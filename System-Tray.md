# System Tray

JRC runs in the system tray (Windows notification area / macOS menu bar) so processes can keep running after the window is closed.

## Behaviour

- **Double-click** the tray icon to restore the window
- The tray context menu lists all currently running managed processes with their PIDs
- **Quit** in the tray menu exits the app and stops all managed processes

## Minimize to Tray on Close

When **Minimize to tray on close** is enabled in Settings, clicking the window close button hides the window instead of quitting. Processes continue running in the background.

When this setting is disabled, the close button quits the app immediately.

## Launch on Startup

When **Launch on Windows startup** is enabled, JRC registers with the OS to start on login. Combined with **Start minimized to tray**, the app starts silently in the background with no window shown.

## Tray Icon

The tray icon is loaded from `resources/icon.ico` on Windows and `resources/icon.png` on Linux/macOS. See the [Icons](Icons) page for how to replace it.
