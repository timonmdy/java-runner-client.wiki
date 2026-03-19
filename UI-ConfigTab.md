# UI: ConfigTab

Source: `src/renderer/components/profiles/ConfigTab.tsx`

Per-profile configuration editor. Organised into five sub-sections accessed via an inner tab bar.

---

## Sections

| Section | Contents |
|---------|----------|
| General | Auto-start, auto-restart, restart delay, restart-process button |
| Files & Paths | JAR path, working directory, Java executable — each with a folder picker button |
| JVM Args | `ArgList` for `-Xmx`, `-XX:+…` etc. |
| Properties (-D) | `PropList` for `-Dkey=value` system properties |
| Program Args | `ArgList` for arguments passed after `-jar` |

---

## Draft / Save Pattern

`ConfigTab` keeps a local `draft` copy of the active profile. Changes mutate the draft only — nothing is persisted until the user clicks **Save**.

- `isDirty` is a memoized `JSON.stringify` comparison between `draft` and `activeProfile`
- "unsaved changes" warning and "restart needed" hint appear in the toolbar when dirty and a process is running
- `saved` state triggers a brief "Saved" label on the button

Profile switches (change to `activeProfile.id`) reset the draft and clear the dirty flag.

---

## Pending Arg Warning

When a user types into the draft input of `ArgList` or `PropList` but has not clicked `+ Add`, `onPendingChange(true)` fires. `ConfigTab` stores this as `pendingArg`.

If the user then clicks a different section tab, a `Dialog` intercepts the navigation:

> "You have text in the argument input that hasn't been added yet. Click '+ Add' first, otherwise it will not take effect. Switch anyway?"

On confirm: `pendingArg` is cleared and the section switches.  
On cancel: the dialog closes and the current section is kept.

---

## Command Preview

The bottom of every section shows a live **Command preview** panel, rebuilt from the draft on every render:

```
java -Xmx2g -Dserver.port=8080 -jar C:\servers\app.jar --nogui
```

Only enabled args/props/programArgs appear. Uses `buildCmdPreview(draft)` — a pure function local to the file.

---

## Restart Button

In the `General` section, when a process is running, a **Restart process** button appears. It calls:

```typescript
await stopProcess(draft.id)
setTimeout(() => startProcess(draft), 800)
```

The 800 ms delay gives the OS time to fully release the process before re-spawning.

---

## FilesSection

The three path inputs use `window.api.pickJar()`, `window.api.pickDir()`, and `window.api.pickJava()` behind folder icon buttons (rendered as `FolderBtn`). Each returns an absolute path or `null` on cancel.
