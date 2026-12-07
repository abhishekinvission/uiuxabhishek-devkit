# New work: from a brief to a built screen

**Use for:** a new landing page, a redesign, a new visual identity or anything designed from scratch. Capability `design-new`; owner `ui-designer`. In `plan` the output is a written direction only; in `implement` you build in-scope files after the direction is approved; nothing here commits or pushes. Project facts first: existing brand assets, tokens, components and nearby screens beat every number below. There is no house style: the look comes from this product and its users, never from a default gradient, glass, dark theme, font or rounded-card aesthetic.

## Outcomes
1. **A direction, approved before building.** Short and concrete:
   - who the surface is for, and the one job it does;
   - the concept: what sets this product apart and what the visitor is deciding here, in two sentences; it picks the layout, not a stock template;
   - three character words that fit this product and no competitor unchanged;
   - the type pairing (at most two families) and the scale;
   - the colour roles: neutral base, one accent, semantic colours;
   - the layout idea in a sentence or a rough sketch;
   - one signature element the screen will be remembered by.
2. **A built, responsive screen** in the project's stack, using real or realistic content, meeting the [quality floor](quality-floor.md), with every section justified by the page's job.

## Checks
- **Specific direction.** Ban "clean", "modern", "sleek" and "minimal" as character words. A good set reads like "ledger-calm, exact, unhurried" for an accounting tool, not like an adjective cloud.
- **One concept, committed.** Pick a single idea that comes from this product (its material, its users' work, its promise) and carry it through type, layout and the signature element. A stack of generic template sections with the logo swapped is not a concept; if the layout would fit any competitor unchanged, go back to the concept.
- **One primary action (rule 4).** Visible without scrolling at 360 × 640 and 1280 × 800. Secondary actions are visibly lighter (outline or text style), never a second solid button of the same weight. On a pricing page the recommended plan holds the single primary action; the other plans' buttons are secondary, never the reverse.
- **No invented figures (rule 8).** Never present made-up prices, limits, percentages or claims as fact. Values you were not given become realistic sample values written into the HTML (a config object may mirror them, never replace them); the page shows a visible "Sample" or "Draft" label, never bracketed markers such as `[confirm: …]` or "TBD"; and every sample value is listed in the reply for the user to confirm before release.
- **Reuse before adding.** Use the project's existing components, classes and tokens first (its card and button patterns, say). Add a value only when nothing fits, scoped to the page or component, not the shared global stylesheet, unless the user asks to extend the design system; list new values in the reply.
- **Content without script.** Prices, plan limits, headings, main copy and primary actions sit in the HTML and read without JavaScript. Script only enhances: a billing toggle swaps prices already in the markup for the default period; never leave them empty for script to fill.
- **Hierarchy.** Blur a screenshot (squint test): one element dominates, then a readable order follows. If three things compete, pick one.
- **Type (rule 2).** No more than two families and about six sizes, from a consistent ratio (about 1.2–1.333). Body 16–18 px on the web.
- **Spacing (rule 1).** Every value on the 8-point grid, 4 for tight details. Space inside a group smaller than space between groups.
- **Colour (rules 3, 7).** One accent, used for action and focus, not decoration. Text pairs 4.5:1, large text and controls 3:1. Status never rides on colour alone.
- **Sections earn their place.** Each one answers a single visitor question: what is it, who is it for, why trust it, what does it cost, what do I do next. A section that answers none is filler; cut it. No empty shells: an FAQ without answers, a logo strip without logos or a feature list of headings only is left out and listed as a follow-up, not shipped blank.
- **Honest content (rule 8).** Real product screenshots, real people with permission, or clearly illustrative art. No invented logos, testimonials, user counts or round "10,000+" numbers. No lorem ipsum, even in a first build: draft realistic copy within the product's facts, label the page as a draft, and list drafted lines that need confirming in the reply.
- **Copy (rule 10).** Headlines say what the product does in plain words; buttons name the result ("Start free trial", "See pricing"), not "Learn more" everywhere.
- **States (rule 6).** Forms, buttons and any interactive block have all their states, including loading and error.
- **Motion (rule 9).** Only where it explains a change; reduced-motion fallback always.
- **Public pages.** Title, description and social preview go through the `seo-metadata` route.
- **Speed.** The hero image is sized and prioritised, fonts are subset and preloaded or system-backed, and the page stays inside the [ui-performance](ui-performance.md) budgets.

## Build order (in `implement`, after approval)
1. **Tokens first.** Reuse the project's existing colour roles, type scale, spacing steps and components; add only what is missing, as named values scoped to the page or component (the token source only when asked to extend the system).
2. **Structure at mobile width.** Build the sections in content order at 360 px with real copy; check the primary action is above the fold.
3. **Widen.** Add layout changes at the breakpoints the content needs, up to 1280 px and beyond; cap text columns at about 45–75 characters.
4. **States.** Hover, focus, pressed, selected, disabled, loading and error for every control, and empty or error versions for any data block. The result is a finished, working page: semantic landmarks and headings, native buttons and links, toggles and choices that work by keyboard and announce their state, and the recommended option as the only primary action.
5. **The signature element last,** so it can't distort the rest; give it a static fallback.
6. **Verify.** Run the [quality floor](quality-floor.md), including its visual check at 375 and 1280 px, then the self-check below.

## Self-check before presenting
Before you show the direction mock or the built screen, go through the machine-made tells in [deslop.md](../extensions/deslop.md) and fix every one you find: decorative colour effects, typography tells, icon misuse, off-grid spacing, hype copy, fake-looking data, and everything emphasised at once. Note in the reply which tells you caught and fixed, or "none found".

## Complete-page checklist
Before showing the result, alongside the self-check above, confirm the page type has every section it needs. Cut or swap one only for a stated reason, and list any you left out.
- **Every page:** existing components and tokens reused, new values scoped and listed; key content readable with JavaScript off.
- **Pricing:** usually three plans unless told otherwise; a clear comparison of what each includes; one primary action per plan (the recommended plan's is the solid one); an FAQ on billing, limits and cancelling; trust signals such as security, refund or support terms.
- **Landing:** a headline that says what the product does, with the primary action; how it works or key benefits; proof (screenshots, named customers, results with a source); an answer to the main objection; a closing call to action; a footer with legal and contact links.
- **Sign-up:** only the fields needed now, each labelled; password rules shown up front; a sign-in link for existing users; terms and data-use note; error, loading and success states; what happens next.
- **Settings:** groups by user goal with clear headings; current value and consequence for each setting; one save model with confirmation; a separated danger zone; a way back.

## Questions
Ask at most three, and only what the brief and repository don't already answer:
- Who is the audience, and what single action should they take?
- Which brand assets (logo, colours, fonts) must stay as they are?
- A reference you like, or a competitor you must not resemble?
- Real copy, or permission to draft it within the product's facts?

Told to proceed with no answers: keep existing brand assets, take the most likely audience from the repository, draft copy marked as draft, and say which defaults you chose.

## Inputs and outputs
- **In:** the brief or conversation, brand assets, the stack, any design system or `DESIGN.md`/`PRODUCT.md`.
- **Out in `plan`:** the direction document.
- **Out in `implement`:** new or changed component and style files, any new values (scoped, not inlined), and a reply listing changed files, the approved direction, the self-check result and the floor report.

## Worked examples
**A booking page for a small physiotherapy clinic.** Direction: for people in pain who want an appointment this week; job: book a slot. Words: "reassuring, practical, local". Type: one humanist sans for everything, a 1.25 scale with five sizes. Colour: warm off-white base, one deep teal accent for the booking button and focus ring. Layout: the next three free slots sit right under the headline, above the fold on a 360 px phone. Signature: a small hand-drawn map of the street the clinic is on. Self-check caught a stock-photo smiling doctor and a "Trusted by 1000+ patients" badge with no source; both removed.

**A redesign of a developer tool's home page.** The old page had three equal buttons ("Docs", "GitHub", "Get started"). Rule 4 gives one primary: "Install in 2 minutes" as the solid button; Docs and the repository become text links. The feature grid of nine icon cards became three sections, each with a real terminal snippet, because each answered one question a developer asks before trying the tool.

**A pricing page for a self-hosted backup tool, using the existing styles.** Concept: buyers are sysadmins sizing storage, and the product charges by protected server, not by seat; the visitor is deciding how many servers to cover. So the layout is a server-count stepper with a live total and one recommended tier below it, not three equal cards. Realistic sample prices are written into the markup for the default period (a `PRICING` object only mirrors them for the toggle), the page carries a visible "Sample pricing" label, and every price is listed in the reply to confirm. The FAQ keeps only the two questions the docs answer (restore limits, offline licences); "refund policy" is listed as a follow-up. The stepper is a labelled number input with buttons, the billing switch a radio group with a visible selected state, all styled from existing tokens. Self-check removed a "Save 40%!" badge with no source.

## Hand-offs
- Unclear users or flow: `ux-shape` (`ux-designer`) first, via [ux-shape.md](ux-shape.md).
- Copy beyond headlines and buttons: `ux-copy` (`ux-designer`).
- Motion beyond simple fades: `animate`; spring, gesture and sheet physics: `fluid-motion` via [Apple Design](../apple-design/SOURCE_SKILL.md).
- An indexable page: `seo-metadata` (`frontend-engineer`).
- A Figma source: `figma-to-code` (`figma-translator`).
- Data-heavy app screens: `product-ui`, via [product-ui.md](product-ui.md).
- Turning what you built into tokens and components: [design-system.md](design-system.md).

Rules: apply the ten design rules in [quality-floor.md](quality-floor.md); they win over this guide.
