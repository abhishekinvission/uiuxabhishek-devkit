# Harden: errors, loading, empty, long text, i18n and offline

**Use for:** making UI survive real conditions: edge cases, error states, loading states, empty data, long or translated text, RTL, offline use and network failure. Design `harden` capability; owner `ux-designer`. **Mode caps the change:** `audit` returns a state matrix with gaps, `plan` proposes the missing states, `implement` adds them to in-scope components. Nothing here commits or pushes. Reuse the project's existing skeleton, error, empty and toast components before creating new ones.

## Outcomes
- Every async region and input has its states designed and built, each with a visible next step.
- Nothing breaks with long, missing, huge or translated content.
- Failures never lose what the user typed, and the UI is honest about what is happening.

## Checks
- **All states (rule 6).** Each interactive component covers default, hover, focus, pressed, disabled, loading, empty and error. Each data region covers:
  - idle and loading;
  - success;
  - empty, split into first use, no results and cleared;
  - partial (some items failed or are missing);
  - error, split into network, server, validation, permission and not found;
  - stale or refreshing;
  - offline.
- **Loading timing.** Show feedback within 100 ms of an action. For waits past about 1 s, show a skeleton that matches the final layout (no jump when content lands). Past about 10 s, show progress and an estimate or explain what is happening. Skip spinners for waits under about 300 ms, which only flicker.
- **Pending actions.** Buttons show a pending state, keep their width, and block double submission. Optimistic updates only where rollback is safe and visible.
- **Errors.** Keep user input after any failure. Offer retry for transient failures. Tell apart "you can fix this" (validation, permission) from "we failed" (server, network). No raw stack traces, and no request IDs without context such as "Share this code with support: 8F2K".
- **Words (rule 10).** Each state message says what happened and what to do next, in plain words; see [ux-copy.md](ux-copy.md). One generic "Something went wrong" for every failure is a defect. Write one message per failure kind, for example:
  - offline: "You're offline. Your changes are kept; we'll save when you reconnect.";
  - timeout: "Saving is taking too long. Check your connection and try again.";
  - validation: name the field and the fix, next to it;
  - permission: "You can't edit this project. Ask an owner for access.";
  - conflict: "Someone else changed this. Review their version before saving.";
  - server: "We couldn't save. Your changes are kept. Try again in a minute."
- **Focus while saving.** Don't disable the button that has focus in a way that drops focus to the page; keep it focusable with `aria-disabled` or a pending state. After an error, move focus to the error summary or the first invalid field; after success, leave focus where it was.
- **Colour of results (rule 3).** Success and error text and icons meet 4.5:1 (3:1 for icons and large text) in every theme.
- **Not colour alone (rule 7).** Error, warning and offline states carry an icon and text, not only a red or grey tint.
- **Content stress (rule 8).** Test with real-shaped data:
  - names and words of 40+ characters, unbroken URLs and email addresses;
  - empty strings, nulls and missing images;
  - counts of 0, 1, 2 and 1,000,000 (plurals and number width);
  - translations about 30 to 40 % longer than English (German or Finnish make good tests);
  - RTL scripts, emoji and combining characters.
- **Overflow.** Wrap first; truncate second, and only with a way to see the full text (tooltip, expand or detail view). Add `min-width: 0` to flex and grid children and `overflow-wrap: anywhere` for long tokens.
- **i18n.** No hard-coded strings, dates, numbers or currencies; use logical CSS properties; mirror directional icons (arrows, back chevrons) in RTL, but not clocks, logos or media controls.
- **Offline and flaky networks.** Say when the app is offline, what still works and what will sync later. Show queued actions. Reconnecting resumes without duplicate submissions. Data shown while offline is marked as possibly out of date.
- **Announcements.** Every save result (saved, failed, queued) is announced through a polite live region that already exists in the page, without moving focus; urgent errors may use an assertive one.

## Questions
- Which failures are realistic here: offline use, slow regions, large data sets, shared editing?
- When a save fails, what does the product promise: retry, queue for later, or discard?

## Inputs and outputs
- **In:** components and their data calls, API error shapes if known.
- **Out:** changed components with the new states, and a state matrix marking each cell covered, added or deliberately skipped (with why).

## Hand-offs
- Retry, timeout, cancellation and typed-error mechanics → `api` (frontend-engineer).
- Field-level validation and form errors → [forms.md](../frontend/forms.md).
- Wording of every message → [ux-copy.md](ux-copy.md).
- First-use empty states → [onboarding.md](onboarding.md).
- Tests for the states → `testing` (test-engineer).

## Worked examples

**Order history list.** Matrix before: loading and success only. Added: a skeleton of five rows matching row height; first-use empty ("No orders yet" plus "Browse products"); no-results with "Clear filters"; a network error banner that keeps the list visible with "Retry"; an offline note "Showing orders from 10:42. Reconnect to refresh." Each cell is marked in the matrix.

**Profile header.** A 52-character company name pushed the avatar off-screen in German. Fix: the name wraps to two lines, then truncates with the full name in the detail view; the container gets `min-width: 0`; the layout is checked in an RTL locale.

Rules: apply the ten design rules in [quality-floor.md](quality-floor.md); they win over this guide.
