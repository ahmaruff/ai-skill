---
name: plan
description: "Gather requirements, write a checkable plan doc, and verify delivered work against it. Use when the user wants to plan a feature, clarify what to build, or check a result against its spec. Run as the planner agent; code work belongs to build or implementor."
---

# Plan

One document per feature: `docs/plans/<slug>.md`. Read `FORMAT.md` in this skill's directory before writing. While running the plan procedure you do not write or fix code; anything that needs code becomes a task.

This skill is a task procedure, not an agent identity. It governs plan work only. If the user asks for implementation, or has switched to `build`/`implementor`, stop applying this skill and let that agent take over — do not refuse code work because this skill was loaded earlier. Doc-only enforcement requires the `planner` agent; if an operation is denied, tell the user to switch to `planner` (or switch to `build`/`implementor` for code work).

## Elicit

Interview with `grilling` — it owns the rounds, the frontier, and the fact/decision split. What follows is what makes a requirement *testable*.

- Ask for observable behaviour, not implementation: what must be true when this is done?
- Push vague words — fast, simple, clean, robust — into a number, a case, or a command.
- Ask for the failure case and the boundary: empty input, huge input, wrong permissions.
- A question the user can't answer becomes a `Q` blocking an `R`, never an invented requirement.

Stop when every `R` has an `A` someone could run, and the non-goals are written down.

## Write

Fill the template in order. IDs are sequential and never reused. One fact per line; reference `R` items by ID from `T` tasks, never restate them.

Set `status: draft` while eliciting. `ready` only when the user has confirmed the spec and no `Q` blocks an `A`; otherwise it stays `draft`. `building` when implementation starts — that freezes `R` and `A` items.

## Verify

Verify a result, not a promise. Read `git diff <base>...HEAD` and the plan, then check each `A` against evidence.

Scope is acceptance only: `A` items, nothing else. Standards findings belong to `code-review`, run by the main agent — don't reimplement its two-axis review here.

- Evidence: a test that ran, command output, a file line. Reading the code is not evidence for a runtime claim.
- Under `planner` you cannot run builds or tests — they write. Ask the user to run them and report the output; until then the check is `unverified`.
- On the first pass, add `## Review`. One line per `A`: `ok`, `✗ <symptom>`, or `unverified <why>`.
- Under `planner`, report only: you cannot edit code, so a failure gets reported, not patched. To fix it, switch to `build` or `implementor`.
- `status: review` while checking; `done` only when every `A` is `ok` or an accepted amendment.

## Amend

After freeze, never silently edit an `R` or `A`. Add `A9 (amends A2)` and a `Log` line saying why. If it changes what is being built, put the renegotiation to the user first.

A `Q` that settles a hard-to-reverse trade-off also earns an ADR (`domain-modeling`): the plan records what, the ADR records why.
