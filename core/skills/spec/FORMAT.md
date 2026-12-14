# Spec Format

One issue per outcome, one body file per issue: `docs/specs/<slug>.md`. The GitHub issue is the source of truth; the file is the working copy and the mirror index (`docs/specs/index.md`) is the local registry.

Scannable first: fixed headings, one fact per line, no prose. Body cap: 25 lines. Past that, split the issue or graduate it to a `plan` doc.

## Template

```md
# <imperative title, ≤ 72 chars>

## Goal
One sentence: the outcome or the symptom gone.

## Non-goals
- What this explicitly will not do.

## Acceptance
- A1: the check someone can run; name the test or command if one exists.
- A2: another check.

## Open questions
- Q1 (blocks A2): the question. owner: who can answer.

## Evidence
- <file:line, command output, or trace — redacted>

## Links
- <Plan: docs/plans/<slug>.md, or the issue it was split from>
```

Omit `Open questions` and `Links` when empty. `Goal` and `Acceptance` are never omitted.

## Rules

- **Imperative title.** "Fix CSV export OOM on 300 MB invoices", not "CSV export problem".
- **One acceptance check per line**, prefixed `A`, numbered from 1, never reused. Every `A` is runnable by a person or an agent; "works better" is not a check.
- **Facts cite evidence.** A claim about the code points at `file:line`; a claim about behaviour points at the command that showed it.
- **One outcome per issue.** Two unrelated checks → two issues, cross-linked in `## Links`.
- **No implementation plan inside an issue.** Steps belong to a `plan` doc; the issue states what must be true.
- **Mirror line**: `- #<n> <slug> — <open|closed|planned>` under `docs/specs/index.md`, newest last. The index is append-only per issue; status is edited in place.

## Reading

Someone reading only the title and `Acceptance` knows when the issue is done. An agent jumping in starts from `Evidence` and never re-derives it.
