# IPC API

The renderer communicates with the Electron main process exclusively through a typed, whitelisted bridge defined in `src/main/preload.ts` and exposed as `window.api` via `contextBridge`.

The renderer has no direct access to Node.js, Electron, or the filesystem.

---

## Security Model

```
Renderer (React)
      │  window.api.*
      ▼
preload.ts  ← contextBridge (isolated world boundary)
      │  ipcRenderer.invoke / send / on
      ▼
main.ts  ← ipcMain.handle / on
      │
      ▼
processManager / store / dialog / BrowserWindow
```

Window options that enforce this:

```typescript
{
  contextIsolation: true,    // renderer cannot access Node globals
  nodeIntegration:  false,   // no require() in renderer
  sandbox:          false,   // preload has Node access; renderer does not
}
```

---

## Channel Name Constants

All channel names are defined in `src/main/shared/types.ts`:

```typescript
export const IPC = {
  PROFILES_GET_ALL:      'profiles:getAll',
  PROFILES_SAVE:         'profiles:save',
  PROFILES_DELETE:       'profiles:delete',
  PROCESS_START:         'process:start',
  PROCESS_STOP:          'process:stop',
  PROCESS_SEND_INPUT:    'process:sendInput',
  PROCESS_GET_STATES:    'process:getStates',
  PROCESS_GET_LOG:       'process:getLog',
  PROCESS_CLEAR_LOG:     'process:clearLog',
  PROCESS_SCAN_ALL:      'process:scanAll',
  PROCESS_KILL_PID:      'process:killPid',
  PROCESS_KILL_ALL_JAVA: 'process:killAllJava',
  CONSOLE_LINE:          'console:line',
  SETTINGS_GET:          'settings:get',
  SETTINGS_SAVE:         'settings:save',
  DIALOG_PICK_JAR:       'dialog:pickJar',
  DIALOG_PICK_DIR:       'dialog:pickDir',
  DIALOG_PICK_JAVA:      'dialog:pickJava',
  WINDOW_MINIMIZE:       'window:minimize',
  WINDOW_CLOSE:          'window:close',
  TRAY_SHOW:             'tray:show',
} as const
```

No string literals appear outside this object and `preload.ts`.

---

## Transport Types

### invoke — request/response

```typescript
// renderer
const result = await window.api.getProfiles()

// main
ipcMain.handle('profiles:getAll', () => getAllProfiles())
```

### send — fire and forget (renderer → main)

```typescript
// renderer
window.api.minimizeWindow()

// main
ipcMain.on('window:minimize', () => mainWindow?.minimize())
```

### push — streaming (main → renderer)

```typescript
// renderer
const cleanup = window.api.onConsoleLine((profileId, line) => { ... })
// cleanup() removes the listener

// main
win.webContents.send('console:line', profileId, line)
```

---

## Full window.api Surface

| Method | Transport | Returns |
|--------|-----------|---------|
| `getProfiles()` | invoke | `Promise<Profile[]>` |
| `saveProfile(p)` | invoke | `Promise<void>` |
| `deleteProfile(id)` | invoke | `Promise<void>` |
| `startProcess(p)` | invoke | `Promise<{ ok, error? }>` |
| `stopProcess(id)` | invoke | `Promise<{ ok, error? }>` |
| `sendInput(profileId, input)` | invoke | `Promise<void>` |
| `getStates()` | invoke | `Promise<ProcessState[]>` |
| `getProcessLog()` | invoke | `Promise<ProcessLogEntry[]>` |
| `clearProcessLog()` | invoke | `Promise<void>` |
| `scanAllProcesses()` | invoke | `Promise<JavaProcessInfo[]>` |
| `killPid(pid)` | invoke | `Promise<{ ok, error? }>` |
| `killAllJava()` | invoke | `Promise<{ ok, killed }>` |
| `getSettings()` | invoke | `Promise<AppSettings>` |
| `saveSettings(s)` | invoke | `Promise<void>` |
| `pickJar()` | invoke | `Promise<string \| null>` |
| `pickDir()` | invoke | `Promise<string \| null>` |
| `pickJava()` | invoke | `Promise<string \| null>` |
| `minimizeWindow()` | send | `void` |
| `closeWindow()` | send | `void` |
| `onConsoleLine(cb)` | push | `() => void` (cleanup fn) |
| `onStatesUpdate(cb)` | push | `() => void` (cleanup fn) |

---

## Error Handling

Handlers that can fail return `{ ok: boolean; error?: string }`. The renderer checks `res.ok` before proceeding and displays `res.error` in a banner or dialog. Unhandled throws in `ipcMain.handle` reject the renderer Promise.

---

## Adding a New IPC Handler

1. Add the channel constant to `IPC` in `src/main/shared/types.ts`
2. Add `ipcMain.handle` or `ipcMain.on` in `src/main/main.ts`
3. Expose it in `contextBridge.exposeInMainWorld` in `src/main/preload.ts`
4. Add the type signature to the `window.api` declaration in `src/renderer/types/index.ts`
