# IPC Route: profiles

Profile CRUD handlers. Profiles are persisted to the platform config directory via electron-store.

---

## profiles:getAll

**Transport:** invoke

Returns all stored profiles in insertion order.

### Request
No parameters.

### Response
```typescript
Profile[]
```

Empty array if no profiles exist.

---

## profiles:save

**Transport:** invoke

Upserts a profile. Matches on `id` — replaces if found, appends if not. Stamps `updatedAt` server-side.

Also calls `processManager.updateProfileSnapshot(profile)` so a running process for this profile will use updated config on the next auto-restart.

### Request
```typescript
profile: Profile   // complete object, all fields required
```

### Response
```typescript
void
```

---

## profiles:delete

**Transport:** invoke

Removes a profile by ID. Does not stop a running process — the caller must stop it first.

The renderer clears the profile's `sessionStorage` log entry before calling this handler (see `AppStore.deleteProfile`).

### Request
```typescript
id: string
```

### Response
```typescript
void
```

### Notes
- The renderer prevents deleting the last remaining profile (enforced in `ProfileSidebar`)
- If the deleted profile was active, the renderer switches to the first remaining profile

---

## Storage Layer

`src/main/store.ts` wraps electron-store:

```typescript
getAllProfiles(): Profile[]
saveProfile(profile: Profile): void   // upsert + stamps updatedAt
deleteProfile(id: string): void
```

See [Profile Schema](Profile-Schema) for the full `Profile` type definition.
