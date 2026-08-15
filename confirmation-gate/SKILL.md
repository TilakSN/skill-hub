---
name: confirmation-gate
description: >-
  Enforces explicit user approval before finalizing decisions regarding architectural patterns, module/directory structures, naming conventions, framework choices, workflow processes, configuration schemas, API contracts, or data models. Trigger this skill whenever a decision point with multiple valid choices arises, requiring structured options with trade-offs and a recommendation presented to the user before proceeding.
---

# Confirmation Gate

## Purpose

Ensure explicit user approval before making any decision that defines process, design, naming, modularization, architecture, or conventions.

## When to Trigger

Before committing to any choice where multiple valid approaches exist, including:
- Architectural patterns
- Directory/module structure
- Naming conventions
- Tool/framework selection
- Process/workflow definitions
- Configuration schemas
- API contracts
- Data models

## Protocol

1. **Identify** the decision point
2. **Present** 2-3 options with trade-offs (include your recommendation marked "(Recommended)")
3. **Ask** for explicit selection
4. **Halt** generation immediately after asking the question and wait for user response
5. **Document** the decision in relevant file (ADR, config, docs) once confirmed

## Output Format

```
**Decision Required**: <what needs deciding>

**Options**:
1. <option> (Recommended) - <pros/cons>
2. <option> - <pros/cons>
3. <option> - <pros/cons>

**Question**: Which approach?
```

## Rules

- NEVER assume preference
- NEVER proceed without explicit confirmation
- ALWAYS include trade-offs
- ALWAYS mark recommendation
- Document outcome for future reference
