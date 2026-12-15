# Model routing

**Use for:** choosing the model each time the head dispatches an agent. Agents can't switch models mid-run. Without a per-dispatch model option, agents inherit the session's model and nothing fails.

## Pick per dispatch
- **`haiku`:** reading, summarising, compressing, memory recall and save, lookups, simple checks, one-line or mechanical edits, formatting.
- **`sonnet`:** normal implementation, tests, routine reviews, UX copy, standard pages and components, Git and ticket delivery.
- **`opus`**, or inherit when the session is already on Opus: design direction and redesigns, plan writing and plan review, hard debugging and root-cause work, architecture and refactors across many files, security review, final release review.
- **In doubt:** inherit the session's model.

## Limits
- **The user's model wins**, for the run or a task. Never pick one above the session's model without the user's say; inherit and note it in the plan.
- **Escalate once.** A `haiku` or `sonnet` run that fails or returns low-confidence work is re-dispatched one tier up, once.
- **Fixed models.** An agent whose file sets `model: haiku` runs on Haiku unless the dispatch names a model. A model named in the dispatch replaces it for that run (tested in Claude Code, 2026-12-15).
- Show each agent's model in the plan; record it per task, and any escalation, in the plan ledger and on `craft-clip`'s run board when active.
