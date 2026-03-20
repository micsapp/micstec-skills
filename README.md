# Micstec Skills - AI Agent Skills & Extensions Collection

A managed collection of skills, plugins, extensions, and rules for AI coding agents.
Use this repo to view, install, and manage skills across any AI agent CLI.

**Total: 61 repos | 839 MB | 8 platforms covered**

---

## Directory Structure

```
micstec_skills/
├── claude-code/          # Claude Code plugins, skills, subagents (441 MB)
├── mcp-servers/          # MCP servers - universal across all agents (235 MB)
├── _universal/           # Cross-platform skills, rules, awesome-lists (120 MB)
├── cursor/               # Cursor rules & extensions (23 MB)
├── copilot-cli/          # GitHub Copilot extensions & agents (14 MB)
├── gemini-cli/           # Gemini CLI extensions (6 MB)
├── windsurf/             # Windsurf/Codeium rules (1.3 MB)
├── codex-cli/            # OpenAI Codex CLI settings (632 KB)
├── aider/                # Aider extensions (placeholder)
├── cline/                # Cline extensions (placeholder)
├── continue-dev/         # Continue.dev extensions (placeholder)
└── amazon-q/             # Amazon Q extensions (placeholder)
```

---

## Claude Code (47 official + 20 community repos)

### Official Plugins (from `anthropics/claude-plugins-official`)

| Plugin | Description |
|--------|-------------|
| agent-sdk-dev | Claude Agent SDK Development Plugin |
| claude-code-setup | Analyze codebases and recommend tailored Claude Code automations |
| claude-md-management | Tools to maintain and improve CLAUDE.md files |
| code-review | Automated code review with multiple specialized agents |
| code-simplifier | Simplifies and refines code for clarity and maintainability |
| commit-commands | Streamlined git workflow commands for committing, pushing, PRs |
| example-plugin | Comprehensive example demonstrating all extension options |
| explanatory-output-style | Educational insights about implementation choices |
| feature-dev | Feature development workflow with specialized agents |
| frontend-design | Frontend design skill for UI/UX implementation |
| hookify | Create hooks to prevent unwanted behaviors |
| learning-output-style | Interactive learning mode at decision points |
| playground | Interactive HTML playgrounds with visual controls |
| plugin-dev | Plugin development toolkit |
| pr-review-toolkit | PR review agents for comments, tests, error handling |
| ralph-loop | Continuous self-referential AI loops (Ralph Wiggum technique) |
| security-guidance | Security reminder hooks for potential vulnerabilities |
| skill-creator | Create, improve, and measure skill performance |

### Official External Plugins (MCP integrations)

| Plugin | Description |
|--------|-------------|
| asana | Asana project management integration |
| context7 | Up-to-date documentation lookup via Upstash Context7 |
| discord | Discord messaging bridge with access control |
| fakechat | Localhost iMessage-style web chat for testing |
| firebase | Google Firebase MCP integration |
| github | Official GitHub MCP server for repo management |
| gitlab | GitLab DevOps platform integration |
| greptile | AI code review agent for GitHub and GitLab |
| laravel-boost | Laravel development toolkit MCP server |
| linear | Linear issue tracking integration |
| playwright | Browser automation and E2E testing (Microsoft) |
| serena | Semantic code analysis via LSP integration |
| slack | Slack workspace integration |
| stripe | Stripe development plugin |
| supabase | Supabase MCP integration |
| telegram | Telegram messaging bridge with access control |

### Official LSP Plugins

clangd, csharp, gopls, jdtls (Java), kotlin, lua, php, pyright, ruby, rust-analyzer, swift, typescript

### Custom/User Skills

| Skill | Description |
|-------|-------------|
| azure-diagram | Create Azure cloud architecture diagrams in SVG |
| openclaw | Self-hosted multi-channel AI agent gateway guide |

### Community Repos (cloned)

| Repo | Source | Stars |
|------|--------|-------|
| awesome-claude-code | hesreallyhim/awesome-claude-code | 29,235 |
| awesome-claude-code-subagents | VoltAgent/awesome-claude-code-subagents | 14,438 |
| awesome-claude-skills | travisvn/awesome-claude-skills | 9,290 |
| planning-with-files | OthmanAdi/planning-with-files | 16,579 |
| awesome-agent-skills | VoltAgent/awesome-agent-skills | 12,015 |
| claude-mem | thedotmack/claude-mem | 38,466 |
| claude-hud | jarrodwatts/claude-hud | 8,631 |
| arscontexta | agenticnotetaking/arscontexta | 2,760 |
| plugins-plus-skills | jeremylongshore/claude-code-plugins-plus-skills | 1,658 |
| claude-skills-192 | alirezarezvani/claude-skills | 5,991 |
| trailofbits-security-skills | trailofbits/skills | 3,708 |
| playwright-skill | lackeyjb/playwright-skill | 2,071 |
| awesome-claude-code-toolkit | rohitg00/awesome-claude-code-toolkit | 859 |
| superpowers-marketplace | obra/superpowers-marketplace | 695 |
| ralph-wiggum-marketer | muratcankoylan/ralph-wiggum-marketer | 694 |
| plugins-for-natives | team-attention/plugins-for-claude-natives | 677 |
| cc-marketplace | ananddtyagi/cc-marketplace | 664 |
| awesome-claude-code-plugins | ccplugins/awesome-claude-code-plugins | 636 |
| 0xfurai-subagents | 0xfurai/claude-code-subagents | 783 |
| claude-night-market | athola/claude-night-market | 220 |
| awesome-claude-code-setup | cassler/awesome-claude-code-setup | 257 |
| awesome-claude-agents | rahulvrane/awesome-claude-agents | 296 |
| pinme-deploy | glitternetwork/pinme | 3,021 |
| android-reverse-engineering | SimoneAvogadro/android-reverse-engineering-skill | 1,286 |

---

## MCP Servers (Universal - works with Claude Code, Codex CLI, Gemini CLI, etc.)

| Repo | Source | Stars |
|------|--------|-------|
| awesome-mcp-servers | punkpeye/awesome-mcp-servers | 83,599 |
| awesome-mcp-clients | punkpeye/awesome-mcp-clients | 6,366 |
| awesome-remote-mcp-servers | jaw9c/awesome-remote-mcp-servers | 1,027 |
| awesome-devops-mcp-servers | rohitg00/awesome-devops-mcp-servers | 962 |
| mcp-excalidraw | yctimlin/mcp_excalidraw | 1,490 |

---

## Cursor

| Repo | Source | Stars |
|------|--------|-------|
| awesome-cursorrules | PatrickJS/awesome-cursorrules | 38,575 |
| awesome-cursor-rules-mdc | sanjeed5/awesome-cursor-rules-mdc | 3,394 |
| RIPER-5 | NeekChaw/RIPER-5 | 2,555 |
| Review-Gate | LakshmanTurlapati/Review-Gate | 1,532 |
| rules-template | Bhartendu-Kumar/rules_template | 1,063 |

---

## Gemini CLI

| Repo | Source | Stars |
|------|--------|-------|
| conductor | gemini-cli-extensions/conductor | 3,243 |
| jules | gemini-cli-extensions/jules | 350 |
| prompt-library | harish-garg/gemini-cli-prompt-library | 351 |
| ralph | gemini-cli-extensions/ralph | 269 |
| ralph-wiggum | AsyncFuncAI/ralph-wiggum-extension | 122 |
| philschmid-extensions | philschmid/gemini-cli-extension | 148 |
| figma | figma/figma-gemini-cli-extension | 116 |
| skillz | intellectronica/gemini-cli-skillz | 89 |
| computer-use | automateyournetwork/GeminiCLI_ComputerUse_Extension | 80 |

---

## GitHub Copilot

| Repo | Source | Stars |
|------|--------|-------|
| copilot-sdk | github/copilot-sdk | 7,916 |
| awesome-copilot-agents | Code-and-Sorts/awesome-copilot-agents | 444 |
| blackbeard-extension | copilot-extensions/blackbeard-extension | 202 |
| awesome-copilot-instructions | pamelafox/awesome-copilot-instructions | 136 |
| github-models-extension | copilot-extensions/github-models-extension | 127 |
| copilot-agent-skills | thomast1906/github-copilot-agent-skills | 102 |
| nightscout-cgm-skill | shanselman/nightscout-cgm-skill | 45 |

---

## Codex CLI (OpenAI)

| Repo | Source | Stars |
|------|--------|-------|
| codex-settings | feiskyer/codex-settings | 162 |

---

## Windsurf

| Repo | Source | Stars |
|------|--------|-------|
| awesome-windsurf | detailobsessed/awesome-windsurf | 540 |

---

## Cross-Platform / Universal

| Repo | Source | Stars |
|------|--------|-------|
| cybersecurity-skills | mukul975/Anthropic-Cybersecurity-Skills | 3,503 |
| humanizer | blader/humanizer | 10,166 |
| agent-rules | steipete/agent-rules | 5,638 |
| awesome-llm-skills | Prat011/awesome-llm-skills | 1,017 |
| agency-agents-zh | jnMetaCode/agency-agents-zh | 1,514 |
| ai-prompts | instructa/ai-prompts | 1,022 |
| skill-porter | jduncan-rva/skill-porter | 138 |
| opencode-plugins | eren726290/opencode-cowork-plugins | 32 |
| ai-coding-tools | yayxs/ai-coding | 30 |

---

## Key Tools

| Tool | Purpose |
|------|---------|
| **skill-porter** | Convert Claude Code skills <-> Gemini CLI extensions |
| **awesome-mcp-servers** | 83K-star directory of all MCP servers |
| **awesome-cursorrules** | 38K-star collection of Cursor rules |
| **claude-mem** | 38K-star memory plugin for Claude Code |
| **awesome-claude-code** | 29K-star curated list of Claude Code resources |
| **plugins-plus-skills** | 1,367 agent skills + 340 plugins in one repo |
| **cybersecurity-skills** | 734+ security skills mapped to MITRE ATT&CK |

---

## How to Install Skills

### Claude Code
```bash
# Copy skill to ~/.claude/skills/
cp -r claude-code/<skill-name> ~/.claude/skills/

# Or install a plugin
cp -r claude-code/<plugin-name> ~/.claude/plugins/local/
```

### Gemini CLI
```bash
# Copy extension to ~/.gemini/extensions/
cp -r gemini-cli/<extension-name> ~/.gemini/extensions/
```

### Cursor
```bash
# Copy rules to project .cursor/rules/ or ~/.cursor/rules/
cp cursor/<rules-repo>/*.mdc .cursor/rules/
```

### Copilot
```bash
# Copy instructions to .github/copilot-instructions.md
# Or install via GitHub Marketplace
```

### Codex CLI
```bash
# Copy to ~/.codex/ or project .codex/
cp -r codex-cli/<settings>/* ~/.codex/
```

### MCP Servers (Universal)
```bash
# Add to any agent's MCP config (settings.json, .claude/settings.json, etc.)
# See each server's README for specific installation
```

---

*Last updated: 2026-03-19*
*Managed by Micstec Skills Manager*
