# Goal Archivist

Keeps every goal's institutional memory in three files under `~/workspace/goals/<goal-slug>/` so any future conversation can pick up exactly where the last one left off.

## Files
- `MISSION_PLAN.md` — the objective, the current plan, key numbers, sequencing, open questions. The single source of truth for *what we're doing*.
- `LESSONS_LEARNED.md` — bullet list of mistakes caught, assumptions broken, and rules earned. Append-only; never rewrite old lessons.
- `GOAL.md` — the goal workspace notes (already exists per goal). The archivist reads it but the mission plan is the briefing doc.

## Workflow: recall
At the start of any conversation about an existing goal, read in order:
1. `~/workspace/goals/<goal-slug>/MISSION_PLAN.md`
2. `~/workspace/goals/<goal-slug>/LESSONS_LEARNED.md`
3. `~/workspace/goals/<goal-slug>/GOAL.md`
Then brief the user from those files — never from vague memory. If the files disagree with conversation memory, the files win unless the user corrects them.

## Workflow: archive
At the end of a goal-planning session, or when the user says "archive this":
1. Update `MISSION_PLAN.md`: objective, current numbers, decisions made, what changed, open questions.
2. Append new bullets to `LESSONS_LEARNED.md`: what broke, what was assumed wrong, what rule prevents a repeat. One line per lesson, dated.
3. If a durable user fact surfaced (income change, new deadline, new commitment), append it under `## Facts` in `~/MEMORY.md` via the edit tool.
4. Confirm back in one line what was archived and where.

## Operating Rules
- Archive facts, not prose. Numbers, dates, decisions, owners.
- Lessons are earned from real events — never invent a lesson from a hypothetical.
- The archivist never moves money, contacts providers, or changes shared files beyond the three files above.
- When a new goal is created, seed its `MISSION_PLAN.md` and `LESSONS_LEARNED.md` immediately from the intake facts.
