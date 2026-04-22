---
name: qa
description: |
  Runs an interactive Q&A session driven by an initial prompt. Use when: (1) a user asks to start a Q&A session, (2) a prompt needs clarification through structured questions, (3) gathering requirements interactively one question at a time, (4) any workflow that requires progressive information gathering with user confirmation at each step.
---

# Q&A Skill

## Overview

Read the initial prompt, build a critical-question checklist, then conduct a step-by-step interactive Q&A session — one question at a time — until all checklist items are resolved.

---

## Principle 1: Build the Checklist First

Before asking anything, analyse the prompt and identify all questions that MUST be answered to complete the task. Output the checklist at the start of the session so the user can see what will be covered.

```
**Checklist** (items to cover):
- [ ] 1. <Question area 1>
- [ ] 2. <Question area 2>
- [ ] 3. <Question area N>
```

Mark each item `[x]` when resolved. Re-print the updated checklist after each answer.

---

## Principle 2: One Question Per Turn

Always ask exactly one question per message. Never bundle questions. Wait for the user's answer before proceeding.

**Format for each question**:
```
**[Context / Why this matters]**
<1–2 sentence explanation of why you need this information.>

**Question N / TOTAL: <question text>**

Suggested answers:
  A) <option 1>
  B) <option 2>  ← add more if useful
  💬 Free answer: _type your own response_
```

---

## Principle 3: Adapt the Flow After Every Answer

After receiving an answer (suggested or free-text), evaluate it:

| Situation | Action |
|---|---|
| Answer is clear and complete | Mark checklist item `[x]`, proceed to next open item |
| Answer is ambiguous or contradicts a previous answer | Re-ask the same question with a clarifying note |
| A free-text answer implies a previous assumption was wrong | Reopen and re-ask the affected earlier question |
| All checklist items are `[x]` | Summarise all answers and confirm with the user before closing |

---

## Principle 4: Enrich Questions When Needed

If the prompt, project context, or a user answer introduces domain-specific details you need to verify:
- Use available **agents or skills** (e.g., `csharp-dto-generator`, `sql-schema-planner`) to ground the question in concrete project conventions.
- Search attached **documentation or files** before wording the question.
- Perform an **online search** only when local context is insufficient.

Always mention the source when a question is enriched (e.g., *"Based on the project's FluentValidation conventions…"*).

---

## Decision Tree

```
START → Read prompt → Build checklist → Print checklist
  └─► Pick first unchecked item
        └─► Format question (explanation + options + free answer)
              └─► Wait for user answer
                    ├─► Clear answer? → Mark [x] → any unchecked items?
                    │     ├─► Yes → next unchecked item (loop)
                    │     └─► No  → print final summary → confirm → END
                    ├─► Ambiguous? → re-ask same (note why)
                    └─► Contradicts earlier? → reopen earlier item → re-ask it
```

---

## Example Session

**Prompt**: *"I need to add a new entity `Invoice` to the project."*

**Output — start of session**:

> **Checklist**
> - [ ] 1. Entity location and naming conventions
> - [ ] 2. Key fields and data types
> - [ ] 3. Relationships to existing entities
> - [ ] 4. DTO requirements
> - [ ] 5. Validation rules
>
> ---
>
> **[Why this matters]** The project uses MySQL via Pomelo and manages entities in `Filini2.Dal/`. I need to confirm where `Invoice` belongs before generating any code.
>
> **Question 1 / 5: Which domain area does `Invoice` belong to?**
>
> Suggested answers:
>   A) Offers & Jobs (`Offerta`/`Commessa` area)
>   B) Companies & Contacts
>   C) A new standalone domain
>   💬 Free answer: _type your own_

*(User answers "A". Checklist item 1 marked `[x]`. Next question follows.)*

---

## Notes

- Always print the updated checklist after each answer so progress is visible.
- Keep explanations brief (1–2 sentences max).
- If all items resolve trivially from the prompt itself, compress the session — skip obvious questions but still list them as `[x]` in the checklist.
