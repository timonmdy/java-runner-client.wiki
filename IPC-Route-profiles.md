# IPC Route: profiles

Handlers for creating, reading, updating, and deleting profiles. Profiles are persisted via electron-store to the platform-specific config directory.

---

## profiles:getAll

**Transport:** invoke
**Handler:** `ipcMain.handle(IPC.PROFILES_GET_ALL, () => getAllProfiles())`

Returns all stored profiles in insertion order.

### Request

No parameters.

### Response

```typescript
Profile[]
```

An array of all profiles. Returns an empty array if none exist.

### Profile Shape

```typescript
interface Profile {
  id:                  string            // UUID v4
  name:                string            // Display name
  jarPath:             string            // Absolute path to JAR
  workingDir:          string            // Working directory (empty = JAR dir)
  jvmArgs:             JvmArgument[]
  systemProperties:    SystemProperty[]
  programArgs:         ProgramArgument[]
  javaPath:            string            // Java executable (empty = PATH)
  autoStart:           boolean           // Start on app launch
  autoRestart:         boolean           // Restart on crash
  autoRestartInterval: number            // Seconds between restart attempts
  color:               string            // Hex accent color
  createdAt:           number            // Unix timestamp (ms)
  updatedAt:           number            // Unix timestamp (ms)
}

interface JvmArgument     { value: string; enabled: boolean }
interface ProgramArgument { value: string; enabled: boolean }
interface SystemProperty  { key: string; value: string; enabled: boolean }
```

---

## profiles:save

**Transport:** invoke
**Handler:** `ipcMain.handle(IPC.PROFILES_SAVE, (_e, profile) => { saveProfile(profile); processManager.updateProfileSnapshot(profile) })`

Upserts a profile. If a profile with the same `id` exists it is replaced; otherwise a new entry is appended. `updatedAt` is stamped server-side in `store.ts`.

Also calls `processManager.updateProfileSnapshot(profile)` so any running process for this profile will use updated config on the next auto-restart.

### Request

```typescript
profile: Profile
```

The complete profile object. All fields must be present.

### Response

```typescript
void
```

---

## profiles:delete

**Transport:** invoke
**Handler:** `ipcMain.handle(IPC.PROFILES_DELETE, (_e, id) => deleteProfile(id))`

Removes a profile by ID. Does not stop a running process — the caller is responsible for stopping the process first if needed.

Console logs stored in the renderer's `sessionStorage` for this profile are cleared by the renderer immediately before calling this handler (see `AppStore.deleteProfile`).

### Request

```typescript
id: string   // Profile UUID
```

### Response

```typescript
void
```

### Notes

- The renderer prevents deleting the last remaining profile (enforced in `ProfileSidebar`)
- If the deleted profile was the active one, the renderer switches to the first remaining profile

---

## Storage Implementation

`src/main/store.ts` wraps electron-store:

```typescript
export function getAllProfiles(): Profile[]
export function saveProfile(profile: Profile): void   // upsert + stamps updatedAt
export function deleteProfile(id: string): void
```

The store file is named `java-runner-config` and uses the schema:

```typescript
interface StoreSchema {
  profiles: Profile[]
  settings: AppSettings
}
```
