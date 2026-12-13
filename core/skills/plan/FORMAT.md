# Plan Format

One file per feature: `docs/plans/<slug>.md`. Create the directory lazily, on the first plan. If the repo already documents features somewhere, follow that location and say so.

Humans and agents read the same file, so it is scannable first: fixed headings, one fact per line, no prose.

## Template

```md
---
status: draft        # draft | ready | building | review | done
updated: 2026-12-13
---

# CSV export for invoices

## Goal
One sentence: the outcome, not the implementation.

## Non-goals
- What this explicitly will not do.

## Requirements
- R1: Observable behaviour, one line.
- R2: Another one.

## Acceptance
- A1: R1 — the check that proves it; name the test or command if one exists.
- A2: R2 — another check.

## Open questions
- Q1 (blocks A2): the question. owner: who can answer.

## Plan
- T1: One imperative step at the existing seam. (R1, A1)
- T2: Another step. (R2, A2)

## Review
- A1 ok — test csv_header_order
- A2 ✗ — OOM at 300 MB (test export_streaming)

## Log
- 2026-12-13 created; Q1 open.
```

## Rules

- **IDs, not prose.** `R`, `A`, `Q`, `T` numbered from 1, never reused. Refer to an item by ID; never restate it in another section.
- **One fact per line**, under 100 characters. No paragraphs, no tables, no ASCII diagrams.
- **Fixed order.** Sections always appear in the order above. Omit one only when it is empty; `Goal` and `Requirements` are never omitted, and `## Review` is absent until the first verify pass.
- **`R` pairs with `A`.** `R` says what must be true, `A` says how you know. Every `R` needs an `A`; the verify pass checks `A` items only.
- **`ready` is a gate.** Only when the user has confirmed the spec and no `Q` blocks an `A`. A plan with unresolved blocking questions is still `draft`, however complete it looks.
- **Freeze at `building`.** From that status `R` and `A` are append-only. A changed criterion is a new item (`A9 (amends A2)`) plus a `Log` line.
- **`## Review` is the verdict**, one line per `A`: `ok`, `✗ <symptom>`, or `unverified <why>`. Rewrite in place on each pass.
- **`## Log` is append-only**, newest last: one dated line per created, frozen, amended, reviewed, done.
- **Cap: 120 lines.** Past that, split into one file per sub-feature.

## Reading

Someone who reads only `Goal`, `Non-goals`, and `Open questions` should know what this is, what is out of scope, and what is still stuck. An agent should jump to the one section it needs instead of loading the whole file into its reasoning.
