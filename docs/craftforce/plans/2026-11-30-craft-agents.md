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
- [ ] 28. Craftforce hooks · docs: `using-craftforce.md` resume protocol → Craftmemory; `writing-plans.md` → CraftGraph before planning; `subagent-driven-development.md` → Craftcave and Craftclip (short links only) · Commit: "Craftforce: link the map, memory, compressor and run board"
- [ ] 29. Delivery (M) · docs: `git-recovery-and-release.md` deploy rollback and health check; `git-workflow.md` commit-message rule · scenario rules on `git-release` style prompt ("rollback") · Commit: "Git: rollback-first deploys and commit-message convention"
- [ ] 30. code-reviewer (N) · docs: `references/frontend/review-and-release.md` (callers and dependents outside the diff; weakened, skipped or longer-timeout tests) · scenario rules ("outside the diff") · Commit: "Review: check callers outside the diff and weakened tests"
- [ ] 31. Agent plans · docs: `references/workflows/agent-plans.md` parallel-safe list adds `craft-cave`, `craft-code-setup`, `craft-agent-reach`; handoff may ask for the compact return format · Commit: "Agent plans: new read-only agents and compact returns"
- [ ] 32. GUIDE.md "what can you do" (per D2) · docs · Commit: "Guide: the nine extension agents"
- [ ] 33. README.md, INSTALL.md (12 → 21 agents), `plugin/README.md` (agents table, "What it reads and sends"), PRIVACY.md (per D3) · docs · Commit: "Docs: 21 agents and updated data disclosure"
- [ ] 34. Manifests and provenance · `plugin/.claude-plugin/plugin.json` description and keywords, `.claude-plugin/marketplace.json` description, NOTICE.md (both copies identical), SOURCES.md rows and checksums for new or changed original files · Commit: "Manifests, NOTICE and SOURCES for 3.2.0"
- [ ] 34a. Agent models (D6)
  - Files: `tests/validate.py` (`AGENT_KEYS` already allows `model`; add `HAIKU_AGENTS = {"craft-cave", "craft-memory", "craft-agent-reach"}` and check that exactly these set `model: haiku` and no other agent has a `model` line); add `model: haiku` to the three agent files
  - Test first: add the check, see it fail on the three files, then add the lines
  - Verify: `python3 tests/validate.py` → agents check PASS
  - Commit: "Run craft-cave, craft-memory and craft-agent-reach on Haiku"
- [ ] 34b. INSTALL.md "Agent models" note (docs): three light agents run on Haiku to save usage; every other agent uses the main session's model; one model for all: `CLAUDE_CODE_SUBAGENT_MODEL=<model>` plus `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (Claude Code v2.1.257 or later) · Commit: "INSTALL: agent models"
- [ ] 35. Version 3.2.0 and CHANGELOG (mention the three Haiku agents) · `plugin.json`, SKILL.md `metadata.version`, CHANGELOG `[3.2.0]` (unreleased until you ask) · Commit: "3.2.0"
- [ ] 36. Limits per D1 (measured, capped) and D2 · `tests/validate.py` `MAX_CONTEXT_GROWTH`, `SKILL_MD_MAX_CHARS`, `GUIDE_MAX_CHARS` with a comment naming 3.2.0 · Commit: "Validator: limits for 3.2.0"
- [ ] 37. Full verification · `python3 tests/validate.py --cli` → ALL CHECKS PASSED; `claude plugin validate --strict ./plugin` and `.` → passed; `git diff --check` clean; throwaway plugin install lists 21 agents
- [ ] 38. Outside-name scan and whole-branch review · scan `git diff main...craft-agents` for project, product and author names outside the tool allowlist, remove any; one read-only `code-reviewer` pass on the branch against the spec; fix findings (re-run Task 37)
- [ ] 39. Report · branch, commits, files added and changed, exact commands and results, anything unverified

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
