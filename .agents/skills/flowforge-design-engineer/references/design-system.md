# FlowForge AI Design System & Product UI Standards

FlowForge AI embodies **Industrial Precision**: flat, dark-layered surfaces separated by crisp `1px` borders, tight `4px`-grid spacing, sharp component geometry, consistent Lucide icons, and zero decorative clutter.

---

## 1. Spacing & Sizing System

All layout spacing, component padding, and gaps derive from a strict `4px` base unit.

| Token | Value | Typical Usage |
| --- | --- | --- |
| `--ff-space-1` | `4px` | Icon-to-label gap in compact badges, inline port gap |
| `--ff-space-2` | `8px` | Control internal gaps, form label-to-input gap, button icon gap |
| `--ff-space-3` | `12px` | Compact card padding, sidebar item padding, table cell vertical padding |
| `--ff-space-4` | `16px` | Standard panel padding, form field stack gap, toolbar section gap |
| `--ff-space-5` | `20px` | Dialog body padding, inspector section separation |
| `--ff-space-6` | `24px` | Page section padding, dashboard grid gap, empty-state padding |
| `--ff-space-8` | `32px` | Major layout group spacing |

### Control & Layout Dimensions

- **Primary / Secondary Buttons**: `28px` (`sm`, canvas/table actions), `32px` (`md`, default UI), `36px` (`lg`, auth/dialog submit).
- **Text Inputs / Selects**: `32px` standard height (`36px` in spacious forms); horizontal padding `10px`.
- **Top Application Bar**: `48px` fixed height (`1px` bottom border `#2D333B`).
- **Primary Navigation Sidebar**: `220px`–`240px` expanded, `56px` collapsed icon rail.
- **Node Configuration Inspector**: `380px` default (`340px` min, `520px` max resizable).
- **Viewport Lock**: Application shell and editor routes use `height: 100dvh; overflow: hidden` (never `100vh`) so mobile/browser chrome never causes viewport jumps.

---

## 2. Sharp Component Geometry

| Token | Radius | Components |
| --- | --- | --- |
| `--ff-radius-xs` | `2px` | Keyboard `<kbd>` chips, port connectors, status micro-tags, checkboxes |
| `--ff-radius-sm` | `4px` | Buttons, text inputs, selects, sidebar nav items, dropdown items, segmented controls |
| `--ff-radius-md` | `6px` | Workflow canvas nodes, dashboard cards, popovers, dropdown containers, toast banners |
| `--ff-radius-lg` | `8px` | Modals, dialogs, command palette (`Ctrl+K`), AI prompt composer container |

- **No Oversized Rounded Cards**: Never apply `rounded-xl`, `rounded-2xl`, or `rounded-3xl` (`>= 12px`) to cards, nodes, panels, or containers.
- **Borders Over Shadows**: Separate surfaces with `1px solid var(--ff-border-default)`. Reserve subtle dark shadows (`0 8px 24px rgba(0, 0, 0, 0.45)`) strictly for floating overlays (dropdowns, popovers, dialogs, command palette).
- **Badge Pills**: Keep status badges compact (`height: 20px`, `border-radius: 4px` or subtle pill `9999px` only for numeric count indicators).

---

## 3. Z-Index Layer Scale

Never invent arbitrary `z-[999]` values. Every layer maps to a documented tier:

| Layer | Value | Elements |
| --- | --- | --- |
| Canvas Grid & Edges | `0–10` | Dot grid (`0`), SVG edges (`5`), edge midpoint controls (`10`) |
| Canvas Nodes | `20–30` | Standard nodes (`20`), selected/dragging node (`30`) |
| Floating Canvas Controls | `40` | Zoom toolbar, minimap, execution mode banner |
| Docked Chrome | `50` | Top bar, sidebar, node inspector drawer, execution bottom drawer |
| Popovers & Dropdowns | `60` | Select menus, context menus, tooltips, autocomplete popups |
| Modals & Command Palette | `70` | Dialogs, confirmation modals, `Ctrl+K` command palette |
| Toasts & Alerts | `80` | Transient status notifications (top-right or bottom-right) |

---

## 4. Iconography (Lucide Standard)

- **Single Library**: Use `lucide-react` exclusively for interface iconography. Do not mix icon packs, do not use emojis as icons, and do not hand-draw generic UI SVG paths.
- **Standardized Sizes & Strokes**:
  - `14px` (`w-3.5 h-3.5`, `strokeWidth={1.75}`): inline badges, table actions, port indicators, compact buttons.
  - `16px` (`w-4 h-4`, `strokeWidth={1.75}`): sidebar nav, standard buttons, form prefixes, node headers.
  - `20px` (`w-5 h-5`, `strokeWidth={1.5}`): empty states, major section headers, integration category headers.
- **Alignment**: Always vertically center icons with adjacent single-line text; maintain `6px`–`8px` gap.

---

## 5. Mandatory UI States

Every data-driven component and screen must handle all four lifecycle states using a clean discriminated union (`idle | loading | error | success`), never overlapping boolean flags (`isLoading && isError`).

1. **Empty States**: Explain what belongs here in one concise sentence and provide a single primary action (`Create workflow`, `Add credential`, `Run test execution`). Keep centered inside a clean bordered container (`1px solid #22262C`).
2. **Loading States**: Render layout-matched skeletons (`#191C20` base with `#252A30` subtle shimmer/pulse, honoring `prefers-reduced-motion`). Avoid generic full-page circular spinners.
3. **Error States**:
   - Form fields: inline error message directly beneath input (`#F87171`), `12px`, `gap-1.5`.
   - View/panel fetch failure: inline alert banner with error details and explicit `Retry` button.
4. **Success States**: Confirm saved state via subtle inline status (`Saved` with check icon) or concise toast (`4s` auto-dismiss, never blocking actions).

---

## 6. Responsive Layout Rules

- **Primary Target**: Desktop workbench (`>= 1024px`).
- **Tablet / Narrow Desktop (`768px–1023px`)**: Left sidebar collapses to `56px` icon rail by default; node inspector overlays or docks cleanly at `340px`.
- **Mobile (`< 768px`)**: Multi-column dashboard grids collapse to `grid-cols-1`; sidebar converts to an accessible slide-over drawer; workflow canvas remains read/inspect-safe with bottom sheet inspector instead of cramped side-by-side panels.

---

## 7. Product-Specific UI Standards (All 9 Surfaces)

### 7.1 Main Application Shell & Sidebar
- **Structure**: Full-viewport `100dvh` flex/grid shell with a `48px` top bar and collapsible left sidebar (`228px` expanded / `56px` collapsed).
- **Top Bar**: Workspace switcher (left), breadcrumb or current workflow title + inline status/unsaved indicator (center-left), global `Ctrl+K` command trigger, active run indicator, and primary contextual action (right).
- **Sidebar**: Workspace navigation (`Dashboard`, `Workflows`, `Executions`, `Credentials`, `Templates` / `Catalogue`, `Settings`) at top; collapse toggle and user/account trigger pinned at bottom. Active item uses `--ff-surface-selected` background, `2px` left `#16B8A6` indicator bar, and `#E8ECEF` text.

### 7.2 Dashboard & Workspace
- **Purpose**: Operational overview of real workspace workflows, recent runs, and quick entry points—never decorative vanity charts or fake telemetry.
- **Layout**: Compact header with `New workflow` primary CTA; top summary strip of **real** workspace metrics (e.g., active workflows, runs in last 24h, failed runs requiring attention) using `1px` bordered stat tiles with tabular numbers; split or stacked list of recent workflows and recent failed/active executions.
- **Data Honesty**: If the workspace has zero runs or zero workflows, display structured empty states with direct creation actions—never populate mock percentages or synthetic graphs.

### 7.3 Workflow Editor & Node Canvas
- Prioritizes canvas legibility, orthogonal/bezier connection precision, unmistakable node state, and frictionless keyboard/mouse navigation.
- Full specification in [workflow-editor-ui.md](./workflow-editor-ui.md).

### 7.4 Node Configuration Panel
- Docked right-hand inspector (`380px` default, resizable) that opens on node selection without covering the selected node on canvas.
- Header shows node icon, editable node name, node type ID in Geist Mono, `Test step` button, and overflow/disable/delete actions.
- Organized into clean tabs (`Parameters`, `Input / Output`, `Settings`) with clear label-above-input forms, expression mode toggle (`Fixed` vs `Expression`), and inline schema/validation feedback.
- Detailed layout and expression rules in [workflow-editor-ui.md](./workflow-editor-ui.md).

### 7.5 Node Catalogue & Search
- Accessible via `+` canvas button, edge insertion `+`, or `Tab` / `/` shortcut.
- Features an instant autofocus search input (`32px`–`36px`), category filter chips (`Triggers`, `Actions`, `Logic`, `Transform`, `AI`, `Integrations`), and a keyboard-navigable list (`ArrowUp`/`ArrowDown`/`Enter`).
- Each catalogue row displays: `16px` Lucide or monochrome integration icon, crisp node name, and single-line description (no multi-paragraph descriptions or decorative badges).

### 7.6 Execution History & Execution Details
- **History Table**: Dense, sortable list with columns: Status icon + label, Workflow name, Trigger source, Execution ID (`Geist Mono`), Started timestamp, Duration (`tabular-nums`), and Actions (`Inspect`, `Retry`). Supports filter bar by status (`All`, `Succeeded`, `Failed`, `Running`) and workflow.
- **Execution Details View**: Header summary bar (run ID, status badge, total duration, trigger type, `Re-run` / `Open in editor` CTA) above a split pane: left step timeline (ordered node execution tree with per-step status and ms duration), right step inspector showing `Input`, `Output`, and `Error` in `JSON` / `Table` / `Raw` tabs with one-click copy.

### 7.7 Credentials & Integrations
- **List View**: Clean searchable table/grid of configured integrations showing service icon, credential label, connection type (`OAuth2`, `API Key`, `Webhook Secret`), `Used by N workflows`, last verified timestamp, and status (`Valid`, `Expired`, `Unverified`).
- **Create / Edit Modal**: Explicit security framing (`Encrypted at rest`), masked secret inputs with reveal toggle, inline `Test connection` button with real success/failure response, and zero raw secret re-display after save where write-only applies.

### 7.8 Settings & User Management
- **Navigation**: Left secondary vertical nav (`General`, `Members & Roles`, `API Keys`, `Environment Variables`, `Billing / Quotas`, `Appearance & Shortcuts`) paired with a `max-w-3xl` content column.
- **Forms**: Grouped into `1px` bordered sections with clear section titles, explicit Save/Discard state when dirty, and Danger Zone isolated at the bottom with `#F87171` border and explicit confirmation typing for destructive actions.
- **Members Table**: Email, role selector (`Owner`, `Admin`, `Editor`, `Viewer`), status (`Active`, `Pending invite`), last active, and remove/revoke action.

### 7.9 AI Workflow Generation Interface
- **Visual Restraint**: Uses the exact same `#191C20` / `#252A30` / `#16B8A6` Industrial Precision palette. **Strictly no purple/blue gradients, sparkle confetti, or glowing borders.**
- **Interaction Pattern**: Collapsible prompt drawer or inline command bar (`Generate workflow` / `Edit with AI`) containing:
  1. Multi-line prompt input with clear scope indicator (`New workflow` vs `Modify selected branch`) and example prompt chips.
  2. Explicit progress state while generating (`Generating structure...` with cancel action).
  3. **Structured Plan Diff Preview**: Lists proposed nodes, connections, and required credentials before touching the live canvas, with `Apply to canvas` (`#16B8A6`) and `Discard` actions.
  4. Honest fallback when generation fails or needs clarification—never silently drop broken nodes onto the canvas.

---

## 8. Explicit Anti-Patterns (Hard Bans)

Do not ship any FlowForge AI interface containing:

- Excessive gradients or purple/blue AI-themed gradients.
- Excessive glassmorphism (`backdrop-blur` over dense text or canvas nodes).
- Glowing borders everywhere or heavy colored drop shadows.
- Oversized rounded cards (`>= 12px` radius on standard containers).
- Emojis used as interface icons (replace with Lucide icons).
- Random decorative elements (dots, rotated labels, fake telemetry strips).
- Unnecessary or looping ambient animations.
- Fake analytics, synthetic sparklines, or fabricated workflow execution history.
