---
description: 'AI-optimized markdown writing rules for skills, specs, and AGENTS files. Enforces concise, token-efficient, emoji-free output while preserving full semantics.'
applyTo: '**/SKILL.md, **/specs/**/*.md, **/AGENTS.md, **/agents/**/*.md, **/instructions/**/*.md ,**/.agents.md (except README.md, user guides, changelogs)'
---

# Markdown Style Rules for AI-Destined Files

## Detection Rule

If the markdown file is **explicitly for human consumption only** (e.g., README, user guide, changelog) → these rules MAY be relaxed.
If the file is a **skill, spec, prompt, instruction, AGENTS.md, or agent definition** → these rules MUST apply.

---

## 1. Writing Guidelines

### Structure
- Use YAML frontmatter for metadata; keep values quoted and single-line where possible.
- Section headers: prefer `#` for title, `##` for major sections, and `###` for sub-sections; deeper levels are allowed when they improve clarity.
- Order: frontmatter → purpose/scope → core rules → examples (if needed) → checklist/validation.
- One blank line between sections; no trailing blank lines at end of file.

### Prose
- Prefer bullet lists over paragraphs for rules, options, and facts.
- Maximum one sentence per bullet; no filler words ("note that", "please", "simply").
- Use **bold** for key phrases or key concepts in instructions.
- Use UPPERCASE only for short, high-priority keywords that must not be missed.
- Avoid combining bold and uppercase on the same text (for example: **NEVER**) unless the constraint is truly critical.
- Prefer **bold** over UPPERCASE.
- No introductory or closing filler ("In this document we will...", "As you can see...").

Examples:
- Good: "Use **source code review** before writing requirements."
- Good: "MUST set `status: draft` before first validation."
- Avoid: "Use **MUST** for every important sentence."

### Lists
- Flat lists are preferred for simple content.
- Use nested lists when hierarchy improves precision, readability, or traceability.
- No fixed nesting cap; keep nesting intentional and easy to scan.
- List items start with a verb when describing actions (`Use`, `Avoid`, `Set`).

### Tables
- Use tables only when ≥3 items share ≥2 attributes.
- Keep column count ≤ 5; header names ≤ 3 words each.
- Align columns with spaces only when it aids readability.

### Code Blocks
- Always specify language (` ```csharp `, ` ```yaml `, etc.).
- Include only the minimum code that illustrates the rule — no scaffolding or unrelated lines.
- Prefer inline code (`` `symbol` ``) over full blocks for single symbols or short expressions.

### Checkboxes
- Use `[X]` for completed/true and `[ ]` for incomplete/false — never emoji (`✅`, `❌`, `✓`).
- Use `[~]` to denote partial or in-progress state.

### Prohibited
- No emoji or unicode icons anywhere in AI-destined files.
- No images or image references (`![...](...)`) in AI-destined files.
- No markdown links (`[label](url)`) — use a single backtick-wrapped value (`` `path/to/file` ``) instead.
- No HTML tags.
- No inline comments (`<!-- ... -->`).
- No repeated content — reference an existing section or file instead.

### Token Efficiency
- Cut any word, sentence, or section that does not add new information.
- Prefer abbreviations in headers when unambiguous (`NFR`, `DI`, `API`).
- Replace multi-sentence explanations with a single example when the example is self-evident.

---

## 2. Post-Write Checklist

Run this checklist on your own output before finalizing any AI-destined markdown file:

- [ ] No emoji or unicode icons present
- [ ] No images or HTML tags
- [ ] Header hierarchy is clear and proportionate to content complexity
- [ ] List nesting is intentional, readable, and only as deep as needed
- [ ] Emphasis is correct: prefer bold, use UPPERCASE only for short critical keywords, avoid bold+UPPERCASE combinations unless truly critical
- [ ] No filler prose or redundant sentences
- [ ] Code blocks have language specifiers
- [ ] Tables used only where ≥3 items share ≥2 attributes
- [ ] Checkboxes use `[X]` / `[ ]` / `[~]` — not emoji
- [ ] Frontmatter is present and single-line-valued
- [ ] File ends with a single newline, no trailing blank lines
- [ ] No content duplicated from another existing file — use references instead
