# Lessons Learned

Self-improvement log. Update this file after every correction or unexpected outcome.
Review this file at the start of related sessions to avoid repeating mistakes.

## Format

Each entry should follow this pattern:

```
### YYYY-MM-DD: <short title>

**Context:** What was being worked on
**Mistake / Surprise:** What went wrong or was unexpected
**Root cause:** Why it happened
**Rule:** A concrete rule to prevent recurrence
```

---

## Entries

### 2026-02-23: Initial workflow orchestration setup

**Context:** Setting up workflow orchestration infrastructure for Claude Code repository

**What was done:** Created foundational files (tasks/todo.md, tasks/lessons.md, CLAUDE.md) to support the workflow orchestration principles

**Key principles established:**
- Always enter plan mode for non-trivial tasks (3+ steps or architectural decisions)
- Use sub-agents liberally to keep the main context window clean
- Update this file after every correction
- Validate behavior before marking tasks complete
- Keep changes minimal and focused

**Rule:** Before starting any implementation, check `tasks/lessons.md` for relevant prior learnings that apply to the current task.
