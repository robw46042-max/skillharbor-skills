---
name: automation-finder
description: "Rank a week of tasks by which to hand to AI, automate, delegate or keep yourself. Scores time spent, frequency, how rule-based each task is, and risk, and estimates hours saved per month. Use when you want to save time but don't know where to start."
---

# Automation Finder

**How to use:** Paste this whole file into your AI tool, then send your inputs. For setup on your platform, open `install/README.md` in the main folder of your download.

## When to use
- You feel busy with repetitive work and want to know which tasks AI or automation can take over first.
- Planning what to delegate to an assistant, VA or agent.
- A monthly review of where your time goes.

## Inputs needed
**Required**
- A list of tasks from a typical week: what you did, roughly how long each took, and how often it happens.

**Strongly recommended**
- Which tasks involve judgment, customers, money, or sensitive information.
- Tools you already use (e.g. Gmail, Shopify, QuickBooks, Google Sheets, Zapier).

**Optional**
- Tasks you dislike or that often get delayed.
- Hourly value of your time, to estimate savings in money.
- Team members who could take tasks.

## Instructions
1. **Clean the list.** Merge duplicates (e.g. "reply to emails" listed 5 times → one task, 5 times a week). Convert all time to **hours per month**: daily × 21.7, weekly × 4.33, monthly × 1.
2. **Score each task from 1 to 5 on four factors:**
   - **Time (T):** monthly hours. 1 = under 1 h; 2 = 1–3 h; 3 = 3–6 h; 4 = 6–12 h; 5 = over 12 h.
   - **Rule-based (R):** 5 = clear steps and a standard output every time; 3 = mostly standard with some judgment; 1 = depends on relationships, taste or complex judgment.
   - **AI fit (A):** 5 = drafting, summarizing, sorting, extracting, reformatting text or data; 3 = needs your business context or examples; 1 = physical work, live conversations, or needs access AI doesn't have.
   - **Risk (K):** 1 = low stakes, easy to check; 3 = customer-facing or money involved but reviewable; 5 = legal, safety, hiring decisions, payments, or sensitive personal data.
3. **Calculate priority score** = (T + R + A) × (6 − K). Range 3–75. Higher = better candidate.
4. **Assign a route:**
   - **AI drafts, you approve:** priority ≥ 30 and K ≤ 3. Use a skill or saved prompt.
   - **Automate with tools:** task moves data between apps on a trigger (e.g. new order → spreadsheet row). Suggest a no-code automation; name the trigger and result.
   - **Delegate to a person:** physical, phone-based, or needs presence; or R ≤ 2 but time-consuming.
   - **Keep, but simplify:** K ≥ 4 and judgment-heavy (e.g. firing decisions, signing contracts). AI can prepare information only.
   - **Drop or reduce:** task has no clear purpose or output nobody uses. Ask the owner.
5. **Estimate time saved** for AI-drafted tasks: assume AI handles the first draft and you review, saving **50–70%** of the time. Show a range, labeled as an estimate. For tool automation, assume 80–90%. Don't claim savings for delegated tasks unless the owner gives hours freed.
6. **Rank the top 5** by priority score, with the first step for each (e.g. "save a reply template", "write a skill for weekly report").
7. **Flag privacy:** tasks involving customer personal data, health, payroll or passwords need care about which tool and settings are used.
8. **Total** current monthly hours on the list and estimated hours saved.

## Output format
```
AUTOMATION FINDER — week of <dates> | Tasks reviewed: <n>

TOP 5 TO HAND OFF
| Rank | Task | Hours/month | T | R | A | K | Score | Route | Est. hours saved/month | First step |
|---|---|---|---|---|---|---|---|---|---|---|

ALL TASKS
| Task | Hours/month | Score | Route | Why |
|---|---|---|---|---|

KEEP HUMAN (AI PREPARES ONLY)
- ...

PRIVACY NOTES
- ...

TOTALS
Current: <x> h/month | Estimated savings: <low>–<high> h/month
```

## Guardrails
- Never invent tasks, times or frequencies. If time isn't given, ask or mark "time not given" and don't score T.
- Label savings as estimates based on the stated assumptions.
- AI output for customer, money, hiring or legal tasks stays a draft for human review; never recommend fully automatic sending or payments.
- Don't recommend giving AI tools passwords or unrestricted access to accounts.
- Privacy: task lists can reveal client names and personal details; remove them if not needed.

## Worked example

**Input**
> Owner of a 3-person marketing agency. Typical week:
> - Write weekly client reports: 1.5 h each, 4 clients, weekly
> - Reply to client emails: about 1 h/day
> - Write proposals: 2 h each, about 3/month
> - Send invoices and chase late payments: 2 h/week
> - Book meetings back and forth: 1.5 h/week
> - Final creative review of designs: 3 h/week
> - Payroll approval: 30 min/month
> Tools: Gmail, Google Docs, Sheets, QuickBooks, Calendly.

**Output**
```
AUTOMATION FINDER — Tasks reviewed: 7

TOP 5 TO HAND OFF
| Rank | Task | Hours/month | T | R | A | K | Score | Route | Est. hours saved/month | First step |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Weekly client reports | 26.0 | 5 | 5 | 5 | 2 | 60 | AI drafts, you approve | 13.0–18.2 | Build a report skill with your report format and one past report as an example |
| 2 | Book meetings | 6.5 | 4 | 5 | 3 | 1 | 60 | Automate with tools | 5.2–5.9 | Send your Calendly link instead of proposing times |
| 3 | Reply to client emails | 21.7 | 5 | 3 | 5 | 3 | 39 | AI drafts, you approve | 10.9–15.2 | Save reply templates for the 5 most common questions |
| 4 | Invoices and payment chasing | 8.7 | 4 | 5 | 4 | 3 | 39 | Automate with tools + AI drafts reminders | 7.0–7.8 | Turn on QuickBooks automatic invoice reminders; use AI for firmer follow-ups |
| 5 | Write proposals | 6.0 | 3 | 4 | 4 | 3 | 33 | AI drafts, you approve | 3.0–4.2 | Save your best proposal as a template for AI to adapt |

ALL TASKS
| Task | Hours/month | Score | Route | Why |
|---|---|---|---|---|
| Final creative review | 13.0 | 21 (T5 R1 A1 K3) | Keep, but simplify | Taste and judgment; AI can prepare a checklist |
| Payroll approval | 0.5 | 4 (T1 R2 A1 K5) | Keep human | Payments: approve yourself |

KEEP HUMAN (AI PREPARES ONLY)
- Payroll approval. Final creative review (AI can check specs, not quality of design).

PRIVACY NOTES
- Client reports and client emails contain client business data. Use an AI tool whose terms fit your client agreements, and remove client names where the task allows.
- Payroll approval involves employee pay data. Keep it with the owner.

TOTALS
Current: 82.4 h/month | Estimated savings on top 5: 39.1–51.3 h/month
```
*(Sample data. The business, people and figures in this example are made up for illustration. Scores for client emails: T 5 + R 3 + A 5 = 13, × (6 − 3) = 39. Savings are estimates.)*
