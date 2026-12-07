# Installation Guide

Clone directly into your agent's skills directory (the repo root contains `SKILL.md`, `references/`, and `templates/`).

## 1. Install by Platform

### Claude Code
```bash
# Project-level
git clone https://github.com/bobbysprakoso/craftflow-ui.git .claude/skills/ui-ux-design
# Or global
git clone https://github.com/bobbysprakoso/craftflow-ui.git ~/.claude/skills/ui-ux-design
```

### OpenCode
```bash
# Project-level
git clone https://github.com/bobbysprakoso/craftflow-ui.git .opencode/skills/ui-ux-design
# Or global
git clone https://github.com/bobbysprakoso/craftflow-ui.git ~/.config/opencode/skills/ui-ux-design
```

### Codex CLI
```bash
# Project-level
git clone https://github.com/bobbysprakoso/craftflow-ui.git .agents/skills/ui-ux-design
# Or global
git clone https://github.com/bobbysprakoso/craftflow-ui.git ~/.agents/skills/ui-ux-design
```

### Hermes CLI
```bash
git clone https://github.com/bobbysprakoso/craftflow-ui.git ~/.hermes/skills/ui-ux-design
```

### OpenBot
Register via your local skill library or copy into `<agent-workspace>/.agents/skills/ui-ux-design/`.

## 2. Optional: FigCraft MCP Setup (Not Bundled)

**No local MCP config file is included in this repository** because MCP paths and allowed folders vary by machine.

| Mode | Behavior |
|---|---|
| **With FigCraft MCP** | Builds screens, variables, components, and prototypes in FigCraft |
| **Without FigCraft MCP** | Falls back to `UI-SPEC.md`, `DESIGN-SYSTEM-CONTRACT.md`, and HTML/stack specs |

To enable FigCraft in your client (e.g., `.mcp.json`, `opencode.json`, or OpenBot MCP settings), add:

```json
{
  "mcpServers": {
    "figcraft": {
      "command": "<path-to-figcraft-mcp-binary-or-command>",
      "args": ["<optional-flags-such-as-allowed-folder>"]
    }
  }
}
```

## 3. Project Templates

```bash
mkdir -p docs/design
cp templates/UI-SPEC-template.md docs/design/UI-SPEC.md
cp templates/DESIGN-SYSTEM-CONTRACT-template.md docs/design/DESIGN-SYSTEM-CONTRACT.md
```
