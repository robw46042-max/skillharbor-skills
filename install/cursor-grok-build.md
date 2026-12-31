# Install a Skillharbor skill in Cursor (now Grok Build)

Checked December 30, 2026. Cursor became the Grok Build desktop app on November 30, 2026. The rules and skills folders kept their names.

## A. As a skill (recommended)

1. Copy the folder `dist-adapters/<skill>/agent-skill/<skill>/` into your project as `.cursor/skills/<skill>/` or `.agents/skills/<skill>/`.
2. To use it in every project, copy it to `~/.cursor/skills/<skill>/` or `~/.agents/skills/<skill>/`.
3. In Agent chat, type `/<skill>` to run it, or `@<skill>` to attach it.

## B. As a rule

1. Copy `dist-adapters/<skill>/cursor/<skill>.mdc` into `.cursor/rules/`.
2. The rule has `alwaysApply: false` and a description, so Agent pulls it in when the request matches. Mention it with `@<skill>` to force it.

Project rules must use the `.mdc` extension; a plain `.md` file in `.cursor/rules/` is ignored.

## C. AGENTS.md

Paste `dist-adapters/<skill>/repo-instructions/AGENTS.snippet.md` into `AGENTS.md` in the project root. Keep the skill folder in place so the pointer works.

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

Sources: [Skills](https://grok.com/help/customization/skills) · [Rules](https://grok.com/help/customization/rules) · [Cursor is now Grok Build](https://grok.com/news/cursor-is-now-grok-build)
