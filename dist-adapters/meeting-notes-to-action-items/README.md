# Meeting Notes to Action Items: platform files

Paths below are relative to the main folder of your download (the folder that contains `install/` and `dist-adapters/`). Choose a platform guide in `install/README.md`. To change how this skill behaves in your chat, edit the copy you install.

| File | Use it in |
|---|---|
| `dist-adapters/meeting-notes-to-action-items/claude-skill/meeting-notes-to-action-items.zip` | Claude (Plugins > Add > Upload plugin), ChatGPT Business/Enterprise skills upload |
| `dist-adapters/meeting-notes-to-action-items/claude-skill/meeting-notes-to-action-items/SKILL.md` | Claude Code `.claude/skills/meeting-notes-to-action-items/`, Codex `.agents/skills/meeting-notes-to-action-items/` |
| `dist-adapters/meeting-notes-to-action-items/agent-skill/meeting-notes-to-action-items/SKILL.md` | Gemini, Grok, Perplexity, Copilot Studio, GitHub Copilot |
| `dist-adapters/meeting-notes-to-action-items/agent-skill/meeting-notes-to-action-items.zip` | Gemini, Grok, Perplexity, Copilot Studio, Microsoft 365 Agent Builder, GitHub Copilot, ChatGPT Business |
| `dist-adapters/meeting-notes-to-action-items/cursor/meeting-notes-to-action-items.mdc` | Cursor / Grok Build `.cursor/rules/` (applied when relevant) |
| `dist-adapters/meeting-notes-to-action-items/instructions/*.txt` | Paste-in instruction fields, trimmed to each field's limit (see below) |
| `dist-adapters/meeting-notes-to-action-items/n8n/meeting-notes-to-action-items.n8n-system-message.json` | n8n AI Agent node, Options > System Message |
| `dist-adapters/meeting-notes-to-action-items/mcp/meeting-notes-to-action-items.mcp-prompt.json` | MCP server prompt definition |
| `dist-adapters/meeting-notes-to-action-items/repo-instructions/*.snippet.md` | `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md` |
| `dist-adapters/meeting-notes-to-action-items/paste/meeting-notes-to-action-items.paste.txt` | Any chat: paste it, then add your input |

## Instruction blocks

| Block | Limit | Characters | Version |
|---|---|---|---|
| chatgpt-custom-instructions-free-go | 1500 | 1190 | compact |
| chatgpt-custom-instructions-paid | 5000 | 4781 | full |
| chatgpt-project | 8000 | 4781 | full |
| gemini | 8000 | 4781 | full |
| grok | 8000 | 4781 | full |
| m365-copilot-agent | 8000 | 4781 | full |
| perplexity-project | 8000 | 4781 | full |

Versions: `full` keeps everything. `no-worked-example` drops the worked example. `core-sections` keeps inputs, instructions, output format and guardrails. `core-required-inputs` also drops optional inputs. `compressed-steps` keeps each step's bold lead. `hard-truncated` means content was cut.
