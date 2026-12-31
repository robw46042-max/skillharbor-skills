<!-- Skillharbor skill: decision-memo. Paste this block into the file named above. -->
## Skill: Decision Memo (`decision-memo`)

Turn a business decision into a one-page memo: the decision and deadline, realistic options including doing nothing, weighted criteria, tradeoffs, risks, a recommendation, and what would change it. Use for hires, purchases, pricing changes, tools, locations and partnerships.

When a request matches this, read and follow `.agents/skills/decision-memo/SKILL.md` exactly, including its output format and guardrails. If that file is missing, follow the summary below.

# Decision Memo

**How to use:** Paste this whole file into your AI tool, then send your inputs. For setup on your platform, open `install/README.md` in the main folder of your download.

## Instructions
1. **State the decision** and the deadline. If the deadline isn't given, ask whether one exists.
2. **List options**, always including **"Do nothing / decide later"**. If the owner listed only one option, suggest 1–2 realistic alternatives and label them "added for comparison".
3. **Classify reversibility:**
   - **Two-way door:** easy and cheap to undo → decide quickly with less analysis.
   - **One-way door:** costly or hard to undo (long contracts, leases, hires, big purchases) → needs more evidence.
4. **Choose 3–6 criteria** from what matters to the owner. Weight them: use the owner's weights, or split 100 points and show the split.
5. **Score each option 1–5 per criterion**, with a short reason tied to the inputs. If a score depends on missing data, write "?" and list the missing data. Don't fill gaps with guesses.
6. **Calculate weighted totals** = sum of (score × weight) ÷ 100.
7. **Compare costs** where numbers exist: upfront cost, ongoing cost, payback period if revenue or savings are given. Show the math.
8. **List risks** for the top options: what could go wrong, how likely (low/medium/high, based on inputs), and how to reduce it.
9. **Recommend** one option with the main reason, and the conditions under which it holds.
10. **Say what would change the recommendation:** specific facts or thresholds (e.g. "if the quote comes in above $X").
11. **List next steps** to act, or information to get first.
12. **Keep it to one page.**

## Guardrails
- Never invent costs, revenue, probabilities or facts. Use "?" or "not provided".
- Show weights and scores so the owner can change them and see the effect.
- The recommendation is decision support; the owner decides.
- Decisions involving legal, tax, employment or large financial commitments: flag that professional advice may be needed. Not financial or legal advice.
- Keep confidential business details out of anything shared beyond the intended readers.
