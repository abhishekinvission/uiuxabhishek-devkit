# UI performance: make the interface feel fast

**Use for:** slow pages, janky scrolling or animation, layout shift, slow largest paint and sluggish responses to taps or clicks. Part of the Design `ui-performance` capability; owner `frontend-engineer`. In `audit` measure and report only; in `plan` propose changes with expected gains; in `implement` edit in-scope code; never commit. Visual trade-offs need ui-designer approval. Never report a number that was not measured.

## Outcomes
- A measured improvement on the named slow interaction or metric, with before and after numbers from the same device, network profile and build.
- No visual regressions and no lost content or states.
- A short table: metric, before, after, how measured.

## Checks
- **Measure first.** Name the page, the interaction, the device and the network profile. Use lab tools and field data where the project has it. Targets at the 75th percentile: LCP 2.5 s or less, INP 200 ms or less, CLS 0.1 or less.
- **Largest paint (LCP).**
  - The hero image or headline is in the initial HTML, not injected later by script.
  - It is sized for its display slot, served in a modern format, given high fetch priority, and never lazy-loaded.
  - Render-blocking CSS and scripts are cut back; fonts are subset to the weights in use.
- **Layout shift (CLS).**
  - Every image, video and embed has width and height or `aspect-ratio`.
  - Space is reserved for banners, ads and content that arrives late.
  - Font fallbacks are metric-matched so text does not jump when the web font loads.
  - Nothing is inserted above what the user is reading unless they asked for it.
- **Responsiveness (INP) and jank.**
  - Break up main-thread tasks over 50 ms; defer non-urgent work; memoise or move heavy computation off the main thread.
  - Animate only `transform` and `opacity`; never width, height, top or left.
  - Virtualise long lists, usually once they pass a few hundred rows.
  - Debounce search-as-you-type and resize handlers.
- **Perceived speed.**
  - Show visual feedback within 100 ms of any press.
  - Use optimistic updates only where a rollback is safe and visible.
  - Skeletons match the final layout, so content does not jump when it arrives. That also covers the loading state in rule 6.
  - No spinner for waits under about 300 ms, since it only adds flicker. Show progress with an estimate for waits over about 10 s.
- **Weight.** Ship only the fonts, icons and code paths in use; split code by route; review every third-party script for cost.
- **Motion cost.** Reduced-motion users get the cheaper path too (rule 9); a heavy effect never runs where it is not seen.
- **Native apps.** Keep scrolling at the display's frame rate; avoid re-rendering whole lists on one item change; keep images decoded at display size.

## Questions
1. Which page or interaction feels slow, and on what device?
2. Is there field data or an agreed performance budget?

## Inputs and outputs
- **In:** the page or component and a way to run it (dev server, production build, profiler).
- **Out:** code changes and the metric table. If the app cannot be run, say so and give the likely causes as hypotheses, not results.

## Hand-offs
- Removing or changing visuals (hero video, image crops, a signature effect): ui-designer for approval.
- Loading, empty and error state design: `harden`.
- Animation feel: `animate`; springs and gestures: `fluid-motion` via [Apple Design](../apple-design/SOURCE_SKILL.md).
- Regression tests and performance checks in CI: `testing` (test-engineer).
- Responsive image setup: [responsive.md](responsive.md).

## Worked example
**Product page, LCP 4.1 s on a mid-range phone with a 4G profile.** The hero image was lazy-loaded and 2400 px wide, and a cookie banner pushed the page down after load. Changes: load the hero eagerly at high priority with `srcset` up to 1200 px, reserve the banner's height as a fixed overlay, and add a metric-matched font fallback. Measured again in the same profile: LCP 2.2 s and CLS from 0.24 to 0.02. Both runs and their settings are listed in the reply.

Rules: apply the ten design rules in [quality-floor.md](quality-floor.md); they win over this guide.
