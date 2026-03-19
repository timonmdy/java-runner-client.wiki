# Activity Log

The Activity Log is in **Utilities → Activity Log**. It records every Java process that JRC has started during the current session.

## Columns

Each entry shows:

- **Profile name** and **PID**
- **JAR file name**
- Running indicator (pulsing dot) or stopped status
- **Start time**
- **Duration** (if stopped)
- **Exit code** (green for 0, red for non-zero)

## Refreshing

Click **Refresh** to reload the log from the main process.

## Clearing

Click **Clear** to remove all entries from the log. Running processes are not affected — only the historical records are removed. A confirmation dialog is shown before clearing.

## Limits

The log holds a maximum of 500 entries. Older entries are discarded when the limit is reached.

## Persistence

The activity log lives in memory only for the current app session. It is not written to disk and resets on restart.
