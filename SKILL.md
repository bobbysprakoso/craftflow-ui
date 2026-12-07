---
name: ui-ux-design
description: Cross-project UI/UX design workflow covering design brief, user flows, visual direction, design-system contract, FigCraft prototyping, WCAG 2.2 AA validation, and engineering handoff. Supports Full (production apps), Exploration (prototypes/spikes), Light (interactive learning/static tools), and Native Odoo profiles. Use whenever work changes UI, user flows, interactions, or prototypes.
---

# UI/UX Design

A standalone, cross-project UI/UX design skill. It governs **how design decisions are made and packaged**, without forcing a single visual style across different products.

## 1. Scope & Principles
- **Does not replace project routing:** Your project workflow decides *when* this skill runs and *who* approves release.
- **Fact vs. Assumption vs. Decision:** Separate verified facts, untested assumptions, and agreed design decisions.
- **No silent invention:** Never fabricate user metrics, accessibility test results, or design-system tokens.

## 2. Select a Process Profile (Action 1)

| Profile | Use Case | Depth Required |
|---|---|---|
| **Full** | Production apps, customer/admin portals, major UI redesigns | All 6 actions, full `DESIGN-SYSTEM-CONTRACT.md`, FigCraft screens + prototype (if MCP available), freeze gate before coding |
| **Exploration** | Prototypes, spikes, uncertain UX or visual direction | Actions 1–5 focused on comparing 2–3 concepts; ends with `Promote / Hold / Discard` |
| **Light** | Interactive learning simulators, single-page static tools, small UI tweaks on established patterns | Concise brief, core flow + states, readability/feedback check, WCAG 2.2 AA basics |
| **Native Odoo** | Odoo modules and backend/portal views | UX flow + native Odoo view conventions (form, list, kanban, search, chatter) |

See `references/profile-adapters.md` for profile-specific rules.

## 3. Six-Action Design Workflow

### Action 1 — Intake & Profile Selection
1. Confirm whether the work changes UI, interaction, or user flows.
2. Select one profile (**Full**, **Exploration**, **Light**, or **Native Odoo**).
3. Identify existing design assets, code components, and technical constraints.

### Action 2 — Design Brief & Product Context
1. Define target users, primary devices/viewports, core tasks, and success criteria.
2. Collect 2–3 visual/structural **references** and explicit **anti-references** (patterns to avoid).
3. Record facts, assumptions, and open questions in `UI-SPEC.md` (from `templates/UI-SPEC-template.md`).

### Action 3 — UX Flow, Visual Direction & Design System Contract
1. Map the user flow, information architecture, screen inventory, and **all required states** (`default`, `loading`, `empty`, `error`, `disabled`, `success`).
2. Decide the design-system mode: **Preserve**, **Extend**, or **Redesign**.
3. Document tokens, components, variants, responsive breakpoints, and code mappings in `DESIGN-SYSTEM-CONTRACT.md`.

### Action 4 — Screen Construction & Prototyping
- **When FigCraft MCP is connected:** Build screens iteratively section by section using variables/styles, components/variants, auto-layout, and prototype flows. See `references/figcraft-capabilities.md`.
- **When FigCraft MCP is unavailable:** Produce structured wireframes/specs in `UI-SPEC.md`, throwaway HTML/CSS mockups, or stack-native view specs.

### Action 5 — Validation & Exit Criteria
1. Run a **task walkthrough** for every core user task.
2. Check **WCAG 2.2 AA** compliance (contrast, focus visibility, keyboard navigation, target size >= 24x24 CSS px; 44x44 CSS px recommended for touch/primary actions). See `references/wcag-22-checklist.md`.
3. Check responsive behavior across target viewports and all non-happy-path states.
4. **High-uncertainty trigger:** If user behavior or domain fit is high-risk, require user testing before freezing.

**Freeze Gate (must pass before engineering handoff):**
- [ ] Core flows and primary screens are approved.
- [ ] Important states (`loading`, `empty`, `error`) and responsive rules are documented.
- [ ] Tokens and components are mapped.
- [ ] Prototype or spec is inspectable by engineering and QA.
- [ ] WCAG 2.2 AA baseline is checked.
- [ ] Acceptance criteria link directly to screens/flows, with zero unresolved blockers.

### Action 6 — Engineering Handoff
Deliver a single handoff package containing:
1. Design file / FigCraft link (or HTML mockup / view spec).
2. Completed `UI-SPEC.md`.
3. Completed `DESIGN-SYSTEM-CONTRACT.md` (or reference to an existing contract).
4. Key design decisions and technical trade-offs.

**Do not self-approve final production UI quality.** Hand off post-implementation verification to an independent QA/review pass.
