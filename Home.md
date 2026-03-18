# Java Runner Client — Wiki

Java Runner Client (JRC) is a desktop application built with Electron, React, and TypeScript for running and managing Java JAR files as persistent background processes. It provides per-profile configuration, live console I/O, system tray integration, and a process scanner.

---

## Architecture Overview

JRC follows a standard Electron architecture with a strict security boundary between the main process and the renderer.

```
┌──────────────────────────────────────────────────────┐
│  Renderer Process (React + Vite)                     │
│  src/renderer/                                       │
│  - React UI components                               │
│  - AppStore (useReducer context)                     │
│  - Communicates only via window.api                  │
└──────────────────────┬───────────────────────────────┘
                       │  contextBridge (preload.ts)
┌──────────────────────▼───────────────────────────────┐
│  Main Process (Node.js / Electron)                   │
│  src/main/                                           │
│  - main.ts         — app entry, window, tray, IPC    │
│  - preload.ts      — secure bridge definition        │
│  - processManager.ts — spawn/kill/monitor Java procs │
│  - store.ts        — electron-store persistence      │
└──────────────────────────────────────────────────────┘
```

All IPC channel names are defined in a single constants object in `src/main/shared/types.ts` (`IPC`). No magic strings are used anywhere else.

---

## Tech Stack

| Layer       | Technology                          | Version  |
|-------------|-------------------------------------|----------|
| Runtime     | Electron                            | 28       |
| UI          | React                               | 18       |
| Language    | TypeScript                          | 5.3      |
| Bundler     | Vite                                | 5        |
| Styling     | Tailwind CSS                        | 3        |
| State       | React Context + useReducer          | —        |
| Persistence | electron-store                      | 8        |
| Packaging   | electron-builder                    | 24       |
| Icons       | react-icons                         | 5        |

---

## Repository Structure

```
java-runner-client/
├── resources/              Icon assets (.ico, .png, .icns, .svg)
├── src/
│   ├── config/             App-wide configuration files
│   │   └── FAQ.config.ts   FAQ topic/item definitions
│   ├── main/               Electron main process
│   │   ├── shared/
│   │   │   └── types.ts    Shared types + IPC channel names
│   │   ├── main.ts         Entry point, window, tray, IPC handlers
│   │   ├── preload.ts      contextBridge — defines window.api
│   │   ├── processManager.ts  Java process lifecycle
│   │   └── store.ts        Persistent storage helpers
│   └── renderer/           React renderer process
│       ├── components/
│       │   ├── common/     Shared UI primitives
│       │   ├── console/    ConsoleTab
│       │   ├── faq/        FaqPanel
│       │   ├── profiles/   ProfileSidebar, ConfigTab, ProfileTab
│       │   ├── settings/   SettingsTab
│       │   └── utils/      UtilitiesTab (activity log + scanner)
│       ├── store/
│       │   └── AppStore.tsx  React context + reducer
│       ├── styles/
│       │   └── globals.css
│       ├── types/
│       │   └── index.ts    Renderer types + window.api declaration
│       ├── App.tsx
│       ├── main.tsx
│       └── index.html
├── tailwind.config.js
├── vite.config.ts
├── tsconfig.json           Renderer TypeScript config
├── tsconfig.main.json      Main process TypeScript config
└── package.json
```

---

## Key Concepts

### Profiles

A profile is the central data entity. Each profile maps to exactly one JAR file and stores all configuration needed to spawn it: JVM args, system properties (`-D`), program args, working directory, and java executable path. Profiles are persisted via electron-store and loaded on startup.

### Process Management

Each profile can have at most one running Java process at a time. The `ProcessManager` class in `processManager.ts` handles spawning, I/O capture, graceful shutdown, auto-restart on crash, and process scanning. See [Process Management](Process-Management) for full technical detail.

### IPC Bridge

The renderer never imports Electron directly. All communication goes through `window.api`, which is populated by `preload.ts` using Electron's `contextBridge`. This is the security boundary. See [IPC API](IPC-API) for the full API reference.

### State Management

Renderer state is managed by a single `useReducer` store (`AppStore.tsx`) wrapped in React Context. There is no external state library. Console logs are persisted to `sessionStorage` per profile so they survive React re-renders but not app restarts.

---

## Getting Started

### Prerequisites

- Node.js >= 18
- npm >= 9
- Java installed and on PATH (or configure per-profile)

### Development

```bash
npm install
npm run dev
```

Starts Vite dev server on `http://localhost:5173` and launches Electron pointing at it.

### Production Build

```bash
npm run dist
```

Compiles TypeScript, bundles the renderer with Vite, then packages with electron-builder. Outputs an NSIS installer on Windows, AppImage on Linux.

---

## Configuration File Location

electron-store saves configuration to:

| OS      | Path                                                              |
|---------|-------------------------------------------------------------------|
| Windows | `%APPDATA%\java-runner-client\java-runner-config.json`            |
| Linux   | `~/.config/java-runner-client/java-runner-config.json`            |
| macOS   | `~/Library/Application Support/java-runner-client/java-runner-config.json` |

---

## Wiki Pages

- [Home](Home) — this page
- [Process Management](Process-Management) — deep dive into process lifecycle, I/O, auto-restart, scanner
- [IPC API](IPC-API) — overview of the contextBridge API surface
- [IPC Route: profiles](IPC-Route-profiles) — profile CRUD handlers
- [IPC Route: process](IPC-Route-process) — process start/stop/input/scan/kill handlers
- [IPC Route: settings](IPC-Route-settings) — settings get/save handlers
- [IPC Route: dialog](IPC-Route-dialog) — native file picker dialogs
- [IPC Route: window](IPC-Route-window) — window minimize/close handlers
