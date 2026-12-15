# Agent plans (head only)

**Use for:** a task that [SKILL.md](../../SKILL.md) §5 sends to agents: capabilities owned by two or more agents, or a large task. The main session (the head) plans and dispatches; agents never start agents.

## Plan, then confirm
Before starting any agent, show a short plan: each agent's job, the order, what runs in parallel, and which writes need authorization. Ask any open question in the same message, then **end your turn**. Dispatch only after the user approves the plan in a later message. Authorizations in the original request (to commit, push or open a PR) cover those writes; they don't approve the plan.

## Order
- Read-only agents (`design-auditor`, `code-reviewer`, `figma-translator`, `craft-cave`, `craft-code-setup`, `craft-agent-reach`, `craft-concise`, and `delivery-agent` doing reads) may run in parallel.
- Editing agents run one at a time, in plan order, except independent tasks on disjoint files that each run in their own Git worktree ([dispatching-parallel-agents.md](../craftforce/dispatching-parallel-agents.md)). `delivery-agent` writes last, after every edit and review.
- In `audit` and `plan`, extension capabilities whose agent edits (such as a drift report or a memory recall) run inline in the head from their guide.
- In `audit` and `plan`, only read-only work runs: design capabilities go to `design-auditor`, engineering ones to `code-reviewer`, and `git`, `tickets` and `ado` reads to `delivery-agent` with no writes.
- In `implement` or `deliver`, a read-only agent's capability that needs edits goes, with its files, to the editing agent for that code.

## Handoff
Give each agent exactly:
- the task and the mode;
- the guidance files as absolute paths, resolved from SKILL.md §2, and nothing else to load;
- the files and paths it may touch;
- the authorizations granted, each naming the operation and target;
- the extra guide files an agent's pointer lines name, when they apply: the Git workflow guide whenever a commit or push is authorized, the testing guide for behaviour-preserving changes, the review guide for performance work, the store release guide for store work, and up to 3 relevant lessons for the role from project memory;
- the output format: changed files or findings, commands run with results, open questions (or the compact return format in [craft-cave.md](../extensions/craft-cave.md) to keep the head thin).

## Merge
When the agents return, give one summary: what changed (files, commits, PR), findings by severity, checks run with results, and open questions. Combine duplicates instead of pasting each agent's report. If an agent returns a question, ask the user before continuing that branch of the plan.

## Without subagents
In Claude Chat, Codex, Gemini CLI, Copilot, Antigravity, or Claude Code without the plugin, run the same plan yourself, one phase at a time, loading only each phase's handoff files.
