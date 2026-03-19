# IPC Route: process

Handlers for the full Java process lifecycle plus push events for streaming data to the renderer.

All handlers delegate to the `processManager` singleton. See [Process Management](Process-Management) for internals.

---

## process:start

**Transport:** invoke

Spawns a Java process for the given profile.

### Request
```typescript
profile: Profile
```

### Response
```typescript
{ ok: boolean; error?: string }
```

Fails with `ok: false` if a process is already running for this profile or if `jarPath` is empty.

### Side effects
- Emits `process:statesUpdate` to renderer
- Emits `console:line` system messages (command, working dir, PID)
- Appends entry to activity log

---

## process:stop

**Transport:** invoke

Terminates the running process for the given profile ID. Marks as intentionally stopped — suppresses auto-restart.

### Request
```typescript
id: string   // profile ID
```

### Response
```typescript
{ ok: boolean; error?: string }
```

Returns `{ ok: false, error: 'Not running' }` if no process exists.

**Windows:** `taskkill /PID {pid} /T /F`  
**Unix:** `SIGTERM` → 5 s → `SIGKILL`

---

## process:sendInput

**Transport:** invoke

Writes to the stdin of the running process. A newline is appended if not present. The input is also echoed to the console as a `type: 'input'` line.

### Request
```typescript
profileId: string
input:     string
```

### Response
```typescript
void
```

---

## process:getStates

**Transport:** invoke

Returns current runtime state of all active managed processes.

### Request
No parameters.

### Response
```typescript
ProcessState[]

interface ProcessState {
  profileId:  string
  running:    boolean
  pid?:       number
  startedAt?: number
  exitCode?:  number
}
```

Only profiles with an active process appear in this array.

---

## process:statesUpdate  *(push)*

**Transport:** push (main → renderer)

Broadcast whenever a process starts, stops, or is killed externally.

Register: `const cleanup = window.api.onStatesUpdate(cb)`

### Payload
```typescript
ProcessState[]
```

---

## console:line  *(push)*

**Transport:** push (main → renderer)

Emitted for every line of stdout, stderr, stdin echo, and system messages.

Register: `const cleanup = window.api.onConsoleLine(cb)`

### Payload
```typescript
profileId: string
line: ConsoleLine

interface ConsoleLine {
  id:        number    // monotonically incrementing per profile, session-persistent
  text:      string
  type:      'stdout' | 'stderr' | 'input' | 'system'
  timestamp: number    // Unix ms
}
```

---

## process:getLog

**Transport:** invoke

Returns the in-memory activity log (newest first, max 500 entries).

### Request
No parameters.

### Response
```typescript
ProcessLogEntry[]

interface ProcessLogEntry {
  id:          string
  profileId:   string
  profileName: string
  jarPath:     string
  pid:         number
  startedAt:   number
  stoppedAt?:  number
  exitCode?:   number
  signal?:     string
}
```

---

## process:clearLog

**Transport:** invoke

Empties the in-memory activity log. Does not affect running processes.

### Request / Response
None / void.

---

## process:scanAll

**Transport:** invoke

Scans the entire OS process list. Java processes are sorted first.

### Request
No parameters.

### Response
```typescript
JavaProcessInfo[]

interface JavaProcessInfo {
  pid:        number
  name:       string
  command:    string    // max 400 chars
  isJava:     boolean
  managed:    boolean
  memoryMB?:  number
  startTime?: string
  threads?:   number
  jarName?:   string
}
```

JRC's own process is excluded. Extended fields may be absent on Unix or the Windows fallback scanner.

---

## process:killPid

**Transport:** invoke

Force-kills any process by PID, managed or not.

### Request
```typescript
pid: number
```

### Response
```typescript
{ ok: boolean; error?: string }
```

**Windows:** `taskkill /PID {pid} /T /F`  
**Unix:** `process.kill(pid, 'SIGKILL')`

---

## process:killAllJava

**Transport:** invoke

Kills every process where `isJava === true` from the latest scan. Includes processes not managed by JRC.

### Request
No parameters.

### Response
```typescript
{ ok: boolean; killed: number }
```
