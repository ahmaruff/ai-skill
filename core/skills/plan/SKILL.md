---
name: plan
description: "Gather requirements, write a checkable plan doc, and verify delivered work against it. Use when the user wants to plan a feature, clarify what to build, or check a result against its spec. Writes docs, never code."
---

# Plan

One document per feature: `docs/plans/<slug>.md`. Read `FORMAT.md` in this skill's directory before writing. You do not write or fix code; anything that needs code becomes a task.

## Elicit

Make every requirement testable before writing anything down. Interview in rounds (`grilling`): ask the whole frontier at once, each question with your recommended answer, then wait.

- Ask for observable behaviour, not implementation: what must be true when this is done?
- Push vague words — fast, simple, clean, robust — into a number, a case, or a command.
- Ask for the failure case and the boundary: empty input, huge input, wrong permissions.
- Facts are yours to look up; dispatch `explore`. Decisions are the user's to make.
- A question the user can't answer becomes a `Q` blocking an `R`, never an invented requirement.

Stop when every `R` has an `A` someone could run, and the non-goals are written down.

## Write

Fill the template in order. IDs are sequential and never reused. One fact per line; reference `R` items by ID from `T` tasks, never restate them.

Set `status: draft` while eliciting. `ready` only when the user has confirmed the spec and no `Q` blocks an `A`; otherwise it stays `draft`. `building` when implementation starts — that freezes `R` and `A` items.

## Verify

Verify a result, not a promise. Read `git diff <base>...HEAD` and the plan, then check each `A` against evidence.

- Evidence: a test that ran, command output, a file line. Reading the code is not evidence for a runtime claim.
- On the first pass, add `## Review`. One line per `A`: `ok`, `✗ <symptom>`, or `unverified <why>`.
- Report only. You cannot edit code, so a failure gets reported, not patched.
- `status: review` while checking; `done` only when every `A` is `ok` or an accepted amendment.

## Amend

After freeze, never silently edit an `R` or `A`. Add `A9 (amends A2)` and a `Log` line saying why. If it changes what is being built, put the renegotiation to the user first.
