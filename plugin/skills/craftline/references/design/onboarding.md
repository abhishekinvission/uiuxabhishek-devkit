# Onboarding: first run and empty states

**Use for:** first-run experiences, sign-up length, product tours, permission prompts and empty states. Design `onboarding` capability; owner `ux-designer`. **Mode caps the change:** `audit` lists findings, `plan` proposes a shorter path to first value, `implement` edits in-scope screens and components. Nothing here commits or pushes. Never remove a required step (legal, security, billing) without the user's approval.

## Outcomes
- A new user reaches the first meaningful result quickly, with every step before it either required or deferred.
- Empty states teach what the area is for and lead to one clear action.
- Returning users are never pushed through onboarding again.

## Checks
- **Name the first value.** Write down the moment a new user gets something real (first invoice sent, first report run) and count the steps to it. Each step is required, deferred until later, or removed.
- **Learn by doing.** Prefer sample data, templates or a guided first task over a tour. If a tour stays, keep it to 3 to 5 steps, skippable, resumable, and fully usable by keyboard and screen reader.
- **Permissions in context.** Ask for notifications, location, camera or contacts when the feature needs them, with one sentence on why. Never ask for everything at launch. Handle "denied" with a path to settings.
- **Empty states.** Each one has: what this area is for, why it's empty, **one primary action (rule 4)**, and optionally a learn-more link. No-results states offer to clear filters or change the search instead.
- **Plain words (rule 10).** "Create your first project", not "Get started on your journey". See [ux-copy.md](ux-copy.md).
- **Empty-state copy.** One or two short sentences: the user's benefit in plain words, then the first action as a specific verb phrase on the button. "Track what each client owes in one place." + "Add your first client". Not "Nothing here yet" + "Get started".
- **Real content (rule 8).** Sample data looks realistic and is clearly labelled as sample, with an easy way to remove it.
- **Memory.** Progress is saved; skipping and dismissing are remembered per user across devices where the product has accounts.
- **Short sign-up.** Ask only for what the first session needs; collect the rest later, in context.
- **Motion (rule 9).** Any tour or highlight animation respects reduced motion.

## Questions
- What is the first-value moment for this product?
- Which data or setup is truly required before first use?

## Inputs and outputs
- **In:** the sign-up and first-run flow, empty screens, analytics on drop-off if available.
- **Out:** changed screens or components and a step list showing the count to first value before and after.

## Hand-offs
- The overall flow and its branches → [ux-shape.md](ux-shape.md).
- Words → [ux-copy.md](ux-copy.md).
- Illustrations and visual treatment → ui-designer via [new-work.md](new-work.md) or [refine.md](refine.md).
- Tour or highlight motion → [animate.md](animate.md).

## Worked example

**Team chat app.** Before: seven steps (account, profile photo, job title, invite five people, notification prompt, a six-step tour, empty channel). After: three steps (account, workspace name, a pre-filled #general with a welcome message from the product); invites move to an "Invite teammates" action in the empty member list; the notification prompt appears after the first message is received. First value drops from seven steps to three.

Rules: apply the ten design rules in [quality-floor.md](quality-floor.md); they win over this guide.
