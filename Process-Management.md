# Process Management

JRC spawns and manages Java processes via Node.js `child_process.spawn()`. Each profile maps to one independent Java process.

## Process Launch

When you start a profile, `processManager.start()`:

1. Builds the argument list from the profile (JVM args, system properties, `-jar`, program args)
2. Spawns the process with `shell: false` for direct JVM execution
3. Pipes all three stdio streams
4. Emits system lines to the console (start command, working dir, PID)
5. Records an entry in the activity log

Example command built from a profile:

```
java -Xmx4g -Dserver.port=8080 -jar /path/to/app.jar --nogui
```

## The ManagedProcess Wrapper

`ManagedProcess` is a lightweight in-memory object — not a second process. It stores:

- The `ChildProcess` handle
- Profile ID and name
- JAR path and start timestamp
- `intentionallyStopped` flag (prevents auto-restart on explicit stop)

## Real-Time Output

stdout and stderr are captured line by line and sent to the renderer via the `console:line` IPC channel. Each line receives a persistent, incrementing numeric ID that survives process restarts. Duplicate IDs throw an error.

## Stopping a Process

**Windows** — `taskkill /PID {pid} /T /F` (kills the process tree forcefully).

**Linux / macOS** — sends `SIGTERM`, then `SIGKILL` after 5 seconds if the process has not exited.

## Auto-Restart

If a process exits with a non-zero code and the profile has auto-restart enabled:

1. JRC waits for the configured delay (default: 10 seconds)
2. Restarts using the stored profile snapshot
3. Profile snapshots are updated whenever the user saves the profile

Explicitly stopping a process (via the Stop button) sets `intentionallyStopped = true`, which suppresses auto-restart.

## Process Scanner and Protected Processes

The process scanner enumerates all system processes using platform-native tools. Processes whose name or command line matches an entry in `src/main/config/Scanner.config.ts` are marked as `protected: true`. Protected processes:

- Appear grayed out in the UI
- Are excluded from **Kill All Java**
- Can still be killed individually with explicit confirmation

## Data Structures

| Map | Key | Value | Lifetime |
|-----|-----|-------|----------|
| `processes` | Profile ID | ManagedProcess | Per running process |
| `lineCounters` | Profile ID | Counter number | Per profile, survives restarts |
| `seenLineIds` | Profile ID | Set of IDs | Per profile, auto-clears at 10k |
| `restartTimers` | Profile ID | Timeout handle | Until restart fires or is cancelled |
| `profileSnapshots` | Profile ID | Profile object | While process runs or restart pending |
| `activityLog` | — | ProcessLogEntry[] | Session (max 500) |
