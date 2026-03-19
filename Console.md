# Console

The Console tab is the primary interface for running and interacting with a Java process.

## Controls

| Control | Action |
|---------|--------|
| **Run / Stop** button | Start or forcefully stop the process |
| **Clear** | Discard all buffered output (also `Ctrl+L`) |
| Search icon | Open the search bar (also `Ctrl+F`) |
| Line counter | Shows total buffered lines |

## Sending Commands

Type in the input bar at the bottom and press `Enter`. The command is written to the process's stdin followed by a newline.

- `Up` / `Down` arrows navigate command history
- History size is configurable in Settings (default: 200)

## Search

Press `Ctrl+F` or click the search icon to open the search bar.

- Type to filter — all matching lines are highlighted
- `Enter` jumps to the next match, `Shift+Enter` to the previous
- Match counter shows current position (e.g. `3 / 12`)
- `Esc` closes search and returns to live scrolling

## Output Types

Lines are colour-coded by type:

| Type | Colour | Source |
|------|--------|--------|
| `stdout` | Default text | Process standard output |
| `stderr` | Red | Process standard error |
| `input` | Blue | Commands you sent |
| `system` | Muted | JRC lifecycle messages (start, stop, PID) |

## Auto-scroll

The console auto-scrolls to new output. Scrolling up pauses auto-scroll — a **scroll to bottom** link appears in the toolbar. Auto-scroll resumes when you reach the bottom.

## Line Numbers

Enable **Show line numbers** in Settings to display a gutter with per-session line numbers.

## Buffer Limit

Older lines are discarded once the buffer reaches the configured limit (default: 5000 lines). The limit is adjustable in Settings.

## Console Persistence

Console output is saved to `sessionStorage` keyed by profile ID. It survives tab switches and panel navigation but is cleared when the app restarts.
