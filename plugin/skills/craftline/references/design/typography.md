# Typography: faces, scale, rhythm and readability

**Use for:** choosing or tuning type: font families, heading levels, a type scale, line height, letter spacing and reading comfort. Design `typography` capability; owner `ui-designer`. **Mode caps the change:** `audit` lists findings, `plan` proposes a type system, `implement` edits tokens and in-scope styles only. Nothing here commits or pushes. Brand fonts and the project's existing type tokens win; the ranges below fill gaps and set the readability floor.

## Outcomes
- A type system expressed as tokens: families, a named scale, weights, line heights and tracking.
- Body text that is comfortable to read and headings whose order is obvious.
- Type that scales with user settings and covers every language the product ships.

## Checks
- **Two faces at most (rule 2).** One family is usually enough; a second needs a clear job (for example headings or code). Use two or three weights in total.
- **Small scale (rule 2).** About six sizes, built on one ratio between roughly 1.125 and 1.333. Name steps by role (`caption`, `body`, `title`, `display`), not by pixel value. Any size outside the scale is a defect.
- **Body size.** 16 to 18 px on the web, never below 14 px for text people read, 12 px only for incidental labels. On iOS and Android, start from the platform text styles so Dynamic Type and font scale work.
- **Line height.** Body 1.4 to 1.6; headings 1.1 to 1.3, tighter as size grows. Set sizes in `rem` (or `sp` on Android) so user scaling applies.
- **Measure.** 45 to 75 characters per body line, up to about 90 on wide reading layouts.
- **Heading order.** Each level is visibly distinct by size or weight and matches the HTML heading order; never pick a heading tag for its looks.
- **Case and alignment.** All caps only for short labels, with slight positive tracking (about 0.02 to 0.06 em). No all-caps paragraphs, no justified text on the web, body text left-aligned (start-aligned in RTL).
- **Numbers.** Money, counts, tables, timers and changing values use tabular figures (`font-variant-numeric: tabular-nums`). In columns, right-align numbers (or align on the decimal point when decimals vary) and keep the same number of decimals per column, so digits line up for comparison.
- **Spacing around type (rule 1).** Margins between headings, paragraphs and labels sit on the 8-point grid (4 for tight details); line heights that land on 4 px steps keep text and spacing in rhythm. Space above a heading is larger than below it, so it binds to its content.
- **Contrast (rule 3).** Secondary and muted text still reaches 4.5:1; light grey on white for "elegance" fails.
- **Web fonts.** Load only the weights and subsets used, choose `font-display` on purpose, add a metric-matched fallback to limit layout shift, and confirm the licence allows web use.
- **Languages.** Check glyph coverage, CJK line heights and RTL shaping for every shipped language.

## Questions
- Are brand fonts fixed, or open to change?
- Which languages ship?
- Is this surface mostly read (articles, docs) or mostly scanned (tables, dashboards)?

## Inputs and outputs
- **In:** current styles and tokens, brand guidelines, representative screens.
- **Out:** token and style changes plus a type scale table:

| Step | Size / line height | Weight | Use |
| --- | --- | --- | --- |
| `caption` | 13 / 18 px | 400 | metadata, timestamps |
| `body` | 16 / 24 px | 400 | paragraphs, form text |
| `subtitle` | 18 / 26 px | 600 | card and section labels |
| `title` | 24 / 30 px | 600 | page sections |
| `headline` | 32 / 38 px | 700 | page title |
| `display` | 40 / 46 px | 700 | landing hero only |

(An example only; derive the real table from the project.)

## Hand-offs
- Font loading cost and layout shift → [ui-performance.md](ui-performance.md) (frontend-engineer).
- iOS optical sizes and tracking → [ios.md](ios.md); Apple-style type detail only when asked, via `fluid-motion`.
- Hierarchy that is really a spacing problem → [layout.md](layout.md).

## Worked example

**Dashboard with eleven sizes.** The audit finds sizes 11, 12, 13, 14, 15, 16, 18, 20, 22, 28 and 36 px across one screen, in three families. Fix: one family plus a monospace for IDs, six scale steps, every old size mapped to its nearest step, numbers switched to tabular figures. The table columns stop jittering when values update, and heading levels become distinguishable without extra colour.

Rules: apply the ten design rules in [quality-floor.md](quality-floor.md); they win over this guide.
