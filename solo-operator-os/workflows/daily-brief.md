# Workflow: 10-Minute Daily Brief

Run this at the start of your workday to turn a messy inbox, calendar, and to-do list into one calm action plan.

## What to paste into the chat
1. Today's date and your available focus blocks (or a copy-paste of today's calendar).
2. Any unread emails that might matter (strip sensitive payment/ID info first).
3. Your rough list of open tasks or lingering thoughts.

## Prompt to run
```
Run the Daily Brief workflow (workflows/daily-brief.md) using business-profile.md, guardrails.md, and memory/preferences.md.

Today: [Day, Date]
Calendar:
[Paste today's schedule]

Unread emails:
[Paste 5–15 email snippets]

Open tasks / notes:
[Paste rough list]
```

## Output structure the agent must follow
1. **Top 3 Priorities Today** — the 3 outcomes that actually move the needle, matched to open time blocks.
2. **Inbox Triage** (uses `skills/inbox-triage-and-reply-drafts/SKILL.md`) — Urgent / Today / This Week / Ignore or Suspicious, with short draft replies for Urgent and Today items.
3. **Prep Needed Before Meetings** — 1–3 bullet points for any call on today's calendar.
4. **Parking Lot** — tasks to defer until tomorrow or Friday's weekly review.
5. **Approval Checkpoints** — list of any drafts waiting for your review before sending.
