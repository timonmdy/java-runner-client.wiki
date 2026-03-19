# Getting Started

## Prerequisites

- **Node.js** >= 18
- **npm** >= 9
- **Java** installed (on PATH, or specify path per profile)

## Install and Run (Development)

```bash
cd java-runner-client
npm install
npm run dev
```

Vite starts on `http://localhost:5173` and Electron loads it automatically.

## First Steps

1. Click **New Profile** in the left sidebar.
2. Go to **Configure → Files & Paths** and select your `.jar` file.
3. Switch to the **Console** tab and click **Run**.

## Build for Production

```bash
npm run dist
```

Outputs an installer to `dist/`. On Windows this is an NSIS `.exe` installer.

## Config File Location

electron-store saves all profiles and settings to:

| Platform | Path |
|----------|------|
| Windows  | `%APPDATA%\java-runner-client\java-runner-config.json` |
| Linux    | `~/.config/java-runner-client/java-runner-config.json` |
| macOS    | `~/Library/Application Support/java-runner-client/java-runner-config.json` |

You can edit this JSON file directly — changes take effect on the next app start.
