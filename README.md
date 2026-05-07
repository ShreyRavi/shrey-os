# shrey-os

## How Is This Different From gstack?

shrey-os is an opinionated fork of the amazing [garrytan/gstack](https://github.com/garrytan/gstack). All gstack skills work unchanged. shrey-os keeps the core high level workflow, but changes the following small tweaks:

| Difference | gstack | shrey-os |
|------------|--------|----------|
| Artifact storage | `~/.gstack/projects/` (laptop-local) | `.gstack/` in your repo (travels with project) |
| Skill domains | Software only (git, PRs, code review) | Software + non-software (GTM, marketing, 1:1s) |
| Skill creation | Manual SKILL.md authoring | `/skill-wizard` guided end-to-end + `bin/new-skill` scaffold |

This was on my local machine, but sharing for other builders (including friends building outside of code/software).

Try the other new skills out, or use the `/skill-wizard` to make your own personalized ones!

## One-Sentence Description

gstack with domain-agnostic skills. `/gtm-plan`, `/marketing-review`, `/1on1`, `/decision-framework` — the same structured phased workflow as `/office-hours`, for non-software work.

Design docs save to `.gstack/` inside your repo. They travel with the project, live in git.

> **⚠️ Public repo warning:** `.gstack/` is committed by default. If your repo is public, your design docs (positioning strategy, premise challenges, alternatives analysis) will be visible. Add `.gstack/` to `.gitignore` for public repos, or use a private repo.

## Prerequisites

- [Claude Code](https://code.claude.com) installed
- [gstack](https://github.com/garrytan/gstack) installed (`./setup` run) 

## Install (with gstack already installed — ~2 min)

```bash
git clone https://github.com/ShreyRavi/shrey-os ~/.claude/skills/shrey-os
cd ~/.claude/skills/shrey-os
./setup
```

## Install (fresh, no gstack — ~8 min)

```bash
# 1. Install gstack first
git clone https://github.com/garrytan/gstack ~/.claude/skills/gstack
cd ~/.claude/skills/gstack && ./setup

# 2. Then install shrey-os
git clone https://github.com/ShreyRavi/shrey-os ~/.claude/skills/shrey-os
cd ~/.claude/skills/shrey-os && ./setup
```

## Skills — shrey-os additions

| Command | What it does |
|---------|-------------|
| `/gtm-plan` | GTM strategy: audience → positioning → channels → launch sequence → metrics |
| `/marketing-review` | Marketing critique: copy, campaigns, or channel strategy — with prioritized findings |
| `/hiring-decision` | Post-interview evaluation: strengths, concerns, culture fit → hire/no-hire memo |
| `/pricing-strategy` | Pricing model design: value metric, buyer, competitive context → model recommendation |
| `/board-update` | Board meeting prep: metrics, wins, risks, asks → narrative outline |
| `/1on1` | 1:1 meeting prep: relationship state, goal, hard topics → agenda doc |
| `/decision-framework` | Structured decision making: options, constraints, reversibility → decision memo |
| `/skill-wizard` | Guided end-to-end skill creation: idea → tested SKILL.md in one session |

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

Run `/gtm-plan` in Claude Code on any project. It walks you through 5 questions (audience, positioning, channels, launch sequence, 90-day metrics), challenges each answer, then writes a committed design doc to `.gstack/designs/gtm-plan-YYYYMMDD.md` in your repo.

The doc captures: positioning rationale, target audience, channel tactics, launch sequence, success metrics, each premise challenged and defended, and three alternative approaches with tradeoffs.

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
