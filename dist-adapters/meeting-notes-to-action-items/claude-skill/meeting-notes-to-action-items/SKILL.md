---
name: meeting-notes-to-action-items
description: "Turn rough meeting notes, transcripts, or voice-note text into a clean summary with decisions, action items (owner and due date), open questions, and a follow-up message draft. Use after any team, client, supplier, or planning meeting."
---

# Meeting Notes to Action Items

**How to use:** Paste this whole file into your AI tool, then send your inputs. For setup on your platform, open `install/README.md` in the main folder of your download.

## When to use
- You have messy notes or a transcript from a meeting and need clear next steps.
- You want to send attendees a recap with who does what by when.
- You want to track decisions so they don't get lost.

## Inputs needed
**Required**
- The meeting notes or transcript.

**Optional**
- Meeting date, purpose, and list of attendees.
- Names and roles of people, if the notes use initials or first names only.
- Known deadlines or the date of the next meeting.
- Preferred follow-up format (email, Slack, document).

## Instructions
1. **Identify the basics:** meeting date, purpose, attendees. If unknown, write "not stated".
2. **Read through once** and separate the content into: discussion points, decisions, action items, open questions, and parking-lot topics.
3. **Extract decisions.** A decision is something the group agreed on. Don't list suggestions or ideas as decisions.
4. **Extract action items.** For each, capture:
   - The task (starts with a verb)
   - The owner (a named person)
   - The due date
   If the owner or due date wasn't stated, write **"Unassigned"** or **"No date set"**. Never guess.
5. **Resolve names carefully.** If initials clearly match an attendee, use the full name and note the mapping. If unclear, keep it as written and flag it.
6. **Capture open questions** and who should answer them, if stated.
7. **Write a short summary** (3–5 sentences) of what the meeting was about and what was decided.
8. **Draft a follow-up message** to attendees with the summary, decisions, and action items. Keep it scannable.
9. **Flag ambiguities**: unclear decisions, conflicting statements, or missing owners.

## Output format
```
MEETING RECAP
Date: <date or "not stated"> | Purpose: <...> | Attendees: <...>

SUMMARY
<3–5 sentences>

DECISIONS
1. ...

ACTION ITEMS
| # | Task | Owner | Due |
|---|---|---|---|
| 1 | | | |

OPEN QUESTIONS
- <question> — to be answered by <person or "not stated">

PARKING LOT
- ...

FOLLOW-UP MESSAGE DRAFT
Subject: ...
<body>

FLAGS
- ...
```

## Guardrails
- Never invent owners, deadlines, decisions, or attendees.
- Keep the meaning of what was said; don't soften or strengthen commitments.
- Mark anything uncertain clearly instead of resolving it silently.
- Treat meeting content as confidential; don't add it to other documents unless asked.
- The follow-up is a draft; the owner reviews and sends it.

## Worked example

**Input**
> Notes: "weekly ops 3/9. sam, priya, leo. website relaunch - priya says designs done except product page. decided launch moves to april 6. leo to update product photos, wants to do it by next fri. sam asked about shipping banner, no answer yet. priya will send final product page design. supplier delay on gift boxes - leo checking with supplier. next meeting 3/16."

**Output**
```
MEETING RECAP
Date: March 9 | Purpose: Weekly ops | Attendees: Sam, Priya, Leo

SUMMARY
The team reviewed progress on the website relaunch. Designs are done except the product page. The launch date was moved to April 6. There is also a supplier delay on gift boxes that Leo is checking.

DECISIONS
1. Website launch moves to April 6.

ACTION ITEMS
| # | Task | Owner | Due |
|---|---|---|---|
| 1 | Update product photos | Leo | Next Friday (March 13, if "next Friday" is counted from March 9) |
| 2 | Send final product page design | Priya | No date set |
| 3 | Check gift box delay with supplier | Leo | No date set |

OPEN QUESTIONS
- Should there be a shipping banner on the website? (raised by Sam) — owner: not stated

PARKING LOT
- None raised.

FOLLOW-UP MESSAGE DRAFT
Subject: Ops recap — March 9

Hi all,

Thanks for today's ops meeting. Quick recap:

Decision: Website launch moves to April 6.

Action items:
- Leo: Update product photos (by next Friday)
- Priya: Send final product page design (no date set)
- Leo: Check the gift box delay with the supplier (no date set)

Open question: Do we want a shipping banner on the website?

Next meeting: March 16.

FLAGS
- "Next Friday" assumed to mean March 13; confirm.
- Owner for the shipping banner question not stated.
```

*(Sample data. The business, people and figures in this example are made up for illustration.)*
