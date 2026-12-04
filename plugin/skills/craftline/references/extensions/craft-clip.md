# Craftclip: run coordination

**Use for:** long, multi-agent runs of a Craftforce plan where the head needs a clear picture of who owns what, how much budget is left, and when to stop. Craftclip is **advisory**: it never dispatches, approves or starts anything; the head decides. Agent: `craft-clip`.

## The run board
A `## Run board` section inside the plan file (the ledger from [using-craftforce.md](../craftforce/using-craftforce.md)), above `## Ledger`. Craftclip writes only this section.

```markdown
## Run board
Goal: <the plan's goal line>
Budget: 3 attempts per task · 40 dispatches per run · stop after two identical failures · used: 12 dispatches
| Task | Owner | Status | Attempts | Last result |
| --- | --- | --- | --- | --- |
| 7 | frontend-engineer | in progress | 1 | — |
| 8 | test-engineer | blocked | 2 | `npm test` → 3 failing, same as attempt 1 |
```
- **One owner per task:** the agent the head dispatched, or `head` for inline work.
- **Status:** `claimed`, `in progress`, `blocked` (with the reason in Last result), `done`.
- **Budget:** the head sets the numbers at the start; the defaults are above. Count every dispatch, including reviews and retries.
- Agents' progress goes into the board, not the chat. The head copies each returned result line into Last result.

## Checks after each update
- **Two identical failures** on a task (same command, same failing output): stop that task and recommend asking the user or revising the plan. No third identical attempt.
- **Strike rule:** after 3 failed attempts on one task (the default attempt budget) for any reason, or one critical failure (a secret in a diff, a data-loss risk, a failing security check), mark the task `blocked`, have the head save a lesson (Failures become lessons, below), and escalate to the user with the evidence. Never re-dispatch the same instructions again; a retry needs changed instructions or the user's decision.
- **Runaway loop:** a task over its attempt budget, the run over its dispatch budget, a fix that reverts an earlier fix, or the same two tasks bouncing work between them. Flag it with the evidence.
- **Stale work:** a task `in progress` with no result for a full batch.
- **Failures become lessons:** when a task fails a review or a check, record the failed check or finding and its evidence in Last result, and ask the head to save a lesson through `craft-memory` (Lessons in [craft-memory.md](craft-memory.md)).

## Recommending the next dispatches
Return the next one to three dispatches in plan order, with the owner and the reason. Respect the parallel rule in [agent-plans.md](../workflows/agent-plans.md): only read-only agents run in parallel; editing agents run one at a time.

## Approval gate
Before any irreversible step in a run (a push, merge, deploy, deletion, data migration, history rewrite or external post), mark the task `blocked: needs approval`, name the exact operation and target, and recommend that the head asks the user. A plan approval doesn't cover it unless that operation was named.

## Output
The handoff's format: board changes, flags with evidence, and the recommended next dispatches.
