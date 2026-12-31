---
name: customer-faq-builder
description: "Turn past support emails, chats or tickets into a customer FAQ with clear answers, grouped by topic, plus gaps where your policy is missing. Use when the same questions keep coming in, before launching a help page, or to brief a support agent."
---

# Customer FAQ Builder

**How to use:** Paste this whole file into your AI tool, then send your inputs. For setup on your platform, open `install/README.md` in the main folder of your download.

## When to use
- Your inbox keeps getting the same questions and you want one page that answers them.
- You're setting up a help center, chatbot or support agent and need source answers.
- You want to see which questions your policies don't answer yet.

## Inputs needed
**Required**
- Support history: past customer questions and your replies (emails, chat logs, ticket export). 20+ conversations gives reliable patterns; fewer still works but is labeled as a small sample.

**Optional**
- Current policies (shipping, returns, refunds, warranties, pricing).
- Where the FAQ will live (website, help desk, product page).
- Questions you don't want answered publicly.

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

## Output format
```
SAMPLE: <n> conversations | <date range if known>

FAQ
## <Topic>
**Q: <question as customers ask it>** (asked <n> times)
A: <answer>

...

POLICY GAPS
- [CONFLICT] <question>: <version A> vs <version B>
- [NEEDS POLICY] <question>: <decision needed>

RECURRING ISSUES AN FAQ WON'T FIX
- <issue> (<n> times)
```

## Guardrails
- Never invent policies, timeframes, prices or promises. Unknown answers stay marked.
- Privacy: strip personal data before analysis and keep it out of the FAQ. Don't quote a customer's message word for word if it identifies them.
- Drafts only; the owner approves every answer before it's published or loaded into a support agent.
- Don't give medical, legal or financial advice in answers; point to the owner's policy or a professional.

## Worked example

**Input**
> Business: North & Pine, online candle store.
> 34 support emails from November. Policy: returns within 30 days, unused; standard shipping 3–7 business days.
> Excerpts: "Where is my order?" (6), "tracking stuck" (3), "Can I return a candle I burned once?" (2), "Do you ship to Canada?" (3 — one reply said yes, one said US only), "The lid on my jar cracked in shipping" (4), "Are your candles soy?" (2).

**Output**
```
SAMPLE: 34 conversations | November

FAQ
## Orders & shipping
**Q: Where is my order?** (asked 9 times)
A: Standard shipping takes 3–7 business days. [Add where customers find tracking, if you send a tracking link.]

**Q: My candle arrived damaged. What should I do?** (asked 4 times)
A: [NEEDS POLICY]

## Returns
**Q: Can I return a candle I've already burned?** (asked 2 times)
A: No. Returns are accepted within 30 days, as long as the candle is unused.

## Products
**Q: Are your candles made with soy wax?** (asked 2 times)
A: [NEEDS POLICY]

## International
**Q: Do you ship to Canada?** (asked 3 times)
A: [CONFLICT]

POLICY GAPS
- [CONFLICT] Shipping to Canada: one reply said yes, one said US only.
- [NEEDS POLICY] Damaged on arrival: replacement, refund, or either? What proof is needed?
- [NEEDS POLICY] Wax type.

RECURRING ISSUES AN FAQ WON'T FIX
- Tracking not updating (3 times) — check the carrier.
```

*(Sample data. The business, people and figures in this example are made up for illustration.)*
