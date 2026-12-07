# FigCraft MCP Capabilities Reference

Use these verified FigCraft MCP tools and engine commands during **Action 4 (Screen Construction & Prototyping)** and **Action 5 (Validation)**.

## 1. Core Workflow Tools
- `inspect_document` / `get_node`: Inspect current page, layer tree, layout, styles, and bound variables.
- `create_node` / `set_properties` / `batch`: Build frames, auto-layout containers, text, and shapes atomically.
- `screenshot`: Render PNG of the page or specific frames for visual inspection.
- `design_context`: Extract explicit/derived properties, variables, styles, components, and missing mappings for engineering handoff.
- `component_mappings` / `sync_mappings`: Map design components to codebase components (`figcraft.connect.json`).
- `compare_design`: Diff a rendered browser capture against a FigCraft frame (reports >2% pixel differences by layer).

## 2. Verified Engine Commands (`run_command` / `batch`)

### Variables & Design Tokens
- `variable.createCollection`, `variable.addMode`
- `variable.create`, `variable.set`, `variable.update`, `variable.bind`
- `variable.setMode`, `variable.list`, `variable.export`, `variable.import`

### Styles
- `style.create`, `style.apply`, `style.bind`, `style.update`, `style.list`

### Components & Variants
- `component.create`, `component.createSet`, `component.combineVariants`, `component.addVariant`
- `component.addProperty`, `component.editProperty`, `component.bindProperty`
- `component.list`, `component.properties`

### Prototyping
- `proto.flow.add`, `proto.interaction.add`, `proto.action.add`
- `proto.present`, `proto.preview`, `proto.link`
- `file.exportPrototypeHtml`

### Design Audit
- `design.configure`, `design.rules`, `design.audit`, `design.fix`, `design.assert`

## 3. Fallback Without FigCraft
If FigCraft MCP is not connected in the current environment:
1. Complete `UI-SPEC.md` and `DESIGN-SYSTEM-CONTRACT.md` with explicit layout hierarchy, component states, and token tables.
2. For **Exploration** or **Light** profiles, generate a self-contained static HTML/CSS preview for review.
3. Explicitly note in the handoff that visual screens were not built in FigCraft.
