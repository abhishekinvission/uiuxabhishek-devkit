# UX shape: brief, users, flows and wireframes

**Use for:** planning the UX before any visuals: a design brief, a user flow, wireframes. Capability `ux-shape`; owner `ux-designer`. In `plan` the output is documents only, with no product code changes; in `implement` you write the brief, flow and wireframes where the user asks; nothing here commits or pushes. Read existing screens, research and analytics first; the project's facts beat assumptions.

## Outcomes
- **A brief:** the problem, the users and their context, a measurable success signal, constraints, and what is out of scope.
- **Flows:** the primary flow and its key alternates as numbered steps or a simple diagram.
- **Wireframes or a screen inventory:** per screen, the content and actions in priority order.
- **Open questions and assumptions,** marked as such.

## Checks
- **Real start and end.** Each flow begins from a real trigger (an email, a deadline, a notification) and ends at a clear outcome. Each step has one main decision.
- **No waste.** No step that only confirms what the user just did; no dead ends; every screen has a way back or out.
- **Beyond the happy path.** Error, empty, cancel and "come back later" paths are drawn.
- **Entry points listed:** deep link, notification, search, navigation.
- **One primary action per screen (rule 4)** is named in the wireframe; others are marked secondary.
- **Content, not styling.** Real labels and realistic data lengths (rule 8); no colour or font decisions. Labels already follow rule 10: "Send invoice", not "Submit".
- **States noted (rule 6).** Each screen lists its loading, empty and error versions, even as one line.
- **Facts vs assumptions.** Each assumption has a way to check it (an analytics query, five user interviews, a support-ticket count).

## Questions
- Who is the primary user, and what are they trying to get done?
- What does success look like, as a measurable change?
- What hard constraints apply: platforms, deadlines, legal, flows that must not change?

## Inputs and outputs
- **In:** the request, any research, analytics or support data, existing screens.
- **Out:** a Markdown brief and flow, plus wireframes as Markdown structure, ASCII or simple HTML, written where the user asks.

## Worked example
Brief: tenants miss rent because they forget the date. Success: late payments drop from 18 % to under 10 % in three months. Flow:

1. Reminder arrives three days before the due date (trigger).
2. Tenant opens the link and sees the amount and due date (primary action: "Pay 1,240.00 now").
3. Chooses a saved method or adds one; a failed card shows why and keeps the form filled.
4. Confirmation with a receipt and the next due date (outcome).

Alternates: "Remind me tomorrow" from step 2; the link expired, so sign in and return to step 2. Assumption: most tenants pay on a phone; check the last 90 days of analytics.

## Hand-offs
- Visuals: `design-new` via [new-work.md](new-work.md), or `product-ui` via [product-ui.md](product-ui.md) (`ui-designer`).
- Words: `ux-copy`; failure paths in detail: `harden` via [harden.md](harden.md); first-run: `onboarding` via [onboarding.md](onboarding.md).
- Routing implementation: `pages` (`frontend-engineer`).

Rules: apply the ten design rules in [quality-floor.md](quality-floor.md); they win over this guide.
