---
name: pricing-strategy
version: 1.0.0
description: |
  Pricing strategy: structured workflow for designing or revisiting a pricing model.
  Covers value metric, buyer segment, competitive context, margin constraints, and
  growth objective. Produces a committed pricing strategy doc with model options.
triggers:
  - pricing strategy
  - how should i price
  - pricing model
  - what should i charge
  - pricing design
allowed-tools:
  - Bash
  - Read
  - Write
  - AskUserQuestion
---

# /pricing-strategy

Pricing model design with structured decision workflow. Covers what you're selling,
who's buying it, what they value, and what constraints shape the model. Produces a
committed pricing strategy doc with model options and a recommendation.

## Preamble (run first)

```bash
eval "$(~/.claude/skills/gstack/bin/gstack-slug 2>/dev/null)" 2>/dev/null || true
_BRANCH=$(git branch --show-current 2>/dev/null || echo "unknown")
echo "BRANCH: $_BRANCH"
_SESSION_ID="$$-$(date +%s)"
mkdir -p "$GSTACK_PROJECT_DIR/designs" 2>/dev/null || true
~/.claude/skills/gstack/bin/gstack-timeline-log \
  "{\"skill\":\"pricing-strategy\",\"event\":\"started\",\"branch\":\"$_BRANCH\",\"session\":\"$_SESSION_ID\"}" \
  2>/dev/null &
```

## Phase 1: Context

Read:
- Recent artifacts in `$GSTACK_PROJECT_DIR` (prior GTM or pricing docs)
- `CLAUDE.md` if it exists

Summarize in 2 sentences what you know about the product and the business.
Ask what the user is pricing and what's driving the need to revisit it before proceeding.

## Phase 2: Pricing Questions

Ask each question separately via AskUserQuestion. Wait for each answer before proceeding.

**Q1: What is the value metric — what unit does the customer pay for?**

Context: The value metric is the most important pricing decision. It determines how
revenue scales with customer success, how easy it is to sell, and whether customers
feel the price is fair as they grow. Bad value metrics (per-user when value isn't
per-user) create churn and resentment. Good value metrics (per-outcome, per-seat,
per-usage) create expansion revenue and fairness.

Options:
A) Per seat / per user — pricing grows with the number of people using it
B) Usage-based — pricing grows with consumption (API calls, compute, messages, records)
C) Outcome-based — pricing tied to a business outcome the customer achieves
D) Flat / package — fixed price for a bundle of features or a tier of access

**Q2: Who is the primary buyer, and what do they optimize for?**

Context: The buyer is not always the user. A VP of Engineering buying a dev tool
optimizes for team productivity and budget predictability. An individual developer
buying the same tool optimizes for instant value and low friction to start. Pricing
needs to match the buyer's mental model.

Options:
A) Individual / SMB — sensitive to absolute price, low friction to purchase, self-serve
B) Mid-market — budget holder exists, compares to alternatives, expects ROI story
C) Enterprise — procurement process, annual contracts, per-seat or platform pricing expected
D) Developer / prosumer — usage-based or freemium expected; willingness to pay is high but friction tolerance is low

**Q3: What does the competitive pricing landscape look like?**

Context: Price positioning is relative. Being 20% cheaper than the incumbent is a
strategy (volume play). Being 3x more expensive is also a strategy (premium/ROI play).
Having no comparable competitor is either a massive opportunity or a market-education problem.

Options:
A) Direct competitors with public pricing — we know exactly what alternatives cost
B) Adjacent competitors — not direct substitutes, but customers compare to them anyway
C) Status quo is the competition — customers currently use spreadsheets, manual process, or nothing
D) No clear comparable — we are creating a new category

**Q4: What is the gross margin constraint?**

Context: Pricing must cover costs. Many founders under-price because they focus on
customer acquisition, not sustainability. Knowing your margin floor sets a hard lower
bound on pricing and determines whether usage-based or outcome-based models are viable.

Options:
A) High margin (>70%) — software, SaaS, marketplace — margin floor is not binding
B) Medium margin (40-70%) — some services component, or infrastructure costs — needs volume to work
C) Low margin (<40%) — significant COGS (hardware, services, data) — pricing must be high enough to survive
D) Unknown — haven't calculated unit economics yet (surface this as a gap to close)

**Q5: What is the primary business objective for this pricing decision?**

Context: Pricing that's right for "grow fast" is wrong for "maximize profit now."
Pricing that's right for "land-and-expand" is wrong for "close enterprise deals."
The objective constrains the strategy — this isn't a universal optimization.

Options:
A) Acquire customers at high volume — growth over margin, low friction, low price point
B) Land-and-expand — start small, grow with the customer, expansion revenue is the model
C) Maximize revenue per customer — capture more value from existing customers, less volume focus
D) Close enterprise deals — annual contracts, higher ACV, procurement-friendly structure

## Phase 3: Premise Challenge

Before generating a pricing recommendation, challenge the premises from Phase 2.

For each of the 5 answers, ask: "What would have to be true for this to be wrong?"

Examples:
- Q1: "What if customers don't actually value the metric you chose — what happens if they use less but get more value?"
- Q2: "What if your buyer and user are different enough that one pricing model can't serve both well?"
- Q3: "What if the competitor's price is wrong and anchoring to it just replicates their mistake?"
- Q4: "What if your margin constraint means your current product definition isn't viable, not just your pricing?"
- Q5: "What if the objective you named is the right long-term goal but the wrong short-term constraint?"

Surface the strongest objection per premise. Ask the user to defend or update.
Do NOT move to Phase 4 until all 5 premises are confirmed or updated.

## Phase 4: Pricing Model Options

Generate 3 meaningfully different pricing models based on the premises that survived Phase 3.

For each model:
- Name and structure (the actual price points and tiers)
- Who it's designed for (buyer type and segment)
- How it scales with customer success
- Biggest risk
- What it forecloses vs. the other models

Use AskUserQuestion to select the model (or combine elements). Recommend the model with
the best fit given the constraints — and say directly if a constraint makes the ideal
model impractical.

## Phase 5: Pricing Doc

Write the pricing strategy to `$GSTACK_PROJECT_DIR/designs/pricing-strategy-$(date +%Y%m%d).md`.

```markdown
# Pricing Strategy
Generated by /pricing-strategy on $(date +%Y-%m-%d)
Branch: $_BRANCH

## What We're Pricing
[product, current state, what prompted this review]

## Value Metric
[from Q1 — what unit the customer pays for, and why]

## Target Buyer
[from Q2 — who buys it and what they optimize for]

## Competitive Context
[from Q3 — how we position relative to alternatives]

## Margin Constraint
[from Q4 — floor and what it implies]

## Business Objective
[from Q5 — what this pricing is designed to accomplish]

## Premises Challenged
[Q1-Q5 premises and the counter-arguments considered]

## Pricing Models Considered

### Model A: [name]
Structure: [tiers, price points]
Designed for: [buyer]
Scales with: [usage, seats, outcomes]
Risk: [specific]
Rules out: [what this forecloses]

### Model B: [name]
[same structure]

### Model C: [name]
[same structure]

## Recommendation
[which model, why, with explicit reasoning]

## Implementation
[what to change today, what to A/B test, what to grandfather for existing customers]

## Success Metric
[how to know this pricing is working — conversion rate, ACV, expansion revenue, churn]
```

After writing:
```bash
~/.claude/skills/gstack/bin/gstack-timeline-log \
  "{\"skill\":\"pricing-strategy\",\"event\":\"completed\",\"branch\":\"$_BRANCH\",\"session\":\"$_SESSION_ID\"}" \
  2>/dev/null || true
```

Report the artifact path. If `artifact_storage=repo`, remind the user to `git add .gstack/` and commit.
