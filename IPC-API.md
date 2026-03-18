# IPC API

The renderer process communicates with the Electron main process exclusively through a typed, whitelisted bridge defined in `src/main/preload.ts`. The bridge is exposed as `window.api` in the renderer via Electron's `contextBridge`.

No Electron APIs are accessible directly in the renderer. Every operation goes through `window.api`.

---

## Security Model

```
Renderer (React)
      │
      │  window.api.*
      ▼
preload.ts  ←  contextBridge (isolated world boundary)
      │
      │  ipcRenderer.invoke / ipcRenderer.on
      ▼
main.ts  ←  ipcMain.handle / ipcMain.on
      │
      ▼
processManager / store / dialog / BrowserWindow
```

- `contextIsolation: true` — renderer cannot access Node.js globals
- `nodeIntegration: false` — no `require()` in renderer
- `sandbox: false` — preload script has Node access; renderer does not
- Only explicitly listed methods are exposed through the bridge

---

## Channel Name Convention

All IPC channel names are defined as constants in `src/main/shared/types.ts`:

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

### invoke (request/response)

Used for operations that return a value. The renderer `await`s the result.

```typescript
// Renderer
const profiles = await window.api.getProfiles()

// Main
ipcMain.handle('profiles:getAll', () => getAllProfiles())
```

### send (fire and forget)

Used for one-way messages from renderer to main. No return value.

```typescript
// Renderer
window.api.minimizeWindow()

// Main
ipcMain.on('window:minimize', () => mainWindow?.minimize())
```

### push (main to renderer)

Used for streaming data from main to renderer. The renderer registers a callback and receives a cleanup function.

```typescript
// Renderer
const cleanup = window.api.onConsoleLine((profileId, line) => { ... })
// call cleanup() to unsubscribe

// Main
win.webContents.send('console:line', profileId, line)
```

---

## Full window.api Surface

| Method                        | Transport | Returns                        |
|-------------------------------|-----------|--------------------------------|
| `getProfiles()`               | invoke    | `Promise<Profile[]>`           |
| `saveProfile(profile)`        | invoke    | `Promise<void>`                |
| `deleteProfile(id)`           | invoke    | `Promise<void>`                |
| `startProcess(profile)`       | invoke    | `Promise<{ ok, error? }>`      |
| `stopProcess(id)`             | invoke    | `Promise<{ ok, error? }>`      |
| `sendInput(profileId, input)` | invoke    | `Promise<void>`                |
| `getStates()`                 | invoke    | `Promise<ProcessState[]>`      |
| `getProcessLog()`             | invoke    | `Promise<ProcessLogEntry[]>`   |
| `clearProcessLog()`           | invoke    | `Promise<void>`                |
| `scanAllProcesses()`          | invoke    | `Promise<JavaProcessInfo[]>`   |
| `killPid(pid)`                | invoke    | `Promise<{ ok, error? }>`      |
| `killAllJava()`               | invoke    | `Promise<{ ok, killed }>`      |
| `getSettings()`               | invoke    | `Promise<AppSettings>`         |
| `saveSettings(settings)`      | invoke    | `Promise<void>`                |
| `pickJar()`                   | invoke    | `Promise<string \| null>`      |
| `pickDir()`                   | invoke    | `Promise<string \| null>`      |
| `pickJava()`                  | invoke    | `Promise<string \| null>`      |
| `minimizeWindow()`            | send      | `void`                         |
| `closeWindow()`               | send      | `void`                         |
| `onConsoleLine(cb)`           | push      | `() => void` (cleanup)         |
| `onStatesUpdate(cb)`          | push      | `() => void` (cleanup)         |

---

## Route Groups

| Prefix    | Wiki Page                                    | Description                   |
|-----------|----------------------------------------------|-------------------------------|
| profiles: | [IPC Route: profiles](IPC-Route-profiles)   | Profile CRUD                  |
| process:  | [IPC Route: process](IPC-Route-process)     | Process lifecycle + scanner   |
| settings: | [IPC Route: settings](IPC-Route-settings)   | App settings                  |
| dialog:   | [IPC Route: dialog](IPC-Route-dialog)       | Native file pickers           |
| window:   | [IPC Route: window](IPC-Route-window)       | Window controls               |

---

## Error Handling

Handlers that can fail return `{ ok: boolean; error?: string }`. The renderer checks `res.ok` before proceeding. Unhandled throws in `ipcMain.handle` will reject the renderer `Promise`, so all handlers that touch the filesystem or spawn processes use explicit try/catch internally.

---

## Adding a New IPC Handler

1. Add the channel constant to `IPC` in `src/main/shared/types.ts`
2. Add the `ipcMain.handle` or `ipcMain.on` call in `src/main/main.ts`
3. Add the corresponding method to the `contextBridge.exposeInMainWorld` call in `src/main/preload.ts`
4. Add the type signature to the `window.api` declaration in `src/renderer/types/index.ts`
