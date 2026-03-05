# Memory Bank

This directory is the persistent knowledge base for AI assistants working on this project.
**Always read the relevant files here before starting work.**

## Structure

```
.memory_bank/
├── README.md          ← you are here
├── context/           ← project info, architecture, conventions
├── guides/            ← how-to instructions for non-obvious tasks
└── tasks/             ← log of completed and in-progress tasks
```

## How to Use

### At the start of a session
1. Read `context/project.md` — understand what this project is and how it's structured
2. Read `context/conventions.md` — rules to follow while coding
3. Check `tasks/` for relevant prior work or current task state
4. Read any guide in `guides/` relevant to what you're about to do

### While working
- If you discover something non-obvious that took effort to figure out, add it to `guides/`
- When a task is completed, log it in `tasks/`
- If project structure or conventions change, update `context/`

### What goes where
| Folder | Content |
|--------|---------|
| `context/` | Stable facts: architecture, file map, coding rules, project goals |
| `guides/` | Step-by-step instructions: how to do X, gotchas, recipes |
| `tasks/` | Task history: what was done, decisions made, outcomes |

## Principles
- Keep entries concise and factual — no padding
- Update stale info rather than adding duplicate entries
- Guides should be actionable, not just descriptive
- **Agents are encouraged to update the memory bank** when they spot mistakes, outdated info,
  or clear improvements — don't leave known errors in place
