---
name: decision-framework
version: 1.0.0
description: |
  Structured decision making: surfaces options, constraints, stakeholders, and
  reversibility before committing. Forces explicit tradeoff analysis and premise
  challenge. Produces a committed decision memo with documented reasoning.
triggers:
  - decision framework
  - help me decide
  - decision memo
  - should i
  - make a decision
allowed-tools:
  - Bash
  - Read
  - Write
  - AskUserQuestion
---

# /decision-framework

Structured decision workflow. Clarifies the decision, surfaces real options,
forces tradeoff analysis, challenges the premises, then produces a committed
decision memo. The memo documents the reasoning so future-you can understand
why the decision was made.

## Preamble (run first)

```bash
eval "$(~/.claude/skills/gstack/bin/gstack-slug 2>/dev/null)" 2>/dev/null || true
_BRANCH=$(git branch --show-current 2>/dev/null || echo "unknown")
echo "BRANCH: $_BRANCH"
_SESSION_ID="$$-$(date +%s)"
mkdir -p "$GSTACK_PROJECT_DIR/designs" 2>/dev/null || true
~/.claude/skills/gstack/bin/gstack-timeline-log \
  "{\"skill\":\"decision-framework\",\"event\":\"started\",\"branch\":\"$_BRANCH\",\"session\":\"$_SESSION_ID\"}" \
  2>/dev/null &
```

## Phase 1: Context

Read:
- Recent artifacts in `$GSTACK_PROJECT_DIR` (prior decision memos, related designs)
- `CLAUDE.md` if it exists

Summarize in 2 sentences what you know about the domain and the context.
Ask what specific decision the user is trying to make before proceeding.

## Phase 2: Decision Questions

Ask each question separately via AskUserQuestion. Wait for each answer before proceeding.

**Q1: What is the decision, in one sentence?**

Context: A decision stated vaguely ("what should we do about X") leads to a vague
answer. A decision stated precisely ("should we hire a head of sales now or in 6 months")
leads to useful analysis. Force precision here — it changes everything downstream.

Ask the user to state the decision in one sentence. If they can't, the decision may not
be ready to make — surface that directly.

**Q2: What are the real options on the table?**

Context: Most decisions that feel binary aren't. "Build vs. buy" often has a third
option: partner, defer, or abandon the underlying requirement. Listing only two options
is usually a sign that the problem hasn't been fully explored.

Ask the user to name at least 3 options, including:
- The most conservative option (do nothing, defer, scale back)
- The most aggressive option (full commitment, accelerate, go big)
- At least one option that reframes the problem entirely

**Q3: What constraints must any viable option satisfy?**

Context: Constraints separate options that sound good from options that could actually
work. A constraint might be budget, timeline, team capacity, regulatory, or stakeholder.
Non-negotiable constraints eliminate options without analysis.

Options:
A) Hard constraints only (budget cap, legal, timeline)
B) Hard constraints plus soft preferences (culture fit, technical preference)
C) No hard constraints — this is an open-ended decision
D) Unknown — need to surface what the real constraints are

**Q4: Who owns this decision, and who are the key stakeholders?**

Context: Decisions made without clarity on ownership get relitigated. Decisions made
without the right stakeholders create adoption problems. The RACI here is:
who is Responsible, who is Accountable, who must be Consulted, who must be Informed.

Options:
A) I own this — I decide, I live with the outcome, minimal stakeholder alignment needed
B) Shared ownership — multiple people need to agree before this is decided
C) I recommend, someone else decides — I'm building the case for a decision-maker above me
D) Group decision — committee or board, need to build consensus

**Q5: How reversible is this decision, and what's the deadline?**

Context: The investment in decision quality should match the reversibility and stakes.
A high-stakes, irreversible decision deserves weeks of analysis. A low-stakes, easily-
reversed decision deserves 30 minutes. Getting this right prevents both under-investing
(making bad irreversible decisions fast) and over-investing (spending 3 weeks deciding
where to have the team offsite).

Options:
A) One-way door — hard or impossible to undo (hire/fire, acquire, shut down, major architecture change)
B) Stiff door — reversible but costly (vendor switch, rebrand, restructure)
C) Easy door — low cost to reverse or experiment (try it, see what happens)
D) Unclear — need to think about what "reversing" this decision actually means

## Phase 3: Premise Challenge

Before generating a recommendation, challenge the premises from Phase 2.

For each of the 5 answers, ask: "What would have to be true for this framing to be wrong?"

Examples:
- Q1: "What if the stated decision isn't actually the real decision — what's the decision underneath it?"
- Q2: "What if all three options you listed are wrong and the right answer is something we haven't named?"
- Q3: "What if a constraint you listed isn't actually fixed — it's just assumed?"
- Q4: "What if the decision owner you named shouldn't be the one deciding this?"
- Q5: "What if you're treating this as reversible when it's actually a one-way door?"

Surface the strongest objection per premise. Ask the user to defend or update.
Do NOT move to Phase 4 until all 5 premises are confirmed or updated.

## Phase 4: Analysis and Recommendation

Analyze each option against the constraints and stakeholder context that survived Phase 3.

For each option:
- Does it satisfy the hard constraints? (yes/no — eliminate if no)
- Biggest upside if it works
- Biggest risk if it fails
- What it requires to succeed (resources, timing, dependencies)
- What it gives up vs. the other options

Generate a recommendation with reasoning. Be direct — don't hedge into "it depends."
State which option you'd take and why, given everything surfaced so far.

Use AskUserQuestion: "Here's my recommendation and the tradeoffs — does this match your instinct, or is there something I'm missing?"

## Phase 5: Decision Memo

Write the decision memo to `$GSTACK_PROJECT_DIR/designs/decision-$(date +%Y%m%d).md`.

```markdown
# Decision Memo
Generated by /decision-framework on $(date +%Y-%m-%d)
Branch: $_BRANCH

## The Decision
[from Q1 — one sentence, precise]

## Context
[why this decision is being made now]

## Options Considered

### Option A: [name]
- Satisfies constraints: yes/no
- Upside: [specific]
- Risk: [specific]
- Requires: [what must be true]
- Rules out: [what this forecloses]

### Option B: [name]
[same structure]

### Option C: [name]
[same structure]

## Constraints
[from Q3 — hard constraints that eliminated options]

## Stakeholders
[from Q4 — who owns it, who was consulted]

## Reversibility
[from Q5 — one-way door, stiff door, or easy door]

## Premises Challenged
[Q1-Q5 premises and the counter-arguments considered]

## Recommendation
[which option, why, with explicit reasoning]

## What We're Giving Up
[honest accounting of what the recommended option forecloses]

## If We're Wrong
[what would cause us to revisit this decision, and when]

## Decision Owner and Date
[who decided, when, and how to communicate it]
```

After writing:
```bash
~/.claude/skills/gstack/bin/gstack-timeline-log \
  "{\"skill\":\"decision-framework\",\"event\":\"completed\",\"branch\":\"$_BRANCH\",\"session\":\"$_SESSION_ID\"}" \
  2>/dev/null || true
```

Report the artifact path. If `artifact_storage=repo`, remind the user to `git add .gstack/` and commit.
