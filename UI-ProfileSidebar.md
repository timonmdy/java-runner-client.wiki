# UI: ProfileSidebar

Source: `src/renderer/components/profiles/ProfileSidebar.tsx`

The left-hand navigation panel. Displays all profiles, a "New Profile" button, a context menu on right-click, and footer navigation buttons.

---

## Layout

```
┌─ Sidebar (w-52) ──────────┐
│  + New Profile            │  ← dashed border button
├───────────────────────────┤
│  ● My Server              │  ← ProfileItem
│    app.jar                │
│  ● Dev Instance      ●    │  ← running indicator dot
│    dev.jar                │
│  ...                      │
├───────────────────────────┤
│  [Tools] Utilities        │  ← FooterButton
│  [?]     FAQ              │
│  [⚙]     Settings         │
└───────────────────────────┘
```

---

## ProfileItem

Renders one profile row. Active profile has `bg-surface-raised`. Running profiles show a pulsing dot next to the color indicator and a second dot on the right edge.

Left-click: sets active profile and calls `onProfileClick()` (resets `MainLayout` to the console tab).  
Right-click: opens `ContextMenu`.

---

## Context Menu

Right-clicking a profile opens a `ContextMenu` with:

| Item | Condition | Action |
|------|-----------|--------|
| Start | Process not running, `jarPath` set | `startProcess(profile)` |
| Start (disabled) | Process not running, no `jarPath` | — |
| Stop | Process running | `stopProcess(profile)` |
| — separator — | — | — |
| Select | Always | Set active + close panel |
| Clear Console | Always | `clearConsole(profile.id)` |
| — separator — | — | — |
| Delete | `profiles.length > 1` | Opens delete confirmation Dialog |
| Delete (disabled) | Only one profile exists | — |

Start/stop errors are shown in an error `Dialog` (not a banner, since the context menu target may not be the active profile).

---

## Footer Buttons

Three `FooterButton` components at the bottom:

| Label | Panel key | Opens |
|-------|-----------|-------|
| Utilities | `'utilities'` | `UtilitiesTab` |
| FAQ | `'faq'` | `FaqPanel` |
| Settings | `'settings'` | `SettingsTab` |

Clicking an active panel button toggles it closed (the parent `MainLayout` handles this via `openPanel()` which compares `prev === p ? null : p`).

The active panel button receives `bg-surface-raised` and `text-text-primary` to indicate the open state.

---

## New Profile

Calls `createProfile()` from the store. A new profile with defaults is immediately added to the list and becomes the active profile. The user is expected to configure it via the Configure tab.
