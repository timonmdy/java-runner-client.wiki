# Java Runner Client — Wiki

Java Runner Client (JRC) is a desktop application built with Electron, React, and TypeScript for running and managing Java JAR files as persistent background processes. It provides per-profile configuration, live console I/O, system tray integration, a process scanner, and both an IPC API (internal) and a REST API (external/programmatic access).

---

## Architecture Overview

JRC follows standard Electron architecture with a strict security boundary between the main and renderer processes, plus an optional HTTP server in the main process for external control.

```
┌──────────────────────────────────────────────────────────┐
│  Renderer Process  (React + Vite)                        │
│  src/renderer/                                           │
│  - Component tree rooted at App.tsx                      │
│  - Single useReducer store (AppStore.tsx)                │
│  - Talks to main only via window.api                     │
└──────────────────────────┬───────────────────────────────┘
                           │  contextBridge  (preload.ts)
┌──────────────────────────▼───────────────────────────────┐
│  Main Process  (Node.js / Electron)                      │
│  src/main/                                               │
│  - main.ts            app entry, window, tray, IPC reg   │
│  - preload.ts         secure bridge → window.api         │
│  - processManager.ts  spawn / kill / monitor Java procs  │
│  - store.ts           electron-store persistence         │
│  - server.ts          Express REST API (optional)        │
└──────────────────────────────────────────────────────────┘
         ▲
         │  HTTP  (default :3000)
┌────────┴─────────────────────────────────────────────────┐
│  External clients  (scripts, CI, other apps)             │
└──────────────────────────────────────────────────────────┘
```

---

## Tech Stack

| Layer       | Technology        | Version |
|-------------|-------------------|---------|
| Runtime     | Electron          | 28      |
| UI          | React             | 18      |
| Language    | TypeScript        | 5.3     |
| Bundler     | Vite              | 5       |
| Styling     | Tailwind CSS      | 3       |
| State       | React Context + useReducer | — |
| Persistence | electron-store    | 8       |
| REST server | Express           | 4       |
| Packaging   | electron-builder  | 24      |
| Icons       | react-icons       | 5       |

---

## Repository Structure

```
java-runner-client/
├── resources/              Icon assets (.ico .png .icns .svg)
├── src/
│   ├── config/
│   │   └── FAQ.config.ts   FAQ topic/item definitions
│   ├── main/
│   │   ├── shared/
│   │   │   └── types.ts    Shared types + IPC channel constants
│   │   ├── main.ts         App entry, window, tray, IPC handlers
│   │   ├── preload.ts      contextBridge — exposes window.api
│   │   ├── processManager.ts  Java process lifecycle
│   │   ├── store.ts        electron-store helpers
│   │   └── server.ts       Express REST API
│   └── renderer/
│       ├── components/
│       │   ├── common/     Button, Input, Toggle, ArgList, PropList,
│       │   │               Dialog, ContextMenu, TitleBar
│       │   ├── console/    ConsoleTab
│       │   ├── faq/        FaqPanel
│       │   ├── profiles/   ProfileSidebar, ConfigTab, ProfileTab
│       │   ├── settings/   SettingsTab
│       │   └── utils/      UtilitiesTab
│       ├── store/
│       │   └── AppStore.tsx  Context + useReducer
│       ├── styles/
│       │   └── globals.css
│       ├── types/
│       │   └── index.ts
│       ├── App.tsx
│       ├── main.tsx
│       └── index.html
├── tailwind.config.js
├── vite.config.ts
├── tsconfig.json
├── tsconfig.main.json
└── package.json
```

---

## Key Concepts

### Profile
The central data entity. Maps one-to-one with a JAR file and stores all spawn configuration. Persisted via electron-store. See [Profile Schema](Profile-Schema).

### Process Management
One Java process per profile maximum. Spawned via `child_process.spawn()` with full stdio capture, auto-restart on crash, and system-wide process scanning. See [Process Management](Process-Management).

### IPC Bridge
All renderer↔main communication goes through `window.api` (contextBridge). No direct Electron imports in the renderer. See [IPC API](IPC-API).

### REST API
An optional Express HTTP server in the main process exposes JRC's capabilities to external scripts and tooling. See [REST API](REST-API).

### State Management
Single `useReducer` store in React Context. Console logs are mirrored to `sessionStorage` per profile. See [State Management](State-Management).

---

## Getting Started

### Prerequisites
- Node.js >= 18
- npm >= 9
- Java on PATH or configured per-profile

### Development
```bash
npm install
npm run dev
```

### Production build
```bash
npm run dist
```

---

## Configuration File Location

| OS      | Path |
|---------|------|
| Windows | `%APPDATA%\java-runner-client\java-runner-config.json` |
| Linux   | `~/.config/java-runner-client/java-runner-config.json` |
| macOS   | `~/Library/Application Support/java-runner-client/java-runner-config.json` |
