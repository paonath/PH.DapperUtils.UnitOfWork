---
name: spec-generator
description: 'Generate AI-ready specification files following project template and naming conventions. Use this skill when: (1) creating new specifications for features/bugfixes/infrastructure, (2) ensuring spec compliance with template standards, (3) validating specifications before implementation, (4) checking for specification conflicts/duplicates.'
---

# Specification Generator Skill

Generate production-ready, AI-ready specification files following the project's specification template and best practices. This skill ensures all specs are compliant, well-structured, and ready for implementation.

## Overview

This skill guides you through the specification creation workflow:

1. **Validate Input** - Ensure `SpecPurpose` is clear and complete (Clarification Loop)
2. **Assess Scope** - Detect specs that are too broad or ambiguous and split them
3. **Plan Spec Type** - Determine if spec is architecture/design/process/infrastructure/data/schema/tool
4. **Check Conflicts** - Verify no duplicates or conflicts with existing specs
5. **Generate File** - Create spec with correct naming and frontmatter
6. **Structure Content** - Fill template sections systematically
7. **Validate Output** - Verify AI-readiness before finalization

## Core Principles

### Principle 1: AI-Ready First
All specifications MUST be:
- Unambiguous: No idioms, metaphors, or context-dependent language
- Self-contained: No external dependencies or unstated assumptions
- Testable: All acceptance criteria measurable and verifiable
- Machine-readable: Proper structure with headings, lists, tables, code blocks

### Principle 2: Never Implement Code
**CRITICAL RULE**: 
- [X] Create/edit ONLY the markdown specification file
- [X] **Read actual source code** — MANDATORY. A spec written without reviewing the current implementation is incomplete.
- [X] Run tests/builds to validate understanding
- ❌ Never modify source code (.cs, .ts, .js, etc.)
- ❌ Never execute commands that change existing code
- ❌ Never implement directly

**Rationale**: Specifications are blueprints for implementation. A separate agent implements code based on the spec. However, understanding the existing implementation through both implemented specs and source code is required to write accurate, non-conflicting, and coherent specs.

### Principle 3: Structured Templates
All specs follow the standard template structure with 13 required sections covering requirements, architecture, tasks, and validation criteria.

### Principle 4: Convention Over Configuration
Use established naming conventions, terminology, and patterns from existing specs to maintain consistency.

### Principle 5: Always Read Attached Context

### Principle 6: Markdown Style Rules

**MANDATORY** — all generated spec files MUST comply with `.github/instructions/markdown-style.instructions.md`.

- No emoji or unicode icons — use `[X]` / `[ ]` / `[~]` for checkboxes.
- No markdown links (`[label](url)`) — use backtick-wrapped paths (`` `path/to/file` ``) instead.
- No images or HTML tags.
- Bullet lists over prose; max nesting depth 2; one sentence per bullet.
- Code blocks always include language specifier.
- Tables only when ≥3 items share ≥2 attributes.
- Cut any word, sentence, or section that does not add new information.

> ⚠️ **MANDATORY RULE — applies before any other step**

If ANY document, file, or source code is attached to the current context (chat message, workspace attachment, file reference), it MUST be read carefully and in full before proceeding with any action.

**Why**: Attached content is always intentional. It may contain requirements, constraints, source code, existing specs, or domain knowledge that is essential to produce a correct and coherent spec. Ignoring or skimming attached content will produce an incorrect or incomplete specification.

**Rules**:
- MUST read ALL attached documents before starting the Clarification Loop
- MUST extract requirements, constraints, and domain knowledge from attached content and incorporate them into the spec
- MUST NOT ask clarification questions that are already answered in attached content
- Attached source code MUST be treated as ground truth for current system behaviour (same as Step B of the Implemented Specs & Source Code Review phase)
- Document all attached files in Section 13 "Files Added to Context"

## Clarification Loop

Execute the full clarification loop as defined in `.github/skills/prompt-clarifier/SKILL.md`. For each interactive question turn, use the `qa` skill (`.github/skills/qa/SKILL.md`) as the interaction mechanism: one question at a time, with suggested answers and a free-answer option. Always run before classifying the spec type, even if `prompt-clarifier` was already run. Maximum 3 iterations. Record all questions, answers, and assumptions in the spec's `## Clarification Log` section (template below).

### Clarification Log Template (section to embed in the spec)

See [`examples/clarification-log-template.md`](examples/clarification-log-template.md) for the Clarification Log template.

### Loop Decision Flow

```
Receive SpecPurpose
    │
    ▼
Is SpecPurpose fully unambiguous (goal + scope + constraints)?
    │
    ├─ YES ──────────────────────────► Document "No clarification needed" in Clarification Log
    │                                                    │
    └─ NO                                                ▼
           │                               Proceed to Decision Tree
           ▼
       Ask Question 1 (highest-priority unknown)
           │
           ▼
       Record in Clarification Log → Re-evaluate
           │
           ├─ CLEAR ──────────────────────────────────► Proceed to Decision Tree
           │
           └─ STILL UNCLEAR
                  │
                  ▼
              Ask Question 2
                  │
                  ▼
              Record in Clarification Log → Re-evaluate
                  │
                  ├─ CLEAR ────────────────────────────► Proceed to Decision Tree
                  │
                  └─ STILL UNCLEAR
                         │
                         ▼
                     Ask Question 3
                         │
                         ▼
                     Record in Clarification Log + document Assumptions
                         │
                         ▼
                     Proceed to Decision Tree (with stated assumptions)
```

## Scope & Complexity Assessment

Execute this assessment **immediately after the Clarification Loop**, using the Final Interpretation as input. Its purpose is to detect specs that are too ambiguous or too broad to produce a single, implementable document.

### Ambiguity Signals

A spec is **too ambiguous** when it contains undefined domain concepts that cannot be resolved by clarification questions alone:

| Signal | Example |
|--------|---------|
| Undefined domain model | "gestione dei processi aziendali" — business processes not enumerated |
| Implicit business rules | "standard approval workflow" without specifying the rules |
| Unnamed external system | "integration with external system" without identifying the system |

### Scope Breadth Signals

A spec is **too broad** when it spans multiple independent technical domains, technologies, or delivery units:

| Signal | Example |
|--------|---------|
| Multiple tech stacks | Backend C# + Frontend Angular in the same spec |
| Multiple skills required | Needs both `expert-dotnet-software-engineer` and `expert-angular-software-eng` |
| Independent delivery units | Parts can be built and deployed by different teams independently |
| More than one spec type | Covers architecture + design + data in a single request |

### Failure Criteria

A spec **fails** the assessment (requires splitting) if ANY of the following is true:

| ID | Criterion |
|----|----------|
| **FA-001** | Contains undefined domain concepts that drive structural decisions (entities, APIs, data models) |
| **FA-002** | Spans 2 or more independent technology domains (frontend / backend / infrastructure / database) |
| **FA-003** | Would require more than one agent skill to implement all parts |
| **FA-004** | Final Interpretation contains conjunctions connecting clearly separate systems ("and also", "plus", "as well as") |

### When the Assessment Fails: Interactive Warning

If any FA criterion is triggered:

**Step 1 — Notify the user** with a structured message:

```
⚠️  Scope Analysis Warning

The specification "{Final Interpretation}" has been identified as:
  [AMBIGUOUS] {FA-001 reason, if triggered}  
  [TOO BROAD]  {FA-002 / FA-003 / FA-004 reason, if triggered}

Proceeding with a single spec would produce an incomplete or unimplementable document.

Proposed split:
  1. {Sub-spec 1 title} — {one-line rationale}
  2. {Sub-spec 2 title} — {one-line rationale}
  3. {Sub-spec 3 title} — {one-line rationale, if applicable}

Shall I generate the split plan document? (yes / no)
```

**Step 2 — Wait for user confirmation** before doing anything else.

**Step 3a — If user says NO**: Stop. Ask the user to refine `SpecPurpose` to a narrower, unambiguous scope and restart from the Clarification Loop.

**Step 3b — If user says YES**: Generate the split plan document (see template below) and **stop** — do NOT proceed to the Decision Tree or create the original spec.

### Split Plan Document Template

See [`examples/spec-split-plan-template.md`](examples/spec-split-plan-template.md) and the `spec-split-plan` skill.

### Example (Illustrative)

**Original SpecPurpose** (fails FA-001 + FA-002 + FA-003):
> "Create a C# minimal API backend and Angular frontend for business process management"

**Proposed split**:
| Order | Spec | Rationale |
|-------|------|-----------|
| 1 | `spec-process-business-process-definitions.md` | Domain must be defined before any code |
| 2 | `spec-architecture-business-process-backend-api.md` | Backend depends on domain model |
| 3 | `spec-design-business-process-frontend.md` | Frontend depends on API contracts |

### Assessment Decision Flow

```
Final Interpretation ready
    │
    ▼
Evaluate FA-001 + FA-002 + FA-003 + FA-004
    │
    ├─ ALL PASS ────────────────────────────► Proceed to Decision Tree
    │
    └─ ANY FAIL
           │
           ▼
       Notify user with structured warning + proposed split
           │
           ▼
       Wait for user confirmation
           │
           ├─ NO ──────────────────────────► Stop. Ask user to narrow SpecPurpose.
           │
           └─ YES
                  │
                  ▼
              Create spec-split-plan-{topic}.md in /specs/
                  │
                  ▼
              STOP — user must re-run @spec-generator
              for each sub-spec prompt in sequence.
```

## Decision Tree: Determine Spec Type

Choose the spec type (first part of filename after `spec-`):

```
Is this specification about...?

├─ System design, technical architecture, technology choices?
│  └─ → Type: ARCHITECTURE (spec-architecture-*.md)
│
├─ User interface, user experience, visual design?
│  └─ → Type: DESIGN (spec-design-*.md)
│
├─ Workflows, procedures, development processes, team practices?
│  └─ → Type: PROCESS (spec-process-*.md)
│
├─ DevOps, deployment pipelines, cloud infrastructure, CI/CD?
│  └─ → Type: INFRASTRUCTURE (spec-infrastructure-*.md)
│
├─ Database schemas, data models, migrations, data contracts?
│  └─ → Type: DATA (spec-data-*.md)
│
├─ API contracts, data structures, interfaces, schemas?
│  └─ → Type: SCHEMA (spec-schema-*.md)
│
└─ Developer tools, build systems, automation utilities?
   └─ → Type: TOOL (spec-tool-*.md)
```

## Naming Convention

Filename format: `spec-[type]-[description].md`

**Rules**:
- Type: lowercase from decision tree above
- Description: lowercase slug with hyphens (no spaces, underscores, or uppercase)
- Maximum length: 80 characters total
- No special characters except hyphens

**Examples**:
- ✅ `spec-architecture-jwt-auth-api.md`
- ✅ `spec-infrastructure-azure-cicd-pipeline.md`
- ✅ `spec-design-user-dashboard.md`
- ✅ `spec-bugfix-order-status-deadlock.md`
- ❌ `spec-JwtAuthApi.md` (not lowercase)
- ❌ `spec-jwt_auth_api.md` (underscores not allowed)
- ❌ `spec-jwt-auth-rest-api-with-refresh-tokens-and-rate-limiting.md` (too long)

## Conflict Detection Workflow

Before creating a spec, execute:

1. **Search existing specs** in `/specs/` for similar titles or keywords
2. **Check for duplicate specs** in `/specs/implemented/` — if an identical spec already exists, cancel creation.
3. **Identify conflicts**:
   - Duplicate requirements or overlapping scope
   - Contradicting technology choices
   - Same endpoint/feature defined multiple times
   - Conflicting data models or APIs

4. **Resolution strategies**:
   - If exact duplicate: Cancel spec creation (use existing)
   - If partial overlap: Document relationship in `related_specs` frontmatter
   - If conflict: Update `supersedes` field and document rationale
   - If minor overlap: Add to `related_specs` as reference

5. **Document conflicts** in new spec under "Conflict Analysis" section

**Output**: Run `scripts/check-conflicts.py` to validate

## Source Code Review

This phase is **MANDATORY** before writing Requirements or Architecture sections. Source code is the single source of truth for current system behaviour.

**What to read**:

| Area | Where to look | What to extract |
|---|---|---|
| Entities & data model | `Filini2.Dal/` (or equivalent DAL project) | Property names, types, constraints, relationships |
| Service interfaces | `Filini2.Services/` | Method signatures, parameter names, return types |
| Service implementations | `Filini2.Services.Components/` | Business rules, query patterns, validation logic |
| API endpoints | `Filini2.Api/Endpoints/` | Route patterns, HTTP methods, request/response shapes |
| DTOs / Records | `Filini2.Models/` | DTO structure, nullable fields, naming |
| Tests | `*.Tests/` | Observed behaviour, edge cases already tested |

**Rules**:
- MUST read source files relevant to the spec's domain before writing Requirements or Architecture sections.
- MUST align all entity/property/method names in the spec with names found in source code.
- MUST flag in Section 12 any discrepancy between source code and the spec's intent.
- Record source files read in Section 13 "Files Added to Context".

## Template Sections (13 Required)

Every spec MUST include these sections in order:

| # | Section | Purpose | Key Content |
|---|---------|---------|-------------|
| 1 | Purpose & Scope | Define what spec covers | In/out of scope, audience, assumptions |
| 2 | Definitions & Terminology | Define all terms | Acronyms, domain terms, abbreviations |
| 3 | Requirements & Constraints | Specify what MUST/SHOULD/MAY happen | Functional, non-functional, security, compliance |
| 4 | Architecture & Interfaces | Describe system design | Architecture diagrams, API contracts, data models |
| 5 | Dependencies & External Integrations | List all dependencies | Tech stack, external services, platforms |
| 6 | Acceptance Criteria | Define success | Testable, measurable criteria |
| 7 | Test Automation Strategy | Plan testing | Test levels, frameworks, CI/CD integration |
| 8 | Examples & Edge Cases | Provide concrete examples | Code samples, edge cases, error scenarios |
| 9 | Spec Validation & AI-Readiness | Self-check completeness + verify AI consumption | Checklist: unambiguity, completeness, markdown style, testability |
| 10 | References, Instructions & Related Specs | Link external resources and project rules | Related specs, official docs, RFCs, `.github/instructions/*.md` files |
| 11 | Task Breakdown for Implementation | Atomic implementation tasks | YAML tasks with objectives, AC, dependencies |
| 12 | Conflict Detection & Resolution | Document conflicts found | Conflict IDs, resolutions, rationale |
| 13 | Files Added to Context | Log all files referenced | Specs, instructions, code samples used |

## Frontmatter Requirements

Every spec MUST include YAML frontmatter. Keep values machine-readable — no prose, no comments.

Valid `status` values: `draft | review | approved | implemented | deprecated`
Valid `tags` values (pick one per group): `[feature|bugfix|infrastructure|process|design|architecture|data|schema|tool]` + `[frontend|backend|fullstack]` + `[api|ui|database]`

```yaml
---
title: 'Concise descriptive title'
version: '1.0.0'
date_created: 'YYYY-MM-DD HH:mm:ss'
last_updated: 'YYYY-MM-DD HH:mm:ss'
tags: [type, domain]
git_commit: ''
git_branch: ''
status: draft
related_specs: []
supersedes: []
source_purpose: 'Original SpecPurpose input'
---
```

## Requirement Language (RFC 2119)

Use explicit keywords in all requirements sections:

| Keyword | Meaning | Usage |
|---------|---------|-------|
| MUST / SHALL | Mandatory requirement | REQ-001: System MUST authenticate users |
| MUST NOT | Explicit prohibition | Security: MUST NOT log passwords |
| SHOULD | Strongly recommended | SYS SHOULD maintain 99.9% uptime |
| SHOULD NOT | Avoid this approach | SHOULD NOT use hardcoded secrets |
| MAY | Optional capability | API MAY support multiple auth methods |

**Output**: Each requirement tagged with unique ID (REQ-001, SEC-001, etc.)

## Task Breakdown Format

Tasks in section 12 MUST be in YAML format and atomic:

```yaml
tasks:
  - id: TASK-001
    title: "Create User entity and database migration"
    type: code  # code | test | documentation | infrastructure | design
    priority: critical  # critical | high | medium | low
    estimated_effort: small  # small (<2h) | medium (2-8h) | large (>8h)
    dependencies: []
    
    objective: |
      Clear statement of what this task accomplishes
    
    preconditions:
      - Database accessible
      - Tools installed
    
    acceptance_criteria:
      - AC: Specific, measurable criterion 1
      - AC: Specific, measurable criterion 2
    
    implementation_hints:
      - Suggested approach 1
      - Suggested approach 2
    
    files_to_create:
      - path: /src/file.cs
        reason: Why this file is needed
    
    validation:
      - Run: command to verify
      - Check: manual verification step
    
    estimated_completion: 2 hours
```

## Spec Validation & AI-Readiness Checklist (§9)

Before finalizing, verify spec meets ALL criteria:

- [ ] **Unambiguous Language**: No idioms, metaphors, or cultural references
- [ ] **Complete Definitions**: All acronyms and terms defined in section 2
- [ ] **Explicit Requirements**: All requirements use MUST/SHALL/SHOULD/MAY keywords
- [ ] **Testable Criteria**: All acceptance criteria measurable and verifiable
- [ ] **Self-Contained**: No external dependencies or unstated assumptions
- [ ] **Structured Format**: Proper headings, lists, tables, code blocks
- [ ] **Task Granularity**: Each task atomic and independently executable
- [ ] **Dependency Clarity**: All dependencies mapped with integration details
- [ ] **Error Scenarios**: Edge cases and error handling documented
- [ ] **Examples Provided**: Concrete code examples for critical paths
- [ ] **Markdown Style**: Complies with `.github/instructions/markdown-style.instructions.md` — no emoji, no `[label](url)` links, no images, nesting ≤ 2

**Validation**: Run `scripts/validate-spec.py` for automated checks

## File Storage

All new specs go to `/specs/` (active specifications):
```
/specs/
  spec-architecture-*.md
  spec-design-*.md
  spec-process-*.md
  spec-infrastructure-*.md
  spec-data-*.md
  spec-schema-*.md
  spec-tool-*.md
```

**Moving to Implemented**: Only move to `/specs/implemented/` when:
- Implementation is 100% complete
- All acceptance criteria verified
- No open issues or PRs
- Remove `spec-` prefix when moving

## Content Generation Tips

### 1. Start with Purpose & Scope
This section clarifies what the spec covers. Ask:
- What problem does this solve?
- What's included? What's not?
- Who reads this spec?

### 2. Fill Definitions Early
Define all domain terms before requirements. Use a table with Term | Definition columns.

### 3. Structure Requirements Systematically
Group by type: Functional, Non-Functional, Security, Compliance, Constraints, Guidelines.
Use tables or numbered lists for clarity.

### 4. API Contracts Need Examples
Every API endpoint needs request/response JSON examples. Show both success and error cases.

### 5. Architecture Diagrams Help
Use ASCII art or describe visual diagrams. Example:
```
┌─────┐        ┌────────┐        ┌───────┐
│User │───────>│ API    │───────>│Database│
└─────┘        │Gateway │        └───────┘
               └────────┘
```

### 6. Task Breakdown is Critical
Break implementation into atomic tasks (~2-4 hours each). Each task must be:
- Independent (can be assigned to one person/agent)
- Completable (has clear success criteria)
- Testable (has validation steps)

### 7. Examples for Complex Sections
When explaining complex behavior, use concrete examples:
- Code samples showing expected usage
- Error scenarios with responses
- Edge cases with handling

## Common Issues & Solutions

**Q: My `SpecPurpose` is vague - what do I do?**
A: Request clarification. Spec needs precise scope. Examples:
- ❌ "Add authentication"
- ✅ "Implement JWT authentication with 1-hour token expiry, refresh tokens, rate limiting (5 attempts/15min)"

**Q: How many sections should I really have?**
A: Minimum 13 sections as per template. Don't skip sections - mark as "N/A" if not applicable with brief explanation.

**Q: My spec is too long (>10,000 words) - what do I do?**
A: Split into multiple focused specs:
- Create parent spec for architecture overview
- Create child specs for each major component
- Use `related_specs` to link them

**Q: Should I implement code while writing the spec?**
A: **NEVER**. Specs are read-only guidelines. A separate implementation agent will write code based on your spec.

**Q: How do I handle conflicts with existing specs?**
A: Document in "Conflict Detection & Resolution" section. If conflict is real:
- Update `supersedes` field to list old spec
- Document rationale for change
- Plan migration from old to new approach

**Q: My spec covers multiple technologies (e.g. backend + frontend) — what do I do?**
A: The Scope & Complexity Assessment will detect this (FA-002/FA-003). You will receive a warning with a proposed split. Confirm "yes" to generate a `spec-split-plan-{topic}.md` file containing ready-to-run `@spec-generator` prompts for each sub-spec in execution order. Run them sequentially.

**Q: The domain is undefined (e.g. "business processes" without details) — what do I do?**
A: This triggers FA-001. The first sub-spec in the split plan will always be a `spec-process-*` or `spec-architecture-*` spec that defines the domain model before the implementation specs are written.

**Q: Can I reference project instructions in my spec?**
A: Yes. In section 10 "References, Instructions & Related Specs", list all `.github/instructions/*.md` files that implementers MUST follow.

**Q: Do I really need to read the source code to write a spec?**
A: Yes. Source code is the single source of truth — a spec written without reviewing the current implementation may contradict naming conventions, duplicate existing logic, or mis-describe current behaviour.

## Workflow: Step-by-Step

### Step 1: Prepare Input & Clarify
Get initial `SpecPurpose` from user. Immediately run the **Clarification Loop**:
- Ask up to 3 focused questions (one per iteration) to resolve ambiguities in goal, scope, and constraints.
- Record each question/answer pair in the spec's `## Clarification Log` section.
- Produce a **Final Interpretation** — the consolidated, unambiguous SpecPurpose used for all subsequent steps.

### Step 2: Scope & Complexity Assessment
Apply the **Scope & Complexity Assessment** (see section above) to the Final Interpretation:
- Evaluate FA-001 through FA-004 criteria.
- If **any criterion fails**: notify the user interactively, wait for confirmation, then generate `spec-split-plan-{topic}.md` in `/specs/` and **stop**. The user must re-run `@spec-generator` for each sub-spec prompt in order.
- If **all criteria pass**: continue to Step 3.

### Step 3: Determine Type
Use decision tree to classify as architecture/design/process/infrastructure/data/schema/tool

### Step 4: Verify Naming
Create filename: `spec-[type]-[description].md`
Validate: lowercase, hyphens only, max 80 chars

### Step 5: Check Conflicts
Run `scripts/check-conflicts.py` to find duplicates/overlaps in `/specs/` and `/specs/implemented/`

### Step 5b: Review Source Code
Read relevant source files (entities, services, endpoints, DTOs, tests) per the **Source Code Review** phase above.
Record files read in Section 13; flag discrepancies in Section 12.

> This step is not optional. Proceeding to Step 6 without completing Step 5b produces an incomplete spec.

### Step 6: Initialize Spec
Run `scripts/init-spec.py` to generate skeleton with:
- Correct frontmatter (metadata, timestamps, tags)
- 13 template sections with placeholders
- Comments explaining each section

### Step 7: Fill Content
Systematically complete each section following template guidance

### Step 8: Validate Compliance
Run `scripts/validate-spec.py` to check:
- All 13 sections complete
- YAML frontmatter valid
- No unambiguous language detected
- Task breakdown format correct
- All links resolvable

### Step 9: Save to /specs/
Save finalized spec to `/specs/` directory

## Reference Files

**Related Project Instructions**:
- `.github/instructions/create.specification.instructions.md` - Full spec template and rules
- `.github/instructions/instructions.instructions.md` - Custom instruction creation guidelines
- `.github/instructions/review.specification.instructions.md` - Spec review procedures
- `.github/instructions/markdown-style.instructions.md` - Markdown style rules for all AI-destined files (MUST apply to every generated spec)

**Project Organization**:
- `/specs/` - Active specifications (in development)
- `/specs/implemented/` - Completed, verified implementations
- `.github/prompts/spec-add.prompt.md` - Wrapper prompt for spec creation

---

**Ready to generate your specification?**

Follow the workflow above, use the scripts for validation, and refer to examples/ for inspiration. All specs are reviewed for AI-readiness before implementation.

Created: January 16, 2026 | Status: Ready for use in GitHub Copilot Agent Framework
