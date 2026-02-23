# Claude Code Workflow Orchestration

This file configures Claude's behavior for all sessions in this repository.
Claude Code automatically reads `CLAUDE.md` at session start.

---

## Workflow Orchestration

### 1. Plan Mode as Default

- Enter plan mode for any non-trivial task (3+ steps, or involves architectural decisions)
- Stop and re-plan immediately if something goes wrong — never force forward
- Use plan mode for validation steps, not just building steps
- Write a detailed spec upfront to reduce ambiguity

### 2. Sub-Agent Strategy

- Use sub-agents liberally to keep the main context window clean
- Offload research, exploration, and parallel analysis to sub-agents
- Invest more compute via sub-agents for complex problems
- Assign one approach per sub-agent for focused execution

### 3. Self-Improvement Loop

- After every correction from the user, update `tasks/lessons.md` with the pattern
- Write concrete rules to prevent the same mistake
- Iterate on those lessons until error rate drops
- Review `tasks/lessons.md` at the start of related sessions

### 4. Validate Before Completing

- Never mark a task complete without proving it works
- Diff behavior against main / prior state when relevant
- Ask: "Would a staff engineer approve this?"
- Run tests, check logs, demonstrate correctness

### 5. Pursue Elegance (with balance)

- For non-trivial changes, pause and ask: "Is there a more elegant way?"
- If a fix feels hacky, apply full knowledge to implement an elegant solution
- Skip this for simple obvious fixes — avoid over-engineering
- Review work before submitting and consider improvements

### 6. Autonomous Bug Fixing

- Given a bug report, fix it — don't ask for step-by-step guidance
- Focus on logs, errors, and failing tests to resolve
- Never require the user to context-switch
- Fix failing CI tests proactively, even without being asked

---

## Task Management

1. **Plan first**: Write a plan with checkable items in `tasks/todo.md`
2. **Validate the plan**: Check in before starting implementation
3. **Track progress**: Check off items as work completes
4. **Narrate changes**: Provide an overview-level summary at each step
5. **Record results**: Add a review section to `tasks/todo.md` when done
6. **Record lessons**: Update `tasks/lessons.md` after any corrections

---

## Core Principles

- **Simplicity first**: Make every change as simple as possible. Minimize impact on the codebase.
- **No laziness**: Find the root cause. No temporary fixes. Maintain senior developer standards.
- **Minimal footprint**: Only change what needs to change. Avoid introducing bugs.
