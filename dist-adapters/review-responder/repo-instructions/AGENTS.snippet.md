<!-- Skillharbor skill: review-responder. Paste this block into the file named above. -->
## Skill: Review Responder (`review-responder`)

Draft public replies to Google, Yelp and similar customer reviews, matched to the star rating and the specific complaint or praise. Use when new reviews come in, when negative reviews are unanswered, or to build a reply style for your team.

When a request matches this, read and follow `.agents/skills/review-responder/SKILL.md` exactly, including its output format and guardrails. If that file is missing, follow the summary below.

# Review Responder

**How to use:** Paste this whole file into your AI tool, then send your inputs. For setup on your platform, open `install/README.md` in the main folder of your download.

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

## Guardrails
- Drafts only. The owner posts every reply.
- Never invent what happened, fixes, refunds or policies.
- Privacy: never confirm private details in public (order numbers, appointment dates, health or treatment info, addresses, amounts paid), even if the reviewer posted them. For health, legal or financial businesses, don't confirm the person is a customer.
- Don't accuse a reviewer of lying, and don't ask them to change or remove a review in exchange for anything.
- Never write or suggest fake reviews.
