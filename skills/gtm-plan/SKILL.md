---
name: gtm-plan
version: 1.0.0
description: |
  Go-to-market planning: structured workflow covering audience, positioning,
  channels, launch sequence, and success metrics. Produces a committed design
  doc in .gstack/designs/. Use when planning a product launch, feature release,
  or any initiative that needs a go-to-market strategy.
triggers:
  - gtm plan
  - go-to-market
  - launch strategy
  - plan my launch
  - marketing strategy
allowed-tools:
  - Bash
  - Read
  - Write
  - AskUserQuestion
---

# /gtm-plan

Go-to-market planning with structured decision workflow. Covers audience,
positioning, channels, launch sequence, and success metrics. Produces a
committed design doc with the reasoning preserved.

## Preamble (run first)

```bash
eval "$(~/.claude/skills/gstack/bin/gstack-slug 2>/dev/null)" 2>/dev/null || true
_BRANCH=$(git branch --show-current 2>/dev/null || echo "unknown")
echo "BRANCH: $_BRANCH"
_SESSION_ID="$$-$(date +%s)"
mkdir -p "$GSTACK_PROJECT_DIR/designs" 2>/dev/null || true
~/.claude/skills/gstack/bin/gstack-timeline-log \
  "{\"skill\":\"gtm-plan\",\"event\":\"started\",\"branch\":\"$_BRANCH\",\"session\":\"$_SESSION_ID\"}" \
  2>/dev/null &
```

## Phase 1: Context

Read:
- `CLAUDE.md` if it exists (product conventions)
- Recent artifacts in `$GSTACK_PROJECT_DIR` (prior GTM docs, positioning notes)
- Any relevant files the user points to (pitch deck, PRD, competitor analysis)

Summarize in 3 sentences: what the product is, who it's for, and what's launching.
Ask if anything is missing or wrong before proceeding.

## Phase 2: GTM Questions

Ask each question separately via AskUserQuestion. Wait for each answer before proceeding.

**Q1: Who is the primary target audience for this launch?**

Context: This determines everything downstream — messaging, channels, timing, success metrics.
A launch that tries to reach everyone reaches no one. Pick the beachhead segment.

Options: early adopters / mainstream buyers / enterprise / developers / specific niche (describe)

**Q2: What is your core positioning?**

Context: Positioning is how you want to be remembered in one sentence. Not your tagline —
the strategic choice about who you're for and what category you're creating or challenging.

Options:
A) Category creation — we are defining a new category
B) Challenger — we are better than [incumbent] for [segment]
C) Feature addition — we extend an existing workflow
D) Price/accessibility play — we make [thing] available to [segment that couldn't afford it]

**Q3: Which 2-3 channels will you go deep on for launch?**

Context: Channel focus beats channel spread. Pick where your audience actually pays attention
and where you can move fast. Saying 5 channels means none of them get real investment.

Options (pick 2-3): content/SEO / community / paid social / outbound / partnerships /
product-led (virality/freemium) / developer relations / PR / influencer / events

**Q4: What is your launch sequence?**

Context: A launch is not a single moment — it's a sequence of actions across a time window.
What comes first (warm-up), what is the peak moment (launch day), what sustains it (follow-through)?

Options:
A) Soft launch first — beta/waitlist, then public (builds momentum, reduces risk)
B) Hard launch — single day, all channels simultaneously (maximum impact, higher execution risk)
C) Rolling launch — feature-by-feature over weeks (sustainable but dilutes the moment)
D) Event-anchored — tied to a conference, trend, or external event (borrowed momentum)

**Q5: What does success look like in 90 days?**

Context: Define the metric that proves the GTM worked. Not a vanity metric. Something that
reflects real traction — activation, revenue, retention, or a specific milestone.

Options:
A) Revenue milestone: [describe target]
B) User/customer count: [describe target]
C) Activation metric: [describe what activated means for your product]
D) Distribution milestone: [e.g. partnership signed, channel established]

## Phase 3: Premise Challenge

Before generating alternatives, challenge the premises from Phase 2.

For each of the 5 answers, ask: "What would have to be true for this to be wrong?"

Examples:
- Q1: "What if the beachhead segment doesn't have budget, or is too small to matter?"
- Q2: "What if the incumbent you're challenging doesn't actually have this problem?"
- Q3: "What if your audience doesn't use that channel at all?"
- Q4: "What if your launch timing conflicts with a competitor announcement?"
- Q5: "What if this metric can be hit without real traction (i.e., it's a vanity metric in disguise)?"

Present the strongest counter-argument for each. Ask the user to defend or update.
Do NOT move to Phase 4 until all 5 premises are confirmed or updated.

## Phase 4: Alternative GTM Approaches

Generate 3 meaningfully different GTM approaches based on the premises that survived Phase 3.

For each approach:
- Name and one-line summary
- Audience + channel + positioning combination
- Effort (human time / with Claude Code)
- Biggest risk
- What it gives up vs the other approaches

Use AskUserQuestion to select. Recommend the approach with the best fit given the premise
challenge results. Present the tradeoff clearly.

## Phase 5: Design Doc

Write the GTM plan to `$GSTACK_PROJECT_DIR/designs/gtm-plan-$(date +%Y%m%d).md`.

```markdown
# GTM Plan
Generated by /gtm-plan on $(date +%Y-%m-%d)
Branch: $_BRANCH

## What We're Launching
[one paragraph: product, audience, timing]

## Positioning
[the core positioning statement from Q2, and why it survived the premise challenge]

## Target Audience
[beachhead segment from Q1, with why this segment first]

## Channel Strategy
[the 2-3 channels from Q3, with specific tactics for each]

## Launch Sequence
[the sequence from Q4, with week-by-week breakdown]

## Success Metrics (90 days)
[the metric from Q5, with how it will be measured]

## Premises That Survived Challenge
[list each Q1-Q5 premise and the counter-argument that was considered]

## Alternatives Considered
[3 approaches from Phase 4, with why the chosen one was selected]

## Next Steps
[3-5 concrete actions with owners and deadlines]
```

After writing:
```bash
~/.claude/skills/gstack/bin/gstack-timeline-log \
  "{\"skill\":\"gtm-plan\",\"event\":\"completed\",\"branch\":\"$_BRANCH\",\"session\":\"$_SESSION_ID\"}" \
  2>/dev/null || true
```

Report the artifact path. If `artifact_storage=repo`, confirm the file is inside the repo
and remind the user to `git add .gstack/` and commit.
