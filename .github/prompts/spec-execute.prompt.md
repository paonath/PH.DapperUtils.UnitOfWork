---
description: 'Executes the execution plan defined in an attached spec file.'
---

# Spec Execute

**STOP** if no spec file is attached to the context. Respond:
> ⚠️ No spec file attached. Attach a spec markdown file (e.g. `specs/spec-*.md`) and retry.

If at least one spec file is attached, read it before taking any other action. IF, AFTER READING THE SPEC, IT IS CLEAR THAT THE SPEC ITSELF MUST BE MODIFIED, YOU MUST FIRST ASK THE USER ONE DIRECT QUESTION: "Do you want to proceed with A) only modifying the specification, or B) modifying the specification and then executing the implementation described by the spec?" Wait for the user's reply and do not perform any further steps until you receive explicit instructions.

## MANDATORY RULE - READ ATTACHED CONTEXT

> ⚠️ **Before any other operation**

If the current context contains attached documents, files, or source code (specs, code, notes, instructions), **they MUST BE READ CAREFULLY AND IN FULL** before executing any step of the plan.

- You MUST read all attached documents and files before beginning execution.
- Attached content may include additional requirements, constraints, or technical context that change how the plan should be executed.
- Do NOT assume you know the content of an attached file without having read it.
- Treat attached source code as the source of truth for the current system behavior.

Otherwise, load the `spec-executor` skill and execute the spec:

1. Read the attached spec file and locate the `execution plan` section.
2. Follow all steps defined in the `spec-executor` SKILL.