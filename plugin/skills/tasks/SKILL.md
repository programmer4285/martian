---
name: "tasks"
description: "Step 3 of explore→design→tasks→implement: split the design into self-contained subagent tasks of at most 500 non-test lines, arranged in dependency waves."
---
 
# /tasks

This is step 3 of the `/explore` → `/design` → `/tasks` → `/implement` workflow.

It requires `.martian/changes/<slug>/design.md`. If that is missing, stop and point the user to `/design`. Same working-folder rules as `/explore`.

Before planning, read `explore.md`, `design.md`, and every contract file listed in `design.md`.

## Sizing

- A task may change at most **500 lines of non-test code**. This counts added plus removed lines, as `git diff --numstat` reports them. Test files are not counted.
- Decide what counts as a test file from the project's own conventions (for example `*.test.ts`, `*.spec.ts`, `__tests__/`), and record those patterns in `plan.md`.
- Estimate every file a task touches. If a task's total estimate is over 400 lines, split it; the extra room allows for low estimates.

## Splitting rules

- Split along contract boundaries. Each task implements one or more stubs, or the glue between them.
- Every file belongs to exactly one task. Shared contract files belong to no task and are read-only.
- Each task must be testable on its own against the contracts. Use fakes for dependencies that another task is building.
- Every scenario in `explore.md` is covered by exactly one task, either as a test in that task or as an end-to-end test in a final integration task.
- Tasks with no dependencies between them share a wave. A task that depends on another goes in a later wave.
- A task file must be self-contained. The subagent that runs it sees only that file and the files it lists.

## Output

Write `.martian/changes/<slug>/tasks/plan.md`:

- A one-paragraph summary of how the work is split
- A waves table with columns: wave, task, estimated non-test lines, depends on, scenarios
- The test-file patterns, plus the type-check and test commands

Write one file per task, `.martian/changes/<slug>/tasks/NN-short-name.md`:

```markdown
---
status: todo       # todo | in-progress | done | blocked
wave: 1
depends_on: []
est_lines: 320     # non-test
---
# NN: Title
 
## Summary
Two to four sentences of prose: what this task builds and why.
 
## Read first
- the contract files and existing code to imitate
 
## Owns
- path: create | modify (estimated lines)
 
## Must not touch
- the shared contracts, plus any nearby files that another task owns
 
## Scenarios to test
- R1.S1: <the scenario's Given/When/Then, copied in full so the task file is self-contained>
 
## Acceptance criteria
- specific, checkable statements
 
## Notes
- conventions to follow and pitfalls to avoid. Non-obvious choices get a short "why" comment in the code.
```

Stop. Present the waves table and suggest `/implement` as the next step. The user can ask for edits to individual tasks first.
