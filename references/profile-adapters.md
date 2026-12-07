# Profile Adapters

## 1. Full Profile (Production Apps)
- **When:** Customer-facing apps, admin dashboards, multi-screen workflows, or major redesigns.
- **Required artifacts:** `UI-SPEC.md`, `DESIGN-SYSTEM-CONTRACT.md`, FigCraft screens/prototype (if available), WCAG 2.2 AA check, Freeze Gate sign-off.
- **Rule:** Never skip `empty`, `loading`, and `error` states.

## 2. Exploration Profile (Prototypes & Spikes)
- **When:** UX direction is unclear or risky; comparing multiple concepts.
- **Required artifacts:** Short design brief, 2–3 distinct concept directions, quick prototype/mockup, comparison notes.
- **Exit:** Explicit decision: `Promote` (move to Full), `Hold` (revisit), or `Discard`.

## 3. Light Profile (Interactive Learning & Static Tools)
- **When:** Single-page educational simulators, static utilities, or minor UI updates on established components.
- **Focus areas:**
  - Clear learning/task goal and immediate visual feedback.
  - Readable typography and uncluttered controls.
  - Synthetic/conceptual data clearly labeled (never real PII).
  - Basic WCAG 2.2 AA contrast, keyboard access, and target size.
- **Rule:** Do not invent heavy enterprise design-system governance for a one-page static tool.

## 4. Native Odoo Profile
- **When:** Customizing or building Odoo views (`form`, `list`, `kanban`, `search`, `pivot`, `graph`).
- **Rules:**
  - Apply Actions 1–3 to clarify user roles, field grouping, statusbar/workflow, and error prevention.
  - Map decisions to native Odoo view XML, widgets, `notebook/page`, smart buttons, and `chatter` rather than custom CSS frameworks.
  - Document view structure and access-role visibility in the framework-specific section of `UI-SPEC.md`.
