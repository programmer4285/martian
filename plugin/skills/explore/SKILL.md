---
name: "explore"
description: "Step 1 of explore→design→tasks→implement: map the problem space, resolve ambiguity, and write the desired behavior as requirements with scenarios."
disable-model-invocation: true
---

# /explore

This is step 1 of the `/explore` → `/design` → `/tasks` → `/implement` workflow. Its job is to understand the problem, resolve every ambiguity, and pin down the desired behavior. Do not design interfaces or write code in this step.

## Working folder (shared by all four steps)

- The artifacts are temporary. They live in `.martian/changes/<change-slug>/` at the repo root and are never committed.
- On first use, make sure `.martian/changes/` is listed in `.git/info/exclude`. Do not edit `.gitignore`, which would need a commit.
- Running the next command means the user accepts the previous step's artifact. Do not ask for approval separately.
- If the user asks for changes, revise the artifact. If it has to change after a later step has run, add a `## Changelog` entry.

## Steps

1. **Name the change.** Agree on a short kebab-case slug with the user and create `.martian/changes/<slug>/`.
2. **Look at the current state.** If this is an existing codebase, use an Explore subagent to find the code, data, and behavior the change touches. Note the conventions the code follows, and the type-check and test commands.
3. **Resolve ambiguity.** Ask clarifying questions in batches of at most 4, using AskUserQuestion. Cover:
   - who the users are
   - the main flows
   - edge cases and failure modes
   - limits and scale
   - what is out of scope

   Keep asking until nothing that affects behavior is left to guess.
4. **Write `explore.md`** using the format below.
5. **Stop.** Summarize it for the user and suggest `/design` as the next step.

## `explore.md` format

```markdown
# <Change title>
 
## Summary
One paragraph: what is changing and why. A reviewer should get the gist in 2 minutes.
 
## Current state
What exists today and is relevant to this change (existing codebases only).
 
## Requirements
 
### R1: <name>  `ADDED`
The system SHALL ...
 
#### R1.S1: <scenario name>
- **Given** ...
- **When** ...
- **Then** ...
 
### R2: <name>  `MODIFIED`
Previously: <old behavior, one line>.
The system SHALL ...
...
 
## Out of scope
 
## Decisions
Each behavioral choice: what was chosen, the alternatives considered, and why. This section is copied into the PR description later, so write it for a code reviewer.
 
## Open questions
This list must be empty before you suggest `/design`.
```

## Rules

- Tag every requirement `ADDED`, `MODIFIED`, or `REMOVED`.
- Every requirement needs at least one scenario. Include the failure and edge-case scenarios, not just the happy path.
- Scenarios must be concrete enough to turn into a test. Use specific values, not "valid input".
- Describe behavior only. Do not name types, tables, endpoints, or classes. That is `/design`'s job.
