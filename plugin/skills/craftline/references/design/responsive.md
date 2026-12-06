# Responsive: one layout from the smallest phone to the widest screen

**Use for:** making a web layout work across screen sizes, breakpoints and input types. Part of the Design `responsive` capability; owner `ui-designer`. In `audit` report only; in `plan` write the proposal; in `implement` edit the in-scope layout and style files; never commit. The project's breakpoints, grid and tokens come first; the numbers here are the fallback. No house style: adapting a layout never changes its look. For native apps (iOS, Android, SwiftUI, React Native, Expo, Flutter) load [native-adaptation.md](native-adaptation.md) as well.

## Outcomes
- The layout holds from 320 CSS px up to large desktop, in portrait and landscape.
- Content keeps its order of importance at every size; the primary action stays easy to find (rule 4).
- Touch, mouse and keyboard users each get controls that suit their input.
- A viewport checklist in the reply, with each width marked checked or not verifiable.

## Checks
- **Start small.** Write base styles for the narrowest screen and add `min-width` media queries as content needs room. Put breakpoints where the content breaks, not at named devices.
- **Widths to verify:** 320, 375 to 414, 768, 1024, 1280 and 1440 or wider, plus one phone in landscape.
- **No sideways page scroll at 320 px** (WCAG 1.4.10). A wide table scrolls inside its own container with a visible edge cue, or turns into stacked cards. Maps and data grids are the allowed exceptions.
- **Navigation changes form, not content.** A top bar can become a menu button, but the main action stays outside the menu and every feature is still reachable unless the team chose to drop it.
- **Targets on touch.** Under `@media (pointer: coarse)` make every target at least 44 by 44 px; on fine pointers never go below 24 by 24 px with spacing (rule 5, WCAG 2.5.8).
- **No hover-only content.** Anything revealed on hover also opens on tap and on keyboard focus, and can be dismissed with Escape.
- **Images.** Use `srcset` and `sizes`, or the framework's image component, so phones never download desktop files. Use art direction (a different crop) when the subject would shrink to nothing. Always set width and height or `aspect-ratio` to avoid layout shift.
- **Components that live in many places** (a card in a sidebar and in a main column) use container queries, not viewport queries.
- **Fluid type** with `clamp()` is fine if the maximum is capped and the value includes a `rem` part, so browser zoom to 200 % still enlarges text (WCAG 1.4.4).
- **Spacing** stays on the 8-point scale at every size; shrink by stepping down the scale, never with arbitrary values (rule 1).
- **Readable lines.** Body text stays near 45 to 75 characters per line; set a content max-width on wide screens.
- **Safe areas and keyboards.** Respect `env(safe-area-inset-*)` on notched phones; make sure the on-screen keyboard does not cover the focused field or a sticky submit button.
- **Sticky headers** must not hide focused elements (WCAG 2.4.11); add `scroll-padding-top` equal to their height.
- **Contrast and states hold at every size** (rule 3, rule 6): a collapsed menu still has visible focus, hover and pressed states.
- **Orientation** is not locked unless the product truly needs it.

## Questions
Ask at most three, only if the project does not already answer them:
1. Which devices and smallest width must be supported?
2. Are any features meant to be reduced or hidden on small screens?
3. Is there an existing breakpoint set or grid to follow?

## Inputs and outputs
- **In:** layout and component files, the token or breakpoint source, screenshots if any.
- **Out:** changed styles and components, and a viewport checklist (width, result, notes). When a browser tool such as Playwright is available, render at 375 and 1280 px at least and look at the screenshots; otherwise write "not visually verified".

## Hand-offs
- For platform-specific behaviour on iOS or Android phones, read [native-adaptation.md](native-adaptation.md) together with [ios.md](ios.md) or [android.md](android.md).
- React Native, Expo or Flutter code structure: `cross-platform-native` (frontend-engineer).
- Image weight, font loading and layout shift: [ui-performance.md](ui-performance.md) (frontend-engineer).
- Spacing and grouping problems at one size: `layout`.

## Worked examples
**Pricing page with three plan columns.** At 320 px the columns squeezed to 90 px each and the feature list overflowed. Fix: stack the plans as cards below 720 px, keep the recommended plan first, and move the comparison table into a scroll container with a sticky first column. The "Start free trial" button keeps one style and position in every plan.

**Filter sidebar on a search page.** On phones the sidebar pushed results below the fold. Fix: under 1024 px the filters move into a sheet opened by a "Filters (3)" button that shows the active count in text, not just a coloured dot (rule 7). Focus moves into the sheet when it opens and returns to the button when it closes.

Rules: apply the ten design rules in [quality-floor.md](quality-floor.md); they win over this guide.
