# FlowForge AI Color System

FlowForge AI uses a calibrated, dark-first color system engineered for long engineering sessions, high-density node graphs, and unmistakable execution status differentiation. Color is functional: structural hierarchy comes from layered dark surfaces and `1px` borders, while `#16B8A6` teal is rationed for primary actions, active focus, and selected state.

---

## 1. Core Dark-Theme Palette

| Token | Hex | Role | Usage Rules |
| --- | --- | --- | --- |
| `--ff-bg-app` | `#111315` | App background | Root viewport, infinite workflow canvas substrate, recessed code/JSON wells |
| `--ff-bg-surface` | `#191C20` | Surface | Primary sidebar, top header bar, data tables, node bodies, inspector panels |
| `--ff-bg-elevated` | `#252A30` | Elevated surface | Popovers, dropdown menus, command palette, dialogs, hovered/selected cards, active tabs |
| `--ff-text-primary` | `#E8ECEF` | Primary text | Headings, active labels, node titles, primary form values, key table cells |
| `--ff-text-muted` | `#737C87` | Muted text | Secondary metadata, disabled hints, placeholder cues, timestamps, structural icons (see contrast rule below) |
| `--ff-accent-primary` | `#16B8A6` | Accent | Primary CTA buttons, active focus rings, selected node/edge indicators, active toggle tracks |

### Contrast-Safe Text Companion

Because `#737C87` against `#191C20` yields `4.04:1` and against `#252A30` yields `3.41:1`, use an intermediate secondary text token whenever small text (`< 14px` bold / `< 18px` regular) requires full WCAG AA `4.5:1` readability:

| Token | Hex | Role | Contrast vs `#252A30` |
| --- | --- | --- | --- |
| `--ff-text-secondary` | `#9CA5B0` | Secondary readable text | `~5.4:1` (AA Pass) — use for form helper text, descriptions, secondary table columns, node sub-labels |
| `--ff-text-inverse` | `#111315` | Inverse ink on accent | `7.48:1` on `#16B8A6` (AAA Pass) — mandatory text color on `#16B8A6` solid buttons and badges |

> **Critical Rule**: Never put `#FFFFFF` or `#E8ECEF` text on a solid `#16B8A6` background (`#FFFFFF` on `#16B8A6` is `2.49:1` and fails WCAG AA). Always use `--ff-text-inverse` (`#111315`).

---

## 2. Semantic Interface Tokens

### Surfaces & Interactive States

| Token | Value | Usage |
| --- | --- | --- |
| `--ff-bg-canvas-dot` | `#242930` | `1px` subtle canvas alignment dots on `#111315` |
| `--ff-bg-input` | `#14171A` | Recessed text inputs, expression fields, search inputs |
| `--ff-surface-hover` | `#20242A` | Row hover, sidebar item hover, ghost button hover |
| `--ff-surface-active` | `#2B3138` | Pressed row/button state, active toggle pill |
| `--ff-surface-selected` | `rgba(22, 184, 166, 0.10)` | Selected table row, active sidebar link tint, active catalogue item |
| `--ff-accent-hover` | `#1AD1BC` | Primary accent button hover |
| `--ff-accent-active` | `#129A8B` | Primary accent button pressed state |
| `--ff-accent-subtle` | `rgba(22, 184, 166, 0.14)` | Accent badge background, active node header tint, marquee fill (`0.08`) |

### Borders & Hairlines

| Token | Value | Usage |
| --- | --- | --- |
| `--ff-border-subtle` | `#22262C` | Table row dividers, internal node dividers, subtle grid splits |
| `--ff-border-default` | `#2D333B` | Cards, panels, inputs, default node frames, sidebar seam |
| `--ff-border-strong` | `#3E4652` | Hovered inputs, secondary button borders, active split-pane resize handle |
| `--ff-border-accent` | `#16B8A6` | Selected node border, focused input border, active tab underline |

### Focus & Disabled States

| Token | Value | Usage |
| --- | --- | --- |
| `--ff-focus-ring` | `#16B8A6` | `2px` solid `:focus-visible` outline |
| `--ff-focus-ring-offset` | `#111315` | `2px` outline-offset gap separating focus ring from dark surface |
| `--ff-bg-disabled` | `#171A1E` | Disabled input and button backgrounds |
| `--ff-text-disabled` | `#555C65` | Disabled labels and icons (only for explicitly disabled controls) |
| `--ff-border-disabled` | `#22262C` | Disabled control outlines |

---

## 3. Semantic Feedback Tokens

Keep feedback hues distinct from the `#16B8A6` brand accent so status alerts are immediately distinguishable from selection states.

| State | Foreground (`--ff-status-*`) | Subtle Surface (`--ff-status-*-bg`) | Border (`--ff-status-*-border`) | Usage |
| --- | --- | --- | --- | --- |
| **Success** | `#34D399` | `rgba(52, 211, 153, 0.12)` | `rgba(52, 211, 153, 0.32)` | Validated credentials, saved workflow, completed checks |
| **Warning** | `#F59E0B` | `rgba(245, 158, 11, 0.12)` | `rgba(245, 158, 11, 0.34)` | Unconfigured optional field, rate-limit caution, partial branch warning |
| **Danger** | `#F87171` | `rgba(248, 113, 113, 0.12)` | `rgba(248, 113, 113, 0.35)` | Execution errors, destructive confirmation, invalid expression syntax |
| **Info** | `#38BDF8` | `rgba(56, 189, 248, 0.12)` | `rgba(56, 189, 248, 0.30)` | Neutral system notices, webhook listening status, version notices |

For solid destructive buttons (`Delete workflow`, `Revoke key`), use `#DC2626` background with `#FFFFFF` text (`4.83:1` AA pass) and `#B91C1C` on hover.

---

## 4. Workflow Execution & Node State Tokens

Every node and execution edge must communicate state through both color and iconography/stroke styling—never color alone.

| Execution / Node State | Border / Edge Stroke | Indicator Fill / Tint | Text / Icon Color | Visual Treatment |
| --- | --- | --- | --- | --- |
| `idle` / `draft` | `#2D333B` | `#191C20` | `#9CA5B0` | Solid `1px` border, neutral node header |
| `disabled` / `bypassed` | `#2D333B` (dashed) | `#15181C` | `#737C87` | `opacity: 0.65`, dashed border, strike/slash icon |
| `queued` / `pending` | `#475569` | `rgba(148, 163, 184, 0.10)` | `#9CA5B0` | Clock icon, muted queued pill |
| `running` | `#16B8A6` | `rgba(22, 184, 166, 0.12)` | `#16B8A6` | Crisp `1.5px` `#16B8A6` border, active spinner/pulse indicator, animated dash on active edge |
| `waiting` (pause/approval) | `#38BDF8` | `rgba(56, 189, 248, 0.10)` | `#38BDF8` | Pause/hourglass icon, dashed cyan-blue edge |
| `succeeded` | `#34D399` | `rgba(52, 211, 153, 0.10)` | `#34D399` | Check icon badge + duration pill (`tabular-nums`) |
| `warning` (partial/unconfigured) | `#F59E0B` | `rgba(245, 158, 11, 0.10)` | `#F59E0B` | Triangle-alert icon, inline validation prompt |
| `failed` | `#F87171` | `rgba(248, 113, 113, 0.12)` | `#F87171` | Alert-circle / X icon, error badge + failed edge stroke |
| `cancelled` / `skipped` | `#3E4652` | `#191C20` | `#737C87` | Dashed edge at `0.5` opacity, slash/ban icon |

---

## 5. Accent Restraint & Prohibited Color Patterns

1. **One Accent Rule**: `#16B8A6` is reserved for primary actions, active navigation/selection, focus indicators, and active running telemetry. Do not apply `#16B8A6` as a large background fill for cards, sidebars, or banners.
2. **Banned Gradients**:
   - **Zero purple/blue/violet AI gradients** anywhere (including the AI workflow generator, badges, buttons, and empty states).
   - **Zero multi-stop decorative mesh gradients** behind dashboards or workflow canvases.
3. **Banned Glows**: Do not apply `box-shadow: 0 0 20px rgba(22, 184, 166, ...)` or neon edge halos across cards and nodes. Selected nodes use a crisp `1px` `#16B8A6` border plus at most a `0 0 0 1px rgba(22, 184, 166, 0.35)` precision ring.
4. **No Pure Black (`#000000`) or Pure White (`#FFFFFF`) Surfaces**: Keep backgrounds within `#111315`–`#252A30` and text within `#E8ECEF` so depth and legibility remain controlled.
