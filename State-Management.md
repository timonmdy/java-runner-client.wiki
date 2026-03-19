# State Management

The renderer process uses a single `useReducer` store wrapped in React Context. There is no external state library.

Source: `src/renderer/store/AppStore.tsx`

---

## Store Shape

```typescript
interface AppState {
  profiles:        Profile[]
  activeProfileId: string
  processStates:   ProcessState[]
  settings:        AppSettings | null
  consoleLogs:     Record<string, ConsoleLine[]>
  loading:         boolean
}
```

| Field           | Description |
|-----------------|-------------|
| `profiles`      | All persisted profiles, loaded from main on init |
| `activeProfileId` | The profile currently selected in the sidebar |
| `processStates` | Live running state from the main process; updated via push event |
| `settings`      | App-wide settings, loaded on init |
| `consoleLogs`   | Per-profile console line buffers, keyed by profile ID |
| `loading`       | True until the initial `INIT` action fires |

---

## Actions

| Action type     | Payload                                | Effect |
|-----------------|----------------------------------------|--------|
| `INIT`          | profiles, settings, states             | Sets all initial data, sets `loading: false` |
| `SET_PROFILES`  | profiles                               | Replaces the full profile array |
| `SET_ACTIVE`    | id                                     | Changes the active profile |
| `SET_STATES`    | states                                 | Replaces process state array |
| `SET_SETTINGS`  | settings                               | Replaces settings object |
| `LOAD_LOG`      | profileId, lines                       | Seeds console buffer from sessionStorage |
| `APPEND_LOG`    | profileId, line, maxLines              | Appends one line, trims to maxLines, persists to sessionStorage |
| `CLEAR_LOG`     | profileId                              | Empties buffer and removes sessionStorage key |

---

## Console Log Persistence

Console lines are stored in `sessionStorage` under the key `jrc:console:<profileId>`.

- Lines survive React re-renders and hot-module replacement in dev
- Lines do not survive app restart (sessionStorage is tab-scoped)
- On init, existing sessionStorage logs are loaded back into the store via `LOAD_LOG`
- `APPEND_LOG` calls `saveLogs()` after every new line, trimming to `settings.consoleMaxLines`

---

## Context Value

```typescript
interface AppContextValue {
  state:            AppState
  activeProfile:    Profile | undefined
  setActiveProfile: (id: string) => void
  saveProfile:      (p: Profile) => Promise<void>
  deleteProfile:    (id: string) => Promise<void>
  createProfile:    () => void
  startProcess:     (p: Profile) => Promise<{ ok: boolean; error?: string }>
  stopProcess:      (id: string) => Promise<{ ok: boolean; error?: string }>
  sendInput:        (profileId: string, input: string) => Promise<void>
  clearConsole:     (profileId: string) => void
  saveSettings:     (s: AppSettings) => Promise<void>
  isRunning:        (profileId: string) => boolean
}
```

All methods are stable references wrapped in `useCallback`.

---

## Initialization Sequence

```
AppProvider mounts
    │
    ├─ Promise.all([getProfiles, getSettings, getStates])
    │       │
    │       └─ dispatch INIT
    │
    ├─ For each profile: load sessionStorage logs → dispatch LOAD_LOG
    │
    ├─ Register onConsoleLine listener → dispatch APPEND_LOG on each line
    │
    └─ Register onStatesUpdate listener → dispatch SET_STATES on each update
```

---

## Profile Creation

`createProfile()` builds a new `Profile` with:
- UUID v4 id
- Default JVM arg: `{ value: '-Xmx1g', enabled: true }`
- Color picked from `PROFILE_COLORS` cycling by `profiles.length % colors.length`
- `autoStart: false`, `autoRestart: false`, `autoRestartInterval: 10`

The profile is immediately dispatched locally and saved to main via `window.api.saveProfile()`. No round-trip wait — the UI is optimistic.

---

## Profile Colors

```typescript
export const PROFILE_COLORS = [
  '#4ade80', '#60a5fa', '#f472b6', '#fb923c',
  '#a78bfa', '#34d399', '#fbbf24', '#f87171',
]
```

Used both in `AppStore` (default assignment) and `ProfileTab` (color picker).
