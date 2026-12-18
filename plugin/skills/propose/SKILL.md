---
name: "propose"
description: "Map the problem space, resolve ambiguity, and write the desired behavior as requirements with scenarios in proposal.md."
disable-model-invocation: true
---

# /propose

Understand the problem, resolve every ambiguity, and pin down the desired behavior. Do not design interfaces or write code in this step.

## Working folder

- The artifacts are temporary. They live in `.martian/changes/<change-slug>/` at the repo root and are never committed.
- On first use, make sure `.martian/changes/` is listed in `.git/info/exclude`. Do not edit `.gitignore`, which would need a commit.
- If the user asks for changes, revise `proposal.md`. If it has to change after `design.md` exists, add a `## Changelog` entry.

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
4. **Write `proposal.md`** using the format below.
5. **Stop.** Summarize it for the user.

## `proposal.md` format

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
Each behavioral choice: what was chosen, the alternatives considered, and why. Write it for a code reviewer.
 
## Open questions
This list must be empty before you stop.
```

## Rules

- Tag every requirement `ADDED`, `MODIFIED`, or `REMOVED`.
- Every requirement needs at least one scenario. Include the failure and edge-case scenarios, not just the happy path.
- Scenarios must be concrete enough to turn into a test. Use specific values, not "valid input".
- Describe behavior only. Do not name types, tables, endpoints, or classes.
