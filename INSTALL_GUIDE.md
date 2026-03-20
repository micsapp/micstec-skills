# Cross-Platform Skill Installation Guide

Quick reference for installing skills/plugins/extensions on each AI coding agent.

---

## Claude Code

**Rules file:** `CLAUDE.md` (project root or `~/.claude/CLAUDE.md`)
**Skills dir:** `~/.claude/skills/<skill-name>/SKILL.md`
**Plugins dir:** `~/.claude/plugins/local/<plugin-name>/`
**MCP config:** `~/.claude/mcp.json` or `.claude/mcp.json`

```bash
# Install a skill
cp -r <skill-folder> ~/.claude/skills/

# Install a plugin marketplace
cd ~/.claude/plugins/marketplaces/
git clone <marketplace-repo-url>

# Add MCP server
claude mcp add <name> -- <command> [args...]

# Or edit ~/.claude/mcp.json:
# { "mcpServers": { "name": { "command": "npx", "args": ["-y", "package"] } } }
```

---

## Gemini CLI

**Rules file:** `GEMINI.md` (project root)
**Extensions dir:** `~/.gemini/extensions/<extension-name>/`

```bash
# Install an extension
cp -r <extension-folder> ~/.gemini/extensions/

# Extensions use GEMINI.md format with frontmatter
# See gemini-cli/conductor for reference structure
```

---

## Cursor

**Rules files:** `.cursorrules` (legacy) or `.cursor/rules/*.mdc` (new MDC format)
**MCP config:** Cursor Settings > MCP

```bash
# Install rules (legacy)
cp <rules-file> .cursorrules

# Install rules (MDC format)
mkdir -p .cursor/rules
cp <rules-file>.mdc .cursor/rules/

# Add MCP server via Cursor settings UI
```

---

## GitHub Copilot

**Instructions file:** `.github/copilot-instructions.md` (project-level)
**Agent skills:** `.github/copilot-agents/<agent>.md`
**Extensions:** GitHub Marketplace (web)

```bash
# Install custom instructions
mkdir -p .github
cp <instructions-file> .github/copilot-instructions.md

# Install agent skill
mkdir -p .github/copilot-agents
cp <agent-file>.md .github/copilot-agents/
```

---

## Codex CLI (OpenAI)

**Instructions file:** `codex.md` or `AGENTS.md` (project root)
**Config:** `~/.codex/` or project `.codex/`

```bash
# Install settings
cp -r <settings> ~/.codex/

# Project-level instructions
cp <instructions> codex.md
```

---

## Windsurf / Codeium

**Rules file:** `.windsurfrules` (project root)
**Global rules:** Windsurf Settings > Cascade > Global Rules
**MCP config:** Windsurf settings or `mcp_config.json`

```bash
# Install rules
cp <rules-file> .windsurfrules
```

---

## Continue.dev

**Config:** `~/.continue/config.json` or `~/.continue/config.ts`
**Prompt templates:** `~/.continue/prompts/<command>.prompt`
**MCP config:** in `config.json` under `"mcpServers"`

```bash
# Install custom slash command
cp <command>.prompt ~/.continue/prompts/

# Edit config.json to add slash commands, context providers, models
```

---

## Cline

**Rules file:** `.clinerules` (project root)
**MCP config:** Via Cline settings panel in VS Code
**Custom instructions:** VS Code Settings > Cline > Custom Instructions

```bash
# Install rules
cp <rules-file> .clinerules
```

---

## Aider

**Config:** `.aider.conf.yml` (project or home dir)
**Conventions:** `.aider/conventions.md`
**Model config:** `.aider.model.settings.yml`

```bash
# Install conventions
mkdir -p .aider
cp <conventions-file> .aider/conventions.md

# Install config
cp <config-file> .aider.conf.yml
```

---

## MCP Servers (Universal)

MCP servers work across: Claude Code, Cursor, Cline, Continue.dev, Windsurf, Gemini CLI

```bash
# Most MCP servers install via npx
npx -y @modelcontextprotocol/server-<name>

# Or via pip for Python-based servers
pip install mcp-server-<name>

# Then add to agent's MCP config (format varies by agent)
```

---

## Cross-Platform Conversion

Use **skill-porter** to convert between formats:

```bash
cd _universal/skill-porter
# Convert Claude Code skill -> Gemini CLI extension
python skill_porter.py --from claude --to gemini <skill-path>
```

---

## Rules File Quick Reference

| Agent | File | Location |
|-------|------|----------|
| Claude Code | `CLAUDE.md` | Project root, `~/.claude/` |
| Cursor | `.cursorrules`, `.cursor/rules/*.mdc` | Project root |
| Windsurf | `.windsurfrules` | Project root |
| Cline | `.clinerules` | Project root |
| Copilot | `.github/copilot-instructions.md` | Project `.github/` |
| Codex CLI | `codex.md`, `AGENTS.md` | Project root |
| Gemini CLI | `GEMINI.md` | Project root |
| Aider | `.aider/conventions.md` | Project root |
| Continue.dev | `.prompt` files | `~/.continue/prompts/` |
