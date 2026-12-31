# Install a Skillharbor skill in GitHub Copilot

Checked December 30, 2026.

## A. As an agent skill (recommended)

1. In your repository, create `.github/skills/<skill>/` (or `.agents/skills/<skill>/`).
2. Copy `dist-adapters/<skill>/agent-skill/<skill>/SKILL.md` into it.
3. For all your repositories, use `~/.copilot/skills/<skill>/` instead.
4. Ask Copilot for the task. It loads the skill when your request matches the description.

## B. Custom instructions

Paste `dist-adapters/<skill>/repo-instructions/copilot-instructions.snippet.md` into `.github/copilot-instructions.md`. Copilot also reads `AGENTS.md`, or a `CLAUDE.md` in the repository root. Keep the skill folder in place so the pointer works.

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

Sources: [Adding agent skills for GitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills) · [Repository custom instructions](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions)
