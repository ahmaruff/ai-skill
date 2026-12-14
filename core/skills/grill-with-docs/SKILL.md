---
name: grill-with-docs
description: "Stress-test a plan for drift, overspec, and out-of-scope creep, capturing ADRs and glossary entries as things resolve. Manual only."
disable-model-invocation: true
---

Run the `grilling` and `domain-modeling` skills together: load each with the `skill` tool, then interview the user round-by-round while capturing resolved terms to `GLOSSARY.md` and decisions to ADRs as they crystallise.

Interview for the three failure modes:

- **Drift** — a decision changed but nothing was re-stated; surface the conflict and re-decide.
- **Overspec** — a requirement nobody can test; push it into an observable check or cut it.
- **Out of scope** — work beyond the stated goal; name it and cut it, or amend the goal.

When scope is settled, hand off to `plan` to freeze it into `R`/`A`.
