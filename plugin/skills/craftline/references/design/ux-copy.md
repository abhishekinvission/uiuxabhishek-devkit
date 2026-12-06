# UX copy: interface words

**Use for:** labels, button text, error messages, helper text, empty-state words, confirmations and other microcopy. Design `ux-copy` capability; owner `ux-designer`. **Mode caps the change:** `audit` lists findings, `plan` proposes strings, `implement` edits strings in the i18n source (or the component when no i18n source exists). Nothing here commits or pushes. The project's style guide and voice win; never invent product facts.

## Outcomes
- Words that are short, specific, consistent and in the product's voice.
- Every message tells people what happened and what they can do next.
- Strings that translate cleanly and match their accessible names.

## Checks
- **Buttons say what happens (rule 10).** Start with a verb and name the result: "Save changes", "Delete project", "Send invite". Not "OK", "Submit", "Yes" or "Continue" when something more specific is true. A confirm dialog's button repeats the action ("Delete project"), and the other button is "Cancel" or "Keep project".
- **Errors that help.** Say what went wrong, why if known, and how to fix it, next to the problem. "Card declined. Try another card or contact your bank." Never blame the user, never show a code on its own, no "Oops" or "Something went wrong" without a next step.
- **Visible labels.** Labels are short nouns that stay visible; placeholders are examples, not labels. Use the user's words, not database or internal names.
- **One term per concept.** If the product says "workspace" in one place and "team" in another for the same thing, pick one and list it in a short glossary.
- **Plain and short (rule 10).** Sentence case unless the style guide says otherwise. Put the key word first. Helper text about 40 to 60 characters; messages at most two short sentences. Cut filler like "Please note that".
- **Empty states.** At most two short sentences: what the user gains here, in plain words, then a button with a specific verb phrase for the first action ("Add your first client", "Import contacts"). Never "No data", "Nothing here" or "Get started" alone.
- **No hype.** No "supercharge", "seamless", "effortless", stacked superlatives or exclamation marks. Claims stay within what the product actually does.
- **Real content (rule 8).** Write with real names, limits and timeframes; ask for any fact the code doesn't show ("How long do deleted items stay in the bin?").
- **Translation-safe.** Numbers, dates, currencies and plurals go through the project's formatting and i18n tools. No sentences built by joining fragments ("You have " + n + " items"); use whole strings with placeholders and plural rules. Leave room for text up to about 40 % longer.
- **Accessible names (WCAG 2.5.3).** The accessible name contains the visible label. Link text makes sense out of context: "Read the refund policy", not "Click here".

## Questions
- Is there a voice or style guide?
- What facts does a message need that the code doesn't show (limits, timeframes, what support can do)?

## Inputs and outputs
- **In:** screens, components or string files.
- **Out:** changed strings plus a before/after table for anything substantive, and a glossary if terms conflicted.

## Hand-offs
- Longer strings that overflow layouts → [harden.md](harden.md).
- Headlines and marketing copy on new pages → [new-work.md](new-work.md).
- When and how validation messages appear → [forms.md](../frontend/forms.md) (frontend-engineer).
- Empty-state and first-run messaging structure → [onboarding.md](onboarding.md).

## Worked example

| Before | After | Why |
| --- | --- | --- |
| "Submit" | "Create invoice" | Names the result |
| "Invalid input" | "Enter an amount above 0" | Says how to fix it |
| "Are you sure?" / "Yes" | "Remove Priya from this project?" / "Remove" | Repeats the action and the object |
| "No data" | "Bill clients and see who has paid." / "Create your first invoice" | States the benefit, names the first action |

Rules: apply the ten design rules in [quality-floor.md](quality-floor.md); they win over this guide.
