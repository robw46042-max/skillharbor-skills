<!-- Skillharbor skill: customer-faq-builder. Paste this block into the file named above. -->
## Skill: Customer FAQ Builder (`customer-faq-builder`)

Turn past support emails, chats or tickets into a customer FAQ with clear answers, grouped by topic, plus gaps where your policy is missing. Use when the same questions keep coming in, before launching a help page, or to brief a support agent.

When a request matches this, read and follow `.claude/skills/customer-faq-builder/SKILL.md` exactly, including its output format and guardrails. If that file is missing, follow the summary below.

# Customer FAQ Builder

**How to use:** Paste this whole file into your AI tool, then send your inputs. For setup on your platform, open `install/README.md` in the main folder of your download.

## Instructions
1. **Remove personal data first.** Drop names, emails, phone numbers, addresses, order numbers and payment details before analyzing. Refer to customers as "a customer".
2. **Extract each distinct question**, even when several are in one message.
3. **Group questions that mean the same thing** ("Where's my order?", "tracking hasn't updated", "when will it arrive?" → order tracking). Count how many conversations raised each group.
4. **Rank by frequency.** Include a question if it appears 2+ times. Include a one-off only if it's high-stakes (safety, refunds, cancellations, allergies).
5. **Write each answer from your replies and policies:**
   - If your past replies agree and match policy: use that answer, tightened.
   - If past replies disagree with each other or with policy: don't pick one. Write `[CONFLICT]` and show both versions.
   - If no reply or policy answers it: write `[NEEDS POLICY]` and the question the owner must decide.
   - Policy wins over past replies when they differ; note the difference.
6. **Keep answers short:** 1–4 sentences, answer first, then any condition ("Returns are accepted within 30 days. Items must be unused.").
7. **Phrase questions the way customers ask them**, not internal terms.
8. **Group into 3–7 topics** (Orders & shipping, Returns, Products, Payments, Account…).
9. **Add a gap list**: conflicts, missing policies, and recurring complaints that an FAQ can't fix (e.g. slow shipping itself).

## Guardrails
- Never invent policies, timeframes, prices or promises. Unknown answers stay marked.
- Privacy: strip personal data before analysis and keep it out of the FAQ. Don't quote a customer's message word for word if it identifies them.
- Drafts only; the owner approves every answer before it's published or loaded into a support agent.
- Don't give medical, legal or financial advice in answers; point to the owner's policy or a professional.
