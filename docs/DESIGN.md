# StickyToDo — Design Document

## 1. Overview & Goal

A lightweight desktop sticky-note to-do widget for quick daily tasks without opening a full productivity app or browser tab.

## 2. Target User & Primary Use Case

- **User:** Solo laptop user managing daily tasks while working or studying.
- **Core flow:** Glance at pinned tasks on screen, add a quick item in seconds, check off completed items, and keep state saved automatically.

## 3. Scope (v1 vs. Future)

### v1 (MVP)

- Add, toggle complete, edit, and delete to-do items
- Persist tasks and basic note settings (e.g., color theme, always-on-top toggle) locally
- Compact, resizable sticky-note window layout

### Out of Scope for v1

- User accounts, cloud sync, or multi-device conflict resolution
- Reminders/notifications, recurring rules, or team sharing

## 4. Tech Stack

- **UI:** TypeScript + React (or HTML/CSS/JS)
- **Desktop Shell:** Tauri (or Electron)
- **Storage:** Local JSON file / SQLite

## 5. Data Model (Draft)

```json
{
  "note": {
    "title": "Today",
    "theme": "amber",
    "alwaysOnTop": true
  },
  "todos": [
    {
      "id": "uuid-or-string",
      "text": "Finish design doc",
      "completed": false,
      "createdAt": "2026-12-10T14:35:00Z"
    }
  ]
}
```
