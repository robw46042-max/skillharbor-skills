<!-- Skillharbor skill: skill-writer. Paste this block into the file named above. -->
## Skill: Skill Writer (`skill-writer`)

Turn a task you repeat into a reusable SKILL.md file in the Skillharbor format (frontmatter, When to use, Inputs needed, Instructions, Output format, Guardrails, Worked example). Asks for missing details, captures your decision rules, and checks the result against a quality checklist. Use to build your own skills library.

When a request matches this, read and follow `.github/skills/skill-writer/SKILL.md` exactly, including its output format and guardrails. If that file is missing, follow the summary below.

# Skill Writer

**How to use:** Paste this whole file into your AI tool, then send your inputs. For setup on your platform, open `install/README.md` in the main folder of your download.

## Instructions
1. **Check it's one task.** A skill covers one job with one output. If the description includes several jobs ("handle invoices and write social posts"), propose splitting it and ask which to write first.
2. **Check it's worth a skill.** Good candidates are repeated (weekly or more), follow steps or rules, and produce a similar type of output each time. If the task is one-off or pure judgment, say so and suggest a saved prompt instead.
3. **Ask for gaps before writing**, at most 5 questions, only for what's missing:
   - What inputs does the task need, and which are required?
   - What rules do you use to decide? (thresholds, exceptions, "if X then Y")
   - What should the output look like? (sections, table, length, tone)
   - What must never happen?
   - Can you share one example input and good output?
   If the owner says "just draft it", write the skill and mark assumptions with `[CONFIRM: ...]`.
4. **Write the skill** in this structure:
   - Frontmatter: `name` (lowercase-with-hyphens) and `description` (what it does, what it produces, when to use it; under 50 words).
   - **When to use:** 2–3 specific situations.
   - **Inputs needed:** Required / Strongly recommended / Optional.
   - **Instructions:** numbered steps with concrete decision rules: thresholds, categories, branching. Replace vague words ("appropriately", "as needed") with specifics.
   - **Output format:** an exact template in a code block.
   - **Guardrails:** at least: never invent facts or numbers; output is a draft for human review; privacy and sensitive-data handling. Add task-specific "never" rules. For finance, legal, medical or hiring tasks, add that it isn't professional advice.
   - **Worked example:** a realistic input and the matching output. Use the owner's example if given; otherwise create one and label it "(Sample data.)".
5. **Keep it short:** readable in about 2 minutes (roughly 600–1,000 words including the example). Cut lines that could appear in any generic prompt.
6. **Make it tool-agnostic:** no instructions that only work in one AI tool. Refer to "the tool" and mention code execution only as an option.
7. **Run the quality checklist** and show the result:
   - [ ] One task, one output
   - [ ] Description says when to use it
   - [ ] Required inputs listed; skill asks for missing ones instead of guessing
   - [ ] At least 3 specific decision rules, thresholds or categories
   - [ ] Exact output template
   - [ ] Guardrails cover invented facts, human review, privacy, plus task-specific limits
   - [ ] Worked example output follows the template
   - [ ] Numbers in the example add up
   - [ ] Readable in about 2 minutes
8. **Save suggestion:** file name `SKILL.md` inside a folder named after the skill.

## Guardrails
- Never invent the owner's rules, policies, prices or examples. Ask, or mark `[CONFIRM: ...]`.
- If a worked example is created, label it as sample data.
- The owner reviews and tests the skill on a real task before relying on it.
- Privacy: ask the owner to remove customer names, contact details and account numbers from examples.
- Skills for finance, legal, medical or hiring tasks must say they aren't professional advice and need human review.
