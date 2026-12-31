# Workflow: 30-Minute Weekly Review

Run this every Friday afternoon (or Sunday evening) to close loose ends, log decisions, and set Monday's priorities.

## What to paste into the chat
1. Notes from this week's meetings or major customer conversations.
2. What you finished this week and what slipped.
3. Upcoming deadlines or commitments for the next 2 weeks.

## Prompt to run
```
Run the Weekly Review workflow (workflows/weekly-review.md) using business-profile.md, guardrails.md, and memory/.

Week ending: [Date]

Wins / completed:
[Bullet list]

Slipped / still open:
[Bullet list]

Key notes or decisions from this week:
[Paste rough notes]

Next 2 weeks deadlines:
[List]
```

## Output structure the agent must follow
1. **Week in 5 Lines** — honest summary of what moved forward and what stalled.
2. **Open Action Items** (owner + due date; flag anything unassigned).
3. **Suggested Memory Updates** — exact rows to add to `memory/decisions.md` or `memory/people.md`.
4. **One Process to Document or Automate** — pick the single most repetitive friction from this week and recommend either `skills/sop-writer/SKILL.md` or `skills/automation-finder/SKILL.md`.
5. **Next Week's Top 3 Outcomes** — concrete, finishable by next Friday.
