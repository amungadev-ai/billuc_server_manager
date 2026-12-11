# BSM Design System v0.1

The design system for **Billuc Server Manager (BSM)** — an infrastructure management dashboard that should feel professional, calm, precise, and approachable. Not a developer IDE, not a complicated hosting control panel: a restrained SaaS interface.

**Adapted from** *Design Spec — Master Baseline* (v1.0). Baseline class names and token semantics are preserved where components are shared, so baseline knowledge transfers directly.

## Confirmed M0 decisions

| Setting | Decision | Implementation |
|---|---|---|
| Appearance | **Bold** (default; `calm` optional) | Solid indigo primaries, 600-weight control labels, present borders, clear status color. `data-appearance="calm"` softens primaries/labels for dense admin contexts. |
| Density | **Compact** | `data-density="80"` scales spacing and control geometry to 80%; typography remains at its readable base size. |
| Theme | **Light + Dark** | `data-theme="light|dark"`, every color a semantic token. Light is default. |
| Design baseline | **BSM Design System v0.1** | This package. |

## Direction (one sentence)

Light background, white surfaces, dark readable text, indigo primary actions, subtle borders, and clear status colors — technical complexity stays behind the dashboard (see BSM documentation package, Document 03).

## Files

| File | Purpose |
|---|---|
| `tokens.css` | Semantic tokens: type scale, spacing, radius, control heights, motion, z-index, light/dark color themes, BSM status aliases, density, appearance. |
| `bsm.css` | Reset + components. References tokens only — no raw hex. |
| `bsm-styleguide.html` | **Self-contained living styleguide** (both CSS files inlined) with working Light/Dark, Bold/Calm, and density toggles, interactive components, and a Home-dashboard composition preview. Open it in any browser. |

## Quick start

```html
<link rel="stylesheet" href="tokens.css">
<link rel="stylesheet" href="bsm.css">
<html lang="en" data-density="80" data-theme="light" data-appearance="bold">
```

- **Theme:** set `data-theme` on `<html>`; default light, never rely on `prefers-color-scheme` alone if the user has chosen.
- **Density:** `data-density` = `80` (Compact, BSM default) / `90` (Dense) / `100` (Comfortable) / `110` (Spacious). Density scales spacing and control geometry only; it never reduces the type scale.
- **Appearance:** `data-appearance="bold"` (default) or `"calm"`.

## Token vocabulary (summary)

- **Surfaces:** `--bg` `--surface` `--surface-2` `--surface-3`; borders `--border` `--border-strong`
- **Text:** `--text` `--text-2` `--text-3` (tertiary = meta/placeholder only)
- **Primary:** `--primary` `--primary-hover` `--primary-soft` `--on-primary` `--focus` (indigo #4f46e5 light / #7c86ff dark)
- **Status:** `--success`/`-soft`, `--warning`/`-soft`, `--danger`/`-soft`, `--info`/`-soft`
- **BSM status aliases:** `--status-running|building|deploying|degraded|failed|offline|stopped` (+ `-soft`) — components use only these, so re-mapping state colors is a one-line change.
- **Contrast:** WCAG AA (body 4.5:1, UI 3:1). Never hardcode `#fff` on colored surfaces — use `--on-primary`/`--on-danger`.

## Status vocabulary (product-level)

| Chip class | Maps to | Use |
|---|---|---|
| `.chip--running` | success | App/container healthy and serving |
| `.chip--building` | info | Build/fetch in progress (pulses) |
| `.chip--deploying` | primary | Health-check/activation in progress (pulses) |
| `.chip--degraded` | warning | Working, but attention needed |
| `.chip--failed` | danger | Deployment/backup/etc. failed |
| `.chip--offline` | danger | Server/agent unreachable |
| `.chip` (plain) | neutral | Stopped / idle |

Chips are **always text + dot** — never color-only.

## Component inventory (v0.1)

Adapted from baseline: buttons (primary/secondary/soft/ghost/danger/plain, 32/40/48, loading/disabled states), links, fields/inputs/selects (custom + native), check/radio, switch, segmented control, tabs, badges, spinner/skeleton, tooltip, alerts, toasts, right drawer + bottom sheet, command palette, data table workbench (toolbar, selection + bulk bar, row menus, pagination), dropdown menus.

BSM additions: **app shell** (`.shell` — sidebar → icon rail ≤1080px → off-canvas ≤820px, sticky blurred topbar), **stat tiles + meters** (`.stat`, `.meter` with ok/warn/crit fills), **status chips** (`.chip--*`), **log viewer** (`.log`), **deployment timeline** (`.timeline`), **empty states** (`.empty`).

Explicitly **not** ported from the baseline (deferred until the screens need them): date-range picker, multi-select chip input, context menus, toggletips, data-table drag reordering, spec-bar. Nothing here prevents adding them later — they reuse the same tokens.

## Interaction & accessibility rules

- If it navigates it's an `<a>`; if it acts it's a `<button>`. Never `<div role="button">`, never `<a href="#" onclick>`.
- Focus: `:focus-visible` 2px outline + 3px soft ring, visible on both themes.
- Loading buttons: spinner replaces icon, label dims, width locked, `aria-busy="true"`, not clickable.
- Pressed: `translateY(1px)` — never scale. Disabled: opacity .45 + `cursor:not-allowed`.
- Inputs render ≥16px on ≤680px viewports (no iOS zoom). On touch/coarse-pointer and small viewports, buttons, navigation, form controls, and row actions retain ≥44px minimum targets.
- `prefers-reduced-motion` collapses one-shots; spinner/skeleton slow to ≥2.4 s. `forced-colors` supported.
- Icon-only buttons carry `aria-label` (+ tooltip in toolbars). Z-index only from the token scale (dropdown 60 … ctx 500).

## Responsive behavior

Baseline collapse points: dashboard 2-col → 1-col at 1200px; sidebar → icon rail at 1080px; sidebar → off-canvas drawer at 820px; inputs → 16px and table toolbars stack at 680px. Container max-width 88rem (1408px); auto-grids `repeat(auto-fit, minmax(...))`. Tables scroll inside `.tbl-wrap` — the page itself never scrolls horizontally (verified at 375px).

## M0 design-system closure

The following implementation corrections are part of the v0.1 baseline and must be retained by product screens:

- **Bold labels:** `.label` uses weight 600 under `data-appearance="bold"`; Calm explicitly uses 500.
- **Readable compact density:** density changes spacing and control geometry, not root typography. Compact dashboards therefore retain the base 16px body type and the defined 14px/12px supporting scale.
- **Touch targets:** coarse-pointer and small-screen controls, navigation, and row actions have a 44px minimum target. Desktop controls may remain compact.
- **Styleguide parity:** the self-contained HTML embeds the same token and component CSS as the standalone stylesheets; update all three together.

### M0 acceptance checks

- [ ] Bold is the default appearance; Calm remains an optional override.
- [ ] Compact (80) is the default density and does not scale down typography.
- [ ] Light and Dark themes both render using semantic tokens.
- [ ] Touch-sized controls meet the 44px minimum target rule.
- [ ] Styleguide theme, appearance, and density controls remain functional.
- [ ] At 375px viewport width, the page has no horizontal overflow.
- [ ] Reduced-motion and forced-colors behavior remains enabled.

**Chapter status:** design decisions and implementation baseline are closed for M0. Any further visual changes discovered during prototyping should be recorded as focused defects or deferred improvements, not a new design-system scope.

## Versioning

v0.1 — initial BSM adaptation (2026-12-11), with M0 readability and touch-target closure. Next candidates (v0.2): nav-item variants with badges refinement, empty-state illustration tokens, chart/tooltip tokens for metrics graphs, date-range picker if scheduling UI ships. Changes to tokens require updating `bsm-styleguide.html` (rebuild via `scripts/build_styleguide.py` in the workspace) so the styleguide stays the source of truth.
