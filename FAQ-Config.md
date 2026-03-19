# FAQ Config

The FAQ content is defined in a single configuration file rather than hardcoded in the component. This makes it easy to add, edit, or reorder questions without touching UI code.

Source: `src/config/FAQ.config.ts`

---

## Structure

```typescript
export interface FaqItem  { q: string; a: string }
export interface FaqTopic { id: string; label: string; items: FaqItem[] }

export const FAQ_TOPICS: FaqTopic[]
```

Topics appear as sidebar navigation items in `FaqPanel`. Items within each topic are rendered as collapsible accordion entries.

---

## Current Topics

| id | label | Items |
|----|-------|-------|
| `general` | General | 4 |
| `setup` | Setup & Config | 3 |
| `usage` | Usage | 3 |
| `examples` | Examples | 2 |

---

## Adding a Question

Open `src/config/FAQ.config.ts` and add an `FaqItem` to the appropriate topic's `items` array:

```typescript
{
  q: 'How do I increase heap size?',
  a: 'In Configure → JVM Args, add -Xmx4g to set the maximum heap to 4 GB.'
}
```

Multi-line answers use `\n` — `FaqEntry` renders the answer with `whitespace-pre-wrap`.

---

## Adding a Topic

Append a new `FaqTopic` to the `FAQ_TOPICS` array:

```typescript
{
  id: 'troubleshooting',
  label: 'Troubleshooting',
  items: [
    { q: 'Why does my process exit immediately?', a: '...' }
  ]
}
```

The `id` must be unique. The `label` is displayed in the sidebar. Order in the array determines display order.

---

## Search Behaviour

`FaqPanel` searches across all topics simultaneously (flattening `FAQ_TOPICS`). When a search query is active, the topic sidebar is hidden and all matching items from all topics are shown together. Matching is case-insensitive substring search against both `q` and `a`.
