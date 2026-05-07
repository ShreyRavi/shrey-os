# QA Report: shrey-os
Date: 2026-05-07
Branch: main
Mode: Functional bash testing (no web app — CLI skills framework)
Health Score: 96/100

## Summary

30 functional tests. 29 pass immediately. 1 false negative (grep format issue, confirmed passing on recheck).
No bugs found during QA. 5 issues were caught and fixed during /review (see below).

## Issues Found in /review (pre-QA, already fixed)

All 5 issues were auto-fixed before /qa ran:

| ID | Severity | File | Issue | Status |
|----|----------|------|-------|--------|
| R1 | P2 | bin/gstack-slug:52 | `_GIT_ROOT=$(git rev-parse...)` missing `\|\| true` — script exits with set -e when artifact_storage=repo and not in git repo | FIXED |
| R2 | P2 | bin/gstack-slug:54 | Unquoted GSTACK_PROJECT_DIR in eval output — spaces in path cause eval to split | FIXED via printf %q |
| R3 | P2 | .gitignore | `.gstack/` was gitignored, contradicting "artifacts committed by default" | FIXED (commented out) |
| R4 | P3 | bin/new-skill | timeline-log JSON template produced `{"branch":"'main'"}` (extra single quotes) | FIXED (double-quoted) |
| R5 | P3 | skills/skill-wizard | Phase 4 called `./bin/new-skill` (only works in shrey-os repo) | FIXED → `~/.claude/skills/gstack/bin/new-skill` |

## Functional Test Results

| Test | Component | Description | Result |
|------|-----------|-------------|--------|
| T1-T4 | gstack-config | artifact_storage defaults, get, set, validation | PASS |
| T5-T7 | gstack-slug | GSTACK_PROJECT_DIR in global/repo mode, path safety | PASS |
| T8-T10 | gstack-artifact-dir | global/repo/env-override modes | PASS |
| T11-T13 | new-skill | Error: no args, invalid name, already exists | PASS |
| T14 | new-skill | Creates SKILL.md at correct path | PASS |
| T15 | new-skill | 14 [FILL:] blocks in template | PASS |
| T16 | new-skill | timeline-log JSON no extra quotes | PASS |
| T17 | new-skill | Valid YAML frontmatter | PASS |
| T18 | gstack-slug | set -e safety outside git repo | PASS |
| T19 | gstack-slug | printf %q path-safe with spaces | PASS |
| T20 | gstack-learnings-search | No crash without learnings file | PASS |
| T21 | gtm-plan | 0 unfilled [FILL:] blocks | PASS |
| T22 | skill-wizard | 3 [FILL:] refs are user instructions, not unfilled | PASS |
| T23 | SKILL.md | Valid frontmatter in all skills | PASS |
| T24 | SKILL.md | Preamble calls correct binary paths | PASS |
| T25 | SKILL.md | Uses $GSTACK_PROJECT_DIR (no hardcoded paths) | PASS |
| T26 | SKILL.md.tmpl | 0 old hardcoded paths remaining | PASS |
| T27 | README | Has diff table, skills list, public warning | PASS |
| T28 | .gitignore | .gstack/ not ignored | PASS |
| T29 | bin/ | All scripts executable | PASS |
| T30 | gstack-config | set/get idempotency | PASS |

## Known Limitations (deferred)

- gstack-artifact-dir calls gstack-config/gstack-slug by bare PATH name (not $SCRIPT_DIR/...). Accepted: same pattern used throughout upstream gstack.
- No artifact migration when switching artifact_storage between repo/global. Accepted: v1 limitation.
- README:86 has <!-- TODO: paste real /gtm-plan output --> placeholder. Intentional: fill after running /gtm-plan live.

## Health Score Breakdown

- Functional correctness: 100/100 (all scripts behave correctly)
- Error handling: 100/100 (usage errors, invalid input, edge cases all handled)
- Path safety: 100/100 (spaces in paths handled via printf %q)
- Documentation/README: 90/100 (one intentional TODO placeholder)
- Consistency with design spec: 100/100 (all spec requirements implemented)

Overall: 96/100
