---
name: skill-wizard
version: 1.0.0
description: |
  End-to-end guided skill creation wizard. Takes a skill idea and produces a
  finished, runnable SKILL.md in one session. Covers domain interrogation,
  question design, premise challenge, scaffolding, dry-run, and delivery.
  Use when you want to create a new skill from scratch.
triggers:
  - create a new skill
  - build a skill
  - skill wizard
  - new skill
allowed-tools:
  - Bash
  - Read
  - Write
  - AskUserQuestion
---

# /skill-wizard

Guided end-to-end skill creation. Idea to tested, runnable SKILL.md in one session.

Analogous to `/office-hours` for product design — runs the full loop: what the
skill is, what decisions it should drive, what the output artifact looks like, then
scaffolds and dry-runs the skill before handing it to you.

## Preamble (run first)

```bash
eval "$(~/.claude/skills/gstack/bin/gstack-slug 2>/dev/null)" 2>/dev/null || true
_BRANCH=$(git branch --show-current 2>/dev/null || echo "unknown")
echo "BRANCH: $_BRANCH"
_SESSION_ID="$$-$(date +%s)"
mkdir -p "$GSTACK_PROJECT_DIR" 2>/dev/null || true
~/.claude/skills/gstack/bin/gstack-timeline-log \
  "{\"skill\":\"skill-wizard\",\"event\":\"started\",\"branch\":\"$_BRANCH\",\"session\":\"$_SESSION_ID\"}" \
  2>/dev/null &
```

## Phase 1: Domain Interrogation

Ask these questions, one AskUserQuestion per question. Wait for each answer.

**Q1: What is the skill for?**

Context: Name and describe the domain. Examples: "GTM planning", "1:1 conversation prep",
"marketing review", "hiring decision", "pricing strategy". Be specific.

**Q2: Who runs it and when?**

Context: Is this for you personally, or a team? What triggers the run — a project milestone,
a regular cadence, a specific event? Knowing the trigger shapes Phase 2's questions.

**Q3: What problem does it solve?**

Context: What is the current worst-case experience without this skill? What decisions are
currently made badly or inconsistently because there is no structured workflow?

**Q4: What artifact does it produce?**

Context: A design doc? A decision memo? A scored evaluation? A set of action items?
The output artifact defines the skill's value — if you can't describe the artifact,
the skill isn't ready to be built.

After gathering answers, summarize and confirm:

```
SKILL BRIEF
===========
Name:     <proposed skill name>
Domain:   <what it covers>
Who/When: <who runs it, what triggers it>
Problem:  <what breaks without it>
Artifact: <what it writes to .gstack/designs/>
```

AskUserQuestion: "Does this brief look right before we design the questions?"
Options: A) Yes, proceed / B) Let me correct [X]

## Phase 2: Question Design

Design the 4-6 AskUserQuestion gates for this skill. These are the decisions the skill
needs to drive — each question should unlock different downstream behavior.

For each proposed question, present via AskUserQuestion:

> "Proposed Q[N]: [question text]
> Options: [A / B / C / D]
> This unlocks: [what downstream behavior changes]
> Keep as-is / Reword / Replace / Skip?"

After all questions are approved, confirm the full set:

```
QUESTION SET
============
Q1: [text] — [what it unlocks]
Q2: [text] — [what it unlocks]
...
```

## Phase 3: Premise Challenge

Challenge the assumptions baked into the question design.

For each approved question, ask: "What would have to be true for this question to
be unnecessary or wrong?"

Surface the strongest objection. Ask the user to defend or update.

After the challenge round, note which premises were updated and why. Do NOT move to
Phase 4 until the user has responded to each challenge.

## Phase 4: Scaffold

Run `bin/new-skill` to create the SKILL.md skeleton:

```bash
REPO_ROOT=$(git rev-parse --show-toplevel 2>/dev/null || pwd)
cd "$REPO_ROOT"
./bin/new-skill <name-from-Phase-1>
```

Fill every `[FILL:]` block using Phase 1-3 answers:
- Frontmatter: name, description, triggers from Phase 1
- Phase 2 questions: the approved question set
- Artifact structure: from Phase 1 Q4

Show the completed SKILL.md. AskUserQuestion:

> "Review the filled SKILL.md. Does this match what you wanted?"

Options:
A) Looks right, proceed to dry-run
B) Fix [specific section] first
C) Start over with a different approach

## Phase 5: Dry-Run

Run the new skill's Phase 1 and Phase 2 for real on the current project:

- Execute the preamble
- Run Phase 1 context read
- Run Phase 2 questions (actual AskUserQuestion calls)

After Phase 2, STOP. Do not write the artifact yet.

AskUserQuestion: "Dry-run complete through Phase 2. How did the questions feel?"
Options:
A) Great — questions worked, write the artifact
B) Q[N] needs adjustment
C) Phase 2 needs rethinking

If B: edit SKILL.md in place and repeat for the adjusted question.
If A: complete the dry-run through Phase 5 and write the artifact.

## Phase 6: Delivery

After dry-run completes:

1. Report the skill file and artifact:
   ```
   Skill: skills/<name>/SKILL.md
   Dry-run artifact: $GSTACK_PROJECT_DIR/designs/<name>-YYYYMMDD.md
   ```

2. Check for unfilled blocks:
   ```bash
   grep -c '\[FILL' skills/<name>/SKILL.md 2>/dev/null || echo "0 remaining"
   grep -n '\[FILL' skills/<name>/SKILL.md 2>/dev/null || true
   ```

3. Run timeline completion:
```bash
~/.claude/skills/gstack/bin/gstack-timeline-log \
  "{\"skill\":\"skill-wizard\",\"event\":\"completed\",\"branch\":\"$_BRANCH\",\"session\":\"$_SESSION_ID\"}" \
  2>/dev/null || true
```

Report: "Done. `/<name>` is ready to use."
