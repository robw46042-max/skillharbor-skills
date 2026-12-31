---
name: sop-writer
description: Turn a rough description, voice-note transcript, checklist, or screen-recording notes of how a task is done into a clear standard operating procedure (SOP) with purpose, roles, steps, quality checks, and common mistakes. Use when documenting a repeatable business process for staff, contractors, or an AI agent.
---

# SOP Writer

## When to use
- You do a task a certain way and want it written down so someone else (or an AI agent) can do it the same way.
- Your notes or a transcript explain a process, but it's messy.
- An existing SOP is outdated or unclear and needs rewriting.

## Inputs needed
**Required**
- A description of the process: notes, transcript, bullet list, or step-by-step explanation.

**Optional but helpful**
- Process name and why it matters.
- Who performs it and who approves it.
- Tools, logins (names only, never passwords), templates, or files used.
- How often it's done and what triggers it.
- What "done well" looks like, and common mistakes.
- Intended reader: new hire, contractor, or AI agent.

## Instructions
1. **Identify the process**: name, purpose, trigger (when it starts), and end point (what "done" means).
2. **List the steps in order** as described. Split combined steps into single actions. Start each step with a verb.
3. **Capture details** for each step where given: tool or screen used, inputs, expected result, and any decision points ("if X, do Y").
4. **Find gaps.** If a step seems missing or unclear (e.g. "then process it"), don't fill it in with guesses. Add a clearly marked question: `[QUESTION: ...]`.
5. **Add roles**: who does each step and who checks or approves, if stated.
6. **Add quality checks**: how to verify the task was done correctly, based on the inputs.
7. **Add common mistakes and troubleshooting** only if mentioned or directly implied; label implied ones as suggestions.
8. **Adjust for the reader:**
   - New hire: plain language, explain tool names, include screenshot placeholders.
   - AI agent: precise inputs, exact output format, and rules for when to stop and ask a human.
9. **Add a version line**: version number, date, and owner.
10. **End with a short list of open questions** for the owner to answer.

## Output format
```
# SOP: <Process name>
Version: <n> | Date: <date> | Owner: <name or "not stated">

## Purpose
## Who does this
## When to do it (trigger and frequency)
## Tools and materials
## Before you start (prerequisites)

## Steps
1. <step>
   - Tool: ...
   - Decision: If ..., then ...
2. ...

## Quality checks
- [ ] ...

## Common mistakes
- ...

## Troubleshooting
| Problem | What to do |
|---|---|

## Done when
<end point>

## Open questions
- [QUESTION: ...]
```

## Guardrails
- Document only what the inputs describe. Mark gaps with questions instead of inventing steps.
- Never include passwords, API keys, or other secrets in an SOP; refer to where they are stored instead.
- For processes involving safety, legal, financial, or compliance requirements, flag that a qualified person should review the SOP.
- Keep steps short and specific; avoid vague words like "properly" or "as needed" unless explained.

## Worked example

**Input**
> "When an online order comes in, I print the packing slip from Shopify. I check the items against the slip, then pack them with tissue paper. If it's a gift order there's a gift note, I print that too and put it on top. Then I seal the box, print the label, and stick it on. Orders go in the pickup bin by 3pm. New staff sometimes forget the gift note." Reader: new hire.

**Output (excerpt)**
```
# SOP: Packing Online Orders
Version: 1 | Date: not stated | Owner: not stated

## Purpose
Pack online orders correctly so they are ready for pickup by 3pm.

## Who does this
Fulfillment staff (new hires included).

## When to do it (trigger and frequency)
When an online order comes in. Orders must be in the pickup bin by 3pm.

## Tools and materials
- Shopify (packing slips and shipping labels)
- Printer
- Boxes, tissue paper

## Steps
1. Print the packing slip from Shopify.
2. Check each item against the packing slip.
3. Pack the items with tissue paper.
4. If the order is a gift order with a gift note, print the gift note and place it on top of the items.
5. Seal the box.
6. Print the shipping label and attach it to the box.
7. Place the order in the pickup bin by 3pm.

## Quality checks
- [ ] Items match the packing slip
- [ ] Gift note included for gift orders
- [ ] Label attached and order in the pickup bin by 3pm

## Common mistakes
- Forgetting the gift note on gift orders.

## Done when
The sealed, labeled order is in the pickup bin.

## Open questions
- [QUESTION: What should staff do if an item is missing or doesn't match the packing slip?]
- [QUESTION: Where are packing materials stored?]
```
