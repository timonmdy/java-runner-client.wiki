# UI Components

All UI components live under `src/renderer/components/`. They are split into functional areas plus a `common/` folder for shared primitives.

---

## Component Tree

```
App
└── AppProvider  (context + useReducer)
    ├── TitleBar
    └── MainLayout
        ├── ProfileSidebar
        │   ├── ProfileItem (×n)
        │   ├── ContextMenu
        │   ├── Dialog (delete confirm)
        │   └── FooterButton (×3)
        └── [main panel — either SidePanel or TabPanel]
            │
            ├── SidePanel (settings / faq / utilities)
            │   ├── SettingsTab
            │   ├── FaqPanel
            │   └── UtilitiesTab
            │       ├── ActivityLogPanel
            │       └── ScannerPanel
            │
            └── TabPanel (console / config / profile)
                ├── ConsoleTab
                ├── ConfigTab
                └── ProfileTab
```

---

## Common Components

### Button (`common/Button.tsx`)

Standard button with three variants and two sizes.

```typescript
interface Props {
  variant?: 'primary' | 'ghost' | 'danger'
  size?:    'sm' | 'md'
  loading?: boolean
}
```

- `primary` — filled with accent color (`bg-accent`)
- `ghost` — transparent with border
- `danger` — transparent with red border/text
- `loading` — shows `…` and sets `disabled`

Profiles can override `primary` styling via `style` prop to use their accent color.

---

### Input (`common/Input.tsx`)

Labelled text input with optional hint text and a `rightElement` slot (used for folder picker buttons in ConfigTab).

```typescript
interface Props extends React.InputHTMLAttributes<HTMLInputElement> {
  label?:        string
  hint?:         string
  rightElement?: React.ReactNode
}
```

---

### Toggle (`common/Toggle.tsx`)

Accessible switch button (`role="switch"`, `aria-checked`). Uses accent color when checked.

```typescript
interface Props {
  checked:   boolean
  onChange:  (v: boolean) => void
  disabled?: boolean
}
```

---

### ArgList (`common/ArgList.tsx`)

Manages a list of `{ value: string; enabled: boolean }` items. Each row has a checkbox toggle, an editable text field, and a delete button. A draft input row with `+ Add` button appends new items.

Notifies parent of pending (unadded) draft text via `onPendingChange` — used by `ConfigTab` to warn before switching sections.

---

### PropList (`common/PropList.tsx`)

Same pattern as `ArgList` but for key-value pairs (`{ key, value, enabled }`). Renders two columns (key / value) per row.

---

### Dialog (`common/Dialog.tsx`)

Modal confirmation dialog rendered into a fixed overlay. Accepts `danger` flag to style the confirm button as destructive.

```typescript
interface Props {
  open:           boolean
  title:          string
  message:        string
  confirmLabel?:  string
  cancelLabel?:   string
  danger?:        boolean
  onConfirm:      () => void
  onCancel:       () => void
}
```

---

### ContextMenu (`common/ContextMenu.tsx`)

Floating context menu positioned at `(x, y)`. Closes on outside click or `Escape`. Clamps to viewport edges. Supports separator items.

```typescript
interface ContextMenuItem {
  label?:    string
  icon?:     React.ReactNode
  danger?:   boolean
  disabled?: boolean
  type?:     'separator'
  onClick?:  () => void
}
```

---

### TitleBar (`common/TitleBar.tsx`)

Frameless window chrome. The outer div has `-webkit-app-region: drag`; the control buttons have `-webkit-app-region: no-drag`. Displays the running process count badge when any process is active.

---

## Detailed Component Pages

- [ConsoleTab](UI-ConsoleTab)
- [ConfigTab](UI-ConfigTab)
- [ProfileSidebar](UI-ProfileSidebar)
