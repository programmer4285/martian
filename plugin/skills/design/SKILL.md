---
name: "design"
description: "Turn the behavior in proposal.md into a design document with concrete interface contracts (types, API schemas, DB schema, signatures). Writes no code."
disable-model-invocation: true
---

# /design

It requires `.martian/changes/<slug>/proposal.md`. If that is missing, stop and tell the user. Never commit `.martian/changes/`.

The output is a single document, `.martian/changes/<slug>/design.md`. Do not create or edit any other file, and do not create branches or commits.

## Steps

1. **Read** `proposal.md`, plus the existing code around everything the change touches.
2. **Decide the contracts.** A contract is something that crosses a package or layer boundary: a type or signature that one package or layer (for example db, api, web) defines and another uses, an API request/response schema, or a DB schema change or migration. Use what the project already uses for schemas; prefer zod in TypeScript projects without a convention. In existing code, extend the existing types and patterns rather than adding parallel ones.

   Anything that stays inside one package or layer is not a contract, even if it is new: helpers internal to a package, barrel exports, test fixtures and helpers, a component's internal state, a hook used by one component, query techniques, UI copy, the wording of docs or tool descriptions. Leave it out of the design.
3. **Write `design.md`** using the format below. Give each contract as a code block in the project's language, precise enough to be copied into the codebase as is.
4. **Verify against the proposal.** Go through every requirement and scenario in `proposal.md` and check that it can be built against the contracts as written, without changing or adding to them. Pay attention to the data each scenario needs, its error cases, and the values it names. Fix any gap in `design.md`. If the gap is in the requirement itself, follow the last rule below. Do not record this pass in `design.md`.
5. **Stop.** Summarize it for the user, including any gaps the verification found and fixed.

## `design.md` format

```markdown
# Design: <Change title>

## Summary
The approach, plus the one or two choices everything else follows from. No details: those live in the contracts.

## Contracts

### <Contract name>  `new | modified`
Never more than one sentence of prose, and none if the code already says it.
File: `src/...`
<code block: the full type, schema or signature, with "why" notes as code comments>
Was: <modified contracts only: one line on what it replaced>

## Decisions

### <The choice, stated as a short plain sentence>
<One short paragraph: what we chose, what else we could have done, and why this is better. Name the requirement it serves if that helps.>
```

**Section rules:**
- **Decisions** lists only structural choices that had a real alternative and that a reviewer might push back on, typically five to eight.
- Write each decision in plain prose for someone who knows the codebase but has not read this design. Avoid jargon: if a technical term is unavoidable, say what it means in a few words the first time it appears. Prefer concrete examples ("a deck edited while you page would show up twice") over abstract ones ("ordering is unstable").
- Keep each decision to one paragraph of three to five sentences. No tables, no bullet lists.

## Rules

- Write no code outside `design.md`. Code blocks in the document are the contracts, not implementations: give signatures, not bodies.
- Say each thing once. A "why" about one line of a contract goes in a code comment there, so it carries into the code. A "why" about the overall structure goes in Decisions. Neither is repeated in prose, in the Summary or in the other section. When a choice is in Decisions, the code comment where it shows states only the rule, not the reason.
- The prose limit on each contract is a hard limit. If something does not fit, it belongs in a code comment, in Decisions, or nowhere.
- Every limit, format or behavior an implementer must honor goes in the contract that enforces it, never only in Decisions or the Summary.
- If designing shows that `proposal.md` is wrong or incomplete, stop. Propose the behavior change to the user, and update `proposal.md` before continuing.
