---
description: 'Splits an attached Markdown document into atomic stub spec plan files using the spec-split-plan SKILL.'
---

# Spec Split Plan

**STOP** if no Markdown document is attached to the context. Respond:
> ⚠️ No document attached. Attach the Markdown document you want to split and retry.

Otherwise, load the `spec-split-plan` SKILL and proceed:

1. Run `prompt-clarifier` on the user's prompt.
2. Analyse the attached document and propose a split into logical areas (table: N | area | lines | description).
3. Wait for user approval or adjustments — ask **one focused question per turn**.
4. On approval, generate one stub file per area in `/specs/` as `{N}-STUB-SPEC-PLAN-{ambito}.md`.
5. Summarise the files produced.
