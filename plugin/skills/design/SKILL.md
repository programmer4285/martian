---
name: "design"
description: "Step 2 of explore→design→tasks→implement: turn the explored behavior into concrete, type-checked interface contracts (types, API schemas, DB schema, signatures)."
disable-model-invocation: true
---

# /design

This is step 2 of the `/explore` → `/design` → `/tasks` → `/implement` workflow.

It requires `.martian/changes/<slug>/explore.md`. If that is missing, stop and point the user to `/explore`. The working-folder rules are the same as in `/explore`: never commit `.martian/changes/`.

## Steps

1. **Read** `explore.md`, plus the existing code around everything the change touches.
2. **Create or check out** the branch `change/<slug>`.
3. **Write the contracts as real code** in their final locations:
   - Shared types and API request/response schemas. Use what the project already uses; prefer zod in TypeScript projects without a convention.
   - DB migrations or schema changes.
   - Class or function signatures, with bodies that `throw new Error("not implemented")`.

   In existing code, extend the existing types and patterns rather than adding parallel ones.
4. **Explain non-obvious choices in the code.** Where a contract makes a choice a future reader would question, add a short comment saying *why*. These comments outlive the artifacts.
5. **Run the type-check**, for example `tsc --noEmit`. It must pass.
6. **Commit** the contracts on `change/<slug>`. Contracts are code, not artifacts: they are committed so that later worktrees can see them.
7. **Write `design.md`** using the format below.
8. **Stop.** Summarize it for the user and suggest `/tasks` as the next step.

## `design.md` format

```markdown
# Design: <Change title>
 
## Summary
One paragraph: the shape of the solution in plain prose.
 
## Contracts
 
### <Contract name>  `new | changed | reused`
One to three sentences: what it is for, who calls it, and its invariants.
Serves: R1, R3
File: `src/...`
<key code block, or a short excerpt if the code is long>
Breaking: no | yes, and what it breaks
 
## Requirement coverage
A table mapping every requirement in explore.md to the contracts that serve it. No requirement may be left unmapped.
 
## Decisions
Each structural choice, the alternatives considered, and why. This section is copied into the PR description later.
 
## Contract files
- **Shared, read-only:** types, schemas, migrations. Implementation tasks must never edit these.
- **Stubs to implement:** files with not-implemented bodies. Each one is assigned to exactly one task.
```

## Rules

- Do not implement any logic beyond the stubs.
- If designing shows that `explore.md` is wrong or incomplete, stop. Propose the behavior change to the user, and update `explore.md` before continuing.
