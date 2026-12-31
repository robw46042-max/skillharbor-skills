# Customer FAQ Builder: platform files

Paths below are relative to the main folder of your download (the folder that contains `install/` and `dist-adapters/`). Choose a platform guide in `install/README.md`. To change how this skill behaves in your chat, edit the copy you install.

| File | Use it in |
|---|---|
| `dist-adapters/customer-faq-builder/claude-skill/customer-faq-builder.zip` | Claude (Plugins > Add > Upload plugin), ChatGPT Business/Enterprise skills upload |
| `dist-adapters/customer-faq-builder/claude-skill/customer-faq-builder/SKILL.md` | Claude Code `.claude/skills/customer-faq-builder/`, Codex `.agents/skills/customer-faq-builder/` |
| `dist-adapters/customer-faq-builder/agent-skill/customer-faq-builder/SKILL.md` | Gemini, Grok, Perplexity, Copilot Studio, GitHub Copilot |
| `dist-adapters/customer-faq-builder/agent-skill/customer-faq-builder.zip` | Gemini, Grok, Perplexity, Copilot Studio, Microsoft 365 Agent Builder, GitHub Copilot, ChatGPT Business |
| `dist-adapters/customer-faq-builder/cursor/customer-faq-builder.mdc` | Cursor / Grok Build `.cursor/rules/` (applied when relevant) |
| `dist-adapters/customer-faq-builder/instructions/*.txt` | Paste-in instruction fields, trimmed to each field's limit (see below) |
| `dist-adapters/customer-faq-builder/n8n/customer-faq-builder.n8n-system-message.json` | n8n AI Agent node, Options > System Message |
| `dist-adapters/customer-faq-builder/mcp/customer-faq-builder.mcp-prompt.json` | MCP server prompt definition |
| `dist-adapters/customer-faq-builder/repo-instructions/*.snippet.md` | `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md` |
| `dist-adapters/customer-faq-builder/paste/customer-faq-builder.paste.txt` | Any chat: paste it, then add your input |

## Instruction blocks

| Block | Limit | Characters | Version |
|---|---|---|---|
| chatgpt-custom-instructions-free-go | 1500 | 1359 | compact |
| chatgpt-custom-instructions-paid | 5000 | 4985 | full |
| chatgpt-project | 8000 | 4985 | full |
| gemini | 8000 | 4985 | full |
| grok | 8000 | 4985 | full |
| m365-copilot-agent | 8000 | 4985 | full |
| perplexity-project | 8000 | 4985 | full |

Versions: `full` keeps everything. `no-worked-example` drops the worked example. `core-sections` keeps inputs, instructions, output format and guardrails. `core-required-inputs` also drops optional inputs. `compressed-steps` keeps each step's bold lead. `hard-truncated` means content was cut.
