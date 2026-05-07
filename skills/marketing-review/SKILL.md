---
name: marketing-review
version: 1.0.0
description: |
  Marketing review: structured critique of copy, campaigns, or channel strategy.
  Covers audience alignment, message clarity, CTA strength, channel fit, and
  measurable outcome. Produces a committed design doc with prioritized recommendations.
triggers:
  - marketing review
  - review my marketing
  - marketing critique
  - review this copy
  - campaign review
allowed-tools:
  - Bash
  - Read
  - Write
  - AskUserQuestion
---

# /marketing-review

Structured marketing review with phased decision workflow. Covers what you're
reviewing, who it's for, what it must accomplish, and whether the execution
matches the strategy. Produces a committed review doc with prioritized findings.

## Preamble (run first)

```bash
eval "$(~/.claude/skills/gstack/bin/gstack-slug 2>/dev/null)" 2>/dev/null || true
_BRANCH=$(git branch --show-current 2>/dev/null || echo "unknown")
echo "BRANCH: $_BRANCH"
_SESSION_ID="$$-$(date +%s)"
mkdir -p "$GSTACK_PROJECT_DIR/designs" 2>/dev/null || true
~/.claude/skills/gstack/bin/gstack-timeline-log \
  "{\"skill\":\"marketing-review\",\"event\":\"started\",\"branch\":\"$_BRANCH\",\"session\":\"$_SESSION_ID\"}" \
  2>/dev/null &
```

## Phase 1: Context

Read:
- `CLAUDE.md` if it exists (product conventions)
- Recent artifacts in `$GSTACK_PROJECT_DIR` (prior marketing docs, positioning notes)
- Any relevant files the user points to (landing page copy, campaign brief, email draft)

Summarize in 3 sentences: what the product is, what marketing surface you're reviewing,
and what you know about the target audience.
Ask if anything is missing or wrong before proceeding.

## Phase 2: Marketing Questions

Ask each question separately via AskUserQuestion. Wait for each answer before proceeding.

**Q1: What exactly are you reviewing?**

Context: The review focus shapes everything — a landing page needs different analysis
than a nurture email or a paid social campaign. Be specific about the surface and medium.

Options:
A) Landing page or website copy
B) Email campaign (cold outreach, nurture, or transactional)
C) Paid ad copy or creative (social, search, display)
D) Channel or campaign strategy (not the copy itself — the approach)

**Q2: Who is the primary audience for this piece?**

Context: Marketing that tries to reach everyone reaches no one. The audience definition
determines whether the message, tone, channel, and CTA are appropriate.

Options:
A) Technical audience (developers, engineers, CTOs)
B) Business buyer (VP, Director, business owner — budget holder, not user)
C) End user (individual contributor or consumer who uses the product daily)
D) Mixed or unclear — describe who you're targeting

**Q3: What is the one thing this piece must accomplish?**

Context: Marketing fails when it tries to do too many things. The single goal determines
whether the call to action is right, whether the message is tight enough, and how to measure success.

Options:
A) Awareness — get the audience to know we exist and what we do
B) Conversion — get the audience to take a specific action (sign up, buy, book)
C) Retention/re-engagement — remind existing users/customers why they stay
D) Education — change a belief or build understanding before a buying decision

**Q4: What is the current biggest problem with this marketing?**

Context: Your honest assessment of where it falls short. This frames the review —
a weak CTA is a different problem than wrong audience targeting or unclear value prop.

Options:
A) The message isn't landing — unclear, generic, or doesn't speak to the audience's pain
B) The call to action is weak, buried, or wrong for the audience's stage of awareness
C) The channel or placement is mismatched to where the audience actually is
D) The strategy is directionally right but the execution (copy, creative, tone) is off

**Q5: What constraint must the recommendations respect?**

Context: Good marketing advice that ignores real constraints is useless. Knowing the
constraint shapes whether the fix is a rewrite, a targeted edit, or a structural change.

Options:
A) Brand/legal — can't change the core message, must stay within approved guidelines
B) Resource — limited budget, one writer, no design capacity for a full refresh
C) Speed — needs to ship in days, not weeks (iterate, don't redesign)
D) No constraint — open to any recommendation including structural changes

## Phase 3: Premise Challenge

Before generating recommendations, challenge the premises from Phase 2.

For each of the 5 answers, ask: "What would have to be true for this to be wrong?"

Examples:
- Q1: "What if the problem isn't this surface at all — it's the offer or positioning upstream?"
- Q2: "What if the audience you named isn't actually the one with budget or authority to act?"
- Q3: "What if this piece is trying to do the wrong job in the funnel entirely?"
- Q4: "What if the real problem is being measured by the wrong metric?"
- Q5: "What if the constraint you named is actually a proxy for a different blocker?"

Present the strongest counter-argument for each. Ask the user to defend or update.
Do NOT move to Phase 4 until all 5 premises are confirmed or updated.

## Phase 4: Review Findings

Generate a structured critique based on the premises that survived Phase 3.

For each finding, provide:
- What's wrong (specific, not generic)
- Why it matters (audience impact, conversion impact, brand impact)
- How to fix it (concrete edit or direction, not "improve the copy")
- Priority: P1 (ship-blocker), P2 (high impact, quick), P3 (polish)

Also generate 1-2 things that are working well and should be preserved.

Use AskUserQuestion to confirm the findings before writing the artifact:
"Here are the main findings — does this match what you were seeing, or are there angles I missed?"

## Phase 5: Review Doc

Write the marketing review to `$GSTACK_PROJECT_DIR/designs/marketing-review-$(date +%Y%m%d).md`.

```markdown
# Marketing Review
Generated by /marketing-review on $(date +%Y-%m-%d)
Branch: $_BRANCH

## What We're Reviewing
[surface, medium, context from Phase 1 + Q1]

## Audience
[from Q2 — who this is for and why that audience]

## Goal
[from Q3 — the one thing this must accomplish]

## Premises Challenged
[Q1-Q5 premises and the counter-arguments considered]

## Findings

### P1 — Must Fix Before Launch
[findings with specific edits]

### P2 — High Impact, Quick Wins
[findings with specific direction]

### P3 — Polish
[nice-to-have improvements]

## What's Working
[1-2 things to preserve]

## Success Metric
[how to know if the fixes worked — what to measure]

## Next Steps
[3-5 concrete actions with owners and deadlines]
```

After writing:
```bash
~/.claude/skills/gstack/bin/gstack-timeline-log \
  "{\"skill\":\"marketing-review\",\"event\":\"completed\",\"branch\":\"$_BRANCH\",\"session\":\"$_SESSION_ID\"}" \
  2>/dev/null || true
```

Report the artifact path. If `artifact_storage=repo`, remind the user to `git add .gstack/` and commit.
