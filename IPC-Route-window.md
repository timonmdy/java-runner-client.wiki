# IPC Route: window

Window control handlers. These use `send` (fire-and-forget) because they return no value. Both are triggered from `TitleBar.tsx` — the custom frameless title bar.

---

## window:minimize

**Transport:** send

Minimizes the main window to the taskbar.

### Handler
```typescript
ipcMain.on(IPC.WINDOW_MINIMIZE, () => mainWindow?.minimize())
```

---

## window:close

**Transport:** send

Handles the close button. Behaviour depends on `minimizeToTray`:

- `true` — hides the window, app stays alive in tray
- `false` — sets `forceQuit = true` and calls `app.quit()`

### Handler
```typescript
ipcMain.on(IPC.WINDOW_CLOSE, () => {
  if (getSettings().minimizeToTray) mainWindow?.hide()
  else { forceQuit = true; app.quit() }
})
```

---

## Notes

The `forceQuit` flag in `main.ts` prevents the `close` event handler on the window from suppressing a deliberate quit (e.g. from the tray "Quit" item or `app.quit()` calls).

For full window and tray lifecycle details see [Tray & Window Lifecycle](Tray-and-Window-Lifecycle).
