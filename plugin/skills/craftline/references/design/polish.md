# Polish: the final pass before ship

**Use for:** "polish", "final pass" or "make it ship-ready" on a screen whose structure is already settled. Part of the `refine` capability; owner `ui-designer`. In `audit` you return the checklist with findings; in `implement` you fix in-scope files; nothing here commits or pushes. Polish closes inconsistencies; it does not redesign. If the screen needs a new direction, use [refine.md](refine.md) or [new-work.md](new-work.md) instead.

## Outcomes
A ship-ready finish with every inconsistency closed, and a checklist marking each item done or not applicable.

## Checks
- **Scale (rules 1, 2):** every spacing, size and radius value is on the project's scale; no stray 13 px or 18 px gaps.
- **Sameness:** identical components look identical everywhere (button heights, card padding, input borders).
- **States (rule 6):** default, hover, focus, pressed, disabled, loading, empty and error exist for every interactive element.
- **Alignment:** shared edges line up; icons and rounded shapes are optically centred, not just mathematically.
- **Icons:** one set, one size per context, one stroke width.
- **Copy (rule 10):** proofread; one case style and one term per concept; buttons name the result.
- **Content (rule 8):** no lorem ipsum, placeholder names, round fake numbers, unconfirmed sample values or leftover "Sample"/"Draft" labels in anything that ships; bracketed markers such as "[confirm: …]" or "TBD" never appear in the UI.
- **Focus and contrast (rules 3, 7):** visible focus on every control; contrast rechecked in every theme; meaning never by colour alone.
- **Breakpoints and themes:** every breakpoint and dark mode rechecked, not just the one you worked in.
- **Motion (rule 9):** durations and easings consistent; reduced motion honoured.
- **Console:** no errors or warnings caused by the UI.
- **Floor:** the full [quality floor](quality-floor.md), including visual verification or "not visually verified".

## Self-check before presenting
Run through the machine-made tells in [deslop.md](../extensions/deslop.md) as the last item and fix what you find. Polish is where small tells hide: an emoji used as an icon, one gradient left on a badge, a "seamless" in a tooltip.

## Questions
None normally. Ask only if fixing an inconsistency means choosing between two existing patterns that are both used widely ("cards use 12 px and 16 px radius equally; which is the standard?").

## Inputs and outputs
- **In:** the finished screens and the design system.
- **Out:** changed files and the checklist, for example: "Scale: 6 off-scale values fixed. States: disabled added to 2 buttons. Icons: n/a. Dark mode: rechecked, 1 border contrast fixed. Deslop: 1 emoji replaced."

## Worked example
A settings page before release: two save buttons at 36 px and 40 px height (unified to 40), the danger zone's red text at 3.9:1 (darkened to 5.1:1 and given a warning icon), "Signout" and "Log out" both used (unified to "Sign out"), and a missing loading state on "Save changes" added.

## Hand-offs
- Bigger visual moves: [refine.md](refine.md).
- Motion feel: `animate`; physics: `fluid-motion` via [Apple Design](../apple-design/SOURCE_SKILL.md).
- Systemic accessibility issues: `design-audit` (`design-auditor`).

Rules: apply the ten design rules in [quality-floor.md](quality-floor.md); they win over this guide.
