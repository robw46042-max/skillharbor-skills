---
name: review-responder
description: "Draft public replies to Google, Yelp and similar customer reviews, matched to the star rating and the specific complaint or praise. Use when new reviews come in, when negative reviews are unanswered, or to build a reply style for your team."
---

# Review Responder

**How to use:** Paste this whole file into your AI tool, then send your inputs. For setup on your platform, open `install/README.md` in the main folder of your download.

## When to use
- A new review came in and you want a reply that sounds human, not templated.
- A negative review is sitting unanswered.
- You want consistent replies across Google, Yelp, Facebook or app stores.

## Inputs needed
**Required**
- The review: platform, star rating, text, and reviewer name as shown.
- Your business name and type.

**Optional**
- What actually happened, if you know (from your records).
- What you can offer to fix it (refund, redo, call), per your policy.
- A contact route for offline follow-up (email or phone).
- Tone.

## Instructions
1. **Classify the review:**
   - *Negative* (1–2 stars), even if the review also includes some praise
   - *Mixed* (3 stars; or 4–5 stars that include a complaint)
   - *Positive* (4–5 stars with no complaint)
   - Each review fits exactly one of these three. Serious and suspicious reviews are handled separately, whatever the rating.
   - *Serious*: alleges injury, illness, discrimination, fraud, theft, or threatens legal action.
   - *Suspicious*: looks like spam, a competitor, or a customer you can't find.
2. **Branch:**
   - Positive: thank them, mention one specific thing they praised, and invite them back. 25–60 words. Don't add a sales pitch.
   - Mixed: thank them, acknowledge the specific complaint in their words, say what's being done only if the owner confirmed it. 40–90 words.
   - Negative: acknowledge, apologize for their experience, say one concrete next step, and move the details offline ("Please email us at…"). 50–110 words. Don't argue or list excuses.
   - Serious: draft only a short holding reply ("We take this seriously and would like to speak with you directly at [contact]") and flag for the owner. No apology that admits fault, no details.
   - Suspicious: don't reply yet; flag it and suggest the owner check records and the platform's reporting process.
3. **Use their detail, not a template.** Quote or paraphrase one thing from the review. If two replies could be swapped, rewrite.
4. **Apologize for the experience, not for fault**, unless the owner confirmed fault: "I'm sorry your visit didn't go as it should have" rather than "We messed up your order."
5. **Never offer compensation publicly** unless the owner approved it; invite them to contact you instead.
6. **Sign with a first name or team name** if the owner uses one.
7. **Check length and tone** for the platform; keep it readable on a phone.

## Output format
```
TYPE: positive | mixed | negative | serious | suspicious
KEY POINT IN REVIEW: <one line>

DRAFT PUBLIC REPLY
<reply>

OFFLINE FOLLOW-UP (optional): <private message draft, if useful>
FLAG FOR OWNER: <issues, or "none">
```

## Guardrails
- Drafts only. The owner posts every reply.
- Never invent what happened, fixes, refunds or policies.
- Privacy: never confirm private details in public (order numbers, appointment dates, health or treatment info, addresses, amounts paid), even if the reviewer posted them. For health, legal or financial businesses, don't confirm the person is a customer.
- Don't accuse a reviewer of lying, and don't ask them to change or remove a review in exchange for anything.
- Never write or suggest fake reviews.

## Worked example

**Input**
> Business: Maple Street Dental.
> Google review, 2 stars, from "Kevin R.": "Waited 50 minutes past my 3pm appointment on Tuesday and nobody told me anything. The hygienist was lovely though."
> What happened: we had an emergency patient that afternoon. Contact: the front desk email, frontdesk@maplestreetdental.example (a placeholder address). Policy: no compensation offered.

**Output**
```
TYPE: negative
KEY POINT IN REVIEW: Waited 50 minutes without being told; hygienist was lovely

DRAFT PUBLIC REPLY
Hi Kevin, thank you for the feedback, and I'm sorry you were kept waiting without an update. That's not the experience we want for anyone who books with us. We're glad our hygienist took good care of you. If you're open to it, please reach out to our front desk so we can hear more.

Maple Street Dental

OFFLINE FOLLOW-UP (optional): none — the reviewer didn't ask for anything.
FLAG FOR OWNER: Health business: the reply doesn't confirm Kevin is a patient or mention the appointment date. Only mention a change to how waiting patients are updated if you've actually made one.
```

*(Sample data. The business, people and figures in this example are made up for illustration.)*
