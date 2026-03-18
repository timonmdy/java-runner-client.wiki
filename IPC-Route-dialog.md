# IPC Route: dialog

Handlers that open native OS file picker dialogs. All three handlers use Electron's `dialog.showOpenDialog()` and are attached to `mainWindow` so the dialog is modal to the application window.

---

## dialog:pickJar

**Transport:** invoke

Opens a native file open dialog filtered to `.jar` files.

### Request

No parameters.

### Response

```typescript
string | null
```

The absolute path to the selected file, or `null` if the user cancelled.

### Dialog Configuration

```typescript
{
  filters: [{ name: 'JAR', extensions: ['jar'] }],
  properties: ['openFile']
}
```

### Usage

Triggered by the folder button next to the "JAR File" input in `ConfigTab → Files & Paths`. On selection, the renderer calls `update({ jarPath: result })` to update the draft profile.

---

## dialog:pickDir

**Transport:** invoke

Opens a native directory picker dialog.

### Request

No parameters.

### Response

```typescript
string | null
```

The absolute path to the selected directory, or `null` if the user cancelled.

### Dialog Configuration

```typescript
{
  properties: ['openDirectory']
}
```

### Usage

Triggered by the folder button next to the "Working Directory" input in `ConfigTab → Files & Paths`.

---

## dialog:pickJava

**Transport:** invoke

Opens a native file open dialog for selecting a Java executable. Accepts `.exe` and any extension (for Unix compatibility).

### Request

No parameters.

### Response

```typescript
string | null
```

The absolute path to the selected executable, or `null` if the user cancelled.

### Dialog Configuration

```typescript
{
  filters: [{ name: 'Executable', extensions: ['exe', '*'] }],
  properties: ['openFile']
}
```

### Usage

Triggered by the folder button next to the "Java Executable" input in `ConfigTab → Files & Paths`. If left empty, the profile uses `java` from the system PATH.

---

## Notes

All three handlers are `async` and `await` the dialog result before returning. The renderer `await`s the handler response via `window.api.pickJar()` etc. and checks for `null` before applying the value to the draft profile.
