# IPC Route: settings

Handlers for reading and writing application-wide settings. Settings are persisted alongside profiles in electron-store.

---

## settings:get

**Transport:** invoke

Returns the current application settings, merged with defaults so callers always receive a complete `AppSettings` object even if the stored JSON is missing fields added in newer versions.

### Request

No parameters.

### Response

```typescript
AppSettings
```

### AppSettings Shape

```typescript
interface AppSettings {
  launchOnStartup:    boolean   // Register with OS autostart
  startMinimized:     boolean   // Hide window on launch (requires launchOnStartup)
  minimizeToTray:     boolean   // Close button hides to tray instead of quitting
  consoleFontSize:    number    // px, 10–20
  consoleMaxLines:    number    // Lines kept in buffer, 500–50000
  consoleWordWrap:    boolean   // Wrap long lines in console output
  consoleLineNumbers: boolean   // Show line number gutter
  consoleHistorySize: number    // Command history entries, 10–2000
  theme:              'dark'    // Reserved for future themes
}
```

### Defaults

```typescript
const DEFAULT_SETTINGS: AppSettings = {
  launchOnStartup:    false,
  startMinimized:     false,
  minimizeToTray:     true,
  consoleFontSize:    13,
  consoleMaxLines:    5000,
  consoleWordWrap:    false,
  consoleLineNumbers: false,
  consoleHistorySize: 200,
  theme:              'dark',
}
```

Defaults are merged with stored values in `getSettings()` using object spread, so new fields introduced in future versions will fall back to their defaults when reading an older config file.

---

## settings:save

**Transport:** invoke

Overwrites the stored settings with the provided object. The caller is expected to pass the complete `AppSettings` shape.

### Request

```typescript
settings: AppSettings
```

### Response

```typescript
void
```

### Side Effects

- Persists to disk via electron-store immediately
- The renderer dispatches `SET_SETTINGS` to update local state after a successful save

### Notes

`launchOnStartup` and `startMinimized` are stored but the actual OS autostart registration is not currently wired in `main.ts` — this is a known gap for future implementation using `app.setLoginItemSettings()`.
