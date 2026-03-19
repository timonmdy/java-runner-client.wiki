# REST: GET /processes

Scans the entire OS process list and returns all discovered processes. This is a system-wide operation, not limited to JRC-managed processes.

---

## Request

```
GET /processes
```

### Query parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `java` | boolean | `false` | When `true`, returns only processes where `isJava` is `true` |

Example: `GET /processes?java=true`

No body.

---

## Response

**200 OK**

```json
[
  {
    "pid": 14920,
    "name": "java",
    "command": "java -Xmx2g -jar C:\\servers\\app.jar --nogui",
    "isJava": true,
    "managed": true,
    "memoryMB": 512.4,
    "startTime": "2024-01-15 10:32:11",
    "threads": 42,
    "jarName": "app.jar"
  },
  {
    "pid": 9801,
    "name": "java",
    "command": "java -jar C:\\tools\\other.jar",
    "isJava": true,
    "managed": false,
    "memoryMB": 128.0,
    "startTime": "2024-01-15 09:00:00",
    "threads": 18,
    "jarName": "other.jar"
  }
]
```

### Fields

| Field | Type | Always present | Description |
|-------|------|----------------|-------------|
| `pid` | number | Yes | OS process ID |
| `name` | string | Yes | Process name |
| `command` | string | Yes | Full command line, truncated at 400 chars |
| `isJava` | boolean | Yes | Whether this appears to be a JVM process |
| `managed` | boolean | Yes | Whether JRC spawned this process |
| `memoryMB` | number | No | Working set in MB (Windows WMI / unavailable on fallback) |
| `startTime` | string | No | Human-readable start time (Windows WMI only) |
| `threads` | number | No | Thread count (Windows WMI only) |
| `jarName` | string | No | Filename extracted from `-jar` flag, if present |

Results are sorted with Java processes first.

---

## Notes

JRC's own process is always excluded from results.

Extended fields (`memoryMB`, `threads`, `startTime`) are available on Windows via WMI. They may be absent when the WMI query fails and JRC falls back to `tasklist`, or on Unix where only `ps` is used.

This endpoint triggers a live OS scan on every request. It is not cached.
