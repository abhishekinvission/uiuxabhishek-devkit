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

**Rules every block inherits** (stated once here; each file repeats them in one line, not in full):

- **Project first.** Read the project's design system, tokens, component library, `DESIGN.md`/`PRODUCT.md` (if present) and nearby screens before proposing anything. Their values win over every number below; the numbers here are the fallback when the project has none, and the floor when the project's values fail accessibility.
- **Mode caps the change.** `audit` returns findings only; `plan` returns a written proposal; `implement` edits in-scope files; nothing here commits or pushes.
- **No house style.** No capability imposes a look (no default gradient, glass, dark theme, font or rounded-card aesthetic). Direction comes from the product, its users and its existing brand.
- **Accessibility is a hard floor.** WCAG 2.2 AA is the minimum for every output: a design choice that fails it is a defect, not a trade-off, whatever the brief says.
- **Questions are rationed.** Ask only questions whose answer changes the result, at most three at a time, and only after reading what the project already answers. With no answer and an instruction to proceed, take the safest documented default and say which one.
- **Findings format** (shared by every capability that reports): severity (**Critical**: blocks a task, loses data or fails WCAG A/AA in a core flow; **Major**: a task is slow, confusing or fails AA off the core flow; **Minor**: inconsistency or friction with a workaround; **Polish**: refinement), location (`path:line`, component or screen region), what is wrong, why it matters (the rule or user impact), the suggested fix.

### 2.0 Shared quality floor (any Design capability editing UI in `implement`/`deliver`)

- **Outcomes:** every changed screen still meets the floor below after the edit; the reply names what was checked and what could not be checked (for example, no browser available).
- **Checks:**
  - Contrast: body text ≥ 4.5:1; large text (≥ 24 px, or ≥ 18.7 px bold) ≥ 3:1; icons, input borders, focus indicators and chart marks that carry meaning ≥ 3:1 against their neighbours. Check both themes if the product has two.
  - Targets: interactive targets ≥ 24 × 24 CSS px with spacing (WCAG 2.5.8); aim for 44 × 44 px on touch surfaces (44 pt iOS, 48 dp Android).
  - Keyboard: every interactive element reachable by Tab in visual order, operable by Enter/Space (and arrows inside composite widgets), a visible focus indicator, focus never hidden behind sticky headers or overlays, no keyboard trap; dialogs move focus in and return it on close.
  - Semantics: real buttons for actions and links for navigation; every input has a programmatic label; icon-only controls have an accessible name; headings in order; images have meaningful alt text or are marked decorative.
  - Colour is never the only signal (errors, status, required fields, chart series also use text, icon or pattern).
  - States: each new interactive element has default, hover (pointer devices), focus-visible, active/pressed, disabled and, where relevant, loading, selected, error and empty states.
  - Text: body ≥ 16 px on the web (or the platform's default text style); zooming to 200 % and the WCAG 1.4.12 text-spacing overrides do not clip or overlap content; the layout reflows at 320 CSS px wide without horizontal scrolling (data tables and maps excepted).
  - Motion: honours `prefers-reduced-motion` (or the OS setting); nothing flashes more than three times per second; nothing auto-plays longer than 5 s without a pause control.
  - Consistency: values come from the project's tokens/scale; no new one-off colour, size or spacing value unless it is added to the system on purpose.
  - Content: no lorem ipsum, fake metrics or placeholder names left in shipped UI.
- **Questions:** none; the floor is not negotiable. If the project's own tokens fail it, report that and ask whether to fix the token or only the instance.
- **Inputs and outputs:** the changed files. Returns a short floor report: each check passed, fixed, or not verifiable (with why).
- **Hand-offs:** a failure outside the edited area goes into the reply as a mention, not a fix (surgical changes); a systemic accessibility problem → `design-audit` (design-auditor).

### 2.1 `design-new`: a new surface or visual identity

- **Outcomes:** a short written direction approved before building (who it's for, the one job of the surface, three concrete character words, the type pairing, the colour roles, the layout idea, one signature element); then a built, responsive screen in the project's stack that uses real or realistic content, meets the floor, and has every section justified by the page's job.
- **Checks:**
  - The direction is specific to this product: no "clean, modern, sleek" words; it would not fit a competitor unchanged.
  - One primary action per view, visible without scrolling at 360 × 640 and 1280 × 800; secondary actions visibly subordinate.
  - Clear hierarchy: a squint test (blurred screenshot) shows one dominant element, then a readable order.
  - At most two type families; a modular type scale; a 4- or 8-based spacing scale; one accent used for action and focus, not decoration.
  - Content sections each answer one visitor question (what is it, who is it for, why trust it, what does it cost, what next); none exist only as filler.
  - Images and illustrations are honest (real product, real people with permission, or clearly illustrative); no fake logos or testimonials.
  - Public pages: title, description and social preview are handled via the SEO route.
  - It passes the quality floor and the `ui-performance` budgets (hero image sized, fonts subset and preloaded or system-backed).
- **Questions:** the audience and the single action you want them to take; existing brand assets (logo, colours, fonts) that must stay; a reference you like or a competitor to avoid resembling; real copy or permission to draft it. Skip any question the brief or repository already answers.
- **Inputs and outputs:** a brief (or a conversation), brand assets, the stack and any design system. In `plan`: the direction document. In `implement`: new/changed component and style files, any new tokens added to the token source, and a reply listing changed files, the direction, and the floor report.
- **Hand-offs:** unclear users or flow → `ux-shape` (ux-designer) first; copy beyond headlines → `ux-copy`; motion beyond simple fades → `animate`, physics → `fluid-motion`; indexable page → `seo-metadata`; Figma source → `figma-to-code`; data-heavy app screens → `product-ui`.

### 2.2 `product-ui`: dashboards, settings and dense data views

- **Outcomes:** screens that let a returning user find, compare and act quickly: a stable navigation frame, scannable data, predictable controls and every data state designed.
- **Checks:**
  - Information order follows task frequency: the most-used numbers and actions sit top-left (or top-start in RTL) and above the fold.
  - Density chosen on purpose: row heights of about 32–40 px for dense tables, 44–56 px for comfortable lists; a density toggle only if the product already has one.
  - Tables: numbers right-aligned in tabular figures, text left-aligned, units in headers, sortable columns marked, sticky header for long tables, row actions reachable by keyboard, no truncation without a tooltip or expand.
  - Dashboards: each card states what the number is, the period and the comparison; charts have labelled axes, a legend or direct labels, and an accessible text summary; no more than about seven primary metrics in one view.
  - Settings: grouped by user goal not by implementation; each setting has a label, current value and a one-line consequence; destructive settings are separated and confirmed; save model (instant vs explicit save) is consistent across the screen.
  - Every data region has loading (skeleton matching final layout), empty, partial, error and permission-denied states.
  - Filters show active state and a one-click clear; the URL reflects filters and sort where the stack allows.
- **Questions:** the top three tasks users come to this screen for; how many rows or items are typical and the maximum; whether users mostly scan, compare or edit.
- **Inputs and outputs:** existing screens, data shapes (API types or sample payloads), the component library. Returns changed components and styles, plus notes on any data or API gap discovered.
- **Hand-offs:** table, pagination, filter and export mechanics → `reports` (frontend-engineer); form behaviour → `forms`; edge states → `harden` (ux-designer); slow rendering of large lists → `ui-performance` (frontend-engineer).

### 2.3 `ux-shape`: brief, users, flows and wireframes before visuals

- **Outcomes:** a design brief (problem, users and their context, success measure, constraints, out of scope); the primary flow and its key alternates as numbered steps or a diagram; low-fidelity wireframes or a structured screen inventory listing content and actions per screen; open questions and assumptions marked as such.
- **Checks:**
  - Each flow starts from a real trigger and ends at a clear outcome; every step has one main decision.
  - Steps counted: no step that only confirms what the user just did; no dead ends; every screen has a way back or out.
  - Error, empty, cancel and "come back later" paths are drawn, not just the happy path.
  - Entry points (deep link, notification, search, navigation) are listed.
  - Wireframes carry content priority, not styling: real labels, realistic data lengths, and no colour decisions.
  - Assumptions are distinguishable from facts; each has a way to validate it.
- **Questions:** who the primary user is and what they are trying to get done; what success looks like (a measurable change); hard constraints (platforms, deadlines, legal, existing flows that must not change).
- **Inputs and outputs:** a request, any research, analytics or support data, existing screens. Outputs a Markdown brief and flow, and wireframes as Markdown structure, ASCII or simple HTML, written where the user asks (no product code changes in `plan`).
- **Hand-offs:** visuals → `design-new` or `product-ui` (ui-designer); words → `ux-copy`; failure paths in detail → `harden`; first-run → `onboarding`; implementation of routing → `pages` (frontend-engineer).

### 2.4 `layout`: spacing, alignment, hierarchy and grid

- **Outcomes:** a screen whose grouping, alignment and emphasis read correctly at a glance, using the project's spacing scale and grid.
- **Checks:**
  - Every spacing value is on the scale (fallback: 4, 8, 12, 16, 24, 32, 48, 64, 96).
  - Proximity: space inside a group is smaller than space between groups (roughly 1:2 or more); equal items have equal gaps.
  - Alignment: content shares a small number of left edges (aim ≤ 3 per view); labels, inputs and buttons align to the same lines; optical alignment for icons and rounded shapes where needed.
  - Hierarchy: one focal point per view; emphasis is created by size, weight, position and space before colour; no more than three levels of emphasis visible at once.
  - Readable width: text columns 45–75 characters; content max-width set on wide screens.
  - Grid: a consistent column grid (for example 4/8/12 columns by breakpoint) with consistent gutters; components snap to it.
  - Use intrinsic CSS layout (flex, grid, `gap`, logical properties) over fixed widths and magic margins; RTL works.
  - Nothing overlaps or clips with long text or at 200 % zoom.
- **Questions:** usually none; ask only if two grouping readings are both plausible (which items belong together is a product question).
- **Inputs and outputs:** the screen or component files. Returns changed style/layout files and a short before/after of what was regrouped and why.
- **Hand-offs:** cross-breakpoint behaviour → `responsive`; too many elements to arrange well → `refine` (simplify); type sizing → `typography`.

### 2.5 `typography`: faces, scale, rhythm and readability

- **Outcomes:** a type system (families, a named scale, weights, line heights, letter spacing) applied through tokens, producing comfortable reading and a clear heading order.
- **Checks:**
  - Body text 16–18 px on the web (never below 14 px for any reading text; 12 px minimum for incidental labels); platform text styles on native.
  - A modular scale with a consistent ratio (about 1.125–1.333) and 5–8 steps; no ad hoc sizes.
  - Line height: body 1.4–1.6, headings 1.1–1.3, tighter as size grows; spacing in rem or the platform's scalable unit so user font scaling works.
  - Line length 45–75 characters for body, up to about 90 for wide reading layouts.
  - Two or three weights in use; at most two families (a second only with a clear role).
  - Headings step down visibly (each level distinct by size or weight) and match the HTML heading order.
  - All-caps only for short labels, with slight positive tracking; no all-caps paragraphs; no justified text on the web.
  - Numbers in tables and changing values use tabular figures.
  - Web fonts: `font-display` chosen deliberately, a metric-matched fallback to limit layout shift, only the weights and subsets used; licence permits web use.
  - Supports the languages shipped (glyph coverage, CJK and RTL line heights).
- **Questions:** whether brand fonts are fixed; which languages ship; whether the surface is mostly reading or mostly scanning.
- **Inputs and outputs:** current styles and tokens, brand guidelines. Returns token/style changes and a type scale table (step name, size, line height, weight, use).
- **Hand-offs:** font loading cost → `ui-performance` (frontend-engineer); iOS optical sizes and tracking detail → `ios` and `fluid-motion`'s typography notes only when the user asks for Apple-style type; hierarchy problems that are really layout → `layout`.

### 2.6 `color`: palettes, contrast and dark mode

- **Outcomes:** a palette expressed as roles (background, surface, text primary/secondary, border, accent, focus, success, warning, danger, info) mapped from raw scales through semantic tokens, passing contrast in every theme the product ships.
- **Checks:**
  - All text/background pairs meet 4.5:1 (3:1 for large text); UI components and focus rings 3:1; disabled states are exempt but must still be recognisable.
  - Accent reserved for action, selection and focus; semantic colours used only for their meaning.
  - Neutrals carry most of the interface; saturated colour limited to small areas unless the brand calls for more.
  - Each scale has enough steps (about 9–12) to give hover, pressed, subtle background and border variants without new hex values.
  - Colour-blind safety: states and chart series distinguishable by more than hue (lightness difference, labels or patterns); test against common deficiencies.
  - Dark mode is designed, not inverted: surfaces are dark greys rather than pure black, elevation shown by lighter surfaces, saturated colours desaturated or lightened to keep contrast without glare, images and shadows reviewed; theme follows the OS by default with a user override if the product has one.
  - Components read colours only from semantic tokens; no raw hex in components.
- **Questions:** fixed brand colours; whether dark mode (or high-contrast mode) is in scope; any meaning colours carry in the domain (for example red/green in finance, cultural meanings in target markets).
- **Inputs and outputs:** existing tokens, brand colours, the screens. Returns token changes, a role table with contrast ratios for each pair, and component edits that swap raw values for tokens.
- **Hand-offs:** documenting the palette → `design-system`; chart-specific palettes → `reports`; too much colour overall → `refine` (quieter).

### 2.7 `ux-copy`: interface words

- **Outcomes:** labels, buttons, messages, empty states, errors and helper text that are short, specific, consistent and in the product's voice.
- **Checks:**
  - Buttons start with a verb and name the outcome ("Save changes", "Delete project"), not "OK", "Submit" or "Yes"; confirmation dialogs repeat the action in the confirm button.
  - Errors say what happened, why if known, and how to fix it, in plain words, next to the problem; no blame, no codes alone, no "Oops".
  - Labels are nouns, visible (not placeholder-only), and use the user's vocabulary, not internal system names.
  - One term per concept across the product (a short glossary is produced if terms conflict).
  - Sentence case (unless the project's style guide says otherwise); front-load the key word; about 40–60 characters for helper text and two short sentences for messages.
  - Numbers, dates, currencies and plurals go through the project's i18n and formatting utilities; no string concatenation that breaks translation.
  - Accessible names match visible labels (WCAG 2.5.3); link text makes sense out of context.
  - Claims stay within the product's facts; no hype words.
- **Questions:** the voice (or an existing style guide); facts that a message needs but the code doesn't show (limits, timeframes, what support can do).
- **Inputs and outputs:** the screens or string files. Returns changed strings (in the i18n source when one exists) and a before/after table for anything substantive.
- **Hand-offs:** layout overflow from longer strings → `harden`; marketing headlines on new pages → `design-new`; form validation behaviour → `forms`.

### 2.8 `harden`: errors, loading, empty, long text, i18n and offline

- **Outcomes:** the UI behaves well under real data and real networks: every async region and input has its states designed and implemented, and nothing breaks with long, missing or translated content.
- **Checks:**
  - State matrix per data region: idle, loading, success, empty (first-use vs no-results vs cleared), partial, error (network, server, validation, permission, not found), stale/refreshing, offline. Each is visible and has a next step.
  - Loading: feedback within 100 ms of action; skeletons or placeholders matching final layout when waits pass about 1 s; progress with an estimate for waits over about 10 s; buttons show pending state and block double submission.
  - Errors: preserve user input; offer retry for transient failures; distinguish "you can fix this" from "we failed"; never show raw stack traces or IDs without context.
  - Content stress: test with very long names and words (40+ characters, unbroken URLs), empty and null values, single and huge counts (0, 1, 1,000,000), long translations (+30–40 % length, German or Finnish as a test), RTL scripts, emoji and combining characters.
  - Overflow handled by wrapping first, truncation with a full-text affordance second; `min-width: 0` and `overflow-wrap` where flex/grid children overflow.
  - i18n: no hard-coded strings, dates, numbers or currencies; logical CSS properties; icons with direction mirrored in RTL.
  - Offline and flaky networks: the UI says when it is offline, what still works and what will sync; queued actions are visible; reconnect resumes without duplicate submissions.
  - Status messages are announced to screen readers (live regions) without stealing focus.
- **Questions:** which failures are realistic for this feature (offline use, slow regions, large data); what the product promises when a save fails (retry, queue, discard).
- **Inputs and outputs:** components and their data calls. Returns changed components with the new states, plus a state-matrix table marking each cell covered, added or deliberately skipped.
- **Hand-offs:** retry, timeout and typed-error mechanics → `api` (frontend-engineer); form-level errors → `forms`; wording → `ux-copy`; tests for the states → `testing` (test-engineer).

### 2.9 `onboarding`: first-run and empty states

- **Outcomes:** a new user reaches the first meaningful result quickly; empty states teach and lead to one clear action; returning users are never forced through onboarding again.
- **Checks:**
  - The "first value" moment is named and the steps to it counted; each step either is required or is deferred.
  - Prefer learning by doing (sample data, templates, a guided first task) over tours; any tour is short (≤ 3–5 steps), skippable, resumable, and keyboard and screen-reader operable.
  - Ask for permissions (notifications, location, camera) in context when the feature needs them, with a sentence explaining why, never all at launch.
  - Empty states have: what this area is for, why it's empty, one primary action, and optionally a link to learn more. No-results states offer to clear filters or change the query.
  - Progress is persisted; skipping and dismissing are remembered per user.
  - Sign-up asks only for what the first session needs.
- **Questions:** the first-value moment for this product; which data or setup is truly required before use.
- **Inputs and outputs:** sign-up and first-run flow, empty screens. Returns changed screens/components and a step list showing before/after count to first value.
- **Hand-offs:** the overall flow → `ux-shape`; words → `ux-copy`; visual treatment of illustrations → ui-designer (`design-new` or `refine`); any tour motion → `animate`.

### 2.10 `responsive`: screen sizes, plus native adaptation

- **Outcomes:** the layout works from 320 px to large desktop (and, for native, across phone, tablet, foldable and orientation), with content priority preserved and input differences (touch, mouse, keyboard) respected.
- **Checks (web):**
  - Breakpoints come from content, starting mobile-first; verify at least 320, 375–414, 768, 1024, 1280 and 1440+ widths and in landscape.
  - No horizontal page scroll at 320 px; wide tables scroll within their own container or change to a stacked view.
  - Navigation adapts (bar → menu) without hiding primary actions; the same features are available at every size unless deliberately reduced.
  - Touch targets ≥ 44 px on coarse pointers (`@media (pointer: coarse)`); hover-only information also reachable by tap and focus.
  - Images use `srcset`/`sizes` or the framework's image component; art direction where crops change.
  - Use container queries for components placed in varying widths; fluid type with `clamp()` capped so zoom still works.
  - Safe-area insets respected on notched devices; the virtual keyboard does not cover the focused field.
- **Checks (native adaptation, `+native` signals):**
  - Use platform navigation patterns, not a shrunken web layout: tab bar/bottom navigation on phones, sidebar or navigation rail on tablets and large windows.
  - Respect safe areas, system bars and edge-to-edge insets; support both orientations unless the product forbids it.
  - Layouts react to window size classes (compact, medium, expanded), split view and foldable postures.
  - Text scales with the system font size setting up to the largest accessibility sizes without truncating key content.
  - Platform input: back gestures, keyboard avoidance, hardware keyboards and pointers on tablets.
- **Questions:** target devices and the smallest supported size; whether native screens share one design across platforms or follow each platform.
- **Inputs and outputs:** layouts and components. Returns changed styles/components and a viewport checklist with each width marked checked or not verifiable.
- **Hand-offs:** platform detail → `ios` / `android`; React Native, Expo or Flutter code structure → `cross-platform-native` (frontend-engineer); image and font weight → `ui-performance`.

### 2.11 `ui-performance`: feeling fast

- **Outcomes:** measured improvement on the slow interaction or metric, with before/after numbers from the same environment; no visual regressions.
- **Checks:**
  - Core Web Vitals at the 75th percentile: LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1. Measure first (lab and, where available, field data); name the device and network profile.
  - LCP: the hero element is discoverable in the HTML, correctly sized, prioritised (`fetchpriority`, preload where justified), not lazy-loaded; render-blocking CSS and fonts minimised.
  - CLS: width/height or `aspect-ratio` on media and embeds; reserved space for ads, banners and async content; font fallbacks metric-matched; no content inserted above what the user is reading.
  - INP and jank: long tasks over 50 ms broken up; animations use `transform` and `opacity` only; expensive work deferred, memoised or moved off the main thread; large lists virtualised (typically above a few hundred rows).
  - Perceived speed: immediate feedback on press, optimistic UI where rollback is safe, skeletons that match final layout, no spinners for waits under about 300 ms.
  - Weight: only the fonts, icons and code paths used; images in modern formats at the displayed size; third-party scripts reviewed.
- **Questions:** which interaction or page feels slow and on what device; whether there is field data or an agreed budget.
- **Inputs and outputs:** the page or component, a way to run it (dev server, build, profiler). Returns code changes and a table: metric, before, after, how measured. Never report numbers that were not measured.
- **Hand-offs:** visual trade-offs (removing a hero video, changing image crops) → ui-designer for approval; loading-state design → `harden`; animation feel → `animate`/`fluid-motion`; regression tests → `testing`.

### 2.12 `refine`: bolder, quieter, simplify, delight, signature effect, and polish

All moves work on an existing design, keep its content, routes and behaviour, stay inside the design system, and end with a before/after summary. Each starts with a short diagnosis (what is weak and where) and, for anything beyond small changes in `implement`, a one-paragraph direction the user can veto.

- **Bolder** (bland, bolder)
  - Outcomes: a clearer focal point and more character without losing usability.
  - Checks: increase scale contrast between heading and body (for example ≥ 2× size step); stronger weight contrast; one confident use of colour or imagery in the chosen area; more generous space around the focal element; remove timid duplicates of the primary action. Contrast and hierarchy must still pass the floor.
- **Quieter** (too loud, tone down)
  - Outcomes: calmer screen where the important things still stand out.
  - Checks: count competing emphasis (colours, badges, shadows, borders, bold text) and cut to one primary emphasis per region; reduce saturation and size of decoration; consolidate several primary buttons into one; replace boxes with spacing; keep focus and error colours untouched.
- **Simplify** (simplify, declutter)
  - Outcomes: fewer elements doing the same job, with nothing users need removed.
  - Checks: inventory every element and its purpose; merge duplicates, move rare actions into overflow menus, use progressive disclosure for advanced options; cut words by about a third where meaning survives; never remove a feature, field or route without the user's approval; list what moved where.
- **Delight** (delight, personality)
  - Outcomes: small, purposeful moments of character tied to the product's voice.
  - Checks: delight sits at success moments, empty states and transitions, never on the critical path or in errors; it can be ignored, never slows a task (adds ≤ about 300 ms), respects reduced motion and is not repeated so often it grates; copy stays honest.
- **Signature effect** (wow effect)
  - Outcomes: one memorable, product-specific visual moment (a hero treatment, a distinctive transition, an interactive illustration).
  - Checks: exactly one per surface; it reinforces what the product does; it has a static fallback for reduced motion, low-power devices and no-JS where relevant; it stays inside the `ui-performance` budgets (no CLS, no main-thread jank, LCP unchanged or better); it never hides content or controls.
- **Polish** (polish, final pass)
  - Outcomes: a ship-ready finish with every inconsistency closed.
  - Checks: values on the scale; identical components look identical; all states present; alignment and optical alignment; icon set, size and stroke consistent; copy proofread and consistent in case and terms; focus styles; dark mode and every breakpoint rechecked; no console errors from the UI; the full quality floor.
- **Questions:** which move if the request is vague ("make it better" → ask bolder, quieter or simpler, naming the likeliest); for signature effect, where it should live.
- **Inputs and outputs:** the screens. Returns changed files, a diagnosis list and the before/after summary; polish also returns a checklist marked done/not applicable.
- **Hand-offs:** "looks AI-generated" → `deslop`; any motion in delight or signature → `animate` for whether and where, `fluid-motion` for gesture and spring physics; performance cost of a signature effect → `ui-performance` (frontend-engineer); copy changes beyond trims → `ux-copy` (ux-designer).

### 2.13 `design-system`: extract tokens and components, and document the system

- **Outcomes (extract):** a token set (colour roles, type scale, spacing, radius, elevation, motion durations and easings, breakpoints, z-index) derived from the values actually in use; repeated UI patterns consolidated into components with defined props and variants; callers migrated only within scope.
- **Outcomes (document):** a reference that lets someone build a new screen correctly: principles in a few lines, token tables, each component's purpose, anatomy, variants, states, do/don't, accessibility notes and a usage example, written where the project keeps docs (Storybook, MDX, `DESIGN.md`).
- **Checks:**
  - Inventory first: list every distinct colour, size, spacing, radius and shadow value with counts; cluster near-duplicates (for example within 2 px or a ΔE of about 2) and propose one value per cluster.
  - Tokens are tiered: raw values → semantic roles → (optional) component tokens; components consume semantic tokens only.
  - Names describe role, not appearance (`text-muted`, not `grey-500` at the semantic layer).
  - A component is extracted only when a pattern appears at least about three times or the user asks; its API covers real variants, not imagined ones.
  - Each component documents and implements its states and its keyboard and screen-reader behaviour.
  - Every documented token and component exists in code; examples compile or render.
  - Migration does not change rendered output except where a near-duplicate was merged on purpose (listed).
- **Questions:** where tokens should live (CSS variables, a theme file, a tokens JSON for a pipeline); whether to migrate callers now or only provide the system; documentation location.
- **Inputs and outputs:** the codebase's styles and components. Returns the token file(s), component files, migration edits within scope, the value inventory with merge decisions, and documentation files when documenting.
- **Hand-offs:** publishing as a package → `packages` (frontend-engineer); Figma variables or libraries as source → `figma-to-code` (figma-translator); visual changes to the system's look → the relevant ui-designer capability.

### 2.14 `design-audit`: accessibility and UI quality, plus native audit

- **Outcomes:** a prioritised findings list (format above), a short summary (counts by severity, top three issues, overall state), the scope covered and what was not testable. No edits.
- **Checks (web):**
  - WCAG 2.2 A and AA success criteria relevant to the scope, with special attention to: text and non-text contrast (1.4.3, 1.4.11), keyboard access and focus order (2.1.1, 2.4.3), visible and unobscured focus (2.4.7, 2.4.11), target size (2.5.8), labels and names (1.3.1, 3.3.2, 4.1.2), headings and landmarks, error identification and suggestion (3.3.1, 3.3.3), reflow and resize (1.4.10, 1.4.4), text spacing (1.4.12), status messages (4.1.3), motion and flashing (2.3.1, 2.2.2), consistent help and redundant entry (3.2.6, 3.3.7), accessible authentication (3.3.8).
  - Screen-reader pass of the key flow (names, roles, states, reading order); keyboard-only pass of the key flow.
  - Run the project's automated accessibility checks (axe-based tests, lint rules) if present, read-only; note that automated tools catch only part of the issues.
  - UI quality: hierarchy, spacing consistency, state coverage, copy clarity, responsive behaviour, dark mode, design-system adherence.
- **Checks (native audit, `+native` signals):**
  - Screen reader labels, traits/roles and grouping (VoiceOver, TalkBack); focus order and custom actions for swipe-only gestures.
  - System font scaling up to the largest accessibility sizes; bold text and increased contrast settings; reduce motion and reduce transparency honoured.
  - Targets 44 pt (iOS) / 48 dp (Android); safe areas and insets; both orientations; hardware keyboard and switch control basics.
  - Platform conventions: back behaviour, navigation pattern, system sheets and alerts, permission prompts in context.
- **Questions:** the scope (whole app, a flow, a component) and target standard if not WCAG 2.2 AA; whether a running build is available.
- **Inputs and outputs:** code, a running URL or build, screenshots. Returns findings only, plus every command actually run with its result.
- **Hand-offs:** fixes → ui-designer (visual) or ux-designer (flows, copy, states) or frontend-engineer (semantics in engineering-owned code), via the head's plan; usability rather than compliance questions → `critique`.

### 2.15 `critique`: usability heuristics and goals

- **Outcomes:** an evidence-based critique: what works (briefly), the problems ranked by impact on the design's goal, each tied to a heuristic or principle and a concrete suggestion; a short list of the highest-leverage changes.
- **Checks:**
  - State the design's goal and primary user first; judge against them, not against taste.
  - Walk the primary task step by step as the target user, noting friction, uncertainty and errors.
  - Nielsen's ten heuristics: visibility of status, match with the real world, user control and freedom, consistency and standards, error prevention, recognition over recall, flexibility and efficiency, aesthetic and minimalist design, error recovery, help and documentation.
  - Visual hierarchy and scanning: does the eye land on the right thing first; is the primary action obvious.
  - Cognitive load: number of choices per decision, jargon, memory demands.
  - Trust and clarity: pricing, consequences of actions, data use made visible before commitment.
  - Separate opinion from evidence; mark each point as "breaks a heuristic", "risk worth testing" or "preference".
- **Questions:** the goal and audience if not stated; the stage (early concept vs near-ship) because it changes how deep to go.
- **Inputs and outputs:** screenshots, a running build, Figma frames or code. Returns findings in the shared format plus a "top 3 changes" list. No edits.
- **Hand-offs:** compliance issues → `design-audit`; flow redesign → `ux-shape` (ux-designer); visual fixes → ui-designer capabilities; copy → `ux-copy`.

### 2.16 `ios`: iOS conventions

- **Outcomes:** screens that feel native on iPhone and iPad: standard navigation, system components where they fit, and support for the system's accessibility and appearance settings.
- **Checks:**
  - Navigation: tab bar for 3–5 top-level destinations, navigation stacks with back on the leading edge and edge-swipe back preserved; modal sheets for focused tasks, with detents where partial height helps; no hamburger menu as primary navigation on iPhone.
  - Dynamic Type: use text styles, layouts that grow to accessibility sizes (switch horizontal rows to vertical stacks when needed); no fixed-height text containers.
  - Targets ≥ 44 × 44 pt; respect safe areas and the home indicator area.
  - SF Symbols (or the project's set) sized to adjacent text; system colours or semantic project colours that adapt to light, dark and increased contrast.
  - Standard controls behave as expected (switches for instant settings, pickers, context menus, swipe actions with an accessible alternative); destructive actions use the destructive role and confirm when not undoable.
  - Haptics used sparingly for confirmation and selection, never as the only feedback.
  - iPad: sidebar/split view, pointer and keyboard shortcuts, multitasking sizes.
  - VoiceOver labels and grouping; Reduce Motion and Reduce Transparency honoured.
- **Questions:** minimum iOS version (it changes which components exist); SwiftUI, UIKit or a cross-platform framework; whether the product follows platform style or a shared brand style across platforms.
- **Inputs and outputs:** Swift/SwiftUI/UIKit or cross-platform screens. Returns changed views/styles and notes on any deliberate deviation from platform convention.
- **Hand-offs:** gesture, spring and sheet physics, materials → `fluid-motion` (Apple Design); framework structure in React Native/Expo/Flutter → `cross-platform-native` (frontend-engineer); App Store assets → `store-release`; accessibility audit → `design-audit` (native).

### 2.17 `android`: Android conventions

- **Outcomes:** screens that feel native on Android phones, tablets and foldables, aligned with Material guidance and the project's own theme.
- **Checks:**
  - Navigation by window size class: bottom navigation bar on compact (< 600 dp), navigation rail on medium (600–840 dp), rail or drawer on expanded (≥ 840 dp); top app bar behaviour consistent.
  - System back and predictive back supported; no custom back that fights the system.
  - Edge-to-edge drawing with window insets handled for status, navigation and keyboard (IME) areas.
  - Targets ≥ 48 × 48 dp; text in `sp` so font scale works up to 200 %; layouts survive large font and display size.
  - Theme through Material colour roles (and dynamic colour if the product opts in) with the brand mapped into roles; light and dark themes.
  - Touch feedback (ripple or state layers) on every interactive element; elevation and state layers used consistently.
  - TalkBack: content descriptions, merged semantics for rows, custom actions for swipe gestures; focus order sensible with keyboard and D-pad where relevant.
  - Permissions requested in context with rationale; notifications have channels with clear names.
- **Questions:** minimum API level; Jetpack Compose, Views or a cross-platform framework; whether dynamic colour is wanted.
- **Inputs and outputs:** Compose/View or cross-platform screens. Returns changed composables/styles and notes on deliberate deviations.
- **Hand-offs:** cross-platform code structure → `cross-platform-native` (frontend-engineer); Play Store assets → `store-release`; native accessibility audit → `design-audit`; gesture physics → `fluid-motion` when the user wants that feel.

### 2.18 `animate`: whether and where motion helps

- **Outcomes:** a motion plan (which elements move, why, trigger, duration, easing, reduced-motion behaviour) and, in `implement`, motion built with the project's existing animation approach.
- **Checks:**
  - Every animation has a job: show cause and effect, preserve spatial context between states, direct attention, or confirm an action. Decoration alone is cut.
  - Durations: about 100–200 ms for small state changes (hover, press, toggles), 200–300 ms for elements entering/leaving, up to about 400–500 ms for large surface transitions; exits faster than entrances.
  - Easing: ease-out for entering, ease-in for exiting, ease-in-out for moving on screen; no linear easing for spatial movement; consistent tokens for duration and easing.
  - Animate `transform` and `opacity`; avoid animating layout properties; no layout shift from entrances.
  - Hover effects are enhancements only (nothing essential appears only on hover) and are absent on touch.
  - Reduced motion: replace movement with fades or instant changes; keep essential feedback.
  - Nothing blocks input while animating; repeated actions don't queue long animations; staggered lists cap total time (for example ≤ about 300 ms overall).
  - No flashing over three times per second; auto-playing loops have pause control after 5 s.
- **Questions:** whether the product has motion tokens or an animation library already; the intended feel only if it's a brand question (calm vs energetic).
- **Inputs and outputs:** components and states. Returns the motion table and changed files.
- **Hand-offs:** springs, gestures, drag, swipe, momentum, interruptible transitions, sheets and drawers → `fluid-motion` (Apple Design) for the physics; animation performance problems → `ui-performance` (frontend-engineer).

## 3. Proposed file structure for `references/design/`

One focused file per capability or small group. Each file opens with a one-line "Use for / owner / mode limits" header (as `deslop.md` does), then the Outcomes, Checks, Questions, Inputs and outputs, and Hand-offs from section 2, expanded with short worked examples. Sizes are estimates; the folder targets about 110 KiB and must stay under 150 KiB.

| File | Replaces route segment (capability ID) | Est. size |
| --- | --- | --- |
| `quality-floor.md` | the shared rule (loaded once for any Design edit in `implement`/`deliver`) | 5 KiB |
| `new-work.md` (entry file for new work: direction → build) | `design-new` (both the entry and its new-work file) | 8 KiB |
| `product-ui.md` | `product-ui` | 5 KiB |
| `ux-shape.md` | `ux-shape` | 4 KiB |
| `layout.md` | `layout` | 5 KiB |
| `typography.md` | `typography` | 5 KiB |
| `color.md` | `color` | 6 KiB |
| `ux-copy.md` | `ux-copy` | 4 KiB |
| `harden.md` | `harden` | 6 KiB |
| `onboarding.md` | `onboarding` | 3.5 KiB |
| `responsive.md` | `responsive` (web) | 5 KiB |
| `native-adaptation.md` | `responsive` (+native segment) | 4 KiB |
| `ui-performance.md` | `ui-performance` | 4.5 KiB |
| `refine.md` (bolder, quieter, simplify, delight, signature effect as sections) | `refine` (bolder, quieter, simplify, delight, wow effect segments) | 7 KiB |
| `polish.md` | `refine` (polish, final pass segment) | 3.5 KiB |
| `design-system.md` (extract, then a Document section) | `design-system` (both segments) | 5.5 KiB |
| `audit.md` | `design-audit` (web) | 7 KiB |
| `audit-native.md` | `design-audit` (+native segment) | 3.5 KiB |
| `critique.md` | `critique` | 4.5 KiB |
| `ios.md` | `ios` | 4.5 KiB |
| `android.md` | `android` | 4.5 KiB |
| `animate.md` | `animate` | 4.5 KiB |
| **Total** | | **≈ 109.5 KiB** |

Notes:

- `deslop` keeps `references/extensions/deslop.md`; `fluid-motion` keeps Apple Design. Neither moves.
- No file depends on scripts, hooks or tools, so the † adapter note is no longer needed for Design routes.
- `refine.md` holds all five moves in one file (each move is short and they share a diagnosis step); if it grows past about 9 KiB, split each move into its own file with the same route segments.
- Headroom of about 40 KiB is left for the maintainer's rules (section 4) and worked examples.

## 4. Abhishek's design rules
These take priority over the general guidance wherever they conflict, and apply in every design file. `quality-floor.md` states all ten in full; every other design file applies the relevant ones inline in its checks and ends with a one-line pointer to the full list.

1. Spacing on an 8-point grid (4 for tight UI details); no arbitrary values.
2. At most 2 typefaces per product, and a clear type scale of no more than about 6 sizes.
3. Text contrast at least WCAG AA: 4.5:1 for body text, 3:1 for large text and UI components.
4. One primary action per screen; everything else is secondary or tertiary.
5. Touch targets at least 44×44 pt on iOS and 48×48 dp on Android by default (not just as an aim).
6. Design every component in all its states: default, hover, focus, pressed, disabled, loading, empty and error.
7. Colour is never the only way to carry meaning; pair it with an icon or text.
8. Real content in shipped UI. In drafts and mockups, use realistic sample values (prices, names, numbers) clearly marked as samples, with a visible 'draft' or 'sample' label, and list every sample value for the user to confirm. Never ship sample values, and never use lorem ipsum.
9. Motion only when it explains a change, and always respect reduced-motion settings.
10. Copy is plain, short and specific; buttons say what happens ("Save changes", not "OK").

## 5. Approved additions (2026-12-06)
- **A. Prevent the generic machine-made look up front.** In `new-work.md`, `refine.md` and `polish.md`, before presenting any new design or refine result, run a self-check against the machine-made tells listed in Craftline's own `references/extensions/deslop.md` (decorative colour effects, typography tells, icon misuse, off-grid spacing, hype copy, fake-looking data, everything emphasised), and fix them before showing the result. Link to `deslop.md`; don't copy its text.
- **B. Visual verification.** In `quality-floor.md`: when a browser tool is available (for example Playwright), render the changed screen at least at 375 px and 1280 px wide (plus dark mode if the product has it), look at the screenshots, and fix visible problems before reporting done. When no browser is available, say "not visually verified" in the floor report. Never claim a visual check that didn't happen.
- **C. Worked examples** stay short, are written fresh, and are included in the 8-word overlap scan.
