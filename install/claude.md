# Install a Skillharbor skill in Claude

Checked December 30, 2026. Skills are available on Free, Pro, Max, Ultra, Team and Enterprise plans, and need code execution turned on.

## A. Upload as a skill (recommended)

Use `dist-adapters/<skill>/claude-skill/<skill>.zip`. The zip contains the folder `<skill>/` with `SKILL.md` inside.

1. Turn on code execution: **Settings** > **Capabilities** > **Code execution and file creation** (called **Create and edit files** in the updated layout). On Team and Enterprise, an owner enables it under Organization settings > Plugins & skills.
2. Click **Plugins** in the sidebar, or go to claude.ai/plugins.
3. Click **Add**, then **Upload plugin**, and choose the zip.
4. Check the skill appears under **Your plugins** and is turned on.

If your sidebar still shows **Customize**, go to **Customize** > **Skills**, click **+**, then **+ Create skill**, then **Upload a skill**.

## B. Claude Project

1. Create a Project and put your business profile in the project instructions.
2. Upload the `SKILL.md` to the project knowledge, or paste it into a chat in the project.
3. Start chats inside the project.

## C. Claude Code

1. Copy the folder `dist-adapters/<skill>/claude-skill/<skill>/` into `.claude/skills/` in your project folder, or into `~/.claude/skills/` to use it in every project.
2. Start `claude` in that folder.
3. Ask for the task, or type `/<skill>`.

Skills you enabled on claude.ai also load in Claude Code v2.1.273 or later when it's signed in with the same Claude account. They don't sync if Claude Code uses an API key.

To keep a short pointer in `CLAUDE.md`, paste `dist-adapters/<skill>/repo-instructions/CLAUDE.snippet.md`.

## 60-second test

1. Start a new chat (or run) that uses the skill.
2. Send:

```
Use the meeting-notes-to-action-items skill on this:

Notes: "weekly ops 3/9. sam, priya, leo. website relaunch - priya says designs done except product page. decided launch moves to april 6. leo to update product photos, wants to do it by next fri. sam asked about shipping banner, no answer yet. priya will send final product page design. supplier delay on gift boxes - leo checking with supplier. next meeting 3/16."
```

3. Check the result:
   - The recap lists one decision: launch moves to April 6.
   - The action items table has three rows: Leo (product photos), Priya (product page design), Leo (gift box delay).
   - Priya's design task and Leo's supplier check say "No date set".
   - The shipping banner question appears under open questions.
   - Nothing is invented, such as an owner for the banner question.

If the skill wasn't used, name it in your message. If the format is wrong, start a fresh chat with only the skill and the input.

Sources: [Use skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude) · [Create custom skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills) · [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Claude Code skills](https://code.claude.com/docs/en/skills)
