# Design audit: accessibility and UI quality on the web

**Use for:** accessibility, a11y, WCAG, contrast, keyboard navigation and UI quality audits. Part of the Design `design-audit` capability; owner `design-auditor`. **Read-only in every mode:** an audit returns findings and never edits, formats, installs or commits anything. The target is WCAG 2.2 AA unless the user names another standard. For native apps also load [audit-native.md](audit-native.md).

## Outcomes
- A ranked findings list in the shared format below.
- A summary: counts by severity, the top three issues, and one sentence on the overall state.
- The scope covered, the method used, and what could not be tested and why.
- Every command actually run, with its result. Nothing claimed that was not checked.

## Findings format
Each finding has five parts: **severity**, **location**, **what is wrong**, **why it matters** (the WCAG criterion, design rule or user impact) and **the suggested fix**. Locations use `path:line` where code is available, otherwise the component or screen region.

- **Critical:** blocks a task, loses data, or fails WCAG A or AA in a core flow (sign-in, checkout, the main task).
- **Major:** makes a task slow or confusing, or fails AA outside the core flow.
- **Minor:** an inconsistency or friction that has a workaround.
- **Polish:** a refinement that would lift quality but harms no one.

When unsure between two levels, pick the higher one and say why.

## Checks
Work through these in order, and stop and report if the scope runs out.

**1. Automated pass (read-only).** Run the project's existing accessibility tests or lint rules if present (for example axe-based checks inside Playwright tests). Record the command and the output. Automated tools find only part of the issues, so never treat a clean run as a pass.

**2. Keyboard-only pass of the key flow.**
- Every control reachable by Tab in visual order (2.1.1, 2.4.3); Enter and Space activate; arrows work inside menus, tabs and grids.
- A visible focus indicator with at least 3:1 contrast (2.4.7, 1.4.11), never hidden by sticky headers or banners (2.4.11).
- No keyboard trap; dialogs move focus in, keep it inside, and return it on close; Escape closes.
- A skip link or landmarks let users bypass repeated navigation.

**3. Screen-reader pass of the key flow.**
- Every control has a name, a role and its state (4.1.2); icon-only buttons have a label.
- Inputs have programmatic labels and instructions (1.3.1, 3.3.2); the visible label is part of the accessible name (2.5.3).
- Headings in order, one main landmark, lists and tables marked up as such.
- Errors are identified in text and suggest a fix (3.3.1, 3.3.3); status messages are announced without moving focus (4.1.3).
- Images have useful alt text or are marked decorative.

**4. Visual and layout checks.**
- Text contrast at least 4.5:1, large text 3:1; icons, borders and chart marks that carry meaning 3:1 (rule 3, 1.4.3, 1.4.11). Check both themes if the product has two.
- Colour is never the only carrier of meaning: errors, required fields, status and chart series also use text, an icon or a pattern (rule 7, 1.4.1).
- Reflow at 320 px with no sideways scroll (1.4.10); 200 % zoom (1.4.4) and the text-spacing overrides (1.4.12) clip nothing.
- Targets at least 24 by 24 px with spacing (2.5.8); 44 by 44 px on touch layouts (rule 5).

**5. Time, motion and input.**
- Nothing flashes more than three times a second (2.3.1); auto-moving content longer than 5 s can be paused (2.2.2).
- Reduced motion is honoured (rule 9).
- Help appears in the same place across pages (3.2.6); users are not asked to re-enter information (3.3.7); sign-in does not depend on a memory or puzzle test without an alternative (3.3.8).

**6. UI quality.**
- One primary action per screen (rule 4); a clear hierarchy.
- Spacing on the scale (rule 1); at most two typefaces and about six sizes (rule 2).
- Every component state present: default, hover, focus, pressed, disabled, loading, empty, error (rule 6).
- Real content in shipped UI; drafts use realistic sample values with a visible "Sample" or "Draft" label, never lorem ipsum, "TBD" or bracketed markers (rule 8); plain button labels (rule 10).
- Responsive behaviour, dark mode, and use of the project's design system instead of one-off values.

## Questions
1. What is in scope: the whole app, one flow, or one component?
2. Is a running build or URL available, or only code and screenshots?
3. Is the target something other than WCAG 2.2 AA?

## Inputs and outputs
- **In:** code, a running URL or build, screenshots.
- **Out:** the summary, the findings list, the scope and method, and the commands run. No file changes.

## Hand-offs
Fixes go through the head's plan:
- Visual issues (contrast, spacing, hierarchy): ui-designer.
- Flows, copy, empty and error states: ux-designer.
- Semantics in engineering-owned code (ARIA, focus management, form wiring): frontend-engineer.
- Questions of usability rather than compliance: [critique.md](critique.md).

## Worked example
> **Critical** · `src/checkout/PaymentForm.tsx:84` · The card-number error appears only as a red border. Screen-reader users and people who cannot tell red apart get no message (rule 7, WCAG 3.3.1, 1.4.1). Fix: add an error text tied to the input with `aria-describedby`, plus an error icon, and move focus to the first invalid field on submit.
>
> **Minor** · `src/components/Tag.tsx:12` · The tag text is #8A8A8A on white, a ratio of 3.4:1, used for non-essential metadata (WCAG 1.4.3, rule 3). Fix: switch to the `text-muted` token at 4.6:1.

Rules: apply the ten design rules in [quality-floor.md](quality-floor.md); they win over this guide.
