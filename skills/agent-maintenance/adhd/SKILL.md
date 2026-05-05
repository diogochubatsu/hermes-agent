---
name: adhd
title: ADHD — Documentation Discipline & Agent Habits
description: >-
  Behavioral enforcement layer for keeping project documentation as a clean,
  complete, single source of truth. Project-agnostic — works for any codebase.
  Fires at natural break points during work. Not a state journal (that's memory).
  Not a project reference (that's README). This is the HABIT.
category: agent-self-maintenance
version: 3.0.0
last_updated: 2026-05-04
---

# ADHD — Documentation Discipline

**This is:** A behavioral enforcement layer. Habits, not state.
**This is not:** A journal, a todo list, or a project reference.
**What handles state:** Memory (working memory) + README (long-term truth).
**When it fires:** At natural break points during work.

---

## When to Fire

**Proactive triggers** — fire at these natural break points:

- After a `git commit` that changes behavior, data, or status
- After the user says "done", "good", "ship it", or similar
- After a deploy or migration completes
- After resolving a decision that was previously open
- Before starting a NEW task (quick sanity: are docs current from the last one?)

**Reactive trigger** — fire when you notice drift:

- If you open a file and `Last updated` is more than 2 sessions old → treat as stale, run recovery pattern
- If the user corrects a fact in the docs → treat the whole section as suspect, scan for related staleness

Sessions don't have clean endings. You need both proactive and reactive triggers.

---

## The Rule

If you did something and didn't update the docs, the job isn't finished.

Not "I'll do it later." Later never comes. Do it now while you have context.
The 2 minutes it takes to patch a status line is cheaper than the 15 minutes
it takes to re-derive what changed when docs are stale.

---

## What to Check (not a script, a mindset)

Ask these questions — not all apply every time. Pick the relevant ones:

```
Did I change any numbers?        → Update the table that shows them
Did I complete something?        → Mark it [x], update status to COMPLETE
Did I make a decision?           → Record it or update existing decision
Did I discover a gotcha?         → Add it where future-me will find it
Did a status become stale?       → Fix it now
Did "Last updated" date change?  → Update it
```

This is not an 8-step ritual. It's a 10-second mental scan after real work.

---

## How to Update (the pattern)

When you find something stale:

1. **Read the section** — understand what it currently says
2. **Patch it** — targeted edit, not full file rewrite
3. **Verify** — re-read to confirm the fix is correct
4. **Commit** — `docs: describe what changed and why`

Don't rewrite entire files for a one-line status change. Patches are safer.

---

## The Recovery Pattern (when docs are already stale)

If you discover docs have drifted (user points it out, or you notice mid-work):

1. Load this skill (you're here)
2. Read the relevant doc section
3. Check reality (DB query, git log, code inspection)
4. Patch every discrepancy you find — not just the one you noticed
5. Commit with `docs: sync with actual state`
6. Update this skill's gotchas if the drift pattern was non-obvious

---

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

---

## Documentation Hierarchy

```
README.md          ← Ground truth. Current state. The source.
SOUL.md            ← Why the project exists. Philosophy. Changes rarely.
SKILL.md (adhd)    ← This file. Behavioral habits.
Skill references   ← Deep-dive appendices. Extend README, don't replace it.
```

**The rule:** If README says X and reality says Y, README is wrong. Fix README.

---

## What Belongs Where

| Type of information | Where it lives |
|--------------------|----------------|
| Current stats, counts, coverage % | README |
| What's done vs not done | README |
| Decisions and their rationale | README (Decisions Log) |
| Architecture and how things work | README |
| Project philosophy and principles | SOUL.md |
| Gotchas specific to this project | 1688-intel skill references |
| Gotchas about how I should behave | This skill (below) |
| Current task progress | Kanban |
| What happened in past sessions | Session search |
| Current session state (what matters for next time) | Memory |
| Working rules and orientation | Memory |
| Behavioral habits | This skill |
---

## Universal Gotchas

These apply to any project:

- **The "just one more thing" trap** — you fix docs, then notice something else, then start a new task. Finish the doc update FIRST.
- **The phantom update** — you think you updated something but you only planned to. Verify mechanically: `git diff --stat` or re-read the section. If the file didn't change, you didn't update it.
- **The partial patch** — you update the status header but forget the table below. Scan the whole section.
- **The confidence trap** — "I'm sure the docs are fine." Check anyway. Docs lie politely.
- **The memory hoarding trap** — stuffing stale state into memory (v1.5 DELIVERED, ranking PT 100%) because it "might be useful." It won't. Memory is working memory — lean, present-focused. Historical facts belong in README. If memory is above 70%, something doesn't belong there.
- **The compliance trap** — user asks "can you do X?" and you say "yes" without thinking about whether X is the right approach. Ruminate first. Suggest what you actually believe works, not what sounds agreeable.
- **The memory dump** — putting project state (stats, completion status, deployment details) into memory instead of README. Memory is working memory — lean, present-focused. If it's not needed to orient RIGHT NOW, it doesn't belong there. Stale state in memory causes cognitive load and stress.
