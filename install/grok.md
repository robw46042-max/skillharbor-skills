# Install a Skillharbor skill in Grok

Checked December 30, 2026. Grok launched Skills on grok.com, iOS and Android on May 18, 2026. xAI doesn't publish a step-by-step menu path or character caps, so if a label differs, use route C.

## A. Add it as a Grok skill

Use `dist-adapters/<skill>/agent-skill/<skill>.zip`, or the `SKILL.md` inside it.

1. On grok.com, open **Settings**, then **Skills**.
2. If you see **Upload**, choose the zip.
3. If you only see **New Skill**, create one, name it `<skill>`, and paste the contents of `SKILL.md` into the instructions.
4. Save.

## B. Grok Project

1. Create a Project (from the **+** menu, **Projects**, or grok.com/project).
2. In the Project's configuration tab, add your business profile as the Project instructions.
3. Upload the `SKILL.md` to the Project files, or paste `dist-adapters/<skill>/instructions/grok.txt` into the instructions.
4. Start chats inside the Project.

## C. Paste into the chat

Paste `dist-adapters/<skill>/paste/<skill>.paste.txt` into a new chat, then send your input.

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

Sources: [Skills in web, iOS, and Android](https://grok.com/news/grok-skills) · [Projects](https://grok.com/project). The Settings > Skills path is as reported by a third-party guide checked November 2026, because xAI's help center doesn't document it.
