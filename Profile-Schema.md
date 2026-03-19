# Profile Schema

Full reference for the `Profile` type. Profiles are the central data entity in JRC. Each profile stores all configuration needed to spawn one Java process.

Source: `src/main/shared/types.ts`

---

## TypeScript Definition

```typescript
interface Profile {
  id:                  string
  name:                string
  jarPath:             string
  workingDir:          string
  jvmArgs:             JvmArgument[]
  systemProperties:    SystemProperty[]
  programArgs:         ProgramArgument[]
  javaPath:            string
  autoStart:           boolean
  autoRestart:         boolean
  autoRestartInterval: number
  color:               string
  createdAt:           number
  updatedAt:           number
}

interface JvmArgument     { value: string; enabled: boolean }
interface ProgramArgument { value: string; enabled: boolean }
interface SystemProperty  { key: string; value: string; enabled: boolean }
```

---

## Fields

### id
**Type:** string (UUID v4)  
**Set by:** client on creation (`uuidv4()` in `AppStore.createProfile`)

Immutable after creation. Used as the key in all maps, IPC calls, and REST routes.

---

### name
**Type:** string  
**Default:** `"New Profile"`

Display name shown in the sidebar, title bar, and activity log.

---

### jarPath
**Type:** string  
**Default:** `""`

Absolute path to the JAR file. Must be set before the profile can be started. If empty, `processManager.start()` returns `{ ok: false, error: 'No JAR file specified' }`.

---

### workingDir
**Type:** string  
**Default:** `""`

Working directory passed as `cwd` to `spawn()`. Empty string means the directory containing the JAR is used: `path.dirname(profile.jarPath)`.

---

### jvmArgs
**Type:** `JvmArgument[]`  
**Default:** `[{ value: '-Xmx1g', enabled: true }]`

Arguments inserted before `-jar` in the command line. Only items with `enabled: true` are used. Examples: `-Xmx4g`, `-Xms512m`, `-XX:+UseG1GC`, `-agentlib:jdwp=…`.

---

### systemProperties
**Type:** `SystemProperty[]`  
**Default:** `[]`

Passed as `-Dkey=value` (or `-Dkey` when value is empty). Only enabled items are used. Examples: `server.port=8080`, `spring.profiles.active=prod`.

---

### programArgs
**Type:** `ProgramArgument[]`  
**Default:** `[]`

Arguments appended after the JAR path. Only enabled items are used. Examples: `--nogui`, `--world myWorld`, `--config ./config.yml`.

---

### javaPath
**Type:** string  
**Default:** `""`

Path to the `java` executable. Empty string means `java` is resolved from the system PATH. Set this when multiple Java versions are installed or when Java is not on PATH.

Example: `C:\Program Files\Java\jdk-21\bin\java.exe`

---

### autoStart
**Type:** boolean  
**Default:** `false`

When true, `processManager.start(profile)` is called automatically during app initialisation (after all IPC handlers are registered). Requires `jarPath` to be set.

---

### autoRestart
**Type:** boolean  
**Default:** `false`

When true, the process is automatically restarted after a crash (non-zero exit code) unless it was explicitly stopped. The delay before restarting is controlled by `autoRestartInterval`.

---

### autoRestartInterval
**Type:** number  
**Default:** `10`  
**Unit:** seconds  
**Minimum:** 1

Seconds to wait before restarting a crashed process. The actual value used is `Math.max(1, autoRestartInterval)`.

---

### color
**Type:** string (hex)  
**Default:** cycles through `PROFILE_COLORS`

Accent color used for the sidebar dot, active tab underline, Run button, and Save button. Must be a valid CSS hex color.

Available preset colors: `#4ade80` `#60a5fa` `#f472b6` `#fb923c` `#a78bfa` `#34d399` `#fbbf24` `#f87171`

---

### createdAt
**Type:** number (Unix ms)  
**Set by:** client on creation (`Date.now()`)

Immutable after creation.

---

### updatedAt
**Type:** number (Unix ms)  
**Set by:** `store.saveProfile()` on every save

Stamped server-side (in the main process store) rather than by the renderer, ensuring the timestamp reflects when the data was actually persisted.

---

## Command Line Assembly

Given a profile, the full command line is:

```
{javaPath || 'java'}
  [enabled jvmArgs...]
  [-D{key}={value} for enabled systemProperties...]
  -jar {jarPath}
  [enabled programArgs...]
```

This is implemented in `processManager.buildArgs(profile)` and mirrored for display in `ConfigTab.buildCmdPreview(profile)`.
