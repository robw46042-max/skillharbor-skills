# Install a Skillharbor skill in Microsoft Copilot

Checked December 30, 2026. Microsoft supports `SKILL.md` skills in Copilot Studio agents and in Microsoft 365 Copilot Agent Builder.

## A. Copilot Studio

Use `dist-adapters/<skill>/agent-skill/<skill>/SKILL.md` or the zip.

1. Open your agent in Copilot Studio.
2. Select the **Build** tab.
3. In the components panel, select **Skills**.
4. In **Add skill**, select **Upload a skill**.
5. Drag the file onto the upload box, or browse to it.
6. Save, then test in the **Preview** tab.

If the skill doesn't appear, Copilot Studio skipped it. Common causes: invalid frontmatter, a missing name or description, a duplicate skill name, or a file that isn't UTF-8. The converter writes valid frontmatter and UTF-8.

## B. Microsoft 365 Copilot Agent Builder

Use `dist-adapters/<skill>/agent-skill/<skill>.zip`. Agent Builder needs the complete zip, not `SKILL.md` alone.

1. Open or create a declarative agent in Agent Builder.
2. On the **Configure** tab, expand **Skills**, then select **Add**.
3. Upload the zip.
4. Review the name, description and instructions.
5. Test on the **Try it** tab.

Limits: up to 8 skills per agent, zip up to 50 MB, skill instructions under 20,000 characters. If you paste into the agent's instructions field instead, the limit is 8,000 characters; use `dist-adapters/<skill>/instructions/m365-copilot-agent.txt`.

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

Sources: [Upload a skill (Copilot Studio)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing) · [Skills overview](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-overview) · [Add skills in Agent Builder](https://learn.microsoft.com/en-us/plugins/agent-builder-add-skills) · [Skills in declarative agents](https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/declarative-agent-skills)
