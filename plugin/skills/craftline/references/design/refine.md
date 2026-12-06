# Refine: move an existing design

**Use for:** making an existing screen bolder, quieter, simpler, more delightful, or giving it one signature effect. Capability `refine`; owner `ui-designer`. The final pass lives in [polish.md](polish.md); a screen that looks machine-made goes to [deslop.md](../extensions/deslop.md). In `audit` you return the diagnosis only; in `plan` a written direction; in `implement` you edit in-scope files; nothing here commits or pushes. Every move keeps the content, routes and behaviour, and stays inside the project's design system.

## How every move starts
1. **Diagnose.** List what is weak and where (`path:line`, component or screen region), in a few lines.
2. **Direction.** In `plan`, the direction (one paragraph: what moves, what stays, why) is the output. In `implement` or `deliver`, a clear request ("make it bolder", "tone it down") is the approval: apply the move and state the direction in the summary. Stop to ask first only when the change would alter brand identity (logo, brand colour, typeface) or the request is genuinely ambiguous.
3. **Change**, then **self-check** (below), then report a before/after summary.

**Fix the floor in what you touch.** A restyle that leaves broken parts in place is not done. In every region you change: clickable `div`s or spans become real buttons (actions) or links (navigation) that Tab, Enter and screen readers reach; hype copy becomes plain, specific copy (rule 10); empty or meaningless blocks get real content, or are cut and listed in the summary if they serve no job (rule 8). Problems outside the regions you edit are mentions, not fixes; `audit` and `plan` only report them.

If the request is vague ("make it better"), ask one question: bolder, quieter or simpler? Name the likeliest one from what you see.

## Bolder (bland, bolder)
- **Outcome:** a clear focal point and more character, with usability intact.
- **Checks:**
  - Size contrast between the main heading and body of at least two steps on the scale, still inside about six sizes (rule 2).
  - Stronger weight contrast: a heavy heading against a regular body, not medium on medium.
  - One confident use of colour or imagery in the chosen area only; the rest stays neutral.
  - More room around the focal element, using larger steps of the 8-point scale (rule 1).
  - Remove timid duplicates of the primary action so one stands out (rule 4).
  - Contrast still passes after any colour change (rule 3).
  - Keep the project's own corner radius, spacing scale and type scale: emphasis comes from hierarchy, scale contrast and where colour sits, never from new values.

## Quieter (too loud, tone down)
- **Outcome:** a calmer screen where the important things still stand out.
- **Checks:**
  - Count competing emphasis per region: colours, badges, shadows, borders, bold text. Cut to one primary emphasis per region.
  - Lower the saturation and size of decoration; swap boxed cards for spacing where grouping still reads.
  - Several solid buttons become one primary and the rest secondary or text (rule 4).
  - Leave focus rings, error and warning colours untouched; quieter never means less accessible (rules 3, 7).
  - Loud copy counts as noise: replace hype words and exclamation marks with specific statements, and fix non-semantic controls and filler blocks in the same pass.

## Simplify (simplify, declutter)
- **Outcome:** fewer elements doing the same job, nothing users need removed.
- **Checks:**
  - Inventory every element and its purpose in a short table.
  - Merge duplicates; move rare actions into an overflow menu; put advanced options behind progressive disclosure.
  - Trim words by about a third where the meaning survives (rule 10).
  - Never remove a feature, field or route without the user's approval; list what moved where.
  - Anything moved into a menu keeps its keyboard access and accessible name.

## Delight (delight, personality)
- **Outcome:** small, purposeful moments of character in the product's own voice.
- **Checks:**
  - Place delight at success moments, empty states and transitions; never on the critical path and never in error messages.
  - It can be ignored, adds no more than about 300 ms to a task, and does not repeat so often it grates (for example once per session for a celebration).
  - Motion explains or rewards something and has a reduced-motion version (rule 9).
  - Copy stays honest and specific (rules 8, 10): "Invoice sent to Dana Okafor" beats "Woohoo, you rock!".

## Signature effect (wow effect)
- **Outcome:** one memorable visual moment tied to what the product does, such as a hero treatment, a distinctive transition or an interactive illustration.
- **Checks:**
  - Exactly one per surface; ask where it should live if that isn't obvious.
  - It reinforces the product's job; a generic floating blob does not.
  - A static fallback for reduced motion, low-power devices and no-JS where relevant (rule 9).
  - Inside the [ui-performance](ui-performance.md) budgets: no layout shift, no main-thread jank, LCP the same or better.
  - It never hides content or controls, and text over it keeps its contrast (rule 3).

## Self-check before presenting
Before you show any refine result, run through the machine-made tells in [deslop.md](../extensions/deslop.md) and fix what you find: decorative colour effects, typography tells, icon misuse, off-grid spacing, hype copy, fake-looking data, everything emphasised. A bolder or delight move is the easiest place to add these by accident. Report "tells fixed: …" or "none found".

## Questions
- Which move, if the request doesn't say (one question, likeliest named).
- For a signature effect, where it should live.
- Nothing else unless a change would remove or move something users rely on, or alter the logo, brand colour or typeface.

## Inputs and outputs
- **In:** the screens and their style files, the design system.
- **Out:** changed files, the diagnosis list, the self-check result and a before/after summary, plus the [quality floor](quality-floor.md) report in `implement`.

## Worked examples
**Quieter, an analytics overview.** Diagnosis: seven coloured badges, a shadow on every card, three solid buttons in the header. Change: badges reduced to two meaningful ones (each with an icon and label), cards separated by 24 px gaps instead of shadows, "Export" kept as the single primary and "Share" and "Filter" made secondary. The red overdue badge stayed exactly as it was. In the same pass, a clickable card `div` became a link, "Insane growth!" became "Revenue up 6 % since March", and an empty "Insights" panel was cut and listed in the summary.

**Bolder, a plain pricing section.** Diagnosis: heading at 20 px over 16 px body, three identical plan cards. Change: heading to 40 px bold, the recommended plan gets the accent border and a "Most teams pick this" label, the other two go neutral. Self-check removed a gradient text effect added in the first draft.

## Hand-offs
- Looks AI-generated: `deslop`, via [deslop.md](../extensions/deslop.md).
- Any motion in delight or a signature effect: `animate` for whether and where; gesture and spring physics: `fluid-motion` via [Apple Design](../apple-design/SOURCE_SKILL.md).
- Performance cost of a signature effect: `ui-performance` (`frontend-engineer`).
- Copy changes beyond trims: `ux-copy` (`ux-designer`).
- Spacing or grid problems underneath: [layout.md](layout.md).

Rules: apply the ten design rules in [quality-floor.md](quality-floor.md); they win over this guide.
