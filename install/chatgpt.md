# Install a Skillharbor skill in ChatGPT

Checked December 30, 2026. Custom GPTs were retired on December 11, 2026 for most accounts, so this guide doesn't use them.

Pick the route for your plan:

| Your plan | Best route |
|---|---|
| Business, Enterprise, Healthcare, Edu | A. Upload as a skill |
| Free, Go, Plus, Pro | B. Project with the skill file attached |
| Any plan, one-off use | C. Paste into the chat |

## A. Upload as a skill (Business, Enterprise, Healthcare, Edu)

Use `dist-adapters/<skill>/agent-skill/<skill>.zip`.

1. In the sidebar, select **Plugins**.
2. In the Plugin Directory, select the **Skills** tab.
3. Select **Add**, then **Upload from your computer**, and choose the zip.
4. Wait for the scan. Most skills are ready right away. If it says **Needs Review**, open it and review before using it. **Blocked** means it can't be used.
5. Check the skill is listed under **Installed**.

If you don't see **Upload**, your workspace admin may have turned off skill uploading.

## B. Project with the skill file attached (any plan)

Use `dist-adapters/<skill>/agent-skill/<skill>/SKILL.md`.

1. Create a Project, for example "Customer support".
2. Open the project, select the **•••** menu, then **Project settings**.
3. In **Instructions**, paste your business profile: business name, what you sell, customers, tone and key policies. Keep it short.
4. Add the `SKILL.md` file to the project's files. File limits per project: Free 5, Go/Plus 25, Edu/Pro/Business/Enterprise 40.
5. Start a new chat inside the project.

To keep one skill always on in a project, paste the matching block from `dist-adapters/<skill>/instructions/chatgpt-project.txt` into the project instructions instead. It holds up to 8,000 characters, which fits 36 of the 40 skills in full; the other 4 fit without their worked example.

## C. Paste into the chat

1. Open `dist-adapters/<skill>/paste/<skill>.paste.txt` and copy all of it.
2. Paste it into a new chat and send.
3. Send your input.

## Avoid for skills: custom instructions

Custom instructions apply to every chat and hold 1,500 characters on Free and Go, or 5,000 on paid plans. Use them for standing preferences, not for a skill. If you must, `dist-adapters/<skill>/instructions/chatgpt-custom-instructions-free-go.txt` and `dist-adapters/<skill>/instructions/chatgpt-custom-instructions-paid.txt` are trimmed to fit, and the 1,500-character version is a short summary.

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

Sources: [Skills in ChatGPT](https://help.openai.com/articles/20001066-skills-in-chatgpt) · [Projects in ChatGPT](https://help.openai.com/en/articles/10169521-projects-in-chatgpt) · [Custom instructions](https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions) · [GPTs retirement](https://help.openai.com/en/articles/8554397-creating-a-gpt)
