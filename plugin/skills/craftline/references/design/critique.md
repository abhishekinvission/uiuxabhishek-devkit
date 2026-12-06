# Critique: judge a design against its goal and usability heuristics

**Use for:** UX critique, heuristic review and design feedback on screens, flows, prototypes or built UI. Part of the Design `critique` capability; owner `design-auditor`. **Read-only in every mode:** a critique returns findings and never edits files. Judge against the design's goal and users, never against personal taste or a house style.

## Outcomes
- The goal and primary user stated in one or two lines at the top.
- What works, briefly (two or three points), so good decisions survive the next change.
- Problems ranked by their effect on the goal, each tied to a heuristic or principle, with a concrete suggestion.
- A "top 3 changes" list: the changes with the most leverage.

## Checks
1. **Goal first.** Write down what the design is for and who uses it. If neither is known, ask before going on.
2. **Walk the main task** step by step as that user. Note each moment of hesitation, guesswork or likely error, and count the steps and decisions.
3. **Usability heuristics.** Check each one:
   - The system shows its status: loading, saved, failed.
   - Words and concepts match the user's world, not internal names.
   - Users can undo, cancel and leave.
   - Patterns are consistent with each other and with platform standards.
   - Errors are prevented before they happen (constraints, defaults, confirmations for destructive actions).
   - Options are visible rather than remembered.
   - Experts get shortcuts without novices being hurt.
   - Nothing on screen competes without a reason.
   - Error messages explain and help recovery (rule 10).
   - Help is there when needed.
4. **Hierarchy and scanning.**
   - Does the eye land on the most important thing first? Blur a screenshot to test it.
   - Is there one obvious primary action (rule 4)?
   - Does colour carry meaning alone anywhere (rule 7)?
5. **Cognitive load.** Count the choices per decision; flag jargon, long forms and anything the user must remember from a previous screen.
6. **Trust and clarity.** Price, consequences and data use are clear before the user commits. Content is real, with no fake numbers or placeholder names (rule 8).
7. **States.** Empty, loading, error and success are designed, not left to chance (rule 6).
8. **A fix for every finding.** Each finding ends with a concrete change someone can make today: the new label text, the element to move and where, the value to change, the step to remove. "See the layout guide" or "improve the hierarchy" is not a fix; a hand-off may be added after the fix, never in place of it.
9. **Label every point** as one of: **breaks a heuristic** (evidence-based), **risk worth testing** (plausible, needs users to confirm), or **preference** (taste; say so plainly).

## Severity
Use the shared levels from [audit.md](audit.md): **Critical** (blocks the goal or loses data), **Major** (slows or confuses the main task), **Minor** (friction with a workaround), **Polish** (refinement). Give the location as `path:line`, a frame name or a screen region.

## Questions
1. What is the design's goal and audience, if not stated?
2. What stage is it at? An early concept gets direction-level feedback; a near-final build gets detail.

## Inputs and outputs
- **In:** screenshots, a running build, design frames or code.
- **Out:** the goal statement, what works, ranked findings in the shared format, and the top 3 changes. No file changes.

## Hand-offs
- Compliance and accessibility failures: [audit.md](audit.md).
- Flow redesign: `ux-shape` (ux-designer).
- Visual fixes: ui-designer capabilities (`layout`, `typography`, `color`, `refine`).
- Wording: `ux-copy` (ux-designer).

## Worked example
**Goal:** a new user books a first appointment from a clinic's sign-up flow on a phone.

> **Major** · breaks a heuristic (options visible, not remembered) · Step 3 "Choose time" · The clinic chosen in step 2 is no longer shown, so users go back to check it. Fix: keep a summary line, for example "Riverside Clinic · Dr Mehta", at the top of steps 3 and 4.
>
> **Minor** · risk worth testing · Step 4 · "Proceed" does not say what happens next. Fix: "Book 10:30 appointment" (rule 10).

**Top 3 changes:** keep the booking summary visible; let users book before creating an account; rename the final button to name the booking.

Rules: apply the ten design rules in [quality-floor.md](quality-floor.md); they win over this guide.
