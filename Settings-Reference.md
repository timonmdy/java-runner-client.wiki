# Settings Reference

Full reference for the `AppSettings` type. Persisted via electron-store. Accessible in the UI via Settings panel and programmatically via [IPC](IPC-Route-settings) and [REST](REST-GET-settings).

---

## Schema

```typescript
interface AppSettings {
  launchOnStartup:    boolean
  startMinimized:     boolean
  minimizeToTray:     boolean
  consoleFontSize:    number
  consoleMaxLines:    number
  consoleWordWrap:    boolean
  consoleLineNumbers: boolean
  consoleHistorySize: number
  theme:              'dark'
}
```

---

## Fields

### launchOnStartup
**Type:** boolean  
**Default:** `false`

Register JRC to start automatically when the user logs into Windows. When enabled, the app is launched with `--hidden` if `startMinimized` is also enabled.

> Note: OS registration via `app.setLoginItemSettings()` is not yet wired. The setting is stored and surfaced in the UI but does not currently take effect. See [Tray & Window Lifecycle](Tray-and-Window-Lifecycle).

---

### startMinimized
**Type:** boolean  
**Default:** `false`  
**Requires:** `launchOnStartup: true`

When true, the app window stays hidden on launch. Only the tray icon appears. Disabled in dev mode.

---

### minimizeToTray
**Type:** boolean  
**Default:** `true`

When true, the close button (and OS close event) hides the window instead of quitting. Running processes continue uninterrupted. The app can still be exited via the tray "Quit" item.

---

### consoleFontSize
**Type:** number  
**Default:** `13`  
**Range:** 10–20  
**Unit:** px

Font size for console output and the stdin input bar. Applied via inline `style={{ fontSize }}` on the output container.

---

### consoleMaxLines
**Type:** number  
**Default:** `5000`  
**Range:** 500–50000

Maximum number of lines kept in the console buffer per profile. When exceeded, oldest lines are dropped from the head of the array. Also controls the `sessionStorage` trim in `saveLogs()`.

---

### consoleWordWrap
**Type:** boolean  
**Default:** `false`

When enabled, long lines wrap inside the console output area (`whitespace-pre-wrap break-all`). When disabled, the output area scrolls horizontally (`whitespace-pre`, `min-w-max`).

---

### consoleLineNumbers
**Type:** boolean  
**Default:** `false`

Shows a left gutter with 1-based line numbers in the console output. Line numbers correspond to the position in the current buffer, not the original process output line numbers.

---

### consoleHistorySize
**Type:** number  
**Default:** `200`  
**Range:** 10–2000

Number of previously entered commands stored in the stdin history per session. Navigated with Up/Down arrow keys in the ConsoleTab input. History is stored in component state and does not persist across sessions.

---

### theme
**Type:** `'dark'`  
**Default:** `'dark'`

Reserved for future theme support. Currently only `'dark'` is a valid value. The entire color palette is defined in `tailwind.config.js` and `globals.css`.
