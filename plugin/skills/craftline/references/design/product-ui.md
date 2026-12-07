# Product UI: dashboards, settings and dense data views

**Use for:** working product screens that people return to: dashboards, app UI, settings and data-dense views. Capability `product-ui`; owner `ui-designer`. In `audit` you return findings; in `plan` a written proposal; in `implement` you edit in-scope files; nothing here commits or pushes. The project's component library and tokens come first. No house style: density and look follow the product and its users.

## Outcomes
A returning user can find, compare and act quickly: a stable navigation frame, scannable data, predictable controls, and every data state designed.

## Checks
- **Task order.** The most-used numbers and actions sit top-start (top-left, or top-right in RTL) and above the fold. One primary action per screen or panel (rule 4); row actions are secondary.
- **Density on purpose.** Dense tables about 32–40 px per row, comfortable lists 44–56 px. Row heights and gaps on the 8-point grid (rule 1). Add a density toggle only if the product already has one. On touch, controls inside rows still meet 44 pt or 48 dp (rule 5).
- **Tables.** Numbers right-aligned in tabular figures, text left-aligned, units in the header ("Amount (EUR)"), sortable columns marked with an icon and an accessible sort state, a sticky header for long tables, row actions reachable by keyboard, no truncation without a tooltip or expand.
- **Dashboard cards.** Each states what the number is, the period and the comparison ("Paid invoices, May, +4 % vs April"). Up and down changes use an arrow and a sign, not only green and red (rule 7). About seven primary metrics per view at most.
- **Charts.** Labelled axes, a legend or direct labels, and a short text summary for screen readers. Series differ by more than hue. Contrast of marks 3:1 (rule 3).
- **Settings.** Grouped by what the user wants to achieve, not by implementation. Each setting has a label, its current value and one line on the consequence. Destructive settings sit apart and need confirmation. One save model per screen: instant or explicit, never mixed.
- **States (rule 6).** Every data region has loading (a skeleton shaped like the final layout), empty, partial, error and permission-denied states, and every control has its full state set.
- **Filters.** Active filters are visible with a one-click clear; the URL holds filters and sort where the stack allows.
- **Daily-use data screens.** "Make this work as data-dense app UI" asks for working structure, not a cleaner skin. Deliver, where the data supports it:
  - scannable tables with numbers right- or decimal-aligned in tabular figures;
  - sorting and filtering on the columns people actually compare;
  - status as text plus colour (and an icon where it helps), never a bare dot (rule 7);
  - totals or a summary row/strip so the user doesn't add up figures in their head;
  - a useful empty state that says why it's empty and offers the next action;
  - sticky headers on long tables;
  - density that still meets the touch-target and contrast rules (rules 3, 5).
- **Sample data (rule 8).** Any rows you add to show the design use realistic values, carry a visible "Sample" label in the UI, agree with existing totals (rows add up to the figure shown), and are listed in the reply to confirm; they never ship.
- **Real data (rule 8).** Design and test with realistic names, lengths and values, including 0, 1 and the maximum count, not "John Doe" and "1,000 USD".
- **Copy (rule 10).** Column headers and buttons are short and specific ("Export CSV", not "Go").

## Questions
- What are the top three tasks people come to this screen for?
- How many rows or items are typical, and what's the maximum?
- Do users mostly scan, compare or edit here?

## Inputs and outputs
- **In:** existing screens, data shapes (API types or sample payloads), the component library.
- **Out:** changed components and styles, notes on any data or API gap you found (for example "the API returns no previous-period value, so the comparison can't be shown"), and the [quality floor](quality-floor.md) report in `implement`.

## Worked example
An orders table with 14 columns that users scrolled sideways. Asked about tasks: find an order by customer, check status, refund. Kept six columns (order, customer, date, status, total, actions), moved the rest into a row expand. Status uses a label and icon ("Refunded" with a return arrow), not a coloured dot. Total right-aligned in tabular figures. Rows at 40 px; the refund action moved into the row menu, keyboard-reachable, with a confirmation.

## Hand-offs
- Table, pagination, filter and export mechanics: `reports` (`frontend-engineer`).
- Form behaviour and validation: `forms`, via [forms.md](../frontend/forms.md).
- Edge states in depth: `harden` (`ux-designer`), via [harden.md](harden.md).
- Slow rendering of large lists: `ui-performance` (`frontend-engineer`), via [ui-performance.md](ui-performance.md).
- Spacing and grid problems: [layout.md](layout.md).

Rules: apply the ten design rules in [quality-floor.md](quality-floor.md); they win over this guide.
