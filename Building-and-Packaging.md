# Building and Packaging

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start Vite dev server and Electron simultaneously |
| `npm run build` | Compile renderer (Vite) and main process (tsc) |
| `npm run dist` | Build then package with electron-builder |

## Output

`npm run dist` produces:

- **Windows** — NSIS installer in `dist/` (`Java Runner Client Setup x.x.x.exe`)
- **Linux** — AppImage in `dist/`
- **macOS** — `.dmg` in `dist/`

## electron-builder Config

Defined in `package.json` under `"build"`:

```json
{
  "appId": "com.javarunner.client",
  "productName": "Java Runner Client",
  "icon": "resources/icon",
  "files": ["dist/**/*", "resources/**/*"],
  "win": { "target": "nsis", "icon": "resources/icon.ico" },
  "linux": { "target": "AppImage", "icon": "resources/icon.png" },
  "mac": { "icon": "resources/icon.icns" },
  "nsis": { "oneClick": false, "allowToChangeInstallationDirectory": true }
}
```

## TypeScript Compilation

Two separate tsconfig files are used:

| File | Scope | Output |
|------|-------|--------|
| `tsconfig.json` | Renderer (Vite handles emit) | — |
| `tsconfig.main.json` | Main process | `dist/main/` |

## Version

The app version is read from `package.json` at build time and injected into the renderer via Vite's `define` option as `__APP_VERSION__`. It is displayed in **Settings → About**.

To release a new version, increment the `version` field in `package.json` before running `npm run dist`.
