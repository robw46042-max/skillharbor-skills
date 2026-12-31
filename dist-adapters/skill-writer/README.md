# Skill Writer: platform files

Paths below are relative to the main folder of your download (the folder that contains `install/` and `dist-adapters/`). Choose a platform guide in `install/README.md`. To change how this skill behaves in your chat, edit the copy you install.

| File | Use it in |
|---|---|
| `dist-adapters/skill-writer/claude-skill/skill-writer.zip` | Claude (Plugins > Add > Upload plugin), ChatGPT Business/Enterprise skills upload |
| `dist-adapters/skill-writer/claude-skill/skill-writer/SKILL.md` | Claude Code `.claude/skills/skill-writer/`, Codex `.agents/skills/skill-writer/` |
| `dist-adapters/skill-writer/agent-skill/skill-writer/SKILL.md` | Gemini, Grok, Perplexity, Copilot Studio, GitHub Copilot |
| `dist-adapters/skill-writer/agent-skill/skill-writer.zip` | Gemini, Grok, Perplexity, Copilot Studio, Microsoft 365 Agent Builder, GitHub Copilot, ChatGPT Business |
| `dist-adapters/skill-writer/cursor/skill-writer.mdc` | Cursor / Grok Build `.cursor/rules/` (applied when relevant) |
| `dist-adapters/skill-writer/instructions/*.txt` | Paste-in instruction fields, trimmed to each field's limit (see below) |
| `dist-adapters/skill-writer/n8n/skill-writer.n8n-system-message.json` | n8n AI Agent node, Options > System Message |
| `dist-adapters/skill-writer/mcp/skill-writer.mcp-prompt.json` | MCP server prompt definition |
| `dist-adapters/skill-writer/repo-instructions/*.snippet.md` | `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md` |
| `dist-adapters/skill-writer/paste/skill-writer.paste.txt` | Any chat: paste it, then add your input |

## Instruction blocks

| Block | Limit | Characters | Version |
|---|---|---|---|
| chatgpt-custom-instructions-free-go | 1500 | 1424 | compact |
| chatgpt-custom-instructions-paid | 5000 | 4813 | core-sections |
| chatgpt-project | 8000 | 7763 | full |
| gemini | 8000 | 7763 | full |
| grok | 8000 | 7763 | full |
| m365-copilot-agent | 8000 | 7763 | full |
| perplexity-project | 8000 | 7763 | full |

Versions: `full` keeps everything. `no-worked-example` drops the worked example. `core-sections` keeps inputs, instructions, output format and guardrails. `core-required-inputs` also drops optional inputs. `compressed-steps` keeps each step's bold lead. `hard-truncated` means content was cut.
