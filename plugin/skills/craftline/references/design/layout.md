# Layout: spacing, alignment, hierarchy and grid

**Use for:** a screen whose spacing feels off, whose parts don't line up, or where the eye has no clear place to land; requests about spacing, alignment, visual hierarchy, layout or grid. Design `layout` capability; owner `ui-designer`. **Mode caps the change:** `audit` lists findings, `plan` describes the regrouping, `implement` edits only the in-scope layout and style files. Nothing here commits or pushes. The project's spacing scale, grid and nearby screens come first; the numbers below are the fallback when it has none.

## Outcomes
- Grouping, alignment and emphasis read correctly at a glance: what belongs together looks together, and one thing clearly comes first.
- Every spacing and width value comes from the project's scale and grid.
- The layout survives long text, translation, RTL and 200 % zoom.

## Checks
- **Scale only (rule 1).** Spacing sits on an 8-point grid, with 4 for tight details such as icon-to-label gaps. Fallback scale: 4, 8, 12, 16, 24, 32, 48, 64, 96. A value like 13 px or 22 px is a defect unless the project defines it.
- **Proximity.** Space inside a group is clearly smaller than space between groups, about half or less (for example 8 inside a field group, 24 between groups). Items of equal rank get equal gaps.
- **Few edges.** Content in one view shares at most about three left edges. Labels, inputs and buttons start on the same lines. Nudge icons, play triangles and rounded shapes optically when the maths looks wrong.
- **One focal point (rule 4).** One element leads each view, usually the primary action or the key fact. Build emphasis with size, weight, position and space before reaching for colour. No more than three levels of emphasis visible at once.
- **Readable measure.** Body text columns run 45 to 75 characters; wide screens get a content max-width instead of edge-to-edge text.
- **Consistent grid.** Pick a column grid by breakpoint (for example 4, 8 and 12 columns) with fixed gutters, and snap components to it.
- **Intrinsic CSS.** Prefer flex, grid, `gap` and logical properties (`margin-inline-start`, `padding-block`) over fixed widths, absolute positioning and one-off margins. Spacing lives in the parent's `gap`, not on each child.
- **Stress.** Nothing overlaps or clips with long labels, at 200 % zoom, at 320 px wide, or in RTL. Flex children that hold text get `min-width: 0`.
- **Real content (rule 8).** Judge layout with realistic names, numbers and lengths, not short placeholder words that hide wrapping problems.

## Questions
Usually none. Ask only when two groupings are both plausible, because which items belong together is a product decision (for example, does "Billing email" sit with account details or with payment?).

## Inputs and outputs
- **In:** the screen or component files, the token or spacing source, a screenshot if available.
- **Out:** changed layout and style files, plus a short before/after list of what was regrouped, realigned or re-spaced and why. In `audit`, findings in the shared format (severity, location, problem, why, fix).

## Hand-offs
- Behaviour across breakpoints → [responsive.md](responsive.md).
- Too many elements to arrange well → [refine.md](refine.md) (simplify).
- Size and weight of text → [typography.md](typography.md).
- Colour used as the only emphasis → [color.md](color.md).

## Worked examples

**Settings card.** Before: title, three toggles and a "Save" button, every gap 16 px, so the button seems to belong to the last toggle. After: toggles 12 px apart inside their group, 32 px above the action row, the button aligned to the toggles' left edge. The group and the action now read as separate parts with no new colour.

**Pricing row.** Before: three plan cards with paddings of 20, 24 and 18 px and a heading that floats 40 px above them. After: all cards use 24 px padding on the scale, the heading sits 16 px above its supporting line and 48 px above the cards, and only the recommended plan gains weight through a larger price, not a louder border.

Rules: apply the ten design rules in [quality-floor.md](quality-floor.md); they win over this guide.
