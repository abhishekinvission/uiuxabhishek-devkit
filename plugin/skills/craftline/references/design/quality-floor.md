# Quality floor: the minimum every UI edit must meet

**Use for:** any Design capability that edits UI in `implement` or `deliver`; load it once per task, not once per capability. Owner: whichever agent makes the edit (usually `ui-designer` or `ux-designer`). In `audit` and `plan` it is a checklist only; nothing here commits or pushes. The project's design system and tokens come first, but they never go below this floor.

## The maintainer's ten design rules (these win)
These are the maintainer's rules. Where any other Craftline design guidance, or a generic number, disagrees with them, the rule wins.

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

## Outcomes
- Every screen you changed still meets the checks below after your edit.
- The reply carries a short floor report: each check marked passed, fixed, or not verifiable, with the reason.

## Checks
- **Contrast (rule 3):** body text 4.5:1 or more; large text (24 px and up, or about 18.7 px bold) 3:1; meaningful icons, input borders, focus rings and chart marks 3:1 against what sits next to them. Check every theme the product ships.
- **Targets (rule 5):** on the web at least 24 × 24 CSS px with spacing; on touch surfaces 44 × 44 (44 pt iOS, 48 dp Android).
- **Keyboard:** everything interactive is reachable with Tab in visual order and works with Enter or Space (arrows inside composite widgets); focus is always visible and never hidden under a sticky bar or overlay; no traps; a dialog takes focus when it opens and gives it back when it closes.
- **Semantics:** buttons for actions, links for navigation; every input has a programmatic label; icon-only controls have an accessible name; headings in order; images have useful alt text or are marked decorative.
- **Meaning (rule 7):** errors, status, required fields and chart series also use text, an icon or a pattern.
- **States (rule 6):** each new interactive element has default, hover (pointer only), focus-visible, pressed, disabled, and where it applies loading, selected, error and empty.
- **Text:** body at least 16 px on the web, or the platform's default text style; 200 % zoom and the WCAG 1.4.12 text-spacing overrides cause no clipping or overlap; the page reflows at 320 CSS px with no sideways scroll (data tables and maps aside).
- **Motion (rule 9):** honours `prefers-reduced-motion` or the OS setting; nothing flashes more than three times a second; anything that auto-plays past 5 s has a pause control.
- **Consistency (rules 1, 2):** spacing, sizes and colours come from the project's tokens and scale; reuse existing components, classes and tokens first. A new value is added on purpose, scoped to the page or component (the shared system only when asked), and listed in the reply, never dropped in as a one-off.
- **Content (rules 8, 10):** nothing that ships carries lorem ipsum, sample values, invented metrics or placeholder names. In drafts, show realistic sample values with a visible "Sample" or "Draft" label on the page, never bracketed markers such as "[confirm: …]" or "TBD" in the UI, and list every sample value in the reply for the user to confirm. Button labels name the result.
- **Fix what you touch:** a restyle, refine or quieter pass is not a reason to skip the floor. Inside the parts you edit, a clickable `div` or span becomes a real button or link that keyboards and screen readers reach, hype copy becomes plain and specific, and empty or meaningless blocks get real content or are removed and listed. Outside them, mention only (see Hand-offs); in `audit` and `plan`, report only.

## Visual verification
When a browser tool is available (for example Playwright), render each changed screen at least at **375 px** and **1280 px** wide, and in dark mode too if the product has one. Look at the screenshots, fix what is visibly wrong (overlap, clipping, cramped spacing, lost focus ring, unreadable text), then render again. When no browser is available, write **"not visually verified"** in the floor report. Never claim a visual check that didn't happen.

## Questions
None; the floor is not negotiable. If the project's own tokens fail it, say so and ask one question: fix the token everywhere, or only this instance?

## Inputs and outputs
In: the files you changed. Out: the floor report, for example:

> Contrast passed (light and dark). Targets fixed: the close icon grew from 20 to 44 px. Keyboard passed. Visual: 375 and 1280 rendered in light and dark, one heading wrap fixed. Reduced motion: not verifiable, no motion in scope.

## Hand-offs
- A failure outside the area you edited goes in the reply as a mention, not a fix; keep changes surgical.
- A systemic accessibility problem goes to `design-audit` (`design-auditor`).
