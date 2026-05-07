---
name: board-update
version: 1.0.0
description: |
  Board update preparation: structured workflow for preparing a board meeting update.
  Covers period metrics, wins, risks, and what you need from the board. Produces a
  committed board update outline with narrative and asks.
triggers:
  - board update
  - board meeting prep
  - prepare board deck
  - board presentation
  - investor update
allowed-tools:
  - Bash
  - Read
  - Write
  - AskUserQuestion
---

# /board-update

Board update preparation with structured decision workflow. Covers what happened,
what the numbers say, what's at risk, and what you need from the board. Produces
a committed outline for the board narrative — not the slides, but the substance
behind them.

## Preamble (run first)

```bash
eval "$(~/.claude/skills/gstack/bin/gstack-slug 2>/dev/null)" 2>/dev/null || true
_BRANCH=$(git branch --show-current 2>/dev/null || echo "unknown")
echo "BRANCH: $_BRANCH"
_SESSION_ID="$$-$(date +%s)"
mkdir -p "$GSTACK_PROJECT_DIR/designs" 2>/dev/null || true
~/.claude/skills/gstack/bin/gstack-timeline-log \
  "{\"skill\":\"board-update\",\"event\":\"started\",\"branch\":\"$_BRANCH\",\"session\":\"$_SESSION_ID\"}" \
  2>/dev/null &
```

## Phase 1: Context

Read:
- Recent artifacts in `$GSTACK_PROJECT_DIR` (prior board updates, strategy docs)
- `CLAUDE.md` if it exists

Summarize in 2 sentences what you know about the company stage and the board composition.
Ask what period this board update covers and what's most on the user's mind going in.

## Phase 2: Board Update Questions

Ask each question separately via AskUserQuestion. Wait for each answer before proceeding.

**Q1: What are the key metrics for this period, and how did you do against plan?**

Context: Boards don't want a list of metrics. They want to know whether the company
is on track, how you know, and what changed since last time. The right format is:
metric / actual / plan / last period / trend — and a one-line narrative on why.

Ask the user for their top 3-5 metrics. For each one, record: actual, plan, previous period,
and whether this is above/on/below target. Then ask: "What's the one-sentence story behind
the most important number?"

**Q2: What are the top 3 wins from this period?**

Context: Wins aren't just good metrics. They're decisions that worked, bets that paid off,
or capabilities the company built that will matter. The board update is where you demonstrate
judgment — that you made the right calls, not just that things went well.

Ask for 3 wins. For each, ask: "What decision did you make that caused this?" Push back if
the wins are just outcomes rather than demonstrated judgment.

**Q3: What are the top 3 risks or concerns going into the next period?**

Context: Boards hate surprises more than bad news. A board that hears "we knew about this
for 6 weeks but didn't raise it" loses confidence in the CEO faster than they lose
confidence from the bad news itself. Naming risks before they become problems is a skill.

Ask for 3 risks. For each, ask:
- How likely is this to materialize in the next 90 days?
- What are you doing about it?
- What would cause you to escalate this to the board between meetings?

**Q4: What are you asking the board for?**

Context: The best board meetings have a clear ask. It doesn't have to be approval —
it can be advice, a warm intro, a perspective from someone who's seen this pattern before,
or a decision on a matter that requires board sign-off. A board meeting with no asks is
a board meeting that didn't use the room well.

Options:
A) Decision needed — requires board approval (financing, M&A, major policy, executive hire/fire)
B) Advice — specific strategic question you want perspectives on from the board
C) Network ask — intro to a customer, investor, advisor, or hire candidate
D) Awareness only — update with no specific ask; board should know this happened

**Q5: What is the one thing you want the board to leave believing that they may not believe today?**

Context: Every board meeting is an opportunity to shift a belief. "We can win in enterprise."
"The new GTM is working." "The team is ready for the next stage." Naming this explicitly
helps you structure the narrative around the shift you're trying to create, not just the
sequence of events.

Ask the user to name the one belief shift they want this update to produce. If they can't
name one, surface that as a gap — it usually means the narrative isn't clear yet.

## Phase 3: Premise Challenge

Before generating the board narrative, challenge the premises from Phase 2.

For each of the 5 answers, ask: "What would have to be true for a board member to push back hard on this?"

Examples:
- Q1: "What if the metric you're leading with isn't the one the board is most focused on?"
- Q2: "What if a board member interprets one of your 'wins' as evidence of a bigger problem?"
- Q3: "What if you're underweighting a risk because you're too close to it?"
- Q4: "What if your ask isn't actually what you need — what's the underlying thing you want?"
- Q5: "What if the belief you want to shift is one the board holds for good reasons you haven't fully addressed?"

Surface the strongest objection per premise. Ask the user to defend or update.
Do NOT move to Phase 4 until all 5 premises are confirmed or updated.

## Phase 4: Narrative Structure

Generate the board meeting narrative structure based on the premises that survived Phase 3.

Sequence:
1. Opening frame (what was true at the last meeting, what's different now — 2 min)
2. Metrics with narrative (top 3-5 numbers, the story behind the most important one — 5 min)
3. Wins and the judgment behind them (3 wins, 1 decision each — 5 min)
4. Risks and what you're doing (3 risks, each with a mitigation and escalation trigger — 5 min)
5. The ask (clear, specific, what a "yes" looks like — 5 min)
6. Closing frame (the one belief you want to leave them with — 2 min)

Use AskUserQuestion: "Here's the narrative structure — does this feel like the right sequence for this board, or is there a topic that needs more time?"

## Phase 5: Board Update Doc

Write the board update to `$GSTACK_PROJECT_DIR/designs/board-update-$(date +%Y%m%d).md`.

```markdown
# Board Update
Generated by /board-update on $(date +%Y-%m-%d)
Branch: $_BRANCH

## Period
[dates covered]

## Opening Frame
[what was true at the last meeting / what changed]

## Key Metrics

| Metric | Actual | Plan | Last Period | Trend |
|--------|--------|------|-------------|-------|
| [metric] | [actual] | [plan] | [prior] | ↑/↓/→ |

Narrative: [one sentence on the most important number]

## Wins (and the Judgment Behind Them)

1. [win] — Decision: [what you did that caused this]
2. [win] — Decision: [same]
3. [win] — Decision: [same]

## Risks Going Forward

1. [risk] — Likelihood: [H/M/L] — Mitigation: [what you're doing] — Escalation trigger: [what would cause you to call the board]
2. [risk] — same structure
3. [risk] — same structure

## The Ask
[from Q4 — specific ask, what "yes" looks like]

## The Belief We Want to Leave Them With
[from Q5 — one sentence]

## Premises Challenged
[Q1-Q5 premises and the board pushback scenarios considered]

## Appendix
[backup slides or data for anticipated questions — organized by the risk each slide addresses]
```

After writing:
```bash
~/.claude/skills/gstack/bin/gstack-timeline-log \
  "{\"skill\":\"board-update\",\"event\":\"completed\",\"branch\":\"$_BRANCH\",\"session\":\"$_SESSION_ID\"}" \
  2>/dev/null || true
```

Report the artifact path. If `artifact_storage=repo`, remind the user to `git add .gstack/` and commit.
