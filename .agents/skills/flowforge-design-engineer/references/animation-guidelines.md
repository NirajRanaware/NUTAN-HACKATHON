# FlowForge AI Animation Guidelines

Motion in FlowForge AI communicates direct physical responsiveness and state transitions—never decoration. Every transition must feel instantaneous, tight, and deterministic, while keeping the workflow canvas locked at 60+ fps even with large graphs.

---

## 1. Duration & Easing Standards

| Interaction | Allowed Duration | Recommended Default | Easing | Properties |
| --- | --- | --- | --- | --- |
| **Button feedback** | `100–150 ms` | `120 ms` | `cubic-bezier(0.2, 0, 0, 1)` | `background-color`, `border-color`, `transform: scale(0.98)` on `:active` |
| **Hover transitions** | `120–180 ms` | `150 ms` | `cubic-bezier(0.2, 0, 0, 1)` | `background-color`, `border-color`, `color`, `opacity` |
| **Dropdowns & popovers** | `150–200 ms` | `160 ms` enter / `120 ms` exit | `cubic-bezier(0.16, 1, 0.3, 1)` | `opacity`, `transform: translateY(-4px) scale(0.98)` -> `none` |
| **Sidebar transitions** | `180–240 ms` | `200 ms` | `cubic-bezier(0.16, 1, 0.3, 1)` | `transform` or layout-contained rail transition (`200ms`) |
| **Dialogs & command palette** | `180–250 ms` | `200 ms` backdrop / `220 ms` panel | `cubic-bezier(0.16, 1, 0.3, 1)` | `opacity`, `transform: scale(0.97) translateY(4px)` -> `none` |
| **Node insertion** | `180–260 ms` | `220 ms` | `cubic-bezier(0.16, 1, 0.3, 1)` | `opacity: 0 -> 1`, `transform: scale(0.96) -> 1` |

### Easing Tokens

- `--ff-ease-out`: `cubic-bezier(0.16, 1, 0.3, 1)` — panels, dropdowns, dialogs, node insertions.
- `--ff-ease-snappy`: `cubic-bezier(0.2, 0, 0, 1)` — buttons, toggles, tabs, hover states.
- `--ff-ease-linear`: `linear` — strictly for active execution edge dash flow or determinate progress indicators.

---

## 2. Hardware Acceleration & Property Rules

- **Animate GPU-composited properties**: `transform` and `opacity` (plus lightweight color/border transitions on discrete UI controls).
- **Never animate layout-thrashing properties**: Do not transition `top`, `left`, `right`, `bottom`, `width`, `height`, `margin`, or `padding` on interactive elements inside scrolling lists or canvas nodes.
- **Avoid animating `box-shadow` continuously**: Transition border colors instead of expensive multi-layer shadow blurs.
- **Use `will-change` sparingly**: Only apply `will-change: transform` transiently during active drag/insertion if profiling proves a benefit; never attach `will-change` permanently to every node in a graph.

---

## 3. Canvas Performance Protection (Mandatory)

Workflow editors routinely render dozens or hundreds of nodes, SVG paths, and port handles simultaneously. Violations here cause visible frame drops:

1. **Zero CSS Transitions on Pan & Zoom**: Never attach CSS `transition` to the canvas viewport transform (`translate` / `scale`). Panning and wheel zooming must update synchronously per frame (`0ms` lag).
2. **Zero `backdrop-filter` Inside Canvas**: Do not apply `backdrop-blur` to workflow nodes, edge labels, or floating mini-toolbars that overlap moving nodes. Solid `#191C20` / `#252A30` surfaces maintain crisp legibility without GPU compositing stalls.
3. **Zero Node-Drag Transitions**: Disable `transform` transitions while a node is being dragged (`isDragging === true`) so cursor tracking never lags behind the pointer.
4. **Targeted Edge Animation Only**:
   - Idle edges must be static SVG paths (`stroke-dasharray: none`, zero animation).
   - Animate dash flow (`stroke-dashoffset`) **only** on edges currently carrying an active `running` execution.
   - Stop edge animations immediately when the execution completes, pauses, or fails.
5. **No Global Scroll Listeners**: Never use `window.addEventListener('scroll', ...)` for UI animations. Use `IntersectionObserver`, CSS transitions, or explicit component event handlers with strict `useEffect` cleanup.

---

## 4. `prefers-reduced-motion` Support

Every animation above `0ms` transform/motion must degrade cleanly when the user enables reduced motion:

- **CSS Media Query**:
  ```css
  @media (prefers-reduced-motion: reduce) {
    *,
    *::before,
    *::after {
      animation-duration: 0.01ms !important;
      animation-iteration-count: 1 !important;
      transition-duration: 0.01ms !important;
      scroll-behavior: auto !important;
    }
  }
  ```
- **JS / Motion Library Integration**: Check `useReducedMotion()` (or `window.matchMedia('(prefers-reduced-motion: reduce)')`) before running programmatic node insertion, fit-view camera eases, or edge dash animations.
  - Node insertion degrades to instant mount (`opacity: 1`, `scale: 1`).
  - Fit-view / center-canvas camera jumps instantaneously rather than animating pan/zoom.
  - Active `running` nodes display a static `#16B8A6` border + static status icon/label instead of pulsing or spinning indicators.

---

## 5. Forbidden Motion Patterns

- Continuous idle pulsing, floating, or breathing animations on cards, buttons, or AI prompt inputs.
- Bouncy spring overshoots (`scale(1.08)` -> `0.95` -> `1`) on developer controls or nodes.
- Staggered entrance delays on dense tables, execution logs, or node catalogue search results (search results must appear immediately).
- Full-screen blocking loading curtains when partial data or skeletons can render.
