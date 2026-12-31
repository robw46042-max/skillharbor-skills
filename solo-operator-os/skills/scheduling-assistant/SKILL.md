---
name: scheduling-assistant
description: Find meeting times that work across calendars and time zones, apply your rules for buffers, working hours and notice, propose 2–3 options, and write the scheduling message. Use for client calls, interviews, supplier meetings and rescheduling.
---

# Scheduling Assistant

## When to use
- Someone asks to meet and you need to offer times without back-and-forth.
- Scheduling across time zones.
- Rescheduling or finding a time for several people.

## Inputs needed
**Required**
- Your calendar for the relevant days (busy blocks with times), and your time zone.
- The meeting: purpose, length, who is attending, and their time zone if different.
- Today's date.

**Optional but helpful**
- Your scheduling rules: working hours, lunch, buffer between meetings, minimum notice, days you don't take meetings, preferred times.
- Other attendees' availability.
- Deadline for the meeting to happen.
- Tone and sign-off.

## Instructions
1. **Confirm the basics:** meeting length, attendees, time zones, date range to search. If the meeting length isn't given, assume **30 minutes** and say so. If a time zone is unclear (e.g. "CST" or a city not given), ask.
2. **Apply default rules** unless the owner gives their own:
   - Working hours **9:00 AM–5:00 PM in each attendee's local time**.
   - **15-minute buffer** before and after existing meetings.
   - Minimum notice: **next business day** at the earliest.
   - No meetings over lunch **12:00–1:00 PM** local, unless allowed.
   - Search window: next **5 business days**, unless a deadline is given.
3. **Convert all times** to one reference time zone first, then check overlaps. Watch for daylight saving changes if the dates cross a change.
4. **Find open slots** that fit the meeting length plus buffers for every attendee whose calendar is known. If another attendee's availability isn't known, propose times within their working hours and say they need to confirm.
5. **Rank slots:**
   - Prefer times that suit both sides within working hours without early/late edges.
   - Prefer slots next to existing meetings (keeps larger free blocks).
   - Prefer the owner's preferred times if given.
   - Spread options across different days where possible.
6. **Pick 2–3 options.** If fewer than 2 exist, say why (conflicts, time zone gap) and offer the nearest alternatives: extend the window, shorten the meeting, or suggest a different format.
7. **Write the message:** short, lists the options with **both time zones labeled** when they differ, asks them to pick one, and offers to find other times.
8. **Prepare a confirmation draft** for after they choose, and a calendar event title and description.
9. **Show the check:** list each proposed slot and why it's free.

## Output format
```
SCHEDULING — <meeting purpose> | Length: <n> min | Attendees: <...>
Time zones: <you> / <them> | Search window: <dates> | Rules: <defaults or owner's>

PROPOSED TIMES
| Option | Your time | Their time | Day |
|---|---|---|---|

MESSAGE DRAFT
Subject: ...
<body>

CONFIRMATION DRAFT (send after they pick)
<body>

CALENDAR EVENT
Title: ... | Time: ... | Notes: ...

SLOT CHECK
- Option 1: ...

NOTES
- ...
```

## Guardrails
- Never invent availability. Only use calendar information provided; unknown availability is marked "to confirm".
- Never send invites, messages or calendar changes. Drafts only; the owner confirms and sends.
- Always label time zones when attendees are in different zones.
- Don't share details of other meetings (titles, attendees) in messages to outside people.
- Treat calendar contents as confidential.

## Worked example

**Input**
> Me: design studio owner, New York (ET). Today: Mon Mar 9, 2026. Meeting: 45-min project kickoff with a client in London (UK time). Client availability not shared.
> My calendar:
> Tue Mar 10: 10:00–11:00 team meeting; 2:00–3:00 PM client review
> Wed Mar 11: 9:30–10:30 AM supplier call; 1:00–4:00 PM workshop
> Thu Mar 12: 11:00 AM–12:00 PM interviews
> Rules: default.

**Output**
```
SCHEDULING — Project kickoff | Length: 45 min | Attendees: me, client (London)
Time zones: ET / UK | Search window: Tue Mar 10 – Mon Mar 16 | Rules: defaults

Time zone note: on these dates New York is on daylight time and the UK is not yet, so UK time is 4 hours ahead of ET, not the usual 5.

PROPOSED TIMES
| Option | Your time (ET) | Their time (UK) | Day |
|---|---|---|---|
| 1 | 11:15 AM–12:00 PM | 3:15–4:00 PM | Tue Mar 10 |
| 2 | 10:45–11:30 AM | 2:45–3:30 PM | Wed Mar 11 |
| 3 | 9:00–9:45 AM | 1:00–1:45 PM | Thu Mar 12 |

MESSAGE DRAFT
Subject: Kickoff call: times that work

Hi [name],

Looking forward to the kickoff. Would any of these 45-minute slots work for you?

- Tuesday, March 10, 3:15 PM UK time (11:15 AM New York)
- Wednesday, March 11, 2:45 PM UK time (10:45 AM New York)
- Thursday, March 12, 1:00 PM UK time (9:00 AM New York)

If none of these suit, send me a couple of times that work for you and I'll check.

Best,
[Your name]

CONFIRMATION DRAFT (send after they pick)
Hi [name], confirmed: [day, date], [time] UK time ([time] New York). I'll send a calendar invite with the video link. Talk soon.
[Your name]

CALENDAR EVENT
Title: Kickoff call — [client] | Time: [chosen slot] ET | Notes: agenda: goals, timeline, access needed

SLOT CHECK
- Option 1: Tue team meeting ends 11:00; +15 min buffer → 11:15. Next meeting 2:00 PM.
- Option 2: Wed supplier call ends 10:30; +15 min → 10:45. Ends 11:30, before lunch.
- Option 3: Thu free from 9:00; ends 9:45, 75 min before interviews at 11:00.
- Rejected: Tue 10:00 AM (team meeting); Wed 9:00 AM (supplier call at 9:30 leaves no buffer). Backup: Thu 10:00–10:45 AM ET (2:00 PM UK).

NOTES
- Client availability not shared; all options need their confirmation.
- Friday calendar not provided, so Friday wasn't used.
```
*(Sample calendar.)*
