# Automation Finder: platform files

Paths below are relative to the main folder of your download (the folder that contains `install/` and `dist-adapters/`). Choose a platform guide in `install/README.md`. To change how this skill behaves in your chat, edit the copy you install.

| File | Use it in |
|---|---|
| `dist-adapters/automation-finder/claude-skill/automation-finder.zip` | Claude (Plugins > Add > Upload plugin), ChatGPT Business/Enterprise skills upload |
| `dist-adapters/automation-finder/claude-skill/automation-finder/SKILL.md` | Claude Code `.claude/skills/automation-finder/`, Codex `.agents/skills/automation-finder/` |
| `dist-adapters/automation-finder/agent-skill/automation-finder/SKILL.md` | Gemini, Grok, Perplexity, Copilot Studio, GitHub Copilot |
| `dist-adapters/automation-finder/agent-skill/automation-finder.zip` | Gemini, Grok, Perplexity, Copilot Studio, Microsoft 365 Agent Builder, GitHub Copilot, ChatGPT Business |
| `dist-adapters/automation-finder/cursor/automation-finder.mdc` | Cursor / Grok Build `.cursor/rules/` (applied when relevant) |
| `dist-adapters/automation-finder/instructions/*.txt` | Paste-in instruction fields, trimmed to each field's limit (see below) |
| `dist-adapters/automation-finder/n8n/automation-finder.n8n-system-message.json` | n8n AI Agent node, Options > System Message |
| `dist-adapters/automation-finder/mcp/automation-finder.mcp-prompt.json` | MCP server prompt definition |
| `dist-adapters/automation-finder/repo-instructions/*.snippet.md` | `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md` |
| `dist-adapters/automation-finder/paste/automation-finder.paste.txt` | Any chat: paste it, then add your input |

## Instruction blocks

| Block | Limit | Characters | Version |
|---|---|---|---|
| chatgpt-custom-instructions-free-go | 1500 | 1335 | compact |
| chatgpt-custom-instructions-paid | 5000 | 4616 | no-worked-example |
| chatgpt-project | 8000 | 6915 | full |
| gemini | 8000 | 6915 | full |
| grok | 8000 | 6915 | full |
| m365-copilot-agent | 8000 | 6915 | full |
| perplexity-project | 8000 | 6915 | full |

Versions: `full` keeps everything. `no-worked-example` drops the worked example. `core-sections` keeps inputs, instructions, output format and guardrails. `core-required-inputs` also drops optional inputs. `compressed-steps` keeps each step's bold lead. `hard-truncated` means content was cut.
