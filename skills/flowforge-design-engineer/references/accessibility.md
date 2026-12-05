# FlowForge AI Accessibility Standards

FlowForge AI must be fully operable by keyboard, legible to users with low vision or color-vision deficiency, and comfortable under reduced-motion preferences. Target **WCAG 2.1 Level AA** across every view, including the visual workflow editor.

---

## 1. Color Contrast Requirements

- **Normal Text (`< 18px` regular or `< 14px` bold)**: Minimum `4.5:1` contrast ratio against its immediate surface.
- **Large Text (`>= 18px` regular or `>= 14px` bold) & UI Borders/Icons**: Minimum `3.0:1` contrast ratio.

### FlowForge Token Contrast Guardrails

| Foreground | Background | Ratio | Compliance & Rule |
| --- | --- | --- | --- |
| `#E8ECEF` (`--ff-text-primary`) | `#111315` / `#191C20` / `#252A30` | `15.67:1` / `14.39:1` / `12.16:1` | AAA Pass across all dark surfaces |
| `#9CA5B0` (`--ff-text-secondary`) | `#111315` / `#191C20` / `#252A30` | `~7.0:1` / `~6.4:1` / `~5.4:1` | AA Pass — use for all readable small descriptions, form labels, and helper copy |
| `#737C87` (`--ff-text-muted`) | `#111315` / `#191C20` / `#252A30` | `4.40:1` / `4.04:1` / `3.41:1` | UI/3:1 Pass — restrict to disabled hints, placeholder cues, timestamps, or non-critical icons; upgrade to `#9CA5B0` when small text is essential |
| `#16B8A6` (`--ff-accent-primary`) | `#111315` / `#191C20` / `#252A30` | `7.48:1` / `6.87:1` / `5.80:1` | AA/AAA Pass for accent links, active icons, and focus borders |
| `#111315` (`--ff-text-inverse`) | `#16B8A6` | `7.48:1` | AAA Pass — **mandatory** ink color on `#16B8A6` buttons and badges (never white `#FFFFFF`) |

---

## 2. Never Convey State by Color Alone

For execution telemetry, node validation, and credentials status:

- Pair every color token with a distinct **Lucide icon** and/or **text label** or **stroke pattern**:
  - `succeeded`: `#34D399` + `CheckCircle2` / `Check` icon + `"Succeeded"`
  - `failed`: `#F87171` + `AlertCircle` / `XCircle` icon + `"Failed"`
  - `warning`: `#F59E0B` + `AlertTriangle` icon + `"Warning"`
  - `running`: `#16B8A6` + `Loader2` / status badge + `"Running"`
  - `disabled`: dashed border + `65%` opacity + `Ban` / `Slash` icon + `"Bypassed"`

---

## 3. Keyboard Navigation & Shortcuts

Every mouse action in FlowForge AI must have an equivalent keyboard path.

### Global & Shell Navigation

- **Skip Link**: Provide a visually hidden `Skip to main content` link as the first focusable element in the app shell (visible on `:focus-visible`).
- **Command Palette**: `Cmd/Ctrl + K` opens global command search; `Esc` closes and restores focus to the triggering element.
- **Primary Shortcuts**:
  - `Cmd/Ctrl + S`: Save workflow
  - `Cmd/Ctrl + Enter`: Run workflow
  - `Tab` / `Shift + Tab`: Move between major landmarks (Sidebar -> Top Bar -> Canvas -> Inspector)

### Workflow Canvas Keyboard Model

Visual node editors fail accessibility when nodes are unreachable `<div>` elements. Enforce:

1. **Focusable Nodes**: Every canvas node must be focusable (`tabIndex={0}` or managed roving `tabIndex`) with semantic `role="button"` or `role="group"` + `aria-roledescription="workflow node"` and clear `aria-label` (e.g., `"HTTP Request node, status Succeeded, 2 connections"`).
2. **Spatial / Graph Navigation**:
   - `ArrowLeft` / `ArrowRight` / `ArrowUp` / `ArrowDown` (when canvas node is focused): Navigate between connected or spatially adjacent nodes, or nudge selected nodes when in Move mode (`Shift + Arrow` for larger step).
   - `Enter` or `Space`: Select node and open/focus the Node Configuration Panel.
   - `Delete` / `Backspace`: Remove selected node(s) or edge(s) with immediate `Undo` (`Cmd/Ctrl + Z`) support.
   - `+` or `/`: Open Node Catalogue to insert a node cleanly via keyboard without drag-and-drop.
   - `Cmd/Ctrl + =` / `-` / `0`: Zoom in, zoom out, reset zoom (`100%`).
3. **Edge Accessibility**: Edges that support selection/deletion must be keyboard focusable or manageable directly via the node's connection list inside the inspector (`Inputs` / `Outputs` links) so users never rely purely on pixel-precise pointer dragging to connect or disconnect nodes.

### Roving Tabindex for Toolbars & Lists

Use roving `tabindex` (`0` on active item, `-1` on siblings, `ArrowUp`/`ArrowDown` or `ArrowLeft`/`ArrowRight` navigation) for:

- Sidebar navigation groups
- Canvas floating zoom toolbar
- Node catalogue search results
- Execution step timeline

---

## 4. Focus Management

- **Visible Focus Ring**: Every interactive element (`button`, `a`, `input`, `select`, `textarea`, node, tab, menuitem) must show `:focus-visible`:
  ```css
  :focus-visible {
    outline: 2px solid #16B8A6;
    outline-offset: 2px;
  }
  ```
- **Never Strip Outlines**: `outline: none` is banned unless replaced immediately with an equally high-contrast `:focus-visible` ring.
- **Modal & Drawer Trapping**:
  - Dialogs (`role="dialog"`, `aria-modal="true"`) and the Command Palette must trap `Tab` focus inside the container while open.
  - Pressing `Esc` closes the top-most overlay and restores focus to the element that opened it.
  - Opening the Node Catalogue focuses the search `<input>` automatically.

---

## 5. Semantic HTML, ARIA & Screen Readers

1. **Semantic Elements First**: Use `<button>` for actions, `<a href>` for route navigation, `<table>` with `<th>` scopes for execution/credential tables, and `<label htmlFor>` for every form control. Never attach `onClick` to raw `<div>` or `<span>` elements.
2. **Icon-Only Buttons**: Every icon-only control (collapse sidebar, zoom in, close inspector, delete node, copy execution ID) MUST have an explicit `aria-label` and matching tooltip.
3. **Form Validation**:
   - Bind helper text and error messages with `aria-describedby`.
   - Mark invalid fields with `aria-invalid="true"`.
4. **Live Execution Announcements**:
   - Announce workflow run start, completion, and failures via an `aria-live="polite"` status region (or `aria-live="assertive"` for fatal submission errors), without spamming every sub-millisecond intermediate tick.

---

## 6. Reduced Motion & Zoom Resilience

- Respect `@media (prefers-reduced-motion: reduce)` across CSS transitions, node insertion, and running-edge animations (see [animation-guidelines.md](./animation-guidelines.md)).
- Support browser zoom up to `200%` without overlapping text, clipped buttons, or unreachable inspector fields (`overflow-y: auto` inside docked panels, `min-w-0` on flex items).

---

## 7. Accessibility Audit Checklist

- [ ] No clickable `<div>` or `<span>` elements without proper native semantics.
- [ ] Every icon-only button has `aria-label`.
- [ ] Every form input has a visible `<label>` and `aria-describedby` for errors.
- [ ] Solid `#16B8A6` CTAs use `#111315` dark text (`7.48:1`), never white.
- [ ] Essential small copy uses `#E8ECEF` or `#9CA5B0` (`>= 4.5:1`), never low-contrast muted `#737C87` on `#252A30`.
- [ ] Full keyboard flow tested across shell, catalogue, canvas node insertion/connection, inspector, and execution drawer.
- [ ] `prefers-reduced-motion: reduce` verified with zero continuous/disorienting motion.
