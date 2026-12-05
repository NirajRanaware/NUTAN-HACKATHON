# FlowForge AI Typography

Typography in FlowForge AI is engineered for fast scanning across dense configurations, technical expressions, execution logs, and node graphs. The system pairs **Geist Sans** for all interface chrome with **Geist Mono** for machine-exact data.

---

## 1. Font Stack & Loading

| Role | Token | Font Family Stack |
| --- | --- | --- |
| Interface Sans | `--ff-font-sans` | `'Geist', 'Geist Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif` |
| Technical Mono | `--ff-font-mono` | `'Geist Mono', ui-monospace, 'SFMono-Regular', Menlo, Monaco, Consolas, monospace` |

### Loading Rules

- Load Geist Sans and Geist Mono via local package/assets (`geist/font` or `next/font`) or self-hosted `@font-face` with `font-display: swap`.
- Never load fonts via external `<link>` CDN tags in production builds.
- Never substitute Inter, Roboto, Space Grotesk, or decorative serif fonts for FlowForge AI interface views.

---

## 2. Type Scale

Use a compact, high-clarity scale tailored to desktop developer tooling (`16px` root).

| Token | Size | Line Height | Weight | Tracking | Usage |
| --- | --- | --- | --- | --- | --- |
| `--ff-text-page` | `20px` (`1.25rem`) | `28px` (`1.4`) | `600` | `-0.02em` | Top-level view headings (Workflows, Executions, Credentials, Settings) |
| `--ff-text-section` | `16px` (`1rem`) | `24px` (`1.5`) | `600` | `-0.015em` | Dialog titles, inspector panel headers, dashboard section headers |
| `--ff-text-card` | `14px` (`0.875rem`) | `20px` (`1.43`) | `500–600` | `-0.01em` | Card titles, workflow row titles, node header labels |
| `--ff-text-body` | `13px` (`0.8125rem`) | `20px` (`1.54`) | `400` | `0em` | Standard dense UI body, sidebar items, form inputs, table cells |
| `--ff-text-sm` | `12px` (`0.75rem`) | `16px` (`1.33`) | `400–500` | `0em` | Form helper text, secondary table metadata, node subtitles, branch edge labels |
| `--ff-text-xs` | `11px` (`0.6875rem`) | `14px` (`1.27`) | `500` | `0.02em` | Port labels, status pills, keyboard shortcut `<kbd>` chips, timestamps |

> **Display Heading Restraint**: FlowForge AI is an application workbench, not a marketing site. Avoid oversized hero headings (`>= 32px`) inside the product workspace.

---

## 3. Geist Mono Usage Rules

Use `--ff-font-mono` strictly for structured technical data so code and identifiers separate cleanly from prose:

- **Workflow & Execution Identifiers**: `wf_94k2m`, `exec_01J9X4...`, node IDs (`http_request_2`).
- **Expressions & Templates**: `{{ $json.customer.email }}`, `$now.toISO()`, filter formulas.
- **Payloads & Schemas**: JSON inspector trees, headers, query parameters, cron expressions (`0 */6 * * *`), webhook URLs.
- **Telemetry & Metrics**: execution durations (`142ms`, `1.84s`), HTTP status codes (`200 OK`, `429`), payload sizes (`14.2 KB`), zoom indicator (`100%`).
- **Keyboard Shortcuts**: `<kbd>` hints in menus, buttons, and the command palette (`Ctrl+K`, `Shift+D`).

### Tabular Numerals

Apply `font-variant-numeric: tabular-nums` on **every** numeric readout that aligns vertically or updates live:

- Execution table duration and timestamp columns.
- Live run elapsed timer.
- Canvas zoom percentage and node execution badges.
- Pagination counters and quota usage meters.

---

## 4. Hierarchy, Truncation & Microcopy

1. **Line Length**: Keep explanatory paragraphs, empty-state descriptions, and confirmation dialog copy within `max-w-[60ch]` (`~540px`).
2. **Single-Line Truncation**:
   - Workflow names, node titles, credential labels, and sidebar items must truncate cleanly (`overflow: hidden; text-overflow: ellipsis; white-space: nowrap`) rather than wrapping into messy multi-line blocks.
   - Always pair truncated titles with an accessible tooltip or full title in the inspector header.
   - Apply `min-w-0` on flex/grid parents so truncation works without pushing sibling controls off-screen.
3. **Label & Copy Tone**:
   - Write crisp, literal, technical UI copy: `Run workflow`, `Save changes`, `Webhook URL`, `Test step`, `No executions recorded`.
   - Avoid hype or AI-slop phrasing (`Supercharge`, `Unleash`, `Magic workflow`, `Seamless`).
   - Avoid em-dashes (`—`) in UI labels, tooltips, empty states, and error messages; use colons, periods, or plain hyphens (`-`).
   - Never use emojis in headings, sidebar items, node titles, status pills, or buttons.
4. **Error Copy Structure**: State what failed, why (if known), and the exact next action. Example: `Request timed out after 30s. Increase timeout in Settings or retry step.`
