# shrey-os

gstack with domain-agnostic skills. `/gtm-plan`, `/marketing-review`, `/1on1`, `/decision-framework` — the same structured phased workflow as `/office-hours`, for non-software work.

Design docs save to `.gstack/` inside your repo. They travel with the project, live in git.

> **⚠️ Public repo warning:** `.gstack/` is committed by default. If your repo is public, your design docs (positioning strategy, premise challenges, alternatives analysis) will be visible. Add `.gstack/` to `.gitignore` for public repos, or use a private repo.

## How this is different from gstack

shrey-os is an opinionated fork of [garrytan/gstack](https://github.com/garrytan/gstack). All gstack skills work unchanged. shrey-os adds:

| Difference | gstack | shrey-os |
|------------|--------|----------|
| Artifact storage | `~/.gstack/projects/` (laptop-local) | `.gstack/` in your repo (travels with project) |
| Skill domains | Software only (git, PRs, code review) | Software + non-software (GTM, marketing, 1:1s) |
| Analytics | Usage written to `skill-usage.jsonl` | Zero analytics; nothing written outside your machine |
| Skill creation | Manual SKILL.md authoring | `/skill-wizard` guided end-to-end + `bin/new-skill` scaffold |
| Resource suggestions | Curated links after skills | None — questions → decisions → artifact only |

## Prerequisites

- [Claude Code](https://code.claude.com) installed
- [gstack](https://github.com/garrytan/gstack) installed (`./setup` run)

## Install (with gstack already installed — ~2 min)

```bash
git clone https://github.com/ShreyRavi/shrey-os
cd shrey-os
git remote add upstream https://github.com/garrytan/gstack
git fetch upstream && git merge upstream/main
./setup
gstack-config set artifact_storage repo
```

## Install (fresh, no gstack — ~8 min)

```bash
# 1. Install gstack first
git clone https://github.com/garrytan/gstack ~/.claude/skills/gstack
cd ~/.claude/skills/gstack && ./setup

# 2. Then install shrey-os
git clone https://github.com/ShreyRavi/shrey-os ~/.claude/skills/shrey-os
cd ~/.claude/skills/shrey-os
git remote add upstream https://github.com/garrytan/gstack
git fetch upstream && git merge upstream/main
./setup
gstack-config set artifact_storage repo
```

## Skills — shrey-os additions

| Command | What it does |
|---------|-------------|
| `/skill-wizard` | Guided end-to-end skill creation: idea → tested SKILL.md in one session |
| `/gtm-plan` | GTM strategy: audience → positioning → channels → launch sequence → metrics |
| `/marketing-review` | coming soon |
| `/1on1` | coming soon |
| `/decision-framework` | coming soon |

## Skills — inherited from gstack (all work unchanged)

| Command | What it does |
|---------|-------------|
| `/office-hours` | Product/architecture brainstorming with structured design doc output |
| `/plan-eng-review` | Architecture review: code quality, tests, performance |
| `/plan-ceo-review` | Strategy and scope review |
| `/plan-devex-review` | Developer experience review |
| `/review` | Code review on the current diff |
| `/ship` | Pre-ship checklist and PR creation |
| `/investigate` | Bug investigation and root cause analysis |
| `/qa` | QA and browser testing |
| `/design-review` | Visual and UX review |
| `/retro` | Sprint retrospective |
| `/learn` | Capture and search project learnings |
| `/benchmark` | Performance benchmarking |
| `/canary` | Canary deploy management |
| `/codex` | Codex-powered code tasks |
| `/autoplan` | Full review pipeline |
| + more | See [garrytan/gstack](https://github.com/garrytan/gstack) for full list |

## What a /gtm-plan run produces

<!-- TODO after Part 4: paste real /gtm-plan design doc output here -->

*Run `/gtm-plan` in Claude Code on any project to see the output.*

## Maintaining your fork

```bash
# Pull upstream gstack improvements
git fetch upstream
git merge upstream/main
# Resolve conflicts: upstream wins on bin/gstack-* EXCEPT bin/gstack-config (this fork wins)
# Your skills/ additions are never touched by upstream merges
./setup
bun run gen:skill-docs  # requires bun: https://bun.sh
```

## License

MIT — same as [garrytan/gstack](https://github.com/garrytan/gstack).
