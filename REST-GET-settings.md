# REST: GET /settings

Returns the current application settings.

---

## Request

```
GET /settings
```

No parameters, no body.

---

## Response

**200 OK**

Always returns a complete `AppSettings` object. Missing fields in the stored config are filled with defaults.

```json
{
  "launchOnStartup": false,
  "startMinimized": false,
  "minimizeToTray": true,
  "consoleFontSize": 13,
  "consoleMaxLines": 5000,
  "consoleWordWrap": false,
  "consoleLineNumbers": false,
  "consoleHistorySize": 200,
  "theme": "dark"
}
```

See [Settings Reference](Settings-Reference) for full field documentation and valid ranges.
