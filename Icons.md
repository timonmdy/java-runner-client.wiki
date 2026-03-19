# Icons

Electron requires icons in three formats. All icon files live in `resources/`.

## Required Files

| File | Used for |
|------|----------|
| `resources/icon.ico` | Windows taskbar, window corner, tray, NSIS installer |
| `resources/icon.png` | Linux taskbar and tray; macOS fallback |
| `resources/icon.icns` | macOS Dock, Finder, App Switcher |

## Generating Icons

Start with a **1024x1024 px PNG** source file saved as `resources/icon-master.png`.

### Option A — electron-icon-builder (recommended)

```bash
npm install --save-dev electron-icon-builder
npx electron-icon-builder --input=resources/icon-master.png --output=resources/ --flatten
```

This generates all three formats automatically, including a multi-resolution `.ico`.

### Option B — ImageMagick

```bash
magick convert icon-master.png -define icon:auto-resize=256,128,64,48,32,16 resources/icon.ico
magick convert icon-master.png -resize 512x512 resources/icon.png
```

### Option C — Online tools

- `.ico`: https://www.icoconverter.com/
- `.icns`: https://cloudconvert.com/

## Placeholder Icon

Run `node generate-icon.js` to generate a placeholder SVG at `resources/icon.svg`. Convert it to the required formats before distributing.

## How Icons Are Loaded

In `src/main/main.ts`, the correct icon is resolved at runtime:

```typescript
const ICON_PATH = path.join(
  IS_DEV ? path.join(__dirname, '../../resources') : path.join(process.resourcesPath, 'resources'),
  process.platform === 'win32' ? 'icon.ico' : 'icon.png'
)
```

The same path is used for both the window icon and the tray icon.

## Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| Tray icon is blank | Wrong path | Log `ICON_PATH` in main.ts |
| Window icon did not update | Electron cache | Delete `dist/` and rebuild |
| Blurry tray icon | Source too small | Use at least 512x512 source |
| `.ico` shows only one size | Not multi-resolution | Use electron-icon-builder |
