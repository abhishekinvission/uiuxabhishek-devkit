# Design system: extract tokens and components, then document

**Use for:** extracting design tokens and components from UI that already exists, and documenting the system. Capability `design-system`; owner `ui-designer`. In `audit` you return the value inventory only; in `plan` a proposal; in `implement` you write token and component files and migrate callers only within scope; nothing here commits or pushes. Extract what the project actually uses; don't impose a look or replace an existing system.

## Extract

### Outcomes
- A token set derived from values in use: colour roles, type scale, spacing, radius, elevation, motion durations and easings, breakpoints, z-index.
- Repeated UI patterns consolidated into components with defined props and variants.
- Callers migrated only within scope.

### Checks
- **Inventory first.** List every distinct colour, font size, spacing, radius and shadow value with how often it appears. Cluster near-duplicates (within about 2 px, or colours that look the same, roughly ΔE 2) and propose one value per cluster.
- **Fit the rules.** Spacing tokens land on the 8-point grid with 4 for tight details (rule 1); the type scale has at most about six sizes from no more than two families (rule 2). Report values that had to move.
- **Contrast in the tokens (rule 3).** Every semantic text and background pair passes 4.5:1, large text and UI components 3:1; record the ratio next to each pair.
- **Tiers.** Raw values, then semantic roles, then (optionally) component tokens. Components read semantic tokens only.
- **Names by role.** `text-muted`, `surface-raised`, `border-danger`; not `grey-500` at the semantic layer.
- **Extract only real patterns.** A component is pulled out when a pattern appears about three times or the user asks. Its props cover real variants, not imagined ones.
- **States and access (rules 6, 7).** Each component implements default, hover, focus, pressed, disabled, loading, empty and error where they apply, plus its keyboard and screen-reader behaviour; status variants carry an icon or text, not colour alone.
- **Touch size (rule 5).** Interactive component sizes meet 44 pt / 48 dp on touch platforms.
- **No silent visual change.** Migration keeps the rendered output identical except where a near-duplicate was merged on purpose; list each merge.

## Document

### Outcomes
A reference that lets someone build a new screen correctly, written where the project keeps docs (a component explorer, MDX pages, `DESIGN.md`):
- principles in a few lines, specific to this product;
- token tables (name, value, role, contrast where relevant);
- per component: purpose, anatomy, variants, states, do and don't, accessibility notes and a usage example.

### Checks
- Every documented token and component exists in code, and every example compiles or renders.
- Examples use real content (rule 8) and real labels (rule 10).
- Motion tokens state their reduced-motion behaviour (rule 9).
- "Don't" items explain why, in one line.

## Questions
- Where should tokens live: CSS custom properties, a theme file, or a tokens JSON for a build pipeline?
- Migrate callers now, or only provide the system?
- Where should the documentation go?

## Inputs and outputs
- **In:** the codebase's styles and components.
- **Out:** token file(s), component files, migration edits within scope, the value inventory with merge decisions, documentation files when documenting, and the [quality floor](quality-floor.md) report in `implement`.

## Worked example
Inventory found 23 spacing values. Clustered: 7, 8 and 9 px became 8; 14, 15 and 16 became 16; 22 and 24 became 24; a single 13 px gap became 12. Result: nine tokens from 4 to 96. Colours: four near-identical greys used for muted text merged into `text-muted`, at 5.6:1 on the main surface. The "pill" pattern appeared 11 times with three looks; one `Badge` component with `neutral`, `success`, `warning` and `danger` variants, each with an icon, replaced them.

## Hand-offs
- Publishing as a package: `packages` (`frontend-engineer`).
- Figma variables or libraries as the source: `figma-to-code` (`figma-translator`).
- Changing the system's look: the relevant `ui-designer` capability, such as [color.md](color.md), [typography.md](typography.md) or [refine.md](refine.md).
- Motion token feel: `animate`; physics: `fluid-motion` via [Apple Design](../apple-design/SOURCE_SKILL.md).

Rules: apply the ten design rules in [quality-floor.md](quality-floor.md); they win over this guide.
