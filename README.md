# Eunux Software factory — a Claude Code plugin

A small, visual software factory: one skill (`/factory`) orchestrates five subagents.

```
feature → intent questions → spec-writer → builder ─┬─ security-reviewer ─┐
                                              ▲     └─ code-reviewer ─────┤ WAIT FOR ALL
                                              │                           ▼
                                              └── human approves ◄── claims-reviewer (VALID / NOT VALID)
```

## Install
```
/plugin marketplace add ~/Documents/factory-plugin     # or <github-user>/factory-plugin
/plugin install factory@factory
```

## Use
- `/factory:factory <feature>` — new job
- `/factory:factory next` — first unchecked item in `factory/backlog.md`
- `/factory:factory valid <job-id> [claim#…]` — approve review claims, start next round

First run in a repo creates `factory/` (config, board, backlog, dashboard).
Dashboard: `cd factory && python3 -m http.server`, open `/dashboard.html`.

Each job gets its own git worktree on branch `factory/<id>`. Nothing is committed for you.
