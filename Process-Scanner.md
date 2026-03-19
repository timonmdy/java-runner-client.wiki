# Process Scanner

The Process Scanner is in **Utilities → Process Scanner**. It lists all running processes on the machine and lets you inspect or kill them.

## Scanning

Click **Scan** to enumerate all processes. Click **Re-scan** to refresh the list. Previously killed processes are removed from the view automatically.

## Filters

| Filter | Description |
|--------|-------------|
| Java only | Shows only processes where the name or command line contains `java` |
| All | Shows every running process |

Use the search box to filter by PID or command string.

## Process Rows

Each row shows:

- **Tags** — `Managed`, `Java`, `Non-Java`, or `Protected` (see below)
- **PID** — process ID
- **Name** — JAR name if detectable, otherwise process name
- **Memory** — working set in MB (where available)

Click the expand arrow to see the full command line, memory, threads, start time, and whether the process is managed by JRC.

## Protected Processes

Some processes are **protected** — they appear in the scanner but are grayed out and marked with a shield badge. Protected processes:

- Are still listed and fully inspectable
- Can be killed individually by clicking their **Kill** button (with confirmation)
- Are **excluded from Kill All Java** — the bulk kill operation skips them

By default, `Java Runner Client` itself is protected. To adjust the list, edit `src/main/config/Scanner.config.ts`:

```typescript
export const SCANNER_PROTECTED_NAMES: string[] = [
  'Java Runner Client',
  // add more process name substrings here
]
```

Matching is case-insensitive and checks both the process name and the full command line.

## Kill All Java

The **Kill All Java** button appears when at least one non-protected Java process is visible. It forcefully terminates all non-protected Java processes on the machine — including those not started by JRC. Protected processes are always skipped.

A confirmation dialog warns that running servers will lose unsaved data.

## Killing a Single Process

Click **Kill** on any row. If the process is not Java, an extra warning is shown before confirming.

## Platform Notes

**Windows** — uses a PowerShell WMI query to retrieve full command lines, memory, thread count, and start time. Falls back to `tasklist /fo csv` if PowerShell is unavailable.

**Linux / macOS** — uses `ps -eo pid,comm,args`.
