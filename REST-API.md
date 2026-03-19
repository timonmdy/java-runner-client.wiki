# REST API

JRC exposes an optional HTTP server (`src/main/server.ts`) built with Express. It provides programmatic access to the same operations available through the UI — managing profiles, controlling processes, and querying state — from external scripts, CI pipelines, or other tooling.

---

## Enabling the Server

The server is started from `main.ts` after the app is ready. By default it listens on `http://localhost:3000`. The port is configurable via app settings.

---

## Base URL

```
http://localhost:3000
```

All routes are relative to this base.

---

## Request & Response Format

- All request bodies are `application/json`
- All responses are `application/json`
- Successful responses use `2xx` status codes
- Error responses use `4xx` / `5xx` with a body of `{ "error": "<message>" }`

### Common error shape

```json
{
  "error": "Profile not found"
}
```

---

## Authentication

The server binds to `localhost` only and has no authentication by default. It is not intended to be exposed to a network. Do not bind it to `0.0.0.0` without adding authentication.

---

## Routes

### Profiles

| Method | Path | Description |
|--------|------|-------------|
| GET    | [/profiles](REST-GET-profiles)              | List all profiles |
| POST   | [/profiles](REST-POST-profiles)             | Create a profile |
| PUT    | [/profiles/:id](REST-PUT-profiles-id)       | Update a profile |
| DELETE | [/profiles/:id](REST-DELETE-profiles-id)    | Delete a profile |

### Process Control

| Method | Path | Description |
|--------|------|-------------|
| GET    | [/profiles/:id/state](REST-GET-profiles-id-state)   | Get process state for a profile |
| POST   | [/profiles/:id/start](REST-POST-profiles-id-start)  | Start the process for a profile |
| POST   | [/profiles/:id/stop](REST-POST-profiles-id-stop)    | Stop the process for a profile |
| POST   | [/profiles/:id/input](REST-POST-profiles-id-input)  | Send stdin to a running process |

### System

| Method | Path | Description |
|--------|------|-------------|
| GET    | [/processes](REST-GET-processes)            | List all Java processes (system-wide scan) |
| DELETE | [/processes/:pid](REST-DELETE-processes-pid) | Kill a process by PID |
| GET    | [/log](REST-GET-log)                        | Get the activity log |

### Settings

| Method | Path | Description |
|--------|------|-------------|
| GET    | [/settings](REST-GET-settings)              | Get app settings |
| PUT    | [/settings](REST-PUT-settings)              | Update app settings |

---

## Relationship to IPC API

The REST API is a thin HTTP wrapper around the same `processManager` and `store` singletons used by the IPC handlers. The business logic is identical — a `POST /profiles/:id/start` call invokes `processManager.start()` the same way `process:start` IPC does.

Console output (`console:line`) is not available over REST. For real-time streaming use the IPC push events from within the Electron renderer, or implement a WebSocket endpoint.
