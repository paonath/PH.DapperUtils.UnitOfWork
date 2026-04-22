---
description: 'Require root .tmp/ for all temporary files in this repository.'
applyTo: '**/*'
---

# Temporary Files in `.tmp/`

Scope: all development, editing, testing, planning, CI, scripts, and agent operations.

## Required Rules

- Ensure `./.tmp/` exists before any temporary write.
- Create it when missing: `mkdir -p .tmp`.
- Write all temporary files only in `./.tmp/` or its subfolders.
- Use typed folders such as `.tmp/logs/`, `.tmp/output/`, `.tmp/test-results/`, `.tmp/agents/<agent-name>/`.
- Delete temporary files when no longer needed.
- Never route application/runtime logs to `.tmp/` (for example NLog setup/output logs).
- Never change logging configuration to write real app logs into `.tmp/`.
- If temporary inspection is needed, use shell read/pipe redirection only (for example `cat`, `grep`, pipes) without changing logger targets.
- Skills may write temporary files in `.tmp/` only when those files are disposable.
- Never use `.tmp/` for outputs that must be preserved (for example final spec outputs).
- Do not store long-term or sensitive data in `.tmp/`.
- Do not commit `.tmp/` content.
- Keep `.tmp/` in `/.gitignore`.

## CI Rules

- Create `./.tmp/` at job start for stages that need temp files.
- Do not publish `./.tmp/` as release artifacts.

## Quick Example

```bash
mkdir -p .tmp/logs .tmp/output
echo "temp output" > .tmp/output/op-123.log
rm -f .tmp/output/op-123.log
```

## Pre-Run Check

```bash
if [ ! -d "./.tmp" ]; then
  mkdir -p .tmp
fi
```


