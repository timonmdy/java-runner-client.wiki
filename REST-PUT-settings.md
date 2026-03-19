# REST: PUT /settings

Updates application settings. Replaces the stored settings with the provided object.

---

## Request

```
PUT /settings
Content-Type: application/json
```

### Body

Complete `AppSettings` object. All fields are required — send the full object to avoid accidentally resetting fields to defaults.

```json
{
  "launchOnStartup": false,
  "startMinimized": false,
  "minimizeToTray": true,
  "consoleFontSize": 14,
  "consoleMaxLines": 10000,
  "consoleWordWrap": true,
  "consoleLineNumbers": false,
  "consoleHistorySize": 500,
  "theme": "dark"
}
```

---

## Response

**200 OK**

Returns the saved settings object:

```json
{
  "launchOnStartup": false,
  "startMinimized": false,
  "minimizeToTray": true,
  "consoleFontSize": 14,
  "consoleMaxLines": 10000,
  "consoleWordWrap": true,
  "consoleLineNumbers": false,
  "consoleHistorySize": 500,
  "theme": "dark"
}
```

**400 Bad Request** — body is missing required fields or contains invalid values.

---

## Notes

Settings take effect immediately for most fields. The following require the next relevant action to take effect:

| Field | When it takes effect |
|-------|---------------------|
| `launchOnStartup` | Requires OS registration (currently not auto-wired — see [Tray & Window Lifecycle](Tray-and-Window-Lifecycle)) |
| `startMinimized` | Next app launch |
| `minimizeToTray` | Next window close action |
| `consoleMaxLines` | Next console line appended |
| `consoleFontSize` | Immediately in open UI |
| `consoleWordWrap` | Immediately in open UI |
| `consoleLineNumbers` | Immediately in open UI |
| `consoleHistorySize` | Next command entered |

The `theme` field is reserved for future use. `"dark"` is the only accepted value.

See [Settings Reference](Settings-Reference) for valid ranges.
