# Design core spec (Craftline 4.0.0)

Goal: Craftline's own design guidance for every design capability that today loads the bundled third-party design guide. Same capability IDs and user-facing signals; only the files they load change. Clean-room: written from general design knowledge, Craftline's own files, this inventory and the maintainer's rules.

## 1. Capability inventory (from SKILL.md's routing table only)

| ID | Owner | Signals (unchanged) | Purpose |
| --- | --- | --- | --- |
| `design-new` | ui-designer | new landing page, redesign, new visual identity, from scratch (+ public page, landing page, marketing site, website → SEO guide) | Design a new surface or a new visual identity from a brief to a built screen |
| `product-ui` | ui-designer | dashboard design, app ui, settings ui, data-dense ui | Design working product screens: dashboards, settings, dense data views |
| `ux-shape` | ux-designer | plan ux, design brief, user flow, wireframe | Shape the UX before visuals: brief, users, flows, wireframes |
| `layout` | ui-designer | spacing, alignment, visual hierarchy, layout, grid | Fix spacing, alignment, hierarchy and grid |
| `typography` | ui-designer | typography, font, headings, type scale, line height | Choose and tune type: faces, scale, rhythm, readability |
| `color` | ui-designer | color, palette, dark mode | Build and fix palettes, contrast and dark mode |
| `ux-copy` | ux-designer | ux copy, microcopy, labels, error message, button text | Write clear interface words |
| `harden` | ux-designer | edge cases, error states, loading states, i18n, long text, offline state, offline support, network failure | Make UI survive real conditions: errors, loading, empty, long text, i18n, offline |
| `onboarding` | ux-designer | onboarding, first-run, empty state | Design first-run experiences and empty states |
| `responsive` | ui-designer | responsive, mobile breakpoints, screen sizes (+ native app, ios, android, swiftui, react native, expo, flutter → native adaptation) | Adapt layouts across screen sizes and to native apps |
| `ui-performance` | frontend-engineer | slow ui, jank, layout shift, lcp | Make the UI feel fast: loading, layout shift, smoothness |
| `refine` | ui-designer | bland, bolder · too loud, tone down · simplify, declutter · delight, personality · wow effect · polish, final pass (deslop already Craftline's own) | Move an existing design: bolder, quieter, simpler, more delightful, a signature effect, a final polish |
| `design-system` | ui-designer | design tokens, extract components (+ document design system) | Extract tokens and components from existing UI, and document the system |
| `design-audit` | design-auditor | accessibility, a11y, wcag, contrast, keyboard navigation, ui audit (+ native app, ios, android, swiftui, react native, expo, flutter → native audit) | Audit UI for accessibility and quality, with findings by severity |
| `critique` | design-auditor | ux critique, heuristic review, design feedback | Critique a design against usability heuristics and its goals |
| `ios` | ui-designer | ios, swiftui, uikit | Apply iOS platform conventions |
| `android` | ui-designer | android, jetpack compose | Apply Android platform conventions |
| `animate` | ui-designer | animation, transition, micro-interaction, hover effect, entrance | Decide where motion helps and specify it; physics hands off to `fluid-motion` |
| (shared rule) | any design editor | every Design capability in `implement`/`deliver` | A quality floor loaded once for any UI edit |

`fluid-motion` routes to Apple Design, which stays unchanged; `deslop` is already Craftline's own (`references/extensions/deslop.md`).

## 2. Per-capability spec
*(written by the clean-room spec agent: for each capability, the outcomes it must produce, the checks it applies, the questions it asks, its inputs and outputs, and its hand-offs to Apple Design's motion guidance and to the agents)*

## 3. Proposed file structure for `references/design/`
*(written by the clean-room spec agent; total target ≤ 150 KiB)*

## 4. Abhishek's design rules
*(to be filled in by the maintainer; these rules take priority over the general guidance)*

1. …
2. …
3. …
