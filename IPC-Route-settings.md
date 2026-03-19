# IPC Route: settings

Handlers for reading and writing application-wide settings. Settings are persisted alongside profiles in electron-store.

---

## settings:get

**Transport:** invoke

Returns current settings merged with defaults, guaranteeing a complete `AppSettings` object even when reading configs written by older versions.

### Request
No parameters.

### Response
```typescript
AppSettings
```

See [Settings Reference](Settings-Reference) for the full schema and defaults.

---

## settings:save

**Transport:** invoke

Overwrites the stored settings. Caller must pass the complete `AppSettings` shape.

### Request
```typescript
settings: AppSettings
```

### Response
```typescript
void
```

### Side effects
- Persists to disk immediately via electron-store
- Renderer dispatches `SET_SETTINGS` to update local state after save
