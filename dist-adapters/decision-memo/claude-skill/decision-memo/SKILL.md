---
name: decision-memo
description: "Turn a business decision into a one-page memo: the decision and deadline, realistic options including doing nothing, weighted criteria, tradeoffs, risks, a recommendation, and what would change it. Use for hires, purchases, pricing changes, tools, locations and partnerships."
---

# Decision Memo

**How to use:** Paste this whole file into your AI tool, then send your inputs. For setup on your platform, open `install/README.md` in the main folder of your download.

## When to use
- A decision with real money, time or risk: hire or outsource, buy equipment, change prices, switch software, open or close a location.
- When you're going back and forth and want the options laid out side by side.
- To explain a decision to a partner, investor or team.

## Inputs needed
**Required**
- The decision, in one sentence.
- The options you're considering.

**Strongly recommended**
- What matters: cost, speed, quality, risk, cash, time required from you.
- Known numbers: prices, quotes, expected revenue, hours.
- Deadline for deciding, and whether the decision is easy to reverse.

**Optional**
- Constraints (budget, cash, contracts).
- Weights for criteria.
- Past experience or data.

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

## Output format
```
DECISION MEMO — <decision>
Deadline: <date or "none stated"> | Type: <one-way / two-way door>

OPTIONS
1. ...
2. ...
3. Do nothing / decide later

CRITERIA AND WEIGHTS
| Criterion | Weight |
|---|---|

SCORING
| Option | <C1> | <C2> | <C3> | Weighted total |
|---|---|---|---|---|

COST COMPARISON
| Option | Upfront | Ongoing | Payback |
|---|---|---|---|

RISKS
| Option | Risk | Likelihood | Mitigation |
|---|---|---|---|

RECOMMENDATION
<Option> — <reason>. Holds if: <conditions>.

WHAT WOULD CHANGE THIS
- ...

NEXT STEPS
- ...

MISSING INFORMATION
- ...
```

## Guardrails
- Never invent costs, revenue, probabilities or facts. Use "?" or "not provided".
- Show weights and scores so the owner can change them and see the effect.
- The recommendation is decision support; the owner decides.
- Decisions involving legal, tax, employment or large financial commitments: flag that professional advice may be needed. Not financial or legal advice.
- Keep confidential business details out of anything shared beyond the intended readers.

## Worked example

**Input**
> Decision: how to handle growing online orders. Options: hire a part-time packing assistant, or outsource fulfillment to a 3PL. Deadline: before holiday season, decide by Sep 30.
> Current: owner packs ~25 orders/day, about 3 hours/day.
> Assistant: $17/hour, 15 hours/week, plus payroll costs about 12%. Needs training.
> 3PL quote: $3.20 per order pick-and-pack, $450/month minimum storage and account fee, 6-month contract.
> What matters: cost, my time freed, control over packaging quality, flexibility. Weights: cost 35, time 30, quality 20, flexibility 15.

**Output**
```
DECISION MEMO — Hire a packing assistant or outsource fulfillment to a 3PL
Deadline: Sep 30 | Type: 3PL has a 6-month contract → closer to one-way door; hiring is easier to adjust

OPTIONS
1. Hire part-time packing assistant
2. Outsource to 3PL
3. Do nothing / decide later

CRITERIA AND WEIGHTS
| Criterion | Weight |
|---|---|
| Cost | 35 |
| Time freed | 30 |
| Control over packaging quality | 20 |
| Flexibility | 15 |

SCORING
| Option | Cost (35) | Time freed (30) | Quality control (20) | Flexibility (15) | Weighted total |
|---|---|---|---|---|---|
| Assistant | 4 | 4 | 5 | 4 | 4.20 |
| 3PL | 2 | 5 | 3 | 2 | 3.10 |
| Do nothing | 5 | 1 | 5 | 5 | 3.80 |

COST COMPARISON
| Option | Upfront | Monthly ongoing | Notes |
|---|---|---|---|
| Assistant | Training time: not provided | 15 h × $17 × 4.33 = $1,104.15, + 12% = $1,236.65 | About $1.90 per order at 25 orders/day × 26 days |
| 3PL | Setup fee: not stated | 25 × 26 × $3.20 = $2,080 + $450 = $2,530 | About $3.89 per order |
| Do nothing | $0 | Owner's 3 hours/day continues | Cost of owner's time not provided |

RISKS
| Option | Risk | Likelihood | Mitigation |
|---|---|---|---|
| Assistant | Hard to find or train someone reliable before the holidays | Medium | Start hiring now; write a short packing checklist |
| Assistant | 15 hours/week may not cover a holiday volume spike | Medium | Plan for extra hours or temporary help if volume rises |
| 3PL | Less control over packaging quality | Medium | Agree packing standards and check sample orders |
| 3PL | Locked into a 6-month contract | High | Ask for a shorter term before signing |
| Do nothing | Owner keeps spending about 3 hours/day packing | High | Set a decision date before Sep 30 |

RECOMMENDATION
Hire the part-time assistant — lower monthly cost (about $1,237 vs $2,530), keeps control of packaging, and is easier to change than a 6-month contract. Holds if: you can find and train a reliable person before the holiday season, and volume stays near 25 orders/day.

WHAT WOULD CHANGE THIS
- If volume grows well beyond what 15 hours/week can pack, compare again.
- If a 3PL offers no minimum term or lower per-order fees.
- If hiring takes longer than the time left before the holidays.

NEXT STEPS
- By [date]: post the part-time assistant role and start interviewing.
- Ask the 3PL for its setup fee and whether a shorter contract is possible, as a fallback.
- Decide by Sep 30.

MISSING INFORMATION
- 3PL setup fee, training time for an assistant, value of the owner's time.
```
*(Sample data. The business, people and figures in this example are made up for illustration. Scores are judgments based on the inputs and can be changed.)*
