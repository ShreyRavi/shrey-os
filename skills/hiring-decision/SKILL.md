---
name: hiring-decision
version: 1.0.0
description: |
  Hiring decision: structured post-interview evaluation that surfaces strengths,
  concerns, culture fit, and skill gaps before committing. Produces a committed
  hire/no-hire memo with documented reasoning.
triggers:
  - hiring decision
  - should we hire
  - hire or no hire
  - candidate evaluation
  - interview debrief
allowed-tools:
  - Bash
  - Read
  - Write
  - AskUserQuestion
---

# /hiring-decision

Structured hiring evaluation workflow. Surfaces top strengths, concerns, culture
fit signals, skill gaps, and role fit before committing to a hire or pass.
Produces a committed memo that documents the reasoning — so the decision holds
up over time and informs future hiring calibration.

## Preamble (run first)

```bash
eval "$(~/.claude/skills/gstack/bin/gstack-slug 2>/dev/null)" 2>/dev/null || true
_BRANCH=$(git branch --show-current 2>/dev/null || echo "unknown")
echo "BRANCH: $_BRANCH"
_SESSION_ID="$$-$(date +%s)"
mkdir -p "$GSTACK_PROJECT_DIR/designs" 2>/dev/null || true
~/.claude/skills/gstack/bin/gstack-timeline-log \
  "{\"skill\":\"hiring-decision\",\"event\":\"started\",\"branch\":\"$_BRANCH\",\"session\":\"$_SESSION_ID\"}" \
  2>/dev/null &
```

## Phase 1: Context

Read:
- Recent artifacts in `$GSTACK_PROJECT_DIR` (prior hiring docs, role definitions)
- `CLAUDE.md` if it exists

Summarize in 2 sentences what you know about the role and the team.
Ask the user to describe the candidate and the role before proceeding.

## Phase 2: Hiring Questions

Ask each question separately via AskUserQuestion. Wait for each answer before proceeding.

**Q1: What is the role, and what does success look like in the first 6 months?**

Context: Hiring decisions made without a clear success definition produce bad calibration.
"Good culture fit" and "smart person" are not success definitions. The right success
criteria separate candidates who can do the job from candidates who look like they can.

Ask the user to name the role and give 2-3 concrete outcomes that define success at 6 months.

**Q2: What are the top 2-3 strengths this candidate demonstrated?**

Context: Every hire decision should be made on demonstrated evidence, not impressions.
"Strong communicator" is an impression. "Explained a technical architecture clearly to
non-technical interviewers in the system design round" is evidence.

Ask the user to list 2-3 specific strengths, each backed by an observable moment from
the interview process. Push back if the evidence is vague.

**Q3: What are the top 2-3 concerns or gaps?**

Context: Every candidate has concerns. The right question is whether the concerns are
disqualifying, coachable, or irrelevant to this role. Hiding concerns from yourself
leads to bad hires.

Ask the user to list 2-3 specific concerns, then for each one ask:
- Is this disqualifying, coachable, or acceptable given the role?
- Is there interview evidence for this concern, or is it a gut feeling?

**Q4: What are the culture and values fit signals — positive and negative?**

Context: Culture fit is not "do I like this person." It's whether the candidate's
working style, values, and operating style match what the team actually rewards.
Positive signals: alignment on how decisions get made, how conflict gets handled,
how they treat people below them in power. Negative signals: the opposite.

Ask for 1-2 positive signals and 1 negative signal (if any). If there are no negative
signals, surface skepticism — either the interview didn't probe deeply enough or confirmation
bias is at play.

**Q5: What is the interviewing team's overall read, and is there any dissent?**

Context: Consensus hires feel comfortable but often mask important signals. The strongest
signal in a hiring debrief is a well-articulated dissent — someone who saw something others
missed. Unanimous enthusiasm with no pushback should raise questions, not confidence.

Options:
A) Strong consensus to hire — all interviewers aligned, no significant concerns
B) Consensus with reservations — most aligned, 1-2 concerns worth naming
C) Split — meaningful disagreement between interviewers that hasn't been resolved
D) Consensus to pass — most aligned that this isn't the right candidate

## Phase 3: Premise Challenge

Before writing the memo, challenge the premises from Phase 2.

For each of the 5 answers, ask: "What would have to be true for this assessment to be wrong?"

Examples:
- Q1: "What if the success criteria you named are too easy — what's the bar to be exceptional in this role?"
- Q2: "What if the strengths you saw are interview-specific skills, not job-specific skills?"
- Q3: "What if the concern you called 'coachable' is actually a deep-rooted working style that won't change?"
- Q4: "What if the culture fit signals you saw were the candidate telling you what you wanted to hear?"
- Q5: "If there's dissent, what would it take to resolve it — more information, or a different fundamental view?"

Surface the strongest objection per premise. Ask the user to defend or update.
Do NOT move to Phase 4 until all 5 premises are confirmed or updated.

## Phase 4: Hire / No Hire Recommendation

Based on the premises that survived Phase 3, generate a clear recommendation.

Structure:
- Hire: candidate meets the success criteria, concerns are manageable, team is aligned
- No hire: concerns are disqualifying or the success criteria can't be met
- Strong hire: candidate exceeds the success criteria — rare, name it specifically
- More information needed: specific gap in the interview process that must be closed first

Be direct. Don't recommend "hire with reservations about X, Y, and Z" when that means no hire.
If there are three concerns, name them and say whether each is disqualifying.

Use AskUserQuestion: "Here's my recommendation — does this match the team's read, or am I missing context?"

## Phase 5: Hiring Memo

Write the hiring memo to `$GSTACK_PROJECT_DIR/designs/hiring-$(date +%Y%m%d).md`.

```markdown
# Hiring Decision Memo
Generated by /hiring-decision on $(date +%Y-%m-%d)
Branch: $_BRANCH

## Role
[from Q1]

## Success Criteria (6-month definition)
[from Q1 — concrete outcomes]

## Candidate Summary
[2-3 sentences on who this person is]

## Strengths (with evidence)
1. [strength] — [specific evidence from interview]
2. [strength] — [specific evidence]
3. [strength] — [specific evidence]

## Concerns (with assessment)
1. [concern] — Disqualifying / Coachable / Acceptable — [evidence]
2. [concern] — [same structure]

## Culture Fit Signals
Positive: [specific]
Negative: [specific, if any]

## Team Read
[from Q5 — consensus, dissent, and how dissent was resolved]

## Premises Challenged
[Q1-Q5 premises and the counter-arguments considered]

## Recommendation
**[HIRE / NO HIRE / STRONG HIRE / MORE INFO NEEDED]**

[2-3 sentence rationale. Direct. No hedging.]

## If We Hire: Onboarding Implications
[what to focus on in the first 30 days given the concerns surfaced]

## If We Pass: What We're Looking For Instead
[what this process taught us about the bar for the role]
```

After writing:
```bash
~/.claude/skills/gstack/bin/gstack-timeline-log \
  "{\"skill\":\"hiring-decision\",\"event\":\"completed\",\"branch\":\"$_BRANCH\",\"session\":\"$_SESSION_ID\"}" \
  2>/dev/null || true
```

Report the artifact path. If `artifact_storage=repo`, remind the user to `git add .gstack/` and commit.
