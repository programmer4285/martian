---
name: implement
description: Step 4 of explore→design→tasks→implement: run the planned tasks wave by wave with subagents in worktrees, gate each wave on review, then write the PR description and clean up.
---

# /implement

This is step 4 of the `/explore` → `/design` → `/tasks` → `/implement` workflow.

It requires `.martian/changes/<slug>/tasks/plan.md`. If that is missing, stop and point the user to `/tasks`.

## Paths

The `.martian/changes/` folder is never committed, so subagent worktrees cannot see it. Resolve the absolute path of `.martian/changes/<slug>/` in the main checkout, and give subagents absolute paths to their task files. The contract code is committed on `change/<slug>`, so worktrees branched from it already have that.

## Each wave

For every `todo` task in the current wave, launch a subagent with `isolation: "worktree"`, branched from `change/<slug>`. Run all the tasks in a wave in parallel. Fill in this prompt for each one:

> You are implementing one task of a larger change. Your complete instructions are in `<absolute path to task file>`. Read it first, then read every file it lists under "Read first".
>
> Rules:
>
> - Edit only the files listed under "Owns". Never edit the shared contract files (types, schemas, migrations).
> - Write a test for every scenario listed. Run the type-check and test commands: `<commands from plan.md>`.
> - Keep your non-test diff at or under 500 lines. Check with `git diff --numstat`, leaving out files that match `<test patterns>`. If you are going to exceed it, stop and report back with a proposed split instead of finishing.
> - If a contract is wrong or missing something you need, stop. Do not work around it, add parallel types, or edit the contract. Write `<absolute path>/.martian/changes/<slug>/change-requests/<NN>-<short-name>.md` describing the problem, the proposed change, and which tasks it affects. Then report back.
> - Where you make a choice a reader would question, leave a short comment in the code saying why.
> - Once the tests pass, run the `mt:simplify` skill on your full diff, including new files, and apply what it finds. Stay within the files you own, and keep a test for every scenario listed. Then run the type-check and tests again.
> - When you are done, commit on branch `change/<slug>/<NN>-<short-name>`.
>
> Report back:
>
> - outcome: done, too large, or change request
> - your non-test line count, after simplifying
> - what `mt:simplify` changed, if anything
> - test results
> - any deviations from the task
> - one to three things a reviewer should look at closely

When a subagent finishes, append a `## Result` section to its task file. Write it in prose, covering what changed, the line count, test status, anything unexpected, and what the reviewer should focus on. Then set the task's status to `done` or `blocked`.

## Review gate

After the whole wave finishes, stop. Give the user one line per task with its branch, line count and test status. Then list any change requests and blocked tasks, and ask the user to review the branches.

Only after the user approves:

- Merge the approved task branches into `change/<slug>`.
- Run the full type-check and test suite on the merged result.
- Start the next wave.

If the user asks for changes to a task, re-run its subagent with their feedback added to the prompt.

## Change requests and oversized tasks

**Change requests:** pause every task that depends on the affected contract. Send the user to `/design` to revise the contract. Once it is revised, re-plan only the affected tasks with `/tasks`, then resume.

**Oversized tasks:** turn the proposed split into new task files with `status: todo`. List them at the review gate, and run them once the user has reviewed the wave.

## Finish

1. Once every wave is merged, run the full suite again and confirm it passes.
