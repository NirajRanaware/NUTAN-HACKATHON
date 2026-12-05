# FlowForge AI Workflow Editor & Canvas UI

The workflow editor is FlowForge AI's primary workbench. Every visual and interaction choice here prioritizes **canvas clarity**, **precise node connections**, **readable execution states**, and **efficient node configuration**.

---

## 1. Editor Workspace Layout

The editor occupies `100dvh` with zero outer page scrolling (`overflow: hidden`):

1. **Top Editor Bar (`48px`)**:
   - Left: Back to Workflows button, editable workflow name (truncated with inline edit on click/Enter), dirty/saved state indicator (`Saved` / `Unsaved changes`).
   - Center: Mode switch (`Editor` | `Executions`) so users toggle between building and inspecting past runs in context.
   - Right: Active/Paused workflow toggle, `Run workflow` primary CTA (`#16B8A6` fill, `#111315` ink), `Save` button, and overflow actions (`Export JSON`, `Duplicate`, `Settings`).
2. **Left Node Catalogue Drawer / Trigger (`280px` collapsible or command overlay)**:
   - Can remain collapsed to maximize canvas area; opens quickly via `+` floating button, `Tab`, or `/` shortcut.
3. **Center Infinite Canvas (`flex-1`)**:
   - Background `#111315` with crisp `1px` dot grid (`#242930` at `16px` or `20px` intervals).
   - Bottom-left compact floating canvas controls (`#191C20`, `1px solid #2D333B`, `6px` radius): Zoom Out, Zoom Percentage (`tabular-nums`, click to reset `100%`), Zoom In, Fit View, Lock/Unlock Canvas, and Minimap toggle.
   - Bottom-center contextual bar (only when relevant): `Add Node (+)`, `AI Assist`, or active `Execution Replay` banner.
4. **Right Node Configuration Inspector (`380px–440px` docked, collapsible)**:
   - Opens automatically on node double-click or single-click when inspector pin is active; never floats over the selected node.

---

## 2. Node Anatomy & Visual Hierarchy

Nodes are precision engineering units—not bloated mini-forms. Keep standard node width between `220px` and `260px` (`border-radius: 6px`, `background: #191C20`, `1px solid #2D333B`).

### Node Structure

1. **Header (`36px–40px` height, `border-bottom: 1px solid #22262C`)**:
   - Left: `16px` category/service icon inside a subtle `24px × 24px` `#252A30` square badge (`4px` radius).
   - Center: Node title (`13px`, weight `500`, `#E8ECEF`, single-line truncated).
   - Right: Single execution/validation status icon (`Check`, `AlertCircle`, `Loader2`, `Slash`)—never clutter with multiple badges.
2. **Body (`8px 12px` padding, optional if self-explanatory)**:
   - Maximum 1–2 concise summary lines (`12px`):
     - Action/operation label in `#9CA5B0` (e.g., `Create Record`).
     - Key parameter preview in `Geist Mono` (`11px`, `#737C87` or `#9CA5B0`), e.g. `POST /v1/invoices` or `status === "paid"`.
   - Never embed multi-field inputs, JSON editors, or large tables inside canvas nodes.
3. **Ports / Handles**:
   - Positioned cleanly on left/right edges (horizontal flow default) or top/bottom if vertical mode is explicitly chosen; keep flow direction consistent across a workflow.
   - Visual handle size: `10px × 10px` (`2px` or full crisp circle with `1.5px` `#191C20` border and `#737C87` fill, turning `#16B8A6` on hover/valid target).
   - Hit target radius: minimum `20px × 20px` invisible interactive zone for effortless connection dragging.
   - Multi-output nodes (e.g., `If/Else`, `Switch`, `Try/Catch`) must render short mono port labels (`true`, `false`, `error`) directly beside each output handle.

### Node Visual States

- **Default**: `#191C20` background, `1px solid #2D333B`.
- **Hovered**: `1px solid #3E4652`, subtle `#1D2126` header lift.
- **Selected**: `1px solid #16B8A6` plus crisp `0 0 0 1px rgba(22, 184, 166, 0.35)` ring (no blurred neon glow).
- **Disabled / Bypassed**: `opacity: 0.65`, dashed `#2D333B` border, explicit `Bypassed` indicator icon.
- **Validation Warning / Unconfigured**: `1px solid #F59E0B` left accent bar or warning icon in header.
- **Running**: `1.5px solid #16B8A6` border, active status badge.
- **Succeeded**: `#34D399` check badge + compact mono duration chip (`142ms`) anchored cleanly below or in header.
- **Failed**: `1px solid #F87171` border, `#F87171` error badge, click opens inspector directly on Error tab.

---

## 3. Connections & Edge Precision

- **Path Geometry**: Smooth cubic bezier or clean rounded orthogonal routing (`1.5px` stroke width, `#3E4652` default).
- **Directional Clarity**: Subtle directional arrowhead (`6px`) at target port; crisp `2px` stroke in `#16B8A6` when hovered or selected.
- **Midpoint Quick-Insert**: Hovering an edge reveals a compact `20px × 20px` `+` button (`#252A30` fill, `1px solid #3E4652`, `#E8ECEF` plus icon) to insert a node directly inline without manual rewiring.
- **Branch Labels**: Small `#191C20` mono pills (`1px solid #2D333B`, `11px`) placed cleanly along conditional edges without overlapping sibling paths.
- **Execution Edge Telemetry**: Completed edges tint subtly (`#34D399` at `0.7` opacity) or carry a compact item-count pill (`12 items`) in Execution Replay mode; failed edges stop cleanly at the failing node.

---

## 4. Node Configuration Panel (Inspector)

When a node is selected, the right inspector renders a focused, predictable configuration workflow:

1. **Inspector Header**:
   - Service icon, inline-editable node display name, immutable node ID (`Geist Mono`, copyable), `Test step` secondary/accent action, and quick toggles (`Enable/Disable`, `Delete`).
2. **Primary Tabs**:
   - **Parameters**: Schema-driven form controls with labels above inputs (`12px` `#9CA5B0`), required markers, credential selector dropdown (with inline `+ New credential` action), and `Fixed | Expression` mode switch per supported field.
   - **Input / Output**: Split or sub-tabbed data view showing the real upstream payload entering the node (`Input`) and the real step result (`Output`) in `JSON`, `Schema`, or `Table` format. Show explicit empty state (`Run previous step or trigger workflow to inspect input data`) when no run exists—never fabricate sample JSON silently without marking it explicitly as mock test data.
   - **Settings**: Retry on fail, timeout (`ms`), continue-on-error toggle, and developer notes.
3. **Expression Fields**:
   - Clearly marked with `fx` or `{ }` toggle icon; uses `#14171A` background, `Geist Mono`, syntax coloring restrained to `#16B8A6` variables and `#E8ECEF` literals, and live evaluated preview strip directly beneath the input.

---

## 5. Node Catalogue & Search

- **Command / Drawer UX**: Instant focus on search input on open. Supports fuzzy matching on node name, integration, and action verbs (`send slack`, `http`, `webhook`, `filter`).
- **Grouping**:
  1. `Triggers` (Webhook, Schedule/Cron, Manual, App Event)
  2. `Core Logic` (If/Else, Switch, Loop, Merge, Wait, Error Handler)
  3. `Data & Code` (Transform, Set Fields, Code/JS, HTTP Request)
  4. `AI & Agents` (LLM Prompt, Structured Extract, Classifier, Tool Node)
  5. `Integrations` (Alphabetical / categorized external services)
- **Keyboard Selection**: `ArrowUp` / `ArrowDown` moves active highlight (`--ff-surface-selected`), `Enter` inserts node at canvas center or target edge, `Esc` closes catalogue and returns focus to canvas.

---

## 6. Execution Overlay & Run Inspector

- **Mode Clarity**: When inspecting a past or live run, display a crisp top canvas strip (`#191C20`, `1px solid #2D333B`) showing Execution ID (`Geist Mono`), status badge, started time, total duration, and `Back to Editor` button. Canvas mutations are locked (or explicitly warn before editing) during historical run inspection.
- **Bottom Execution Drawer (Collapsible)**:
  - Left column: Chronological node execution list with status icon, node name, and `tabular-nums` duration.
  - Right column: Selected step's `Input`, `Output`, `Logs`, and structured `Error` stack trace (with `Copy JSON` and `Copy error` buttons).

---

## 7. AI Workflow Generation Interface

The AI workflow assistant accelerates workflow authoring without disrupting Industrial Precision:

- **Placement**: Toggleable docked panel (`360px`) or centered `Ctrl+J` / `Generate` command composer (`8px` radius, `#191C20`, `1px solid #2D333B`).
- **Visual Rules**: Strictly `#191C20` / `#252A30` surfaces and `#16B8A6` accent buttons. Zero purple/blue gradients, zero animated neon borders, zero emoji sparkles.
- **Required Workflow**:
  1. User enters prompt (e.g., `When a GitHub PR opens, summarize the diff and post to Slack #eng-reviews`).
  2. Loading state displays deterministic progress (`Designing nodes and connections...`) with a `Cancel` button.
  3. Output renders as a **Plan Preview Card** listing: proposed trigger, ordered nodes, edges/branches, and missing credentials/inputs that require user configuration.
  4. User clicks `Apply to canvas` (inserts cleanly without overwriting unrelated existing nodes unless specified) or `Discard`.
  5. If the prompt is ambiguous or generation fails, show clear inline clarification or retry options.
