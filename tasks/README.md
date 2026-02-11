# Tasks

Task management using markdown files. Each task is a file with metadata.

## Folders

| Folder | What's in it |
|--------|-------------|
| `to-do/` | Active tasks with due dates |
| `completed/` | Finished tasks (for reference) |
| `ideas/` | Backlog items, no date yet |
| `recurring/` | Weekly/monthly task templates |

## Task File Format

```yaml
---
type: task
status: active
due: 2026-02-15
tags: [content, urgent]
---

# Task Title

What needs to be done...

## Checklist
- [ ] Step 1
- [ ] Step 2
```

## Common Commands

Tell your AI:
- "new task: [description]" - Creates in to-do/
- "show tasks due this week"
- "complete [task name]" - Moves to completed/

## Why Files Instead of a Tool?

- AI can see your priorities and help plan
- Everything is searchable and version-controlled
- No vendor lock-in
