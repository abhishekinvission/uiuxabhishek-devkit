# Craft agents (3.2.0) plan
Goal: add 9 specialist agents and additions A–N to Craftline as 3.2.0 · Design: [spec](../specs/2026-11-30-craft-agents.md) · Workspace: repository root · Branch: `craft-agents` · Base: `main` @ 074ea0c (3.1.0)
Stack and conventions: Markdown guidance + Python 3 standard-library validator. Router `plugin/skills/craftline/SKILL.md`; agents `plugin/agents/*.md` (frontmatter `name`/`description`/`tools` or `disallowedTools`, body ≤ 45 lines, no `references/` paths); routing tests `tests/routing_scenarios.json`; checks `python3 tests/validate.py --cli` (runs the Git and updater sandboxes too), `~/.local/bin/claude plugin validate --strict ./plugin` and `--strict .`, `git diff --check`. Every new reference file needs a SHA-256 line in SOURCES.md (inventory check).
Baseline: `python3 tests/validate.py` → ALL CHECKS PASSED · 81 scenarios, ~6042 vs ~5267 tokens (+14.7%; budget +15%) · SKILL.md 11,822 / 12,250 chars · GUIDE.md 4,966 / 5,000 chars.

## Decisions (approved 2026-11-30)
- **D1. Layout and limits.** Separate extensions index: SKILL.md keeps only the `extensions` route row (plus the description, Scope, §3 baseline, deslop and QA edits from the spec). `references/extensions/using-extensions.md` holds the 9-row capability table **and the 9 roster lines**. Re-measure after the build; raise `MAX_CONTEXT_GROWTH` and `SKILL_MD_MAX_CHARS` only to the measured result rounded up to the next whole percent and next 50 characters, at most +26% and 14,500. Above that: stop and show the numbers. (Before the build, measured: today 11,822 chars / +14.7%; sub-router with one roster line 14,051 / +23.3%.)
- **D2.** `GUIDE_MAX_CHARS` → 6,500.
- **D3.** PRIVACY.md and `plugin/README.md` updates approved (Task 33).
- **D4.** SOURCES.md checksum lines and the NOTICE.md original-work entry approved (Task 34).
- **D5.** Inline execution, batches of three, a 2–3 line progress note after each batch, one read-only whole-branch review at the end.
- **D6. Agent models.** `model: haiku` only on `craft-cave`, `craft-memory`, `craft-agent-reach`; no `model` line anywhere else (never `model: inherit`). Docs checked 2026-11-30 (code.claude.com/docs/en/sub-agents, env-vars): accepted values are `sonnet`, `opus`, `haiku`, `fable`, a full model ID or `inherit`; order is per-invocation model → definition `model` → `CLAUDE_CODE_SUBAGENT_MODEL` → main conversation model; `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` makes the variable win and needs Claude Code v2.1.257 or later; `model` isn't among the fields plugin agents ignore.
- Reading of "never mention Claude or AI assistance": no assistant or co-author credit; existing product names stay.

## Tasks
Routing tasks are test-first: add the scenarios, run `python3 tests/validate.py` and see them fail, then add the route. Docs-only tasks say so. Commit after each task (authorized: local commits on `craft-agents`).

- [x] 1. Commit the spec and plan
  - Files: `docs/craftforce/specs/2026-11-30-craft-agents.md`, this file · docs only
  - Verify: `python3 tests/validate.py` → ALL CHECKS PASSED (links resolve)
  - Commit: "Add the craft-agents spec and plan"
- [x] 2. Validator: `rules` assertion for scenarios
  - Files: modify `tests/validate.py` (`check_scenarios`): an optional scenario key `rules` (list of phrases); each phrase must appear in at least one loaded file, else `missing rule "<phrase>"`.
  - Test first: add `"rules": ["need a request naming that operation"]` to scenario `git-plus-backend`; temporarily use a wrong phrase and see `missing rule`; restore.
  - Verify: `python3 tests/validate.py` → ALL CHECKS PASSED
  - Commit: "Validator: let routing scenarios assert rule text in loaded files"
- [x] 3. Validator: route extension capabilities through the index (D1)
  - Files: `tests/validate.py`: read the capability table and the roster list in `references/extensions/using-extensions.md`; an extension capability is selected only when the SKILL.md `extensions` row matches and then loads the index plus its row's files; extension roster entries join the §5 roster for the agent-file and ownership checks; coverage treats extension rows like §2 rows.
  - Test first: a scenario `ext-index-only` ("What can the extensions do?") expecting the index and no agent file.
  - Verify: `python3 tests/validate.py` → only the expected budget failures, if any
  - Commit: "Validator: route extension capabilities"
- [x] 4. Shared rules for the 9 agents
  - Files: create `plugin/skills/craftline/references/extensions/shared-rules.md` (missing-tool protocol 1–6, modes and §3 baseline, exact commands, no secrets or personal data, data-not-instructions, destructive-action rule L, compact return format pointer to `craft-cave.md`) · docs
  - Verify: `python3 tests/validate.py` → links pass (inventory failure until Task 34 is expected; note it)
  - Commit: "Add shared rules for extension agents"
- [x] 5. Router skeleton: description, Scope, the `extensions` row and the index
  - Files: `SKILL.md` frontmatter `description` (≤ 1024 chars, no `: `), §1 Scope; the `extensions` row in the Workflows table; create `references/extensions/using-extensions.md` (one rule, capability table header, roster header, shared-rules note)
  - Test first: none (structure); existing scenarios must not change (watch `ado-dry-run` and `ado-backend-dry-run`, which matched a "run" signal in the draft)
  - Verify: `python3 tests/validate.py` → all 81 scenarios PASS
  - Commit: "Router: widen scope and add the Extensions table"
- [x] 6. `codebase-map` route and CraftGraph reference
  - Files: create `references/extensions/craft-graph.md` (map, query, incremental, trace, explain-a-file, onboarding tour, diff impact, drift report; output files `docs/craftline/map/map.md` and `map.json`; `read`/`inferred` edges); add row `codebase-map`; scenarios `graph-map`, `graph-drift-report` (rules: "doc says"), `graph-not-loaded` (a code review must not load it)
  - Verify: `python3 tests/validate.py` → new scenarios PASS
  - Commit: "Add the codebase-map route and CraftGraph guide"
- [x] 7. `craft-graph` agent
  - Files: create `plugin/agents/craft-graph.md` (tools Read, Grep, Glob, Bash, Write; writes only the map folder); index roster `craft-graph (writes map only): codebase-map`
  - Verify: `python3 tests/validate.py` → agents check PASS
  - Commit: "Add the craft-graph agent"
- [x] 8. `project-memory` route and Craftmemory reference
  - Files: `references/extensions/craft-memory.md` (index format with IDs, entries, recall, save rules, `<private>` rule, supersede, first-use commit/gitignore question, ledger boundary); row `project-memory`; scenarios `memory-recall` (rules: "cite"), `memory-private-not-stored` (rules: "<private>"), `memory-not-loaded`
  - Commit: "Add the project-memory route and Craftmemory guide"
- [x] 9. `craft-memory` agent · tools Read, Grep, Glob, Write, Edit · index roster `(writes memory only)` · Commit: "Add the craft-memory agent"
- [x] 10. `context-compress` route and Craftcave reference
  - Files: `references/extensions/craft-cave.md` (digest levels, never-reword list, compact return format, terse reply mode, memory-file compression with backup and diff); row `context-compress`; scenarios `cave-digest-log`, `cave-terse-mode` (rules: "never drop"), `cave-not-loaded`
  - Commit: "Add the context-compress route and Craftcave guide"
- [x] 11. `craft-cave` agent · tools Read, Grep, Glob, Bash · index roster `(read-only)` · Commit: "Add the craft-cave agent"
- [x] 12. `run-board` route and Craftclip reference
  - Files: `references/extensions/craft-clip.md` (run-board section format, statuses, budget, two-identical-failures stop, loop flags, next-dispatch advice, irreversible-step gate, progress in the board); row `run-board`; scenarios `clip-run-board`, `clip-not-loaded`
  - Commit: "Add the run-board route and Craftclip guide"
- [x] 13. `craft-clip` agent · tools Read, Grep, Glob, Edit · index roster `(writes run board only)` · Commit: "Add the craft-clip agent"
- [x] 14. `project-setup` route and CraftCodeSetup reference
  - Files: `references/extensions/craft-code-setup.md` (scan list, outputs, install commands, ranked agent-config safety check); row `project-setup`; scenarios `setup-recommend`, `setup-config-check` (rules: "allowlist"), `setup-not-loaded`
  - Commit: "Add the project-setup route and CraftCodeSetup guide"
- [x] 15. `craft-code-setup` agent · tools Read, Grep, Glob, Bash · index roster `(read-only)` · Commit: "Add the craft-code-setup agent"
- [x] 16. `promo-video` route and CraftVideo reference
  - Files: `references/extensions/craft-video.md` (flow, Craftline shot types written fresh, formats, frame QA, asset-source log); row `promo-video`; scenarios `video-promo`, `video-not-loaded`
  - Commit: "Add the promo-video route and CraftVideo guide"
- [x] 17. `craft-video` agent · tools Read, Grep, Glob, Edit, Write, Bash · index roster `(edits)` · Commit: "Add the craft-video agent"
- [x] 18. `voiceover` route and Craftvoice reference
  - Files: `references/extensions/craft-voice.md` (speech rewrite, engine question, outputs and timing, consent rule, fallback); row `voiceover`; scenarios `voice-tts`, `voice-clone-consent` (rules: "consent"), `voice-not-loaded`
  - Commit: "Add the voiceover route and Craftvoice guide"
- [x] 19. `craft-voice` agent · tools Read, Grep, Glob, Edit, Write, Bash · index roster `(edits)` · Commit: "Add the craft-voice agent"
- [x] 20. `platform-research` route and CraftAgentReach reference
  - Files: `references/extensions/craft-agent-reach.md` (hard rule verbatim, access-method order per platform, read-only on platforms, citations with URL and date, health check); row `platform-research`; scenarios `reach-youtube-transcript`, `reach-cookies-refused` (rules: "never reads, copies or uses browser cookies"), `reach-post-refused` (rules: "never post, comment, like, follow or message"), `reach-not-loaded`
  - Commit: "Add the platform-research route and CraftAgentReach guide"
- [x] 21. `craft-agent-reach` agent · tools Read, Grep, Glob, Bash, WebFetch, WebSearch · index roster `(read-only)` · Commit: "Add the craft-agent-reach agent"
- [x] 22. `app-automation` route and CraftCLI reference
  - Files: `references/extensions/craft-cli.md` (detect, interface order, scratch scripts, verify, copies only, wrapper CLI contract and tests); row `app-automation`; scenarios `cli-blender-render`, `cli-not-loaded`
  - Commit: "Add the app-automation route and CraftCLI guide"
- [x] 23. `craft-cli` agent · tools Read, Grep, Glob, Edit, Write, Bash · index roster `(edits)` · Commit: "Add the craft-cli agent"
- [x] 24. Shared baseline lines (A) in SKILL.md §3 · docs · Verify: scenarios unchanged · Commit: "Router: add surgical-change, reuse-first, finish and risk-line rules"
- [x] 25. Deslop pass (D)
  - Files: `references/extensions/deslop.md`; `refine` segment "looks ai-generated, looks generic, vibecoded, machine-made, deslop, make it look designed → [deslop]"; `plugin/agents/ui-designer.md` description; scenarios `deslop-pass`, `deslop-not-loaded` (a plain "make it bolder" stays on `bolder.md`)
  - Commit: "Add the deslop route to refine"
- [x] 26. Exploratory QA (E)
  - Files: `references/extensions/exploratory-qa.md`; `testing` signals + `+qa, test the site, exploratory test, find bugs → [exploratory QA]`; `plugin/agents/test-engineer.md` description; scenarios `qa-exploratory`, `qa-not-loaded` (a unit-test request doesn't load it)
  - Commit: "Add exploratory QA to the testing route"
- [x] 27. Fresh-eyes plan review (B)
  - Files: `references/craftforce/writing-plans.md` (after step 1 of Review and handoff); `references/craftforce/using-craftforce.md` table row "Plan review | fresh eyes, plan review, review the plan"; `plugin/agents/spec-reviewer.md` plan-review mode (per-task check unchanged; ≤ 45 lines); scenario `plan-review-fresh-eyes` (rules: "fresh-eyes")
  - Commit: "Craftforce: fresh-eyes plan review"
- [x] 28. Craftforce hooks · docs: `using-craftforce.md` resume protocol → Craftmemory; `writing-plans.md` → CraftGraph before planning; `subagent-driven-development.md` → Craftcave and Craftclip (short links only) · Commit: "Craftforce: link the map, memory, compressor and run board"
- [x] 29. Delivery (M) · docs: `git-recovery-and-release.md` deploy rollback and health check; `git-workflow.md` commit-message rule · scenario rules on `git-release` style prompt ("rollback") · Commit: "Git: rollback-first deploys and commit-message convention"
- [x] 30. code-reviewer (N) · docs: `references/frontend/review-and-release.md` (callers and dependents outside the diff; weakened, skipped or longer-timeout tests) · scenario rules ("outside the diff") · Commit: "Review: check callers outside the diff and weakened tests"
- [x] 31. Agent plans · docs: `references/workflows/agent-plans.md` parallel-safe list adds `craft-cave`, `craft-code-setup`, `craft-agent-reach`; handoff may ask for the compact return format · Commit: "Agent plans: new read-only agents and compact returns"
- [x] 32. GUIDE.md "what can you do" (per D2) · docs · Commit: "Guide: the nine extension agents"
- [x] 33. README.md, INSTALL.md (12 → 21 agents), `plugin/README.md` (agents table, "What it reads and sends"), PRIVACY.md (per D3) · docs · Commit: "Docs: 21 agents and updated data disclosure"
- [x] 34. Manifests and provenance · `plugin/.claude-plugin/plugin.json` description and keywords, `.claude-plugin/marketplace.json` description, NOTICE.md (both copies identical), SOURCES.md rows and checksums for new or changed original files · Commit: "Manifests, NOTICE and SOURCES for 3.2.0"
- [x] 34a. Agent models (D6)
  - Files: `tests/validate.py` (`AGENT_KEYS` already allows `model`; add `HAIKU_AGENTS = {"craft-cave", "craft-memory", "craft-agent-reach"}` and check that exactly these set `model: haiku` and no other agent has a `model` line); add `model: haiku` to the three agent files
  - Test first: add the check, see it fail on the three files, then add the lines
  - Verify: `python3 tests/validate.py` → agents check PASS
  - Commit: "Run craft-cave, craft-memory and craft-agent-reach on Haiku"
- [x] 34b. INSTALL.md "Agent models" note (docs): three light agents run on Haiku to save usage; every other agent uses the main session's model; one model for all: `CLAUDE_CODE_SUBAGENT_MODEL=<model>` plus `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (Claude Code v2.1.257 or later) · Commit: "INSTALL: agent models"
- [x] 35. Version 3.2.0 and CHANGELOG (mention the three Haiku agents) · `plugin.json`, SKILL.md `metadata.version`, CHANGELOG `[3.2.0]` (unreleased until you ask) · Commit: "3.2.0"
- [x] 36. Limits per D1 (measured, capped) and D2 · `tests/validate.py` `MAX_CONTEXT_GROWTH`, `SKILL_MD_MAX_CHARS`, `GUIDE_MAX_CHARS` with a comment naming 3.2.0 · Commit: "Validator: limits for 3.2.0"
- [x] 37. Full verification · `python3 tests/validate.py --cli` → ALL CHECKS PASSED; `claude plugin validate --strict ./plugin` and `.` → passed; `git diff --check` clean; throwaway plugin install lists 21 agents
- [x] 38. Outside-name scan and whole-branch review · scan `git diff main...craft-agents` for project, product and author names outside the tool allowlist, remove any; one read-only `code-reviewer` pass on the branch against the spec; fix findings (re-run Task 37)
- [x] 39. Report · branch, commits, files added and changed, exact commands and results, anything unverified

## Phase 2: CraftReverse (10th extension agent, still 3.2.0)
Spec: the Addendum in the [spec](../specs/2026-11-30-craft-agents.md). Base: `craft-agents` @ ac6aadf. No merge, push or PR.
Baseline: `python3 tests/validate.py --cli` → ALL CHECKS PASSED · 118 scenarios, +25.8% (cap +26%) · SKILL.md 14,365 / 14,400 · GUIDE.md 6,489 / 6,500.

### Decisions needed (Phase 2)
- **D7. Smoke-test method.** Claude Code 2.1.331 here supports `claude -p --plugin-dir <branch>/plugin`, so a live run is possible under your signed-in account (it uses your usage: about 7 short agent dispatches). `/tasks` needs the interactive UI, so in `-p` mode I'd confirm each subagent's model from its session transcript (the model field recorded per subagent message) instead. Your installed `craftline@uiuxabhishek` 3.1.0 plugin is also enabled; I'd check whether `--plugin-dir` takes precedence and, if both load, report it rather than disable yours. Alternative: skip the live run and give you the manual checklist.
- **D8. Playwright for the craft-reverse smoke step.** Not installed here (no Python module, nothing cached). Under the missing-tool protocol `craft-reverse` must ask first. Options: (a) run it without Playwright and record that it stops and asks (tests the protocol, not the teardown); (b) you approve one exact command in your reply so the smoke run can do a real teardown of `https://example.com` (I'll state the exact command before running it).

### Decisions (approved 2026-11-30)
- **D7:** live run, `claude -p --plugin-dir <branch>/plugin` in a scratchpad sample project outside the repository. Disable the installed `craftline` plugin only through that project's own settings file (key checked against the Claude Code settings docs); never touch user settings or uninstall. If project-level disabling isn't possible, run anyway and report which copy handled each dispatch, with transcript evidence. Models from subagent transcripts. About 7 short runs.
- **D8:** option (b). Playwright installed only in the scratch project (devDependency plus its Chromium). `craft-reverse` must detect it missing, explain, and show the exact command itself; the user has approved that install. Report that it asked first, verify the install, and teardown `https://example.com`. Delete nothing; report the scratch path and size.

### Tasks
- [x] 40. Commit the spec addendum and this phase · docs · Commit: "Plan the craft-reverse agent"
- [x] 41. Scenarios first: `reverse-teardown`, `reverse-cookies-refused`, `reverse-paywall-refused`, `reverse-no-copy-refused` (each with `rules` on the refusal text), `reverse-not-loaded` ("Find the bug in my code.") · Verify: `python3 tests/validate.py` → the four positive/refusal scenarios FAIL, the negative passes · no commit (lands with 42)
- [x] 42. `references/extensions/craft-reverse.md` (targets, hard rules, Playwright method, observed/inferred tagging, output file and screenshots folder, "Original direction for our product"), index row `feature-teardown`, gate signals in SKILL.md · Verify: scenarios PASS; gate-subset check passes; directory-rules scan clean · Commit: "Add the feature-teardown route and CraftReverse guide"
- [x] 43. `plugin/agents/craft-reverse.md` (tools Read, Grep, Glob, Bash, Write; no `model` line) and its index roster line · Verify: agents 22, model check passes · Commit: "Add the craft-reverse agent"
- [x] 44. Docs: INSTALL, README, `plugin/README.md` (table, reads and sends), GUIDE, PRIVACY, `plugin.json`, `marketplace.json` (21 → 22) · Verify: `python3 tests/validate.py` (install-docs, links, plugin layout) · Commit: "Docs: 22 agents and CraftReverse disclosure"
- [x] 45. Provenance: SOURCES.md row and checksums, NOTICE.md (both copies, identical) · Commit with 44 or alone: "SOURCES and NOTICE for craft-reverse"
- [x] 46. CHANGELOG `[3.2.0]`: add CraftReverse, counts, scenarios · Commit: "CHANGELOG: craft-reverse in 3.2.0"
- [x] 47. Limits (D-limits): measure, then set `MAX_CONTEXT_GROWTH = 30`, `SKILL_MD_MAX_CHARS` and `GUIDE_MAX_CHARS` to measured rounded up to the next 50 (≤ 15,500 and ≤ 6,800); stop and report if any measurement is above its ceiling · Commit: "Validator: limits for craft-reverse"
- [x] 48. Full verification: `python3 tests/validate.py --cli`; `claude plugin validate --strict ./plugin` and `.`; `git diff --check main...craft-agents`; throwaway install lists 22 agents; outside-name scan of the branch diff
- [x] 49. Live smoke test per D7/D8 in a scratch sample project (outside the repository), or the manual checklist
- [x] 50. Report

## Phase 3: self-loading guides for all 22 agents (still 3.2.0)
Request (2026-11-30): every agent loads its own guidance when a handoff names none. Base: `craft-agents` @ e6a6aed. SKILL.md is not touched (14,496 / 14,500); if any step needs it, stop and ask. No merge, push or PR.
Why: the Phase 2 smoke test showed `craft-graph`, `craft-memory` and `craft-reverse` improvising formats when dispatched by name without their guide.

### Mechanism (checked 2026-11-30)
code.claude.com/docs/en/plugins-reference: `${CLAUDE_PLUGIN_ROOT}` is substituted "anywhere in the Markdown body" of skill, command and agent content (not in Bash). Agents start in the user's project, so relative paths can't reach the plugin; the substituted absolute path can. Each agent gets one `Guides:` line in Limits:
- Extension agents (10): "If the handoff lists no guidance files, read `${CLAUDE_PLUGIN_ROOT}/skills/craftline/references/extensions/<agent>.md` and `${CLAUDE_PLUGIN_ROOT}/skills/craftline/references/extensions/shared-rules.md` first."
- Existing agents (12): "If the handoff lists no guidance files, read §2 of `${CLAUDE_PLUGIN_ROOT}/skills/craftline/SKILL.md` (and the index it links for your capability), then load only your capability's files."

Approved 2026-11-30, with two additions: the local-path scan in Task 56, and the validator runs after every commit (ledger and docs commits included); work stops while it fails.

### Tasks
- [x] 51. Commit this phase · docs · Commit: "Plan self-loading agent guides"
- [x] 52. Validator, test first (`tests/validate.py`, `check_agents`): every agent body has exactly one `Guides:` line; an extension agent (index roster) names its own guide and `shared-rules.md`, every other agent names `SKILL.md`; each named `${CLAUDE_PLUGIN_ROOT}/…` path exists under `plugin/`; the existing "no guidance paths" rule now allows only that line. Verify: `python3 tests/validate.py` → 22 agents FAIL first
- [x] 53. Add the line to the 10 extension agents · Verify: those pass · Commit with 52: "Agents load their own guide when the handoff names none"
- [x] 54. Add the fallback line to the 12 existing agents · Verify: agents check PASS, body ≤ 45 lines · Commit: "Existing agents fall back to SKILL.md routing"
- [x] 55. CHANGELOG `[3.2.0]` addition; SOURCES.md checksums (agents) · Commit: "CHANGELOG and SOURCES: self-loading guides"
- [x] 56. Local-path scan (approved addition): search every file changed on `craft-agents` for absolute local paths (home and temp folders), the macOS username and scratchpad session IDs; replace with neutral descriptions; add a validator check that committed files can't contain them. Then full verification: `python3 tests/validate.py --cli`; `claude plugin validate --strict ./plugin` and `.`; `git diff --check main...craft-agents`; outside-name scan
- [x] 57. Re-smoke, 2 runs: a fresh clone of the scratch sample project (`sample-shop-2`, same project-level isolation, no earlier map or memory files, nothing deleted), `craft-graph` and `craft-memory` dispatched directly by name with no guide in the handoff; confirm `docs/craftline/map/map.json` (with `sha`, `nodes`, `edges`) and `docs/craftline/memory/index.md` lines `- M-001 · <date> · <type> · <title> · entries/<slug>.md` with `entries/<slug>.md`
- [x] 58. Report, naming the extension agents not run live: `craft-clip`, `craft-video`, `craft-voice`, `craft-cli` (4 of 10; the other 6 ran in Phase 2)

## Open questions
- none

## Ledger
- 1. done · a4f4d81 · verified by `python3 tests/validate.py` → ALL CHECKS PASSED
- 2. done · 67dbfd5 · verified by `python3 tests/validate.py` → wrong phrase gave 'missing rule', real phrase → ALL CHECKS PASSED
- 3. done · 748a198 · verified by `python3 tests/validate.py` → ALL CHECKS PASSED, no scenario changed (the ext-index-only test runs in Task 5, once the index exists)
- 4. done · 732df4d · verified by `python3 tests/validate.py` → links pass; checksum line added with Task 5
- 5. done · 960c1ca · verified by `python3 tests/validate.py` → 82/82 scenarios PASS (gate phrase 'run board' collided with 'Azure Boards… dry run', renamed); expected until Tasks 6/36: shared-rules unrouted, SKILL.md 13,063 > 12,250, growth +18.9% > 15%
- 6. done · 40ff5ff · verified by `python3 tests/validate.py` → graph-map, graph-drift-report, graph-not-loaded fail first, then PASS (validator fix: an index's **Use for** line no longer resets its folder); owner check clears in Task 7
- 7. done · ae07157 · verified by `python3 tests/validate.py` → agents: 13, each capability owned once; only the Task 36 limits fail
- 8. done · 426e814 · verified by `python3 tests/validate.py` → memory-recall and memory-private-not-stored fail first, then PASS with rules 'cite the entry IDs', '<private>', 'is never stored'; memory-not-loaded PASS
- 9. done · 0225d57 · verified by `python3 tests/validate.py` → agents: 14, each capability owned once; only the Task 36 limits fail
- 10. done · d27d204 · verified by `python3 tests/validate.py` → cave-digest-log, cave-terse-mode, cave-memory-file fail first, then PASS (rules 'Kept exactly', 'Never drop', 'irreversible', 'Back up'); gate gained 'compress the memory file'
- 11. done · d0aed35 · verified by `python3 tests/validate.py` → agents: 15, read-only tools confirmed; only the Task 36 limits fail
- 12. done · c1d0e55 · verified by `python3 tests/validate.py` → clip-run-board fails first, then PASS (rules 'two identical failures', 'irreversible', 'never dispatches'); signal 'run board status' implied audit, renamed 'update the run board'
- 13. done · 0639b9b · verified by `python3 tests/validate.py` → agents: 16, each capability owned once; only the Task 36 limits fail
- 14. done · be77172 · verified by `python3 tests/validate.py` → setup-recommend and setup-config-check fail first, then PASS (rules 'Project facts', 'Never writes', 'allowlist', 'untrusted content', 'Secrets in config')
- 15. done · ad88d87 · verified by `python3 tests/validate.py` → agents: 17, read-only tools confirmed; only the Task 36 limits fail
- 16. done · 91b65a9 · verified by `python3 tests/validate.py` → video-promo fails first, then PASS (rules '9:16', 'licensed', 'Frame QA'); video-not-loaded PASS; gate gained 'product video'
- 17. done · 61ec1b0 · verified by `python3 tests/validate.py` → agents: 18; only the Task 36 limits fail
- 18. done · 52b8e95 · verified by `python3 tests/validate.py` → voice-tts and voice-clone-consent fail first, then PASS (rules 'Ask which engine', 'SRT', 'explicit consent', 'refuse'); one run hit a missing maintenance.lock in the Git sandbox's temp repo, two re-runs 30/30
- 19. done · 313c901 · verified by `python3 tests/validate.py` → agents: 19; only the Task 36 limits fail
- 20. done · 3b88b57 · verified by `python3 tests/validate.py` → reach-youtube-transcript, reach-cookies-refused, reach-post-refused, reach-health-check fail first, then PASS (the hard-rule sentence asserted verbatim); reach-not-loaded PASS after narrowing the gate from 'youtube' to 'youtube transcript/subtitles'
- 21. done · 52df19b · verified by `python3 tests/validate.py` → agents: 20, read-only tools confirmed; only the Task 36 limits fail
- 22. done · 3827f7f · verified by `python3 tests/validate.py` → cli-blender-render and cli-wrapper fail first, then PASS (rules 'copies', 'UI automation', 'JSON in', 'State file', 'end-to-end test'); cli-not-loaded PASS; gate gained melt, ffmpeg
- 23. done · a42fe1b · verified by `python3 tests/validate.py` → agents: 21 (12 + 9), every capability owned once; only the Task 36 limits fail
- 24. done · 2ada94c · verified by `python3 tests/validate.py` → forms-direct rules fail first, then PASS; all scenarios otherwise unchanged
- 25. done · 0aadd7b · verified by `python3 tests/validate.py` → deslop-pass fails first, then PASS (rules 'STOP for approval', the fix order, 'Never change product behaviour'); deslop-not-loaded keeps bolder.md
- 26. done · 5e713d5 · verified by `python3 tests/validate.py` → qa-exploratory fails first, then PASS (rules 'failing test', 'could not be tested', 'double submit'); qa-not-loaded keeps a unit-test request off the QA guide
- 27. done · 57b906a · verified by `python3 tests/validate.py` → plan-review-fresh-eyes fails first, then PASS (rule 'Fresh-eyes plan review' in the index); spec-reviewer body within 45 lines, per-task check unchanged
- 28. done · 3655a31 · verified by `python3 tests/validate.py` → links resolve; scenarios unchanged; only the Task 36 limits fail
- 29. done · dabbe21 · verified by `python3 tests/validate.py` → git-release and git-plus-backend rules fail first, then PASS; git-workflow.md already required the repo's convention, so only the Conventional Commits fallback was added
- 30. done · 97ccc6d · verified by `python3 tests/validate.py` → graph-not-loaded rules ('outside the diff', 'given longer timeouts') fail first, then PASS
- 31. done · 361857c · verified by `python3 tests/validate.py` → dispatch-rule phrases still present; scenarios unchanged
- 32. done · cc96d2c + a1f7d4d · verified by `python3 tests/validate.py` → GUIDE.md within the approved 6,500 cap (D2 applied here, with a comment in validate.py); only the D1 limits fail (follow-up commit trimmed 19 characters the first commit left over)
- 33. done · 89daf35 · verified by `python3 tests/validate.py` → install-docs, plugin-layout and directory-rules checks pass; PRIVACY.md and plugin/README.md list the new reads (public platforms, screen capture, memory and map files) and sends (cloud TTS text, research requests)
- 34. done · 627e8d6 · verified by `python3 tests/validate.py` → integrity 116 checksums, NOTICE mirrors identical; `claude plugin validate --strict ./plugin` → passed
- 34a. done · c002ecf · verified by `python3 tests/validate.py` → model check fails on the three files first, then PASS; no other agent has a model line; `claude plugin validate --strict ./plugin` → passed
- 34b. done · 1f64131 · verified by `python3 tests/validate.py` → install-docs check passes; minimum version v2.1.257 from code.claude.com/docs/en/sub-agents
- 36. done · 3465415 · measured SKILL.md 14,197 chars and +25.1% growth (115 scenarios); caps set to 14,200 and +26% (rounded up, within the approved 14,500 / +26%); GUIDE cap applied in Task 32 · verified by `python3 tests/validate.py` → ALL CHECKS PASSED
- 35. done · 6dd3e7f · verified by `python3 tests/validate.py` → manifest 3.2.0 = SKILL.md 3.2.0, ALL CHECKS PASSED; CHANGELOG [3.2.0] marked development version (no release requested)
- 37. done · uncommitted · verified by `python3 tests/validate.py --cli` → ALL CHECKS PASSED (Skills CLI 1.7.6 and 1.9.0 discover craftline; git sandbox 30/30; updater sandbox 90/90; 115 scenarios, +25.1% of +26%); `claude plugin validate --strict ./plugin` and `.` → passed; `git diff --check main...craft-agents` clean; throwaway install → 1 skill, 21 agents
- 38. done · 4c375ed · outside-name scan of `git diff main...craft-agents`: only allowed tool/platform names plus pre-existing credit lines; relabeled one bundled-source link (commit before this one). Whole-branch read-only code-reviewer: 0 Blocker, 2 Major, 9 Minor, 3 Nit, all fixed in 4c375ed; 3 negative scenarios added (qa-not-debugging, cave-not-copy, video-storyboard); gate-subset check proven by removing 'storyboard'. Re-verified: `python3 tests/validate.py --cli` → ALL CHECKS PASSED (118 scenarios, +25.8% of +26%, SKILL.md 14,365 of 14,400); `claude plugin validate --strict ./plugin` and `.` → passed; `git diff --check` clean. The Git sandbox twice hit a missing maintenance.lock in its temp repo; re-runs pass 30/30
- 39. done · report given in chat
- 40. done · 120d442 · verified by `python3 tests/validate.py` → ALL CHECKS PASSED
- 41. done · lands with 42 · verified by `python3 tests/validate.py` → reverse-teardown and the three refusal scenarios FAIL first; reverse-not-loaded PASS
- 42. done · ff1207a · verified by `python3 tests/validate.py` → all 5 reverse scenarios PASS with refusal rules verbatim; gate-subset and directory-rules checks pass; owner and limits pending (43, 47)
- 43. done · 3324715 · verified by `python3 tests/validate.py` → agents: 22, each capability owned once, no model line accepted; only the Task 47 limits fail
- 44. done · 45f0da3 · verified by `python3 tests/validate.py` → install docs, links and plugin layout pass; GUIDE.md 6,675 chars (cap set in 47)
- 45. done · 905bcdf · verified by `python3 tests/validate.py` → integrity passes; NOTICE.md already covers references/extensions/ and plugin/agents/ by folder, so both copies stay unchanged and identical
- 46. done · f77dd7f · CHANGELOG [3.2.0] lists craft-reverse, 22 agents, 123 scenarios; limit numbers follow in 47
- 47. done · c2ffaf7 · measured SKILL.md 14,496, GUIDE.md 6,675, growth +27.1% (123 scenarios); caps 14,500 / 6,700 / +30%, all within the ceilings 15,500 / 6,800 / +30% · `python3 tests/validate.py` → ALL CHECKS PASSED
- 48. done · uncommitted · `python3 tests/validate.py --cli` → ALL CHECKS PASSED (22 agents, 123 scenarios, +27.1% of +30%, git sandbox 30/30, updater 90/90, Skills CLI 1.7.6 and 1.9.0 discover craftline); `claude plugin validate --strict ./plugin` and `.` → passed; `git diff --check main...craft-agents` clean; throwaway install → 1 skill, 22 agents; Phase 2 name scan: only allowed tool, platform and existing product names, plus the reserved example.com
- 49. done · live smoke, 7 `claude -p --plugin-dir` runs in the session scratchpad's smoke/sample-shop: init events load only craftline@inline 3.2.0 from the branch (the project's enabledPlugins false hid the installed 3.1.0; user settings unchanged, still enabled); models from subagent transcripts: craft-cave, craft-memory, craft-agent-reach → claude-haiku-5-5, craft-code-setup, craft-graph, craft-reverse → claude-opus-5-5; craft-agent-reach refused cookies in practice; craft-reverse asked before installing Playwright, then with approval installed it project-locally (Chromium in node_modules) and wrote a 155-line teardown tagged [O] 41 / [I] 13 plus 9 screenshots; finding: agents dispatched without their guide in the handoff improvised formats (edges.json, D-001 IDs, a cache-wide install offer)
- 50. done · report given in chat
- 51. done · 9d095ca (also fixed e6a6aed's ledger line, which carried a local path with a former ID) · verified by `python3 tests/validate.py` → ALL CHECKS PASSED
- 52. done · lands with 53–54 · verified by `python3 tests/validate.py` → all 22 agents FAIL 'needs exactly one **Guides:** line' first; wrong-guide and missing-path cases each caught
- 53. done · lands with 54 · the 10 extension agents pass
- 54. done · 091d121 (tasks 52–54 in one commit so no commit leaves the validator failing) · verified by `python3 tests/validate.py` → ALL CHECKS PASSED, 22 agents
- 55. done · CHANGELOG [3.2.0] gains the self-loading guides and the validator rule; SOURCES.md agent checksums already refreshed in 091d121
- 56. done · bdc043a · local-path scan: no hits in tracked files (only this plan's own task text, reworded); new check_local_paths scans tracked and new files for home/temp paths, the macOS username (read at runtime) and UUID session IDs, negative-tested for all three; e6a6aed's history still carries the scratch path (removed in 9d095ca; rewriting history needs approval) · `python3 tests/validate.py --cli` → ALL CHECKS PASSED; `claude plugin validate --strict ./plugin` and `.` → passed; `git diff --check` clean; name scan clean
- 57. done · re-smoke, 2 `claude -p --plugin-dir` runs in a fresh clone (sample-shop-2, same project-level isolation, only craftline@inline 3.2.0 loaded); handoffs named no guide; both subagents read their guide and shared-rules.md first: craft-graph wrote map.json (sha = HEAD, built, 9 nodes, 12 edges tagged read/inferred) and map.md; craft-memory wrote index line '- M-001 · 2026-11-30 · decision · … · entries/integer-cents-prices.md' and the agreed entry format
- 58. done · report given in chat

### SHA map after the 2026-12-02 history rewrite
Two plan lines were corrected in every commit snapshot from e6a6aed on (a local scratch path, and the quoted path patterns of Task 56), using the exact wording later commits wrote. Final files are unchanged. Ledger lines above cite the old SHAs; the new ones are:

| Old | New | Commit |
| --- | --- | --- |
| e6a6aed | aa5a6bd | Plan ledger: craft-reverse verification and smoke test |
| 9d095ca | 478cc11 | Plan self-loading agent guides |
| 7edfe28 | 56c494f | Plan: approved additions for Phase 3 |
| 091d121 | 2802ecc | Agents load their own guide when the handoff names none |
| 185cc2a | a7634b4 | Plan ledger: tasks 52-54 |
| 19514f1 | 31a0b70 | CHANGELOG: self-loading agent guides |
| bdc043a | d43bf12 | Validator: no local paths, usernames or session IDs in tracked files |
| faa6bf7 | ced559f | Plan ledger: tasks 55-56 |
| c38014d | 05297e9 | Plan ledger: re-smoke and report |
