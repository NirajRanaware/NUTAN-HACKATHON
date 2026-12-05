---
name: flowforge-design-engineer
description: "Visual identity, Industrial Precision design system, dark-theme tokens, product UI standards, motion timing, and accessibility rules for FlowForge AI. Use when designing, building, styling, refactoring, or reviewing any FlowForge AI interface, including the app shell, dashboard, workflow canvas, node inspector, node catalogue, execution history, credentials, settings, or AI workflow generator."
---

# FlowForge AI Design Engineering

FlowForge AI is an independent visual workflow automation platform engineered for developers and automation operators. Its interface follows **Industrial Precision**: dark-first, structurally disciplined, keyboard-native, and visually calm—drawing structural rigor from developer tools like Linear, Stripe, Vercel, and Raycast without copying their branding, layouts, or assets.

Combine this skill's visual system with sound frontend engineering (component composition, discriminated-union state machines, cleanup of listeners, and minimal client bundle overhead). Do not treat FlowForge AI like a marketing landing page or a decorative analytics dashboard.

## When to Use This Skill

Activate this skill whenever you:

- Design or build any FlowForge AI UI surface, view, or component.
- Configure Tailwind tokens, CSS variables, typography, or dark-theme surfaces for FlowForge AI.
- Implement or refine the workflow editor, node canvas, edges, node inspector, node catalogue, or execution debugger.
- Design or review AI workflow generation prompts, previews, credentials screens, or workspace settings.
- Audit an interface for contrast, keyboard navigation, motion discipline, or anti-pattern compliance.

## Reference System (Progressive Disclosure)

Consult the specific reference file matching your task before writing or reviewing UI code:

| Reference | Read When |
| --- | --- |
| [references/design-system.md](./references/design-system.md) | Defining layout structure, spacing, sharp component geometry, Lucide iconography, interactive states, or building any of the 9 FlowForge product surfaces |
| [references/color-system.md](./references/color-system.md) | Applying dark-theme palette tokens, borders, hover/focus states, semantic alerts, or workflow execution state colors |
| [references/typography.md](./references/typography.md) | Setting up Geist Sans and Geist Mono, type scales, tabular numbers, code/expression formatting, or UI copy rules |
| [references/animation-guidelines.md](./references/animation-guidelines.md) | Adding transitions, dropdowns, dialogs, sidebar collapses, node insertion motion, or checking canvas performance and reduced-motion rules |
| [references/workflow-editor-ui.md](./references/workflow-editor-ui.md) | Designing or implementing the workflow canvas, nodes, ports, edges, node configuration panel, node catalogue, execution overlay, or AI workflow generator |
| [references/accessibility.md](./references/accessibility.md) | Verifying WCAG 2.1 AA contrast ratios, keyboard shortcuts, canvas focus navigation, ARIA landmarks, screen-reader announcements, or reduced-motion fallbacks |

## Core Visual & Engineering Rules

1. **Dark-First Palette Lock**: Anchor every surface in `#111315` (app background), `#191C20` (surface), and `#252A30` (elevated surface), with `#E8ECEF` primary text, `#737C87` muted metadata, and restrained `#16B8A6` teal accent.
2. **Sharp, Precise Geometry**: Use `2px`–`8px` radii and crisp `1px` structural borders instead of heavy drop shadows or oversized rounded cards.
3. **Typography Discipline**: Use **Geist Sans** for interface text and **Geist Mono** (with `tabular-nums`) for expressions, node/execution IDs, durations, payloads, and shortcuts.
4. **Consistent Iconography**: Use **Lucide** (`lucide-react`) across all UI controls with standardized stroke widths (`1.75` default, `1.5` at `20px+`). Never use emojis as UI icons.
5. **Canvas Performance First**: Never animate layout properties (`width`, `height`, `top`, `left`), apply `backdrop-filter` blur inside canvas nodes, or add CSS transitions to pan/zoom transforms.
6. **Real States Only**: Every view and panel must implement explicit empty, loading (layout-matched skeletons), error (inline + recovery), and success states. Never invent fake analytics or fabricated workflow execution metrics.
7. **Strict Aesthetic Bans**:
   - No purple/blue AI-themed gradients.
   - No excessive gradients or glowing borders everywhere.
   - No excessive glassmorphism.
   - No unnecessary ambient/looping animations.
   - No decorative filler chrome.

## Pre-Flight Review Checklist

Before finalizing any FlowForge AI UI work, verify every item:

- [ ] Colors map strictly to semantic tokens in [color-system.md](./references/color-system.md); primary `#16B8A6` buttons use dark ink (`#111315`) text for WCAG AAA contrast.
- [ ] Typography uses Geist Sans / Geist Mono per [typography.md](./references/typography.md), with `tabular-nums` on all numeric telemetry.
- [ ] Component radii (`2px`–`8px`), spacing (`4px` grid), and Lucide icons follow [design-system.md](./references/design-system.md).
- [ ] All 9 product surfaces follow their surface-specific rules; workflow canvas rules match [workflow-editor-ui.md](./references/workflow-editor-ui.md).
- [ ] Transitions stay within exact duration budgets in [animation-guidelines.md](./references/animation-guidelines.md) and degrade cleanly under `prefers-reduced-motion`.
- [ ] Keyboard navigation, focus-visible rings, ARIA labels, and contrast pass [accessibility.md](./references/accessibility.md).
