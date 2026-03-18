# IPC Route: process

Handlers for the full Java process lifecycle: starting, stopping, sending stdin, querying state, reading the activity log, and the process scanner.

All handlers delegate to the `processManager` singleton (`src/main/processManager.ts`). See [Process Management](Process-Management) for deep technical detail.

---

## process:start

**Transport:** invoke

Spawns a Java process for the given profile. Fails if a process for this profile is already running or if no JAR path is set.

### Request

```typescript
profile: Profile
```

The full profile object. The process is spawned using the exact configuration present in this argument.

### Response

```typescript
{ ok: boolean; error?: string }
```

On success, `ok` is `true`. On failure, `ok` is `false` and `error` contains a human-readable message.

### Side Effects

- Emits `process:statesUpdate` to the renderer
- Emits `console:line` system messages (start command, working dir, PID)
- Appends an entry to the activity log

---

## process:stop

**Transport:** invoke

Requests termination of the running process for the given profile ID. Marks the process as intentionally stopped to suppress auto-restart.

### Request

```typescript
id: string   // Profile ID
```

### Response

```typescript
{ ok: boolean; error?: string }
```

`ok` is `false` with `error: 'Not running'` if no process exists for this profile.

### Platform Behavior

- **Windows:** `taskkill /PID {pid} /T /F` — kills entire process tree
- **Unix:** `SIGTERM`, then `SIGKILL` after 5 seconds if the process has not exited

---

## process:sendInput

**Transport:** invoke

Writes a string to the stdin of the running process. A newline is appended automatically if not already present.

### Request

```typescript
profileId: string
input:     string
```

### Response

```typescript
void
```

The input is also echoed to the console as a line with `type: 'input'`.

---

## process:getStates

**Transport:** invoke

Returns the current runtime state of all managed (running) processes.

### Request

No parameters.

### Response

```typescript
ProcessState[]

interface ProcessState {
  profileId: string
  running:   boolean
  pid?:      number
  startedAt?: number
  exitCode?:  number
}
```

Only profiles with an active process appear in this array.

---

## process:statesUpdate (push)

**Transport:** push (main → renderer)

Broadcast on every process start, stop, or external kill. The renderer registers via `window.api.onStatesUpdate(cb)`.

### Payload

```typescript
ProcessState[]
```

Same shape as `process:getStates` response.

---

## console:line (push)

**Transport:** push (main → renderer)

Emitted for every line of stdout, stderr, stdin echo, and system messages. The renderer registers via `window.api.onConsoleLine(cb)`.

### Payload

```typescript
profileId: string
line: ConsoleLine

interface ConsoleLine {
  id:        number                               // Monotonically incrementing per profile
  text:      string
  type:      'stdout' | 'stderr' | 'input' | 'system'
  timestamp: number                               // Unix ms
}
```

Line IDs are persistent across process restarts within a session.

---

## process:getLog

**Transport:** invoke

Returns the in-memory activity log of all process start/stop events since app launch.

### Request

No parameters.

### Response

```typescript
ProcessLogEntry[]

interface ProcessLogEntry {
  id:          string    // UUID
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

Returned in reverse-chronological order (newest first). Maximum 500 entries.

---

## process:clearLog

**Transport:** invoke

Empties the in-memory activity log. Does not affect running processes.

### Request

No parameters.

### Response

```typescript
void
```

---

## process:scanAll

**Transport:** invoke

Scans the entire OS process list and returns all discovered processes. Java processes are identified by process name or command line and sorted first.

### Request

No parameters.

### Response

```typescript
JavaProcessInfo[]

interface JavaProcessInfo {
  pid:       number
  name:      string
  command:   string
  isJava:    boolean
  managed:   boolean       // true if JRC spawned this process
  memoryMB?: number
  startTime?: string
  threads?:  number
  jarName?:  string        // extracted from -jar flag if present
}
```

JRC's own process is excluded from results. Extended fields (`memoryMB`, `threads`, `startTime`) are available on Windows via WMI and may be absent on the `tasklist` fallback or Unix.

---

## process:killPid

**Transport:** invoke

Force-kills an arbitrary process by PID. Works on both JRC-managed and unmanaged processes.

### Request

```typescript
pid: number
```

### Response

```typescript
{ ok: boolean; error?: string }
```

### Platform Behavior

- **Windows:** `taskkill /PID {pid} /T /F`
- **Unix:** `process.kill(pid, 'SIGKILL')`

If the killed PID matches a managed process, that entry is removed from the `processes` map and a state broadcast is sent.

---

## process:killAllJava

**Transport:** invoke

Calls `scanAllProcesses()` and kills every process where `isJava === true`. This includes processes not managed by JRC.

### Request

No parameters.

### Response

```typescript
{ ok: boolean; killed: number }
```

`killed` is the count of processes successfully terminated.

### Warning

This is a destructive operation. Any Java process on the machine — including IDEs, build tools, or servers not started by JRC — will be killed.
