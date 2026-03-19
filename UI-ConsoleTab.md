# UI: ConsoleTab

Source: `src/renderer/components/console/ConsoleTab.tsx`

The main output view for a profile. Renders live stdout/stderr, accepts stdin commands, and provides search with match highlighting.

---

## Layout

```
┌─ Toolbar ────────────────────────────────────────────────┐
│  [Run/Stop]  PID 14920 ●          [search] [Clear] 432 lines │
├─ Search bar (when open) ─────────────────────────────────┤
│  [ search query…          ]  3/12  ∧  ∨  ✕              │
├─ Error banner (when set) ────────────────────────────────┤
│  No JAR file selected. Go to Configure…           ✕      │
├─ Console output ─────────────────────────────────────────┤
│  (scrollable, selectable)                                │
├─ Input bar ──────────────────────────────────────────────┤
│  ›  [ send command…                              ]       │
└──────────────────────────────────────────────────────────┘
```

---

## Key Behaviours

### Auto-scroll

The output area auto-scrolls to the bottom on each new line when `autoScroll` is `true`. Auto-scroll is disabled when the user scrolls up (detected via scroll event: `scrollHeight - scrollTop - clientHeight >= 40`). A "scroll to bottom" link appears in the toolbar when auto-scroll is off. Auto-scroll re-enables when clicked or when search is closed.

### Command history

Up/Down arrow keys navigate `cmdHistory`. History is stored per session in component state, capped at `settings.consoleHistorySize` entries, and de-duplicated (most recent wins).

### Keyboard shortcuts

| Key | Action |
|-----|--------|
| `Enter` | Send current input |
| `↑` / `↓` | Navigate command history |
| `Ctrl+L` | Clear console output |
| `Ctrl+F` | Open search bar |
| `Escape` (in search) | Close search |

### Search

`searchQuery` is matched case-insensitively against `line.text`. `matchIndices` is a memoized array of matching line indices. Navigation (`goNext` / `goPrev`) cycles through matches and scrolls to them via refs. The current match is highlighted with `bg-yellow-300`; other matches with `bg-yellow-400/30`.

---

## ConsoleLineRow

Each line is rendered by `ConsoleLineRow`, a `React.forwardRef` component. A ref is attached to matched lines so the search can `scrollIntoView` them.

Line colors by type:

| Type | Color class |
|------|-------------|
| `stdout` | `text-text-primary` |
| `stderr` | `text-console-error` (red) |
| `input` | `text-console-input` (blue) |
| `system` | `text-text-muted` (grey) |

`renderHighlighted()` splits the line text around the search term and wraps matches in `<mark>` elements.

---

## State Reset on Profile Switch

When `profileId` changes, the following state is reset:
- `inputValue` → `""`
- `historyIdx` → `-1`
- `errorMsg` → `null`
- `searchOpen` → `false`
- `searchQuery` → `""`
- `searchIdx` → `0`

---

## Props / Context Dependencies

`ConsoleTab` uses `useApp()` and reads:

| Value | Source |
|-------|--------|
| `activeProfile` | current profile |
| `state.consoleLogs[profileId]` | line buffer |
| `state.settings` | font size, word wrap, line numbers |
| `state.processStates` | running state + PID |
| `startProcess` / `stopProcess` | process control |
| `sendInput` | stdin |
| `clearConsole` | log clearing |
| `isRunning` | boolean helper |
