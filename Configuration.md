# Configuration

Each profile has a **Configure** tab with five sections.

## General

| Setting | Description |
|---------|-------------|
| Auto-start on app launch | Runs this JAR automatically when JRC opens |
| Automatically restart JAR on crash | Restarts the process if it exits with a non-zero exit code |
| Restart delay | Seconds to wait before restarting (default: 10) |
| Restart process | Available while running — stops and restarts with current (unsaved) config |

## Files & Paths

| Field | Description |
|-------|-------------|
| JAR File | Path to the `.jar` file to execute |
| Working Directory | The process's working directory. Defaults to the JAR's parent folder if left empty |
| Java Executable | Path to `java`. Defaults to whatever is on `PATH` |

Use the folder icon buttons to open a file picker.

## JVM Args

Arguments passed to the JVM before `-jar`, for example:

```
-Xmx4g
-Xms512m
-XX:+UseG1GC
```

Each argument is a separate row. Use the checkbox to toggle individual args without deleting them.

## Properties (-D)

System properties passed as `-Dkey=value`, for example:

| Key | Value |
|-----|-------|
| `spring.profiles.active` | `prod` |
| `server.port` | `8080` |

Leave the value field empty to pass `-Dkey` without a value.

## Program Args

Arguments appended after the JAR path, for example:

```
--nogui
--world myWorld
```

## Command Preview

At the bottom of the Configure tab, a live **Command preview** shows the exact command that will be executed, including all enabled args and properties.

## Unsaved Changes

An **unsaved changes** indicator appears in the toolbar when the draft differs from the saved profile. Changes to arguments take effect on the next process start. If the process is running, a **restart needed** hint is shown.

## Pending Arg Warning

If you type in an argument input field but have not yet clicked **+ Add**, a yellow dot appears on the current section tab. Switching sections triggers a confirmation dialog.
