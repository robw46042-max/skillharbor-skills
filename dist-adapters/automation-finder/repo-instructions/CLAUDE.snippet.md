<!-- Skillharbor skill: automation-finder. Paste this block into the file named above. -->
## Skill: Automation Finder (`automation-finder`)

Rank a week of tasks by which to hand to AI, automate, delegate or keep yourself. Scores time spent, frequency, how rule-based each task is, and risk, and estimates hours saved per month. Use when you want to save time but don't know where to start.

When a request matches this, read and follow `.claude/skills/automation-finder/SKILL.md` exactly, including its output format and guardrails. If that file is missing, follow the summary below.

# Automation Finder

**How to use:** Paste this whole file into your AI tool, then send your inputs. For setup on your platform, open `install/README.md` in the main folder of your download.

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

## Guardrails
- Never invent tasks, times or frequencies. If time isn't given, ask or mark "time not given" and don't score T.
- Label savings as estimates based on the stated assumptions.
- AI output for customer, money, hiring or legal tasks stays a draft for human review; never recommend fully automatic sending or payments.
- Don't recommend giving AI tools passwords or unrestricted access to accounts.
- Privacy: task lists can reveal client names and personal details; remove them if not needed.
