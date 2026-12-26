# AI Skill Repository

A compact library of reusable skills for working with AI as a technical partner. The agent investigates and writes code; **you review every diff line by line and commit manually.**

The bias throughout: small, incremental changes; evidence over guesswork; explicit reasoning.

## Skills

### Think

- `code-review` — review a diff on two axes: standards and spec
- `codebase-design` — design deep modules, place seams, improve testability
- `diagnosing-bugs` — build a red-capable loop, minimise, hypothesise, fix
- `domain-modeling` — sharpen terms in `GLOSSARY.md`, record decisions as ADRs
- `research` — gather evidence from primary sources into Markdown
- `grilling` — stress-test a plan by interviewing the user
- `grill-with-docs` — grilling + domain-modeling in one pass; catches drift, overspec, and scope creep

### Do

- `explore` — map an unfamiliar codebase: entry points, data flow, conventions, gotchas
- `implement` — pin the contract, test first, smallest change, verify, hand off the diff (includes refactoring)
- `plan` — gather requirements, write a checkable plan doc, verify a result against it (docs only)
- `spec` — write a small, checkable GitHub issue and mirror it in `docs/specs/` (docs + issues only)

### Meta

- `wait-what` — pause and re-pitch the last message in plain language (manual only)

`/skills` routes a task to the right skill.

## Repo structure

```text
core/
├── AGENTS.md
├── agents/
│   ├── implementor.md # code-writing agent: tested changes, no commit/push
│   ├── mentor.md      # senior-mentor agent: discusses concepts, guides tasks, writes no code
│   ├── planner.md     # docs-only agent: cannot edit outside docs/
│   └── scribe.md      # docs + gh issues only: cannot edit outside docs/
├── skills/
│   ├── code-review/
│   ├── codebase-design/
│   ├── diagnosing-bugs/
│   ├── domain-modeling/
│   ├── explore/
│   ├── grill-with-docs/
│   ├── grilling/
│   ├── implement/
│   ├── plan/
│   │   ├── SKILL.md
│   │   └── FORMAT.md # plan doc template + rules
│   ├── research/
│   ├── spec/
│   │   ├── SKILL.md
│   │   └── FORMAT.md # issue body template + rules
│   └── wait-what/
└── command/          # thin slash-command wrappers that load a skill
```

`core/AGENTS.md` is the shared operating guidance: be critical, investigate before acting, prefer simple correct solutions, verify claims.

## Install / update

This repo lives on disk and is symlinked into opencode's global config. The sync script is idempotent and prunes links for deleted skills:

```bash
git clone git@github.com:ahmaruff/ai-skill.git ~/ai-skill
~/ai-skill/bin/sync.sh          # create/refresh symlinks, prune stale ones
~/ai-skill/bin/sync.sh --check  # report drift; exit non-zero if out of sync
```

It links `core/AGENTS.md`, every `core/agents/*.md`, every `core/skills/<name>/`, and every `core/command/*.md` into `~/.config/opencode/`. Set `OPENCODE_CONFIG_DIR` to target a different config directory. Run `/reload` after syncing or editing: the watcher may not follow these symlinks.

## Agents

`build` is OpenCode's built-in default coding agent. The custom agents split the other roles:

- `planner` — plan docs only; edits outside `docs/` are denied, shell is limited to read-only inspection commands plus `gh issue create`, and anything else that writes or mutates state is denied.
- `scribe` — docs and GitHub issues only; `gh` is limited to issue/label commands.
- `implementor` — explicit code-writing counterpart to `planner` and `scribe`; same broad tool access as `build`, but denies `git commit`, `git push`, and `gh pr create`.
- `mentor` — senior-engineer mentor: explains concepts Socratically and guides tasks step by step; edits are denied and shell is ask-only, so you write the code and it reviews.

Run `/plan` and `/spec` as `planner`/`scribe`, then switch back to `build` (default) or `implementor` for code. Skills are task procedures, not agent identities: once you switch agents, the new agent's prompt and permissions govern the session.

## Plans

`plan` writes one doc per feature to `docs/plans/<slug>.md` in the target repo. Requirements (`R`), acceptance checks (`A`), open questions (`Q`), and tasks (`T`) carry IDs so the plan and its review stay one line per fact. The `planner` agent enforces the doc-only rule: edits outside `docs/` are denied, shell is limited to read-only inspection commands, and anything that writes or mutates state is denied.

`implement` treats an existing plan doc as the contract and cites the `T`/`A` IDs it covered. Put `Plan: docs/plans/<slug>.md` in the commit message so `code-review` can find the spec without guessing. Run `implement` in `build` (default) or `implementor`.

## Issues

`spec` (running as the `scribe` agent) files small, checkable issues on GitHub with `gh` and mirrors them into `docs/specs/` — one body file per issue plus an index at `docs/specs/index.md`. The tracker is the source of truth; the mirror is the local registry. An issue holds one outcome and runnable acceptance checks; when it outgrows that (more than ~3 tasks, frozen requirements, an ADR), `spec` hands it to `plan` (`planner` agent) and links the plan doc back into the issue. Code changes belong to `build` or `implementor`, not `scribe`. GitLab would slot in later as the same shape via `glab`.

## How to use

1. Pick the skill that matches the task, or run `/skills` to have the assistant route it.
2. Most skills are model-invocable from their `description`; slash commands are explicit entry points.
3. Keep the engineering bias: challenge assumptions, verify evidence, prefer clarity over complexity.
