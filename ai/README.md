# ai/ — Personal AI Development Skills & Agents

A tool-agnostic library of Claude Code **skills** and **agents** I've built for
AI-assisted frontend and backend development: code review, architecture review, testing, docs,
DRY/style checks, story generation, and a quality umbrella that runs several at once.

These are **genericized** — all company/project-specific names, commands, and internal
doc paths have been replaced with neutral placeholders (`@org/*`, `@app/modules`,
`pnpm check:changed`, `pnpm gen`, "your styleguide / architecture / error-handling
guide", etc.). Adapt the placeholders to whatever project you drop them into.

## How it works

Definitions live here once (`ai/skills/`, `ai/agents/`). To use them in a project, you
**symlink** the ones you want into that project's `.claude/` directory. The symlinks
point back here, so editing a definition updates every project that links it.

```bash
# from the target project's root:
~/.dotfiles/ai/link.sh --list                       # see what's available
~/.dotfiles/ai/link.sh --all                        # link everything
~/.dotfiles/ai/link.sh cr quality unit-test          # link specific skills (+ their agents)
~/.dotfiles/ai/link.sh --agent knip-agent           # link a standalone agent
```

`link.sh` creates `.claude/skills/<name>` and `.claude/agents/<name>.md` symlinks, and
automatically links the agents a skill depends on. Add `.claude/skills/` and
`.claude/agents/` to the project's `.gitignore` so your local selection isn't committed.

To link into `~/.claude/` for **every** project instead, prefix with `--global`:

```bash
~/.dotfiles/ai/link.sh --global --all    # link everything globally (re-run after adding skills)
~/.dotfiles/ai/link.sh --global build    # link one skill (+ its agents) globally
```

`--all` also prunes stale links (pointing into this library at a skill/agent that no
longer exists), so re-running it after a rename or delete keeps things clean.

To remove: `rm .claude/skills/<name>` / `rm .claude/agents/<name>.md` (only deletes the
link, never the source here).

## Skill → agent dependency map

| Skill | Dispatches agents |
|-------|-------------------|
| `/architecture-review` | `ar-agent` |
| `/audit-changes` | (none) |
| `/backend-security-audit` | (none) |
| `/build` | (none — orchestrates other skills) |
| `/chaos-failure-injection` | (none) |
| `/contract-test` | (none) |
| `/cr` | `cr-agent` |
| `/create-story` | `story-agent` |
| `/document` | `doc-agent` |
| `/dry-review` | `dry-agent` |
| `/generate-api-tests` | (none) |
| `/operational-readiness` | (none) |
| `/perf-load-test` | (none) |
| `/quality` | `cr-agent`, `ar-agent`, `dry-agent`, `style-agent` |
| `/rfc-review` | (none) |
| `/style-review` | `style-agent` |
| `/unit-test` | `ut-agent` |
| `/verify-issues` | (none) |

**Standalone agents** (run directly, not tied to a skill here): `knip-agent`
(unused-code review), `readme-auditor` (README coverage audit).

## What's inside

**Agents** (`ai/agents/`): `ar-agent` (architecture), `cr-agent` (code review),
`doc-agent` (Diátaxis docs), `dry-agent` (duplication), `knip-agent` (dead code),
`readme-auditor`, `story-agent` (Storybook), `style-agent`, `ut-agent` (unit tests).

**Skills** (`ai/skills/`): `architecture-review`, `audit-changes`, `build`,
`cr`, `create-story`, `document`, `dry-review`, `quality`, `rfc-review`,
`style-review`, `unit-test`, `verify-issues`.

**Backend skills**: `generate-api-tests` while building, then as pre-release gates, in
order: `contract-test` → `perf-load-test` → `chaos-failure-injection` →
`backend-security-audit` → `operational-readiness`. The load and chaos skills are for
local or disposable stacks only.

## Placeholders to adapt per project

| Placeholder | Means |
|---|---|
| `@org/test-utils` | your shared test utilities package |
| `@app/modules`, `apps/<app>/modules/<name>/` | your module/feature folders |
| `pnpm check:changed` | your changed-file validation (lint + type-check + tests) |
| `pnpm gen` | your code generation step (e.g. GraphQL codegen) |
| `STYLEGUIDE.md`, "your architecture/error-handling/testing guide" | your project's docs (optional — skills skip them if absent) |
| `plan/` | where review findings are written |
