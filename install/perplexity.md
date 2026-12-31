# Install a Skillharbor skill in Perplexity

Checked December 30, 2026. Spaces became Projects on July 30, 2026. Projects have instructions and a Skills section. Skills are available on plans that include Perplexity Computer.

## A. Upload as a skill

Use `dist-adapters/<skill>/agent-skill/<skill>/SKILL.md` or the zip.

1. Open the **Plugins** page in Computer.
2. Select **Add custom**, then **Upload plugin or skill**.
3. Drop in the `.md` file or the zip.
4. Check it appears on the **Installed** tab and is enabled.

Limits: up to 20 MB; a zip can hold up to 100 files.

## B. Project

1. Create a Project.
2. Open **Project settings** > **General** and paste `dist-adapters/<skill>/instructions/perplexity-project.txt` (up to 8,000 characters). Put your business profile above it if there's room.
3. Or, in **Project settings** > **Skills**, upload the skill for that Project only.
4. Start a session inside the Project.

## C. Paste into a session

Paste `dist-adapters/<skill>/paste/<skill>.paste.txt`, then send your input.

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

Sources: [What are Projects?](https://www.perplexity.ai/help-center/en/articles/10352961-what-are-projects) · [How to use Computer Skills](https://www.perplexity.ai/help-center/en/articles/13914413-how-to-use-computer-skills) · [Spaces are now Projects](https://www.perplexity.ai/hub/blog/spaces-are-now-projects)
