# REST: GET /log

Returns the in-memory activity log of all process start and stop events recorded since the app launched.

---

## Request

```
GET /log
```

No parameters, no body.

---

## Response

**200 OK**

Results are returned newest-first. Maximum 500 entries.

```json
[
  {
    "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "profileId": "550e8400-e29b-41d4-a716-446655440000",
    "profileName": "My Server",
    "jarPath": "C:\\servers\\app.jar",
    "pid": 14920,
    "startedAt": 1700000000000,
    "stoppedAt": 1700003600000,
    "exitCode": 0,
    "signal": null
  },
  {
    "id": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
    "profileId": "550e8400-e29b-41d4-a716-446655440000",
    "profileName": "My Server",
    "jarPath": "C:\\servers\\app.jar",
    "pid": 13755,
    "startedAt": 1699996000000,
    "stoppedAt": 1699999600000,
    "exitCode": 1,
    "signal": null
  }
]
```

### Fields

| Field | Type | Always present | Description |
|-------|------|----------------|-------------|
| `id` | string | Yes | UUID v4 entry identifier |
| `profileId` | string | Yes | Owning profile UUID |
| `profileName` | string | Yes | Profile display name at time of start |
| `jarPath` | string | Yes | JAR path used for this run |
| `pid` | number | Yes | OS process ID |
| `startedAt` | number | Yes | Unix timestamp ms |
| `stoppedAt` | number | No | Unix timestamp ms, absent if still running |
| `exitCode` | number | No | Exit code, absent if still running or killed by signal |
| `signal` | string | No | Signal name if the process was killed by a signal |

---

## Notes

The activity log is in-memory only. It does not persist across app restarts.

An entry without `stoppedAt` represents a currently running process.

`exitCode: 0` indicates clean exit. Non-zero exit codes (when `autoRestart` is enabled) trigger an automatic restart attempt — see [Process Management](Process-Management).
