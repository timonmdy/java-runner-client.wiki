# Profiles

Each profile represents one JAR file and its complete configuration. Profiles are independent — they each have their own JVM args, system properties, program args, console output, and process lifecycle.

## Creating a Profile

Click **New Profile** at the top of the sidebar. A profile is created immediately with a default name and a `-Xmx1g` JVM arg.

## Reordering Profiles

Drag profiles up or down in the sidebar using the grip handle on the left side of each row. The new order is persisted automatically — no save button required.

## Profile Identity

The **Profile** tab lets you set:

- **Name** — displayed in the sidebar and title bar
- **Accent colour** — used for the sidebar dot, active tab underline, and Run button

## Deleting a Profile

Go to **Profile → Danger Zone → Delete**. At least one profile must exist at all times — the delete button is disabled when only one profile remains.

Profiles can also be deleted via right-click context menu in the sidebar.

## Context Menu

Right-clicking a profile in the sidebar shows:

| Action | Description |
|--------|-------------|
| Start / Stop | Toggle the process without switching to that profile |
| Select | Switch the active view to this profile |
| Clear Console | Discard all buffered console output |
| Delete | Permanently remove the profile |

## Auto-start

Enable **Auto-start on app launch** in **Configure → General** to have JRC start the JAR automatically when the app opens.

## Profile Storage

Profiles are stored in the electron-store config file as a JSON array. Each profile has an `order` field that determines sidebar position.
