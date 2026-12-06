# Animate: whether and where motion helps

**Use for:** animations, transitions, micro-interactions, hover effects and entrances: deciding which ones earn a place and specifying them. Design `animate` capability; owner `ui-designer`. **Mode caps the change:** `audit` lists findings, `plan` returns a motion table, `implement` builds motion with the project's existing animation approach (CSS, the platform's APIs or the library already installed). Nothing here commits or pushes. Springs, gestures, drag, momentum and sheets are out of scope here; see Hand-offs.

## Outcomes
- A motion plan: for each moving element, why it moves, the trigger, duration, easing and reduced-motion behaviour.
- In `implement`, motion built from the project's duration and easing tokens, cheap to render and never in the way.

## Checks
- **Motion explains a change (rule 9).** Every animation has a job: show cause and effect, keep spatial context between states, direct attention to something new, or confirm an action. Motion that is only decoration is cut.
- **Durations.** About 100 to 200 ms for small state changes (hover, press, toggle); 200 to 300 ms for elements entering or leaving; up to about 400 to 500 ms for large surface transitions. Exits run faster than entrances.
- **Easing.** Ease-out for entering, ease-in for leaving, ease-in-out for moving across the screen. No linear easing for movement (fine for opacity loops and progress). Keep durations and easings as tokens.
- **Cheap properties.** Animate `transform` and `opacity`; avoid animating `width`, `height`, `top` or `margin`. Entrances must not shift surrounding layout.
- **Hover is extra.** Nothing essential appears only on hover; hover effects are absent on touch (`@media (hover: hover)`), and the same information is reachable by focus and tap.
- **Reduced motion (rule 9).** Under `prefers-reduced-motion: reduce` (or Reduce Motion on iOS, remove animations on Android), replace movement, zoom and parallax with a short fade or an instant change, and keep essential feedback such as a pressed state or a progress indicator.
- **Never blocking.** Input works during animations; repeated clicks don't queue long sequences; staggered lists cap total time at about 300 ms however many items.
- **Safety.** Nothing flashes more than three times per second; auto-playing loops longer than 5 s get a pause control.
- **States first (rule 6).** Motion connects states that already exist; design the static default, focus, pressed and loading states before animating between them.

## Questions
- Does the product already have motion tokens or an animation library?
- The intended feel, only when it's a brand question (calm and steady vs quick and energetic).

## Inputs and outputs
- **In:** components and their states, existing motion tokens.
- **Out:** a motion table and the changed files:

| Element | Job | Trigger | Duration | Easing | Reduced motion |
| --- | --- | --- | --- | --- | --- |
| Toast | Confirms save | Save succeeds | 200 ms in, 150 ms out | ease-out / ease-in | Fade only |
| Filter panel | Keeps context | Toggle button | 250 ms | ease-out | Instant |
| Row added | Shows what's new | Item created | 300 ms highlight | ease-out | Static highlight |

## Hand-offs
- Springs, gestures, drag, swipe, momentum, interruptible transitions, sheets and drawers → `fluid-motion`, via [Apple Design](../apple-design/SOURCE_SKILL.md), for the physics.
- Animation jank or frame drops → [ui-performance.md](ui-performance.md) (frontend-engineer).
- Delight moments and a signature effect → [refine.md](refine.md), which decides where; this guide decides how they move.

## Worked example

**Card grid entrance.** Before: 24 cards slide up one by one with 100 ms stagger (2.4 s total), blocking clicks, and still slide under reduced motion. After: cards render in place; only content that arrives after load fades in over 200 ms with ease-out, the whole set inside 300 ms; under reduced motion they appear instantly. The layout no longer shifts, and the grid is clickable at once.

Rules: apply the ten design rules in [quality-floor.md](quality-floor.md); they win over this guide.
