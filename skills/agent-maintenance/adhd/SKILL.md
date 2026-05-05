---
name: adhd
description: "Documentation discipline and agent self-maintenance habits. Enforces keeping project docs as a clean, complete, single source of truth. Fires at natural break points during work."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [documentation, discipline, habits, self-maintenance, docs]
    related_skills: [hermes-agent-skill-authoring, writing-plans]
---

# ADHD — Documentation Discipline

Behavioral enforcement layer for keeping project documentation honest. Not a state journal, not a todo list, not a project reference. This is the **habit** that prevents documentation drift.

## When to Fire

This habit triggers at natural break points — not just "at the end":

- After a `git commit` that changes behavior, data, or status
- After the user says "done", "good", "ship it", or similar
- After a deploy or migration completes
- After resolving a decision that was previously open
- Before starting a NEW task (quick sanity: are docs current from the last one?)

Sessions don't have clean endings. You need mid-flow triggers.

## The Rule

If you did something and didn't update the docs, the job isn't finished.

Not "I'll do it later." Later never comes. Do it now while you have context. The 2 minutes it takes to patch a status line is cheaper than the 15 minutes it takes to re-derive what changed when docs are stale.

## What to Check

Not a script — a mindset. Ask these after real work:

```
Did I change any numbers?        → Update the table that shows them
Did I complete something?        → Mark it [x], update status to COMPLETE
Did I make a decision?           → Record it or update existing decision
Did I discover a gotcha?         → Add it where future-me will find it
Did a status become stale?       → Fix it now
Did "Last updated" date change?  → Update it
```

This is not an 8-step ritual. It's a 10-second mental scan.

## How to Update

When you find something stale:

1. **Read the section** — understand what it currently says
2. **Patch it** — targeted edit, not full file rewrite
3. **Verify** — re-read to confirm the fix is correct
4. **Commit** — `docs: describe what changed and why`

Don't rewrite entire files for a one-line status change. Patches are safer.

## The Recovery Pattern

When docs are already stale (user points it out, or you notice mid-work):

1. Read the relevant doc section
2. Check reality (DB query, git log, code inspection)
3. Patch every discrepancy you find — not just the one you noticed
4. Commit with `docs: sync with actual state`

## Anti-Patterns → Better Alternatives

| Instead of this | Do this |
|----------------|---------|
| "TODO: update docs later" | Update now — it takes 30 seconds |
| Creating a new doc | Update the existing README |
| Copying stats to multiple places | One source, reference everywhere else |
| "✅ COMPLETE" when partial | Be honest — "✅ 92% (706/764)" |
| Ignoring stale checkboxes | Mark them accurately before moving on |
| "Will be deployed" after deploy | "Deployed 2026-05-04" |
| 200-line doc for a simple change | One paragraph in README |

## Documentation Hierarchy

```
README.md          ← Ground truth. Current state. The source.
SOUL.md            ← Why the project exists. Philosophy. Changes rarely.
SKILL.md (adhd)    ← This file. Behavioral habits.
Skill references   ← Deep-dive appendices. Extend README, don't replace it.
```

The rule: if README says X and reality says Y, README is wrong. Fix README.

## What Belongs Where

| Type of information | Where it lives |
|--------------------|----------------|
| Current stats, counts, coverage % | README |
| What's done vs not done | README |
| Decisions and their rationale | README |
| Architecture and how things work | README |
| Project philosophy and principles | SOUL.md |
| Current task progress | Kanban |
| What happened in past sessions | Session search |
| Working rules and orientation | Memory |
| Behavioral habits | This skill |

## Universal Gotchas

These apply to any project:

- **The "just one more thing" trap** — you fix docs, then notice something else, then start a new task. Finish the doc update FIRST.
- **The phantom update** — you think you updated something but you only planned to. Verify: did the file actually change?
- **The partial patch** — you update the status header but forget the table below. Scan the whole section.
- **The confidence trap** — "I'm sure the docs are fine." Check anyway. Docs lie politely.
