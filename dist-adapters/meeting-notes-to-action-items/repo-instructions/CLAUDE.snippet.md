<!-- Skillharbor skill: meeting-notes-to-action-items. Paste this block into the file named above. -->
## Skill: Meeting Notes to Action Items (`meeting-notes-to-action-items`)

Turn rough meeting notes, transcripts, or voice-note text into a clean summary with decisions, action items (owner and due date), open questions, and a follow-up message draft. Use after any team, client, supplier, or planning meeting.

When a request matches this, read and follow `.claude/skills/meeting-notes-to-action-items/SKILL.md` exactly, including its output format and guardrails. If that file is missing, follow the summary below.

# Meeting Notes to Action Items

**How to use:** Paste this whole file into your AI tool, then send your inputs. For setup on your platform, open `install/README.md` in the main folder of your download.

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

## Guardrails
- Never invent owners, deadlines, decisions, or attendees.
- Keep the meaning of what was said; don't soften or strengthen commitments.
- Mark anything uncertain clearly instead of resolving it silently.
- Treat meeting content as confidential; don't add it to other documents unless asked.
- The follow-up is a draft; the owner reviews and sends it.
