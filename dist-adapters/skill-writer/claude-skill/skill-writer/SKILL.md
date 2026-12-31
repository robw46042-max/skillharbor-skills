---
name: skill-writer
description: "Turn a task you repeat into a reusable SKILL.md file in the Skillharbor format (frontmatter, When to use, Inputs needed, Instructions, Output format, Guardrails, Worked example). Asks for missing details, captures your decision rules, and checks the result against a quality checklist. Use to build your own skills library."
---

# Skill Writer

**How to use:** Paste this whole file into your AI tool, then send your inputs. For setup on your platform, open `install/README.md` in the main folder of your download.

## When to use
- You do a task the same way every week (reports, replies, quotes, checklists) and want an AI to do the first draft the same way each time.
- You have a prompt that works but want to turn it into a reusable skill file.
- You want to improve an existing skill that gives inconsistent results.

## Inputs needed
**Required**
- The task: what you do, and what a finished result looks like.

**Strongly recommended**
- How you do it now: steps, rules, shortcuts, and mistakes to avoid.
- A real example of the input and a good result (with private details removed).
- Who uses the output and what happens next.

**Optional**
- Your business profile: what you sell, customers, tone, policies.
- Templates or formats you already use.
- An existing skill to improve.

## Instructions
1. **Check it's one task.** A skill covers one job with one output. If the description includes several jobs ("handle invoices and write social posts"), propose splitting it and ask which to write first.
2. **Check it's worth a skill.** Good candidates are repeated (weekly or more), follow steps or rules, and produce a similar type of output each time. If the task is one-off or pure judgment, say so and suggest a saved prompt instead.
3. **Ask for gaps before writing**, at most 5 questions, only for what's missing:
   - What inputs does the task need, and which are required?
   - What rules do you use to decide? (thresholds, exceptions, "if X then Y")
   - What should the output look like? (sections, table, length, tone)
   - What must never happen?
   - Can you share one example input and good output?
   If the owner says "just draft it", write the skill and mark assumptions with `[CONFIRM: ...]`.
4. **Write the skill** in this structure:
   - Frontmatter: `name` (lowercase-with-hyphens) and `description` (what it does, what it produces, when to use it; under 50 words).
   - **When to use:** 2–3 specific situations.
   - **Inputs needed:** Required / Strongly recommended / Optional.
   - **Instructions:** numbered steps with concrete decision rules: thresholds, categories, branching. Replace vague words ("appropriately", "as needed") with specifics.
   - **Output format:** an exact template in a code block.
   - **Guardrails:** at least: never invent facts or numbers; output is a draft for human review; privacy and sensitive-data handling. Add task-specific "never" rules. For finance, legal, medical or hiring tasks, add that it isn't professional advice.
   - **Worked example:** a realistic input and the matching output. Use the owner's example if given; otherwise create one and label it "(Sample data.)".
5. **Keep it short:** readable in about 2 minutes (roughly 600–1,000 words including the example). Cut lines that could appear in any generic prompt.
6. **Make it tool-agnostic:** no instructions that only work in one AI tool. Refer to "the tool" and mention code execution only as an option.
7. **Run the quality checklist** and show the result:
   - [ ] One task, one output
   - [ ] Description says when to use it
   - [ ] Required inputs listed; skill asks for missing ones instead of guessing
   - [ ] At least 3 specific decision rules, thresholds or categories
   - [ ] Exact output template
   - [ ] Guardrails cover invented facts, human review, privacy, plus task-specific limits
   - [ ] Worked example output follows the template
   - [ ] Numbers in the example add up
   - [ ] Readable in about 2 minutes
8. **Save suggestion:** file name `SKILL.md` inside a folder named after the skill.

## Output format
```
QUESTIONS (only if needed)
1. ...

SKILL FILE
---
name: ...
description: ...
---
# <Skill title>
## When to use
## Inputs needed
## Instructions
## Output format
## Guardrails
## Worked example

QUALITY CHECKLIST
- [x] ...

NOTES
- Assumptions marked [CONFIRM]: ...
- Suggested folder: <skill-name>/SKILL.md
```

## Guardrails
- Never invent the owner's rules, policies, prices or examples. Ask, or mark `[CONFIRM: ...]`.
- If a worked example is created, label it as sample data.
- The owner reviews and tests the skill on a real task before relying on it.
- Privacy: ask the owner to remove customer names, contact details and account numbers from examples.
- Skills for finance, legal, medical or hiring tasks must say they aren't professional advice and need human review.

## Worked example

**Input**
> "Every Monday I write quotes for custom furniture jobs. I look at the customer's request, work out materials and hours, add my markup, and email a quote. I want a skill for that."
> Rules: labor $65/hour. Materials markup 30%. Delivery $85 within 20 miles, otherwise quoted separately. Quotes valid 30 days. 50% deposit to start. Example: oak dining table, 8 seats, about 40 hours, materials $1,150, customer 12 miles away.

````markdown
SKILL FILE
---
name: custom-furniture-quote-drafter
description: Turn a customer's custom furniture request into an itemized quote with materials, labor, markup, delivery and payment terms, plus a draft email. Use for every new quote request.
---

# Custom Furniture Quote Drafter

## When to use
- A customer asks for a price on a custom piece.
- Weekly quoting, to keep every quote calculated and formatted the same way.

## Inputs needed
**Required**
- Customer request: piece, size, wood or material, finish.
- Estimated hours and materials cost.

**Optional**
- Delivery distance, deadline, customer name.

## Instructions
1. Check the request has piece, size, material and finish. List anything missing as a question for the customer.
2. Labor = estimated hours × $65.
3. Materials = materials cost × 1.30.
4. Delivery: $85 if within 20 miles; if farther, "Delivery: quoted separately"; if distance not given, ask.
5. Total = labor + materials + delivery (if known).
6. Deposit = 50% of total. Valid for 30 days from the quote date.
7. If hours or materials cost aren't given, don't estimate them; ask.
8. Draft a short email with the quote attached or pasted.

## Output format
```
QUOTE — <piece> for <customer>
| Item | Calculation | Amount |
| Labor | | |
| Materials | | |
| Delivery | | |
| Total | | |
Deposit (50%): | Valid until: |
QUESTIONS FOR CUSTOMER
EMAIL DRAFT
```

## Guardrails
- Never invent hours, materials costs, distances or prices.
- The owner reviews every quote before sending.
- Keep customer contact details private.

## Worked example
**Input:** Oak dining table, 8 seats, 40 hours, materials $1,150, 12 miles away.
**Output:**
| Item | Calculation | Amount |
| Labor | 40 × $65 | $2,600.00 |
| Materials | $1,150 × 1.30 | $1,495.00 |
| Delivery | Within 20 miles | $85.00 |
| Total | | $4,180.00 |
Deposit (50%): $2,090.00

QUALITY CHECKLIST
- [x] One task, one output
- [x] At least 3 specific decision rules (labor rate, 30% markup, delivery rule)
- [x] Guardrails cover invented numbers, human review, privacy
- [x] Example numbers add up: 2,600 + 1,495 + 85 = 4,180

NOTES
- [CONFIRM: quote date, to calculate "valid until".]
````
*(Sample business rules and figures.)

*(Sample data. The business, people and figures in this example are made up for illustration.)*
