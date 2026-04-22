---
name: spec-executor
description: |
  Executes a spec produced by spec-generator. Use when: (1) run a spec, (2) execute an execution plan, (3) record working commands in AGENTS.md
---

## Hard Stops

- **No spec attached** → stop. Ask: *"No spec attached. Please attach the spec file you want me to execute."*
- **Spec needs modification** → stop. Ask: *"Do you want to A) only modify the spec, or B) modify the spec then execute it?"* Wait for reply.
- Read **all** attached files and context in full before any other action.
- Execute **only** the spec explicitly attached — never discover or queue additional specs.

---

## Execution Steps

**0. Self-Learning Check** (agent-self-learning skill)
- Read `.github/Lessons/` and `.github/Memories/` for active patterns relevant to the spec domain.
- Apply any matching `active` pattern. Never apply `blocked` patterns.

**1. Context Load**
- Read `AGENTS.md` in every project/folder involved.
- Identify relevant skills, agents, and instructions for the plan's tasks.

**2. Execute Plan**
- Execute each task in the `execution plan` section **in order**; do not skip or combine steps.
- After each successful command, append it with context to the project's `AGENTS.md` (create if missing).

**3. Subagent Delegation** (for specs with ≥ 3 independent tasks)
- Split independent tasks across subagents (Parallel Mode) or stage dependent tasks (Orchestration Mode).
- Every subagent brief must include: instruction to record mistakes to `.github/Lessons`, durable insights to `.github/Memories`, and to return the required output contract:
  ```
  LessonsSuggested: <title>: <reason> | none
  MemoriesSuggested: <title>: <reason> | none
  ReasoningSummary: <rationale>
  ```
- Consolidate subagent outputs before marking the spec complete.

**4. Q&A Gate**
- Pause and invoke the `qa` skill when: task is ambiguous, a design decision is unresolved, a command fails unexpectedly, or continuing requires an irreversible action without clear intent.
- Never guess or silently assume — always prefer Q&A over a wrong implementation.

**5. Completion**
- Every subagent brief must include: instruction to use the `agent-self-learning` skill to record mistakes to `.github/Lessons` and durable insights to `.github/Memories`, and to return the required output contract:- Update `AGENTS.md` with project info discovered during execution.
- Create Lessons/Memories via agent-self-learning skill for any mistake corrected or durable insight found.
