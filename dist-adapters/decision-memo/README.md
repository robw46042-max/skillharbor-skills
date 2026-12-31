# Decision Memo: platform files

Paths below are relative to the main folder of your download (the folder that contains `install/` and `dist-adapters/`). Choose a platform guide in `install/README.md`. To change how this skill behaves in your chat, edit the copy you install.

| File | Use it in |
|---|---|
| `dist-adapters/decision-memo/claude-skill/decision-memo.zip` | Claude (Plugins > Add > Upload plugin), ChatGPT Business/Enterprise skills upload |
| `dist-adapters/decision-memo/claude-skill/decision-memo/SKILL.md` | Claude Code `.claude/skills/decision-memo/`, Codex `.agents/skills/decision-memo/` |
| `dist-adapters/decision-memo/agent-skill/decision-memo/SKILL.md` | Gemini, Grok, Perplexity, Copilot Studio, GitHub Copilot |
| `dist-adapters/decision-memo/agent-skill/decision-memo.zip` | Gemini, Grok, Perplexity, Copilot Studio, Microsoft 365 Agent Builder, GitHub Copilot, ChatGPT Business |
| `dist-adapters/decision-memo/cursor/decision-memo.mdc` | Cursor / Grok Build `.cursor/rules/` (applied when relevant) |
| `dist-adapters/decision-memo/instructions/*.txt` | Paste-in instruction fields, trimmed to each field's limit (see below) |
| `dist-adapters/decision-memo/n8n/decision-memo.n8n-system-message.json` | n8n AI Agent node, Options > System Message |
| `dist-adapters/decision-memo/mcp/decision-memo.mcp-prompt.json` | MCP server prompt definition |
| `dist-adapters/decision-memo/repo-instructions/*.snippet.md` | `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md` |
| `dist-adapters/decision-memo/paste/decision-memo.paste.txt` | Any chat: paste it, then add your input |

## Instruction blocks

| Block | Limit | Characters | Version |
|---|---|---|---|
| chatgpt-custom-instructions-free-go | 1500 | 1394 | compact |
| chatgpt-custom-instructions-paid | 5000 | 3985 | no-worked-example |
| chatgpt-project | 8000 | 7157 | full |
| gemini | 8000 | 7157 | full |
| grok | 8000 | 7157 | full |
| m365-copilot-agent | 8000 | 7157 | full |
| perplexity-project | 8000 | 7157 | full |

Versions: `full` keeps everything. `no-worked-example` drops the worked example. `core-sections` keeps inputs, instructions, output format and guardrails. `core-required-inputs` also drops optional inputs. `compressed-steps` keeps each step's bold lead. `hard-truncated` means content was cut.
