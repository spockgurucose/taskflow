# TaskFlow

A fast, local-first task management app with natural language input.

## Features

- **Natural Language Input** — Type `Buy groceries tomorrow at 5pm #shopping !high` and it parses dates, tags, and priorities automatically
- **Priority Grouping** — Tasks auto-sort by High / Medium / Low priority
- **Projects** — Create color-coded projects, auto-created with `//ProjectName` syntax
- **Tags** — Add tags with `#tag` syntax, filter by tag in sidebar
- **Calendar View** — Monthly calendar showing tasks by due date
- **Recurring Tasks** — Daily, weekly, monthly, yearly recurrence with auto-creation
- **Subtasks** — Break tasks into smaller steps
- **Search** — Filter tasks instantly with search (keyboard shortcut: `/`)
- **Keyboard Shortcuts** — `q/a` quick add, `1-5` switch views, `/` search
- **Local-First** — All data stored in localStorage, no account needed
- **Dark Theme** — Clean, modern dark UI

## Quick Start

```
node server.js
```

Open http://localhost:3000

## Natural Language Syntax

| Input | Result |
|-------|--------|
| `tomorrow at 5pm` | Due tomorrow at 5:00 PM |
| `next monday` | Due next Monday |
| `in 3 days` | Due 3 days from now |
| `#shopping` | Tagged "shopping" |
| `!high` / `!medium` / `!low` | Priority level |
| `//Work` | Assigned to "Work" project |

## Tech Stack

- Vanilla HTML/CSS/JS (zero dependencies)
- Node.js static file server
- localStorage for persistence
