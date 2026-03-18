# IPC Route: window

Handlers for controlling the application window. These are the only IPC channels that use `send` (fire-and-forget) rather than `invoke` because they require no return value.

Both are triggered from the custom frameless title bar (`TitleBar.tsx`) since JRC uses `frame: false` and renders its own window chrome.

---

## window:minimize

**Transport:** send (one-way)

Minimizes the main window to the taskbar.

### Request

No parameters.

### Response

None (fire-and-forget).

### Handler

```typescript
ipcMain.on(IPC.WINDOW_MINIMIZE, () => mainWindow?.minimize())
```

### Usage

Called by `window.api.minimizeWindow()` when the user clicks the minimize button in `TitleBar`.

---

## window:close

**Transport:** send (one-way)

Handles the close button. Behavior depends on the `minimizeToTray` setting:

- `minimizeToTray: true` — hides the window, keeps the app alive in the system tray
- `minimizeToTray: false` — sets `forceQuit = true` and calls `app.quit()`

### Request

No parameters.

### Response

None (fire-and-forget).

### Handler

```typescript
ipcMain.on(IPC.WINDOW_CLOSE, () => {
  if (getSettings().minimizeToTray) mainWindow?.hide()
  else { forceQuit = true; app.quit() }
})
```

### Usage

Called by `window.api.closeWindow()` when the user clicks the close button in `TitleBar`.

---

## Window Lifecycle Notes

### Frameless Window

The main window is created with `frame: false`:

```typescript
mainWindow = new BrowserWindow({
  frame: false,
  backgroundColor: '#08090d',
  ...
})
```

This removes the OS-native title bar entirely. `TitleBar.tsx` renders a custom title bar with `-webkit-app-region: drag` applied to the draggable area and `-webkit-app-region: no-drag` on the control buttons.

### Tray Integration

When `minimizeToTray` is enabled, closing the window via the close button or the OS close event hides it rather than destroying it. The app remains running with a tray icon. Processes continue uninterrupted.

The `forceQuit` flag in `main.ts` is set to `true` before calling `app.quit()` so the `close` event handler on the window knows to allow the quit rather than suppress it.

### Window Visibility on Start

```typescript
mainWindow.once('ready-to-show', () => {
  if (isHidden || (settings.startMinimized && !IS_DEV)) mainWindow?.hide()
  else mainWindow?.show()
})
```

The window starts hidden and is shown in `ready-to-show` to avoid a blank white flash. In development mode, `startMinimized` is ignored so the window always appears.
