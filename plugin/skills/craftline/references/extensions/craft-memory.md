# Craftmemory: project memory

**Use for:** durable project knowledge that should outlive a session: decisions, conventions, gotchas and mistakes already fixed. Plain files, no automation. Agent: `craft-memory`.

## Memory versus the plan ledger
The plan ledger ([using-craftforce.md](../craftforce/using-craftforce.md)) tracks task progress. Memory keeps what stays true after the plan is finished. Never copy ledger lines, task status or commit lists into memory.

## Files
- `docs/craftline/memory/index.md`: one line per entry, newest first:
  `- M-012 · 2026-11-30 · decision · ISO 8601 dates in every API payload · entries/iso-dates.md`
- `docs/craftline/memory/entries/<slug>.md`, one per entry:
  ```markdown
  # M-012 · ISO 8601 dates in every API payload
  Type: decision · Date: 2026-11-30 · Source: user, 2026-11-30 · Status: current
  What: the observation in one to three sentences.
  Why: the reason, if known.
  Where: paths or modules it applies to.
  ```
- **IDs** are `M-` plus the next unused three-digit number. They never change and are never reused.
- **Types:** `decision`, `convention`, `gotcha`, `fix` (a mistake already fixed, and how to avoid it again).

**First use:** before creating the folder, ask whether it should be committed (shared with the team) or added to `.gitignore` (personal). Record the answer in the index header.

## Recall
1. Read `index.md` only.
2. Open just the entries whose title, type or area matches the question.
3. Answer from them and **cite the entry IDs**. Say plainly when nothing matches; don't fill the gap from guesswork.

"What did we decide about X": search the index for X and its synonyms, open the matching entries, and answer with their IDs and dates. If two entries conflict, the one marked `current` wins; mention the superseded one.

## Save
Saving writes files, so it needs `implement` or `deliver`. The head saves when resuming work turns up something worth keeping and at the end of a finished task.
- **Only facts** the user stated or that are verified in the repository (name the file or command that verifies it).
- **Observations, not transcripts:** one short statement of what is true, not who said what in which message.
- **Never** secrets, tokens, passwords, keys, personal data, or anything the user wraps in `<private>…</private>`. Private content is never stored, summarized or paraphrased in memory; save the rest of the message without it.
- **Dedupe:** if an entry already says it, update that entry's date instead of adding a new one.
- **Supersede, don't stack:** when a new fact contradicts an entry, add the new entry, set the old one to `Status: superseded by M-0NN`, and keep both index lines.

## Lessons
A fifth entry type, `lesson`, records what an agent got wrong so the next dispatch doesn't repeat it. Lessons follow the Save rules above.
- **Fields, always these:** ID, date, agent role, what failed (the check or finding name, plus `path:line` where relevant), and the rule to follow next time. In the entry file: `Role:`, `What:` (the failed check and evidence), `Where:` (`path:line`) and `Rule:` (the rule to follow next time).
  `- M-014 · 2026-12-04 · lesson · code-reviewer: missing null guard in cart total · entries/lesson-null-guard.md`
- **Facts only:** the failed check's name and its evidence, never guesses about the cause.
- A lesson never stores a secret, token, key, password or personal data; name the kind of value and where it was, not the value.
- **At most 10 active lessons per role.** A duplicate updates the existing lesson's date (Dedupe). When a new one would exceed 10, mark the oldest `Status: superseded by M-0NN` with the new lesson's ID.
- **When:** the head saves a lesson after a review or check fails, usually when `craft-clip` records the failure on the run board; it keeps the rule, not the board line. Before a dispatch, the head puts up to 3 relevant lessons for that role in the handoff.

## Output
The handoff's format, plus the entry IDs read or written.
