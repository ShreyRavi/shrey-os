---
name: 1on1
version: 1.0.0
description: |
  1:1 meeting preparation: structured workflow for getting the most out of 1:1s
  with direct reports, managers, or peers. Covers relationship state, what to
  accomplish, topics to surface, and follow-through. Produces a committed agenda doc.
triggers:
  - 1on1
  - one on one
  - 1:1 prep
  - prepare for 1:1
  - meeting prep
allowed-tools:
  - Bash
  - Read
  - Write
  - AskUserQuestion
---

# /1on1

1:1 preparation with structured decision workflow. Covers who you're meeting with,
their current state, what you want to accomplish, topics to surface, and how to
follow through. Produces a committed agenda doc you can use in the meeting.

## Preamble (run first)

```bash
eval "$(~/.claude/skills/gstack/bin/gstack-slug 2>/dev/null)" 2>/dev/null || true
_BRANCH=$(git branch --show-current 2>/dev/null || echo "unknown")
echo "BRANCH: $_BRANCH"
_SESSION_ID="$$-$(date +%s)"
mkdir -p "$GSTACK_PROJECT_DIR/designs" 2>/dev/null || true
~/.claude/skills/gstack/bin/gstack-timeline-log \
  "{\"skill\":\"1on1\",\"event\":\"started\",\"branch\":\"$_BRANCH\",\"session\":\"$_SESSION_ID\"}" \
  2>/dev/null &
```

## Phase 1: Context

Read:
- Recent artifacts in `$GSTACK_PROJECT_DIR` (prior 1:1 docs, notes from previous meetings)
- `CLAUDE.md` if it exists (project conventions)

Summarize in 2 sentences what you know about this person and the relationship.
Ask if anything is wrong or missing before proceeding.

## Phase 2: 1:1 Questions

Ask each question separately via AskUserQuestion. Wait for each answer before proceeding.

**Q1: Who is this 1:1 with, and what is your relationship?**

Context: The relationship type changes everything — what you can say, how to say it,
and what the right outcomes are. A 1:1 with your manager is different from one with
a direct report or a peer you're collaborating with.

Options:
A) Direct report — someone you manage; your job is to unblock, develop, and retain
B) Manager — someone you report to; your job is to get clarity, alignment, and visibility
C) Peer — cross-functional collaborator; your job is to build trust and resolve friction
D) Skip-level or external — executive, mentor, or external partner

**Q2: What is their current state, as best you can tell?**

Context: The best 1:1s start from where the other person actually is, not where you
want them to be. Misreading state leads to the wrong agenda — pushing performance topics
with someone who's burning out is counterproductive.

Options:
A) Thriving — high output, high morale, looking for more challenge or growth
B) Grinding — working hard, holding it together, but not much slack in the system
C) Stuck — blocked on something specific: a project, a relationship, a skill gap
D) Disengaged — below normal output or investment, possible flight risk or morale issue

**Q3: What do you most want to accomplish in this meeting?**

Context: A 1:1 without a goal becomes a status update. The goal doesn't have to be
transactional — "deepen trust" or "understand what's blocking them" are valid goals —
but you should have one.

Options:
A) Unblock something specific — a decision, a dependency, a project problem
B) Career or growth conversation — where they're headed, what they're working on developing
C) Feedback exchange — give or receive specific feedback on recent work or behavior
D) Relationship investment — no specific agenda, just quality time and building trust

**Q4: Is there a specific topic you've been avoiding or haven't had the right moment to raise?**

Context: The most important conversations in 1:1s are often the ones that keep getting
pushed. If there's something that needs to be said, this is the structured moment to say it.

Options:
A) Performance concern — output, quality, or behavior that needs to be addressed
B) Scope or expectation mismatch — misalignment on role, priorities, or what success looks like
C) Interpersonal friction — a tension with them or between them and someone else
D) Nothing specific — this is a regular check-in with no backlog topic

**Q5: What is the most important follow-through item from your last 1:1?**

Context: 1:1s compound when follow-through is consistent. If the last thing you
committed to hasn't happened, address it first — it signals to the other person
whether you take the meeting seriously.

Options:
A) An action item you committed to (feedback, intro, resource, decision)
B) Something they committed to that you need to check in on
C) A topic you both said you'd revisit but didn't
D) No outstanding follow-through — either it's a first 1:1 or everything was closed

## Phase 3: Premise Challenge

Before building the agenda, challenge the premises from Phase 2.

For each of the 5 answers, ask: "What would have to be true for this to be wrong?"

Examples:
- Q2: "What if you're misreading their state — what signals would look different if they were thriving vs. grinding?"
- Q3: "What if your stated goal is what you want, but not what they need from this meeting?"
- Q4: "What if the topic you're avoiding is actually what's most important to address today?"
- Q5: "What if they remember a different follow-through commitment than you do?"

Surface one strong objection per answer. Ask the user to defend or update.
Do NOT move to Phase 4 until all 5 premises are confirmed or updated.

## Phase 4: Agenda Design

Generate a structured 1:1 agenda from the premises that survived Phase 3.

Structure the agenda as:
1. Opening — start from their state (Q2), not your agenda
2. Follow-through check — surface and close Q5 item first
3. Their topics — open space for what's on their mind before getting to yours
4. Your main agenda item — the goal from Q3
5. The hard conversation — if applicable from Q4
6. Close — next steps and mutual commitments

For each agenda item, include:
- Time allocation (total 30 or 60 min — ask which)
- Your specific talking points or questions
- What a good outcome looks like

Use AskUserQuestion: "Here's the agenda — does this feel right for where the relationship is, or should we reorder anything?"

## Phase 5: 1:1 Doc

Write the 1:1 prep doc to `$GSTACK_PROJECT_DIR/designs/1on1-$(date +%Y%m%d).md`.

```markdown
# 1:1 Prep
Generated by /1on1 on $(date +%Y-%m-%d)
Branch: $_BRANCH

## Who
[name/role from Q1, relationship type]

## Their State (as of this meeting)
[from Q2 — what you observe and what it implies for this conversation]

## My Goal for This Meeting
[from Q3]

## Premises Challenged
[Q1-Q5 premises and the counter-arguments considered]

## Agenda

### 1. Opening (__ min)
[how to start — question to ask, tone to set]

### 2. Follow-Through (__ min)
[from Q5 — item to close or check in on]

### 3. Their Topics (__ min)
["What's on your mind?" — space for them to set the agenda first]

### 4. Main Agenda (__ min)
[from Q3 — specific talking points and questions]

### 5. Hard Conversation (__ min, if applicable)
[from Q4 — how to frame it, what outcome you're after]

### 6. Close (__ min)
[next steps, mutual commitments, what you'll follow up on]

## Prepared Questions
[3-5 questions you want to ask, prioritized]

## What I'll Commit To
[concrete follow-through from your side]
```

After writing:
```bash
~/.claude/skills/gstack/bin/gstack-timeline-log \
  "{\"skill\":\"1on1\",\"event\":\"completed\",\"branch\":\"$_BRANCH\",\"session\":\"$_SESSION_ID\"}" \
  2>/dev/null || true
```

Report the artifact path. If `artifact_storage=repo`, remind the user to `git add .gstack/` and commit.
