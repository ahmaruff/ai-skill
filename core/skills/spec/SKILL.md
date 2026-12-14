---
name: spec
description: "Write a small, checkable GitHub issue (a spec) and mirror it in docs/specs/. Use when the user wants to file, split, or sharpen an issue; runs as the scribe agent."
---

# Spec

An issue is a small contract: one outcome, a few acceptance checks, evidence. Read `FORMAT.md` in this skill's directory before writing. You do not write or fix code; whatever needs code is stated as acceptance, not done by you.

If you are not running as the `scribe` agent, stop and tell the user to switch. The agent's permissions gate `gh` and `docs/`; without them this is only a promise.

## Elicit

One round, not an interview: ask only what makes an acceptance check untestable. Facts are yours to look up — dispatch `explore` or read the code; decisions are the user's. An issue with an unanswerable question stays in `## Open questions` on the issue body; do not invent a requirement.

Stop when every acceptance check is something someone could run, and the non-goals are written down.

## Write

Fill the template in order. Body cap: 25 lines. Imperative title, ≤ 72 characters. One acceptance check per line, prefixed `A`.

## Publish

1. Write the body to `docs/specs/<slug>.md`.
2. `gh issue create --title "<title>" --body-file docs/specs/<slug>.md` — add `--label <type>` only if that label exists (`gh label list`).
3. Update the mirror `docs/specs/index.md`: one line per issue, `- #<n> <slug> — <open|closed>`. Create the file lazily.
4. The `docs/specs/<slug>.md` file is the working copy; the tracker is the source of truth. Keep them in sync on every edit.

## Lifecycle

- **Sharpen**: edit the issue (`gh issue edit`) and the mirror together; say what changed.
- **Split**: one outcome per issue. If checks stop sharing a goal, split and cross-link.
- **Close**: only on the user's word. `gh issue close <n> --comment "<commit sha or reason>"`, then flip the mirror line.
- **Graduate**: needs more than 3 tasks, frozen requirements, or an ADR → hand it to `plan` (`planner` agent), link the plan doc back into the issue, and mark the mirror line `planned`.
