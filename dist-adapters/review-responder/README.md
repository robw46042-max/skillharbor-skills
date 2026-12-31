# Review Responder: platform files

Paths below are relative to the main folder of your download (the folder that contains `install/` and `dist-adapters/`). Choose a platform guide in `install/README.md`. To change how this skill behaves in your chat, edit the copy you install.

| File | Use it in |
|---|---|
| `dist-adapters/review-responder/claude-skill/review-responder.zip` | Claude (Plugins > Add > Upload plugin), ChatGPT Business/Enterprise skills upload |
| `dist-adapters/review-responder/claude-skill/review-responder/SKILL.md` | Claude Code `.claude/skills/review-responder/`, Codex `.agents/skills/review-responder/` |
| `dist-adapters/review-responder/agent-skill/review-responder/SKILL.md` | Gemini, Grok, Perplexity, Copilot Studio, GitHub Copilot |
| `dist-adapters/review-responder/agent-skill/review-responder.zip` | Gemini, Grok, Perplexity, Copilot Studio, Microsoft 365 Agent Builder, GitHub Copilot, ChatGPT Business |
| `dist-adapters/review-responder/cursor/review-responder.mdc` | Cursor / Grok Build `.cursor/rules/` (applied when relevant) |
| `dist-adapters/review-responder/instructions/*.txt` | Paste-in instruction fields, trimmed to each field's limit (see below) |
| `dist-adapters/review-responder/n8n/review-responder.n8n-system-message.json` | n8n AI Agent node, Options > System Message |
| `dist-adapters/review-responder/mcp/review-responder.mcp-prompt.json` | MCP server prompt definition |
| `dist-adapters/review-responder/repo-instructions/*.snippet.md` | `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md` |
| `dist-adapters/review-responder/paste/review-responder.paste.txt` | Any chat: paste it, then add your input |

## Instruction blocks

| Block | Limit | Characters | Version |
|---|---|---|---|
| chatgpt-custom-instructions-free-go | 1500 | 1305 | compact |
| chatgpt-custom-instructions-paid | 5000 | 4986 | full |
| chatgpt-project | 8000 | 4986 | full |
| gemini | 8000 | 4986 | full |
| grok | 8000 | 4986 | full |
| m365-copilot-agent | 8000 | 4986 | full |
| perplexity-project | 8000 | 4986 | full |

Versions: `full` keeps everything. `no-worked-example` drops the worked example. `core-sections` keeps inputs, instructions, output format and guardrails. `core-required-inputs` also drops optional inputs. `compressed-steps` keeps each step's bold lead. `hard-truncated` means content was cut.
