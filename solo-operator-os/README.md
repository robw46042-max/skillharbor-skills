# Solo Operator OS

A ready-to-clone operating system for solo founders and small-business owners who wear every hat. Load it into your AI tool in 15 minutes so your assistant knows your business, follows clear guardrails, and runs your daily inbox, meetings, SOPs, and decisions without sounding generic.

## What's inside

| Path | What it does |
|---|---|
| `AGENTS.md` | Master operating manual — tells your AI how to work, which files to read, and which skill to pick |
| `CLAUDE.md` | Claude Code & Claude Projects entry point pointing to `AGENTS.md` |
| `guardrails.md` | Clear three-tier rules: **Do freely**, **Ask first**, and **Never** (plus prompt-injection protection) |
| `business-profile.md` | Blank template for your business basics, voice, hours, and policies |
| `memory/` | Three plain-text logs: `decisions.md`, `preferences.md`, and `people.md` |
| `workflows/` | Step-by-step prompts for `daily-brief.md` (10 min) and `weekly-review.md` (30 min) |
| `skills/` | 6 Skillharbor `SKILL.md` files ready to use: **SH-06** Meeting Notes, **SH-08** SOP Writer, **SH-34** Inbox Triage, **SH-35** Scheduling Assistant, **SH-36** Decision Memo, **SH-38** Automation Finder |
| `examples/harbor-and-pine/` | Complete worked example for a fictional candle shop (filled profile, memory files, and real sample outputs) |

---

## 15-minute setup

### Step 1: Fill in your files (7 minutes)
1. Open `business-profile.md` and replace every `[bracketed]` field with your real details. (Look at `examples/harbor-and-pine/business-profile.md` if you want a reference.)
2. Open `memory/preferences.md` and add 3–5 writing/scheduling rules you care about.
3. Open `guardrails.md` and adjust any rule to match your comfort level.

### Step 2: Load into your AI tool (8 minutes)
Pick the tool you already use. *(Platform menus verified December 30, 2026.)*

#### Option A — Claude (Projects or Claude Code)
- **Claude Projects (web/desktop):**
  1. Create a new Project named **"Solo Operator OS"**.
  2. Paste `AGENTS.md` and `guardrails.md` into **Project instructions**.
  3. Upload `business-profile.md`, the 3 files in `memory/`, and the `SKILL.md` files from `skills/` into **Project knowledge**. *(Or upload skills via **Plugins > Add > Upload plugin** if code execution is turned on.)*
- **Claude Code (local folder):**
  1. Open this folder in your terminal and copy `skills/*` into `.claude/skills/` (or `~/.claude/skills/` to use across all folders).
  2. Run `claude`. It automatically reads `CLAUDE.md` and `AGENTS.md`.

#### Option B — ChatGPT Projects
*(Note: Custom GPTs were retired on December 11, 2026 for most accounts; use ChatGPT Projects instead.)*
1. Create a new **Project** named **"Solo Operator OS"**.
2. Open **••• > Project settings > Instructions** and paste a short summary of `AGENTS.md` + your core `business-profile.md` rules.
3. Upload `guardrails.md`, `business-profile.md`, `memory/*.md`, and the 6 `SKILL.md` files to **Project files**.
4. Start all daily chats inside that Project. *(On Business/Enterprise/Edu plans, you can also install skills under **Plugins > Skills > Add**.)*

#### Option C — Grok (Skills or Projects)
1. Create a **Project** at grok.com (from **+ > Projects**).
2. Paste `AGENTS.md` and your short business profile into the Project's **Instructions**.
3. Upload `guardrails.md`, `memory/*.md`, and the `SKILL.md` files to **Project files** — or add individual skills under **Settings > Skills**.

#### Option D — Grok Build (formerly Cursor, renamed Nov 30, 2026)
1. Open the `solo-operator-os/` folder in **Grok Build**.
2. Copy `skills/*` into `.cursor/skills/` or `.agents/skills/` inside this folder.
3. Grok Build reads `AGENTS.md` automatically. In Agent chat, type `/inbox-triage-and-reply-drafts` or ask in plain English ("Run my daily brief").

---

## First 3 tasks to run

Test your setup right away with these three prompts. Compare what you get against `examples/harbor-and-pine/sample-outputs.md`.

### Task 1: Triage 5 real emails (SH-34)
```
Use skills/inbox-triage-and-reply-drafts/SKILL.md and my business-profile.md to triage these emails. Sort by urgency, flag anything suspicious, and draft short replies for Urgent and Today items only. Do not send anything.

[Paste 5 recent emails — remove card numbers or passwords first]
```
**Expected output:** A priority table (Urgent / Today / This Week / Ignore or Suspicious), short on-voice draft replies for Urgent and Today items, and bracketed `[NEED: ...]` flags where a date or fact is missing.

### Task 2: Turn messy meeting notes into action items (SH-06)
```
Use skills/meeting-notes-to-action-items/SKILL.md on these notes. Separate real decisions from ideas, list action items with owner and due date (never guess), and draft a short recap message.

[Paste rough notes or a transcript from your last call]
```
**Expected output:** Clear Decisions list, an Owner + Due Date action table (with "Unassigned" or "No date set" where missing), Open Questions, and a copy-paste follow-up recap.

### Task 3: Document one task you keep repeating (SH-08)
```
Use skills/sop-writer/SKILL.md to turn these rough notes into a clear step-by-step SOP someone else could follow. Mark any missing details as questions for me at the end.

Task: [Name of task, e.g., Packing wholesale orders]
Rough steps: [Paste 5–10 messy bullets]
```
**Expected output:** A numbered, plain-English SOP with owner, estimated time, stop-and-check steps, and a short list of gaps for you to answer before finalizing.

---

## License & honest limits
For use in your own business and by your team. Every skill and workflow is draft-only — review every output before you send, schedule, or act on it.
