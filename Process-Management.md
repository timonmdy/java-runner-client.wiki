# Process Management

All process logic lives in `src/main/processManager.ts` and is exposed as a singleton `processManager` instance imported by `main.ts`.

---

## Spawning a Process

### Argument Construction — `buildArgs(profile)`

Assembles the full command line in order:

1. Java executable (`profile.javaPath` or `"java"`)
2. Enabled JVM args (e.g. `-Xmx2g`, `-XX:+UseG1GC`)
3. Enabled system properties as `-Dkey=value` or `-Dkey`
4. `-jar <jarPath>`
5. Enabled program args (e.g. `--nogui`)

### spawn() call

```typescript
proc = spawn(cmd, args, {
  cwd,
  env: process.env,
  shell: false,
  detached: false,
  stdio: ['pipe', 'pipe', 'pipe']
})
```

- `shell: false` — direct JVM launch, no shell wrapper or quoting issues
- `cwd` — `profile.workingDir` if set, otherwise the directory containing the JAR
- All three stdio streams are piped so ProcessManager captures them in real time

---

## ManagedProcess Wrapper

`ManagedProcess` is a plain tracking object — not a second OS process:

```typescript
interface ManagedProcess {
  process:              ChildProcess
  profileId:            string
  profileName:          string
  jarPath:              string
  startedAt:            number
  intentionallyStopped: boolean  // suppresses auto-restart on exit
}
```

Stored in `Map<string, ManagedProcess>` keyed by profile ID. At most one entry per profile at any time.

---

## Real-Time I/O

### Output capture

```typescript
proc.stdout?.on('data', chunk => this.pushOutput(profileId, chunk, 'stdout', managed))
proc.stderr?.on('data', chunk => this.pushOutput(profileId, chunk, 'stderr', managed))
```

Each chunk is split on `\r?\n`. Empty trailing tokens from the split are dropped. Every line is assigned a unique, incrementing numeric ID via `lineCounters`.

### Line IDs

`lineCounters: Map<string, number>` tracks the next ID per profile. Counters are **never reset** on process restart — IDs are monotonically increasing across the entire session. This means the renderer can use them as stable React keys and for deduplication.

### Duplicate detection

`seenLineIds: Map<string, Set<number>>` records every emitted ID. If a collision is detected, an error is thrown. The set auto-clears at 10,000 entries to prevent unbounded memory growth.

### IPC delivery

```typescript
this.window?.webContents.send(IPC.CONSOLE_LINE, profileId, {
  id, text, type, timestamp: Date.now()
})
```

`type` is one of `stdout | stderr | input | system`.

---

## Process Lifecycle

### Start

1. Reject if profile already has a running process or no JAR path is set
2. Cancel any pending auto-restart timer for this profile
3. Store profile snapshot for potential auto-restart
4. Emit system lines: start command, working dir
5. Spawn the process, create `ManagedProcess` entry
6. Emit system line: PID
7. Attach `stdout`, `stderr`, `error`, `exit` handlers
8. Append entry to activity log (max 500 entries, UUID keyed)
9. Broadcast updated states to renderer

### Stop

1. Set `intentionallyStopped = true` — suppresses auto-restart
2. Cancel any pending restart timer
3. Emit system line: "Stopping process..."

**Windows:** `taskkill /PID {pid} /T /F` (kills entire process tree, forced)  
**Unix:** `SIGTERM` → wait 5 s → `SIGKILL` if still alive

### Exit handling

On the `exit` event:

- Remove from `processes` map
- Emit system line with exit code / signal
- Update activity log entry (`stoppedAt`, `exitCode`, `signal`)
- Broadcast state update
- If exit was non-zero and not intentional and `autoRestart` is enabled → schedule restart timer

---

## Auto-Restart

When a process crashes:

1. Read `autoRestart` and `autoRestartInterval` from the stored profile snapshot
2. Schedule restart after `max(1, autoRestartInterval)` seconds
3. Store timer handle in `restartTimers` map so it can be cancelled
4. On restart, use the **latest** stored snapshot — picks up any config saves made while stopped

Calling `stop()` explicitly cancels any pending restart timer via `cancelRestartTimer()`.

---

## Process Scanner

`scanAllProcesses()` enumerates all OS processes, not just managed ones. Results are sorted with Java processes first.

### Windows (primary path)

PowerShell WMI query run via `EncodedCommand` (avoids encoding issues):

- Fetches full command line, memory in MB, thread count, start time
- Parses JSON output
- Falls back to `tasklist /fo csv` if WMI times out or returns no JSON

### Unix

```bash
ps -eo pid,comm,args
```

Parses line by line. No extended metrics on the basic path.

### Result shape

```typescript
interface JavaProcessInfo {
  pid:        number
  name:       string
  command:    string    // truncated at 400 chars
  isJava:     boolean
  managed:    boolean   // true if JRC spawned this PID
  memoryMB?:  number
  startTime?: string
  threads?:   number
  jarName?:   string    // extracted from -jar flag
}
```

JRC's own process is excluded via `isSelf()` which checks `SELF_PROCESS_NAME`.

---

## Activity Log

In-memory record of all start/stop events. Maximum 500 entries (oldest dropped).

| Field       | Type    | Description                              |
|-------------|---------|------------------------------------------|
| id          | string  | UUID v4                                  |
| profileId   | string  | Owning profile                           |
| profileName | string  | Name at time of start                    |
| jarPath     | string  | JAR path used                            |
| pid         | number  | OS process ID                            |
| startedAt   | number  | Unix ms                                  |
| stoppedAt   | number? | Unix ms, set on exit                     |
| exitCode    | number? | Set on exit                              |
| signal      | string? | Signal name if killed by signal          |

Does not persist across app restarts.

---

## Data Structures Summary

| Map              | Key        | Value            | Lifetime                          |
|------------------|------------|------------------|-----------------------------------|
| `processes`      | Profile ID | ManagedProcess   | While process is running          |
| `lineCounters`   | Profile ID | number           | Full session (survives restarts)  |
| `seenLineIds`    | Profile ID | Set\<number\>    | Per-profile, clears at 10k        |
| `restartTimers`  | Profile ID | Timeout handle   | Until timer fires or is cancelled |
| `profileSnapshots` | Profile ID | Profile        | From first start until app closes |

---

## IPC Flow

```
Java Process (stdout / stderr)
        │  piped ChildProcess streams
        ▼
processManager.pushLine()
        │  webContents.send(IPC.CONSOLE_LINE, profileId, line)
        ▼
preload.ts  onConsoleLine listener
        │  callback(profileId, line)
        ▼
AppStore  dispatch(APPEND_LOG)
        │
        ▼
ConsoleTab re-render
```
