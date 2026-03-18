# Process Management

This page documents the technical internals of how Java Runner Client spawns, monitors, and manages Java processes.

---

## Overview

JRC spawns and manages single Java processes via Node.js `child_process.spawn()`. Each profile corresponds to one independent Java process. The term "managed process" refers to JRC's internal wrapper object tracking that process — not a separate secondary process.

All process logic lives in `src/main/processManager.ts` and is exposed to the rest of the main process as a singleton `processManager` instance.

---

## Process Launch Architecture

### Argument Construction

`buildArgs(profile)` assembles the full command line:

1. Collect all enabled JVM args (e.g. `-Xmx2g`, `-XX:+UseG1GC`)
2. Add enabled system properties as `-Dkey=value` or `-Dkey`
3. Append `-jar <jarPath>`
4. Append enabled program args (e.g. `--nogui`)

Example output: `java -Xmx2g -Dserver.port=8080 -jar /srv/app.jar --nogui`

### Spawning

```typescript
proc = spawn(cmd, args, {
  cwd,
  env: process.env,
  shell: false,       // direct JVM launch, no shell wrapper
  detached: false,
  stdio: ['pipe', 'pipe', 'pipe']
})
```

- `shell: false` eliminates shell overhead and avoids quoting issues
- All three stdio streams are piped so ProcessManager captures them
- `cwd` defaults to the directory containing the JAR if not set in the profile

### The ManagedProcess Wrapper

`ManagedProcess` is a plain interface — not a process — that tracks metadata alongside the `ChildProcess` handle:

```typescript
interface ManagedProcess {
  process:              ChildProcess
  profileId:            string
  profileName:          string
  jarPath:              string
  startedAt:            number
  intentionallyStopped: boolean
}
```

Active managed processes are stored in `Map<string, ManagedProcess>` keyed by profile ID.

---

## Real-Time I/O

### Output Capture

```typescript
proc.stdout?.on('data', chunk => this.pushOutput(profileId, chunk, 'stdout', managed))
proc.stderr?.on('data', chunk => this.pushOutput(profileId, chunk, 'stderr', managed))
```

Each data chunk is split on `\r?\n`. Empty trailing lines from the split are dropped. Every line is assigned a unique, sequentially incrementing ID using `lineCounters` (a `Map<string, number>` keyed by profile ID).

### Line ID Persistence

Line counters are **not reset** when a process restarts. This means line IDs are stable across the full session, making deduplication in the renderer reliable. The renderer stores logs in `sessionStorage` keyed by profile ID and uses these IDs as React keys.

### Duplicate Detection

`seenLineIds` (`Map<string, Set<number>>`) tracks every emitted ID per profile. If a duplicate is detected, an error is thrown. The set auto-clears when it exceeds 10,000 entries to prevent unbounded memory growth.

### IPC Delivery

Each line is sent to the renderer via:

```typescript
this.window?.webContents.send(IPC.CONSOLE_LINE, profileId, { id, text, type, timestamp })
```

`type` is one of `stdout | stderr | input | system`.

---

## Process Lifecycle

### Start

1. Validate: reject if already running or no JAR path set
2. Cancel any pending auto-restart timer for this profile
3. Store a profile snapshot for potential auto-restart
4. Push system lines: start command, working dir, PID
5. Create `ManagedProcess` entry
6. Attach stdout/stderr/error/exit event handlers
7. Record entry in the activity log (max 500 entries)
8. Broadcast updated state to renderer

### Stop

1. Mark `intentionallyStopped = true` to suppress auto-restart
2. Cancel any pending restart timer
3. Push a system "Stopping process..." line

**Windows:** `taskkill /PID {pid} /T /F` (kills entire process tree)
**Unix:** `SIGTERM` first, then `SIGKILL` after 5 seconds if still running

### Exit Handling

On the `exit` event:

- Remove from `processes` map
- Push a system "stopped" line with exit code/signal
- Update the matching activity log entry
- Broadcast state update
- If exit was non-zero and not intentional and `autoRestart` is enabled → schedule restart

---

## Auto-Restart

When a process crashes (non-zero exit, not intentionally stopped):

1. Read `autoRestart` and `autoRestartInterval` from the stored profile snapshot
2. Schedule restart after `autoRestartInterval` seconds (minimum 1s)
3. Timer handle is stored in `restartTimers` map so it can be cancelled
4. On restart, use the **latest** profile snapshot (captures any config saves made while the process was stopped)

Auto-restart is suppressed if `stop()` is called explicitly before the timer fires.

---

## Process Scanner

`scanAllProcesses()` enumerates all running processes on the machine, not just managed ones.

### Windows (primary)

PowerShell WMI query via `EncodedCommand`:

- Retrieves full command line, memory (MB), thread count, start time for every process
- Identifies Java by `java` in process name or command
- Falls back to `tasklist /fo csv` if WMI is unavailable

### Unix

```bash
ps -eo pid,comm,args
```

- Parses output line by line
- Identifies Java processes by `java` in name or command
- Extracts JAR name from `-jar` flag via regex

### Result Enrichment

Each result is annotated:

- `isJava` — whether the process appears to be a JVM
- `managed` — whether the PID matches an active managed process
- `jarName` — extracted JAR filename if `-jar` is in the command
- `memoryMB`, `threads`, `startTime` — platform-specific, may be undefined on fallback paths

JRC's own process is excluded via `isSelf()` which checks for the `SELF_PROCESS_NAME` constant.

---

## Activity Log

The activity log records every process start/stop event:

| Field       | Type     | Description                        |
|-------------|----------|------------------------------------|
| id          | string   | UUID                               |
| profileId   | string   | Owning profile                     |
| profileName | string   | Display name at time of start      |
| jarPath     | string   | JAR path used                      |
| pid         | number   | OS process ID                      |
| startedAt   | number   | Unix timestamp (ms)                |
| stoppedAt   | number?  | Unix timestamp (ms), set on exit   |
| exitCode    | number?  | Exit code, set on exit             |
| signal      | string?  | Signal name if killed by signal    |

Maximum 500 entries. Oldest entries are removed when the limit is exceeded. The log is in-memory only and does not persist across app restarts.

---

## Data Structures Summary

| Map                | Key        | Value                   | Lifetime                        |
|--------------------|------------|-------------------------|---------------------------------|
| `processes`        | Profile ID | ManagedProcess          | While process is running        |
| `lineCounters`     | Profile ID | number                  | Entire session (survives restart)|
| `seenLineIds`      | Profile ID | Set\<number\>           | Per-profile (clears at 10k)     |
| `restartTimers`    | Profile ID | Timeout handle          | Until restart fires or is cancelled |
| `profileSnapshots` | Profile ID | Profile                 | From first start until app closes|

---

## IPC Communication Flow

```
Java Process stdout/stderr
        │
        │ piped (Node.js ChildProcess)
        ▼
ProcessManager.pushLine()
        │
        │ webContents.send(IPC.CONSOLE_LINE, profileId, line)
        ▼
preload.ts onConsoleLine listener
        │
        │ callback(profileId, line)
        ▼
AppStore dispatch(APPEND_LOG)
        │
        ▼
React ConsoleTab re-render
```
