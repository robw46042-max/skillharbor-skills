# Install a Skillharbor skill in Gemini

Checked December 30, 2026. Gemini is moving from Gems to skills, which use the `SKILL.md` format. Skills started rolling out on October 13, 2026. Gems stay usable during the transition and will be removed no sooner than March 1, 2027 for Business and Enterprise.

## A. Upload as a skill (recommended)

Use the folder `dist-adapters/<skill>/agent-skill/<skill>/`, its zip, or the `SKILL.md` file.

1. Go to gemini.google.com (skills need you to be 18 or over).
2. In the sidebar, click **Customize**. If you don't see it, click **More** first.
3. Click **Skills** at the top.
4. Click **Create**, then **Upload**.
5. Select the `SKILL.md` file, or the folder or zip that contains it in its main folder.
6. Click **Open**, then **Upload**.
7. Review the skill and click **Create**.

Limits: the skill name must be lowercase with hyphens (ours are), and all uploaded files together must be under 100 MB.

## B. Gem (only if Skills isn't on your account yet)

1. Go to gemini.google.com, open **Settings**, then **Gems**, then **New Gem**.
2. Name it and paste `dist-adapters/<skill>/instructions/gemini.txt` into the instructions.
3. Click **Save**.

## C. Paste into the chat

Paste `dist-adapters/<skill>/paste/<skill>.paste.txt` into a new chat, then send your input.

## Use the skill

Type `/` (or `@`) in the chat and pick the skill, or just ask for the task. Gemini can also pick a matching skill on its own if the skill is turned on.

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

Sources: [Create & manage skills for Gemini Apps](https://support.google.com/gemini/answer/17094296?hl=en) · [Transition from Gems to skills](https://knowledge.workspace.google.com/admin/generative-ai/gemini-app/about-the-transition-to-skills) · [Use Gems](https://support.google.com/gemini/answer/15146780) · [Gemini Enterprise skills](https://docs.cloud.google.com/gemini-enterprise/client/enterprise/web/create-skills)
