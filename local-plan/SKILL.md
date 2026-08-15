---
name: local-plan
description: >-
  Creates and manages ephemeral local planning artifacts (discussions, evaluations, alternative approaches, architectural trade-offs, and research findings) inside a git-ignored `.plans/` directory. Trigger this skill whenever the user explicitly asks to "keep this in a local plan", create a local plan, brainstorm or evaluate architectural alternatives off-the-record, maintain temporary scratchpad notes, or perform any planning activity not intended for git commit.
---

# Local Plan

## Purpose

Manage ephemeral planning artifacts (discussions, evaluations, alternatives, findings) locally without polluting git history.

## When to Use

- User says "keep this in a local plan"
- Evaluating alternative approaches
- Jotting down findings for later review
- Temporary design discussions
- Any planning activity not meant for commit

## Protocol

1. **Generate** unique plan name: `<topic>-<timestamp>` or user-provided (sanitize)
2. **Create** `.plans/<unique-plan-name>/` in project root
3. **Ensure** `.plans/.gitignore` exists with content: `*`
4. **Write** planning files (plan.md or split files) inside the plan folder
5. **Reference** plan location for user to review later

## Structure

```
.plans/
├── .gitignore          # Contains: *
├── auth-refactor-20260816/
│   ├── plan.md
│   ├── alternatives.md
│   └── findings.md
└── api-design-20260817/
    └── plan.md
```

## .gitignore Content

```
*
```

## Rules

- NEVER commit `.plans/` folder
- ALWAYS create `.plans/.gitignore` with `*` if missing
- ALWAYS sanitize folder names (`a-z`, `0-9`, `-`) to prevent path traversal
- Use descriptive, unique plan names
- Clean up after plan is resolved (optional)
