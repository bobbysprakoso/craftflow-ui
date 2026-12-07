# ui-ux-design (Standalone Skill)

A standalone, cross-project UI/UX design skill following the open **Agent Skills (`SKILL.md`)** format.

Works in **OpenCode, Claude Code, Codex CLI, Hermes CLI, OpenBot**, and other `SKILL.md`-compatible agent harnesses—with **zero external skill dependencies**.

## What Is Included

- [`SKILL.md`](SKILL.md) — 6-action UI/UX workflow with 4 profiles (**Full**, **Exploration**, **Light**, **Native Odoo**)
- [`references/profile-adapters.md`](references/profile-adapters.md) — Rules per project type
- [`references/wcag-22-checklist.md`](references/wcag-22-checklist.md) — WCAG 2.2 AA baseline
- [`references/figcraft-capabilities.md`](references/figcraft-capabilities.md) — Verified FigCraft MCP commands + fallback mode
- [`templates/UI-SPEC-template.md`](templates/UI-SPEC-template.md) — Generic UI specification template
- [`templates/DESIGN-SYSTEM-CONTRACT-template.md`](templates/DESIGN-SYSTEM-CONTRACT-template.md) — Design system contract template

## Flow Overview

```mermaid
flowchart TD
    A[Work Request] --> B[Action 1: Select Profile — Full / Exploration / Light / Native Odoo]
    B --> C[Action 2: Design Brief & References]
    C --> D[Action 3: UX Flow, Visual Direction & Design System Contract]
    D --> E{FigCraft MCP connected?}
    E -- Yes --> F[Action 4: Build Screens & Prototype in FigCraft]
    E -- No --> G[Action 4 Fallback: UI Spec / HTML Mockup / View Spec]
    F --> H[Action 5: Walkthrough, WCAG 2.2 AA & Freeze Gate]
    G --> H
    H --> I[Action 6: Engineering Handoff Package]
```

## Using With or Without FigCraft MCP

- **With FigCraft MCP:** Guides variable/token setup, component variants, auto-layout, interactive flows, and `design.audit` / `compare_design`.
- **Without FigCraft MCP:** Automatically falls back to `UI-SPEC.md`, `DESIGN-SYSTEM-CONTRACT.md`, and static HTML/stack specs. No local MCP config file is bundled.

See **[INSTALL.md](INSTALL.md)** for installation across platforms and optional FigCraft MCP setup.

## License

**[MIT License](LICENSE)** — free for personal and commercial use. See [NOTICE.md](NOTICE.md).
