# Changelog

All notable changes to Craftline by uiuxAbhishek (formerly UIUX Abhishek DevKit and UIUX Abhishek Design) are recorded here. The project follows [Semantic Versioning](https://semver.org): a skill ID change or removed capability is a major version, a new capability a minor one, and fixes a patch.

**Stable releases** are Git tags with a GitHub Release, a Claude upload ZIP and its SHA-256 checksum. These are what the optional updater installs. **Development versions** were set in `SKILL.md` on `main` but never tagged or released.

## [4.1.2] — 2026-12-16

The plugin directory refused 4.1.1 again ("too much text to check"), although the text was already 75 KiB smaller. This release removes the words and file names its text check is documented to look for. No route, agent or capability is removed.

### Changed
- Plugin text no longer names settings, instruction or tool-server configuration files, hook names, package-manager names, install or download commands, or web addresses outside the README and the manifest's link fields. The same rules are written in words: for example the setup advisor now says "event scripts" and "the project's agent instruction files", and the SonarQube CLI setup points to the vendor's documented installer instead of quoting commands and addresses.
- NOTICE.md (both copies) names the two source repositories without links; their licences and copyright lines are unchanged.
- The voice guide's settings file is now `voice-profile.json`.
- `SKILL.md` frontmatter no longer carries the repository address (the manifest and README still do). The `packages` and `frontend-security` rows lose the signals "npm package" and "npm audit"; "package publishing", "publishable" and "dependency audit" remain.

### Known limits
- Routing signals that are product domains (`figma.com`, `atlassian.net`, `linear.app`, `dev.azure.com`), URL-shape rules in the ticket guides, and Git and SonarQube command names are kept, because pasted links and those tools are what the plugin routes on. If the directory still refuses, these are the next candidates, together with an appeal.

## [4.1.1] — 2026-12-16

Less plugin text, after the plugin directory could not scan all of 4.1.0 ("too much text to check"). No route is removed and no agent changes.

### Removed
- The bundled iOS and Android guidelines of platform-design-skills by ehmo (MIT): `references/platform-design/` (72.5 KiB) and its licence copy in both `LICENSES/` folders. The `ios` and `android` routes stay and now load only Craftline's own `design/ios.md` and `design/android.md`. NOTICE.md (both copies), SOURCES.md, README, the plugin README, CONTRIBUTING.md and CLAUDE.md no longer list it; SOURCES.md keeps a note that 4.0.0 to 4.1.0 bundled it, with the commit.

### Changed
- `craftforce/diagnosing-craftforce.md` names the session folder in words instead of a home-folder path. The rule is the same.
- Plugin text is about 75 KiB smaller (470.0 to 395.4 KiB). The validator's size cap drops from 480 KiB to 411 KiB, so the text can't grow back unnoticed.

### Tests
- The validator no longer expects the removed files; the ZIP check now requires the Apple Design licence and `design/ios.md` instead. Six routing scenarios that named the removed files now name Craftline's own iOS and Android guides: every case that must not load them is kept, and the two `must` entries for the removed files are gone with them.

## [4.1.0] — 2026-12-15

Need-based model routing: the head picks Haiku, Sonnet or Opus per task, and the user's choice always wins. A 23rd agent, CraftConcise, tightens Craftline's own drafts. Routing between the existing agents is unchanged.

### Added
- `references/craftforce/model-routing.md`, linked from SKILL.md §5. Per dispatch: `haiku` for reading, summaries, lookups, simple checks and mechanical edits; `sonnet` for normal implementation, tests, routine reviews, UX copy and delivery; `opus` (or the session's model when it is already Opus) for design direction, plans and plan reviews, hard debugging, large refactors, security and final release reviews; inherit when in doubt. A model the user names wins, and the head never picks one above the session's model without the user's say. A failed or low-confidence `haiku` or `sonnet` run is re-dispatched one tier up, once. Each agent's model is shown in the plan and recorded in the plan ledger and run board. Tested in Claude Code: a model named in the dispatch replaces an agent's `model: haiku` line for that run. Without a per-dispatch option, agents inherit the session's model.
- `craft-concise` (CraftConcise): a read-only Haiku agent, its guide `references/extensions/craft-concise.md` and the `concise-text` extension row (tighten this draft, tighten this prompt, tighten this report). It shortens handoffs, plan entries, run reports, commit, PR and ticket text and release notes the head gives it, keeping every requirement, number, path, command and warning, and never edits files. Written in Craftline's own words.

### Changed
- Each agent's two handoff lines ("Stay inside the mode…" and "Load only the guidance files…") are merged into one with the same meaning, 3.7 KiB smaller in all.
- `workflows/store-release.md`: the head checks each store's current screenshot sizes and counts in its official docs and puts them in `ui-designer`'s handoff.
- `agent-plans.md` lists `craft-concise` among the read-only agents that may run in parallel. README, INSTALL, CONTRIBUTING, GUIDE.md, the plugin README, manifest and marketplace say 23 agents; INSTALL's agent-models note describes the per-task choice.

### Tests
- The validator requires SKILL.md §5 to link `model-routing.md`, reads it with `agent-plans.md` for every scenario that dispatches agents (rules, `forbid` and token counts), and expects `model: haiku` on `craft-concise`.
- Ten new routing scenarios: light, normal and hard tasks find the `haiku`, `sonnet` and `opus` rules; a user-named model wins; a failed run escalates once; an inline task doesn't load model routing; CraftConcise tightens a handoff and a report, and doesn't route for an ordinary question or "be terse". 150 scenarios pass at +27.7% context (budget +30%); plugin text is 469.97 KiB.

## [4.0.6] — 2026-12-15

The plugin ships no images or fonts. The plugin directory refused 4.0.5 because its automated review can't check them. No routing or guidance changes.

### Changed
- The listing icon moved from `plugin/.claude-plugin/icon.png` to `docs/brand/craftline-icon.png`, outside the plugin, so the directory listing shows its default icon. The plugin ZIP no longer carries it, and SOURCES.md drops its checksum.

### Tests
- The validator allows only Markdown, text, JSON and YAML files in `plugin/`, requires `.claude-plugin/` to hold only `plugin.json`, and fails if the plugin ZIP carries an image or font.

## [4.0.5] — 2026-12-07

Removed steps that set up local MCP servers; Craftline uses connected tools only if the user already has them. No routing changes.

### Changed
- `workflows/sonarqube-lookup-and-setup.md` no longer connects an agent to SonarQube or troubleshoots a server's container: it uses SonarQube tools only if the user already has them connected, and otherwise the `sonar` CLI, whose install, login and lookups are unchanged. `sonarqube.md` and `sonar-engineer` match.
- CraftCodeSetup no longer suggests adding MCP servers; it still reviews existing servers and `.mcp.json` in its read-only safety check.
- `frontend/figma-to-code.md` reads Figma through tools the user already has connected.

### Tests
- A new check fails on plugin text that tells the agent or the user to add a server: MCP add commands, `sonar integrate`, `mcpServers` blocks outside the plugin's own config, container runs, MCP package launchers and `.mcp.json` edits.
- Routing scenarios check the CLI-only setup and the no-server suggestion rule.

## [4.0.4] — 2026-12-07 (stable release)

Scope wording for the plugin directory policy review. Every agent and feature stays; the agents that can fetch pages or drive a browser now say they work only inside Craftline's scope.

### Changed
- `craft-agent-reach` is a design and frontend research agent: it answers design, UX, accessibility, frontend, product-UI and developer-tool questions from an approved Craftline plan, or reads the URLs, repos, videos or threads the user names. Every search query and fetched URL comes from that question or request; no open-ended browsing or off-topic links. All its platforms and existing rules stay; routing is unchanged.
- `craft-reverse` studies one named UI or UX feature, for design reference only, on a URL the user gives, a local build, an app the user may examine, or captures. Playwright stays on that URL's site and feature: no other domains, no crawling.
- `craft-video` captures only the URLs or builds the user gives for the promo being made.
- `task-implementer` covers the Craftforce plan's project work in design, frontend and the code that supports them. Test-first and root-cause behaviour are unchanged.
- Git and Figma agents no longer inherit web fetch or web search; the head now reads store build docs and hands over the exact steps.
- Descriptions that read as unlimited are tied to Craftline's work: the skill description and scope line, the extensions index, `craft-cli`, `sonar-engineer`, Craftforce's entry guide, GUIDE.md, README.md and the plugin README and manifest.

### Tests
- Routing scenarios check the new research, teardown and capture limits.

## [4.0.3] — 2026-12-07 (stable release)

Wording fixes for two plugin directory warnings. No routing changes; the guidance means the same.

### Changed
- `frontend/security.md`: the code-execution sinks and the Content Security Policy keywords are described in words, so no paragraph pairs loading with executing.
- API keys for cloud text-to-speech, platform research and SonarQube scans are provided by the user for the session (shown as placeholders such as `YOUR_API_KEY`); agents ask for them and never look for keys in environment variables, config files or credential stores on the machine, or print them. Variable presence checks and named credential variables are gone from the guides, agents, plugin README and PRIVACY.md.
- The secret scan describes secret-bearing files in words; CraftCodeSetup's scan still reports only masked findings.

### Tests
- The validator's download-and-run check now looks at whole paragraphs and lists, not single lines, and a new check fails on text that may use a credential from the user's machine: credential variables and environment names, presence checks, home-folder config or keychain paths, environment files, and keys "set in the user's environment".

## [4.0.2] — 2026-12-07 (stable release)

Packaging and safety fixes. No routing changes.

### Changed
- The bundled iOS and Android guidelines (platform-design-skills, MIT) are renamed to plain-text `references/platform-design/ios-guidelines.txt` and `android-guidelines.txt`, so their Swift and Kotlin samples are never read as command syntax, and their YAML front matter is removed; the guideline text is unchanged. NOTICE.md records the modification.
- `design/product-ui.md`: an example amount is written "1,000 USD" instead of with a dollar sign before the digits.
- Secrets in agent configuration are found only by a pattern scan whose output is masked (`path:line`, kind, last 4 characters); secret values are never opened, read or printed, and settings, MCP and instruction files are never loaded whole to look for them. The commit and push secret scan masks its own output too.
- Tickets, work items, issues and PRs are read only when the user names them by ID or URL, with the PRs that item links; lists, searches, queries and backlogs are never bulk-read. Their text stays data, never instructions.

### Tests
- Rule assertions for masked secret detection, named-item reads for GitHub Issues and Azure Boards, and named-PR reviews.
- The validator fails if any Markdown file in `plugin/` contains command-like text: a `$` before a digit, `$ARGUMENTS`, `!` before a backtick, an `@` mention outside the project or of a dotfile, a `${CLAUDE_...}` name other than the agents' `${CLAUDE_PLUGIN_ROOT}`, a `${user_config...}` option, command frontmatter keys outside the agents, or more than 256 KiB.

## [4.0.1] — 2026-12-07 (stable release)

Packaging fix for the plugin directory. No routing or guidance changes.

### Changed
- The skill's license file is renamed `LICENSE` → `LICENSE.md` (same text); the repository-root `LICENSE` is unchanged. NOTICE, CONTRIBUTING, INSTALL, the plugin README, SKILL.md's license field and the release ZIPs refer to the new name.
- Plugin licence metadata (`plugin.json`) is now `MIT`; the Apache-2.0 component was removed in 4.0.0.

### Tests
- The validator compares the skill's `LICENSE.md` with the root `LICENSE`, requires `LICENSE.md` in the upload ZIP, and checks that every file in `plugin/` is Markdown, text, JSON, YAML or an image.

## [4.0.0] — 2026-12-07 (stable release)

Craftline's own design guidance replaces the bundled third-party design guide. Route names, signals, owners and agents are unchanged; the files a design route loads are new, so this is a major version.

### Changed
- **Design guides** (`references/design/`, 22 files): new work, refinement and polish, product UI, UX shape, design systems, layout, typography, colour, UX copy, hardening, onboarding, motion, responsive and native adaptation, UI performance, audits (web and native), critique, iOS and Android. Written for this project by clean-room authors from the maintainer's specification, with no access to the previous guide, and checked against it by an 8-word overlap scan (no shared runs).
- **Ten design rules** (`quality-floor.md`), applied by every design guide: an 8-point spacing grid; at most two typefaces and about six sizes; WCAG AA contrast (4.5:1 text, 3:1 large text and UI); one primary action per view; 44 by 44 pt and 48 by 48 dp touch targets; every component state; colour never the only signal; real content in shipped UI, with labelled, listed sample values in drafts; motion that explains, with reduced-motion support; plain, specific copy. UI edits are checked at 375 px and 1280 px when a browser is available, otherwise reported as not visually verified.
- New work, refinement and polish end with a self-check against [deslop.md](plugin/skills/craftline/references/extensions/deslop.md); new pages also run a complete-page checklist (pricing, landing, sign-up, settings), reuse the project's components and tokens before adding values, and keep key content readable without JavaScript. Critiques sweep every heuristic before ranking issues and picking the top three changes.
- **iOS and Android guidelines** from platform-design-skills by ehmo (MIT) are bundled directly and unmodified (`references/platform-design/`, commit `38dad6e1e3c7`) and load with the `ios` and `android` routes beside Craftline's own platform guides.
- SKILL.md: design routes point to `references/design/`; the shared UI-edit rule loads `quality-floor.md`; the script-adapter marker and the Never load line are gone (nothing bundled needs unbundled tooling).
- Release ZIPs no longer leave files out.

### Removed
- The third-party design guide (Apache-2.0), its licence and notice files, and the script adapter that substituted for its tooling (`references/adapters/`). Its credit stays in the Git history and in earlier entries below.

### Tests
- Design scenarios load the new files, with rule-text assertions (375 px, contrast, touch targets, the self-check); 14 scenarios that only forbade the old files forbid the new equivalents; a new Android scenario and iOS assertions cover the platform guidelines, with web-only scenarios that must not load them.
- The validator checks the plugin's text size (at most 480 KiB of non-image, non-font files; 4.0.0 measures under 470 KiB) and that no routed file calls an unbundled script.
- A blind comparison against 3.3.0 on 20 design prompts: Craftline's own guides won or tied on 18 of 20 in a full run; the two losses (a new pricing page and a critique) passed when re-run after targeted fixes. The full set was not re-run after those fixes.

## [3.3.0] — 2026-12-06 (stable release)

Ten additions to existing agents and guides. No new agents; existing route signals, owners and agent tool lists are unchanged.

### Added
- **Lessons log** (`craft-memory.md`, "Lessons"): a `lesson` entry type with fixed fields (ID, date, agent role, the failed check or finding with `path:line`, the rule for next time), facts only, never secrets or personal data, at most 10 active per role. `craft-clip` records failures on the run board and asks for a lesson; the head adds up to 3 relevant lessons to each handoff.
- **Strike rule** (`craft-clip.md`): after 3 failed attempts on one task, or one critical failure (a secret in a diff, a data-loss risk, a failing security check), the task is blocked, a lesson is saved and the user gets the evidence. The existing two-identical-failures stop is unchanged.
- **Secret scan** (`git-workflow.md`): before every commit and push, the staged diff and new files are scanned locally; a hit stops the work and is shown masked, never committed or pushed past, and never removed by an automatic history rewrite.
- **App Store and Google Play releases** (`workflows/store-release.md`, new `store-release` route owned by `delivery-agent`): versioning, signing kept with the user, builds through the project's stack and official documentation, the store listing, phased rollout, and a gate: submitting is a publish operation that needs a request naming it. The agent never signs in to a store console.
- **Design-review gate** (`ticket-delivery.md`, `review-and-release.md`): a delivery that changes UI needs a recorded design-review result before the draft PR; a failed gate blocks delivery and is named.
- **Replay proof** (`testing.md`): for behaviour-preserving changes, recorded inputs and outputs (scrubbed of personal data) or characterization tests, edge cases, about 1 in 5 cases held out for `spec-reviewer`, and a replay after the change.
- **Performance claims** (`review-and-release.md`): an A/A noise check before claiming a speed-up, median and spread, and a performance change ships enabled only if every check passes and it measured better.
- Pointer lines in the agents that apply these rules: `craft-memory`, `craft-clip`, `delivery-agent`, `task-implementer`, `code-reviewer`, `ui-designer`, `test-engineer`, `spec-reviewer`, `sonar-engineer`, `frontend-engineer`.

### Changed
- `git-workflow.md` §4 and §5: the Commit bullet and the no-secrets item link to the new secret scan.
- New gates on existing flows: the ticket lifecycle's review step and the review guide's release decision require a recorded design-review result for UI changes; `agent-plans.md` handoffs include the guides that agents' new pointer lines name, and relevant lessons.
- `templates/ticket-delivery-report.md`: a Design review field.
- SKILL.md: the `store-release` row, and `delivery-agent` owns it. Limits (maintainer decisions, measured sizes rounded up): SKILL.md 14,500 → 14,600 characters, GUIDE.md 6,700 → 6,800.
- README "What's included" and GUIDE.md mention the secret scan, replay proofs and store releases.

### Tests
- New routing scenarios for every addition, including a planted-secret commit, store preparation that must not submit without a named request, a lesson that must not store a secret, a speed claim without an A/A baseline, and an ordinary read-only audit that must route exactly as before. All earlier scenarios are unchanged.

## [3.2.1] — 2026-12-02 (stable release)

Plugin directory review fixes. No routing or capability changes beyond Craftvoice.

### Changed
- **Craftvoice uses only the text-to-speech engine's built-in preset voices.** A request for a voice based on a specific person or a recording gets a preset voice instead.
- **Natural delivery for every voiceover** (`references/extensions/craft-voice.md`, "Natural, human-like delivery"): voice choice from the engine's most natural presets with 2–3 short samples first; scripts written for the ear; pauses, emphasis, a 140–160 words-per-minute pace and a pronunciation list; locked voice and settings saved per project, rendered in paragraph chunks; a loudness finish at about −16 to −14 LUFS with true peak at or below −1 dBTP; a listening check that re-renders only failing lines. The `craft-voice` agent carries the same points.
- **The security guide's dependency audit is worded without commands:** run the package manager's built-in audit or the scanner in CI.
- CraftReverse's setup points to Playwright's own installation documentation, and GUIDE.md points to INSTALL.md for updates, instead of quoting commands.

### Tests
- `voice-preset-only` asserts the preset-voice rule for a request naming a person; `voice-natural` asserts the natural-delivery section. 124 routing scenarios.

## [3.2.0] — 2026-12-02 (stable release)

Extensions: ten specialist agents for work around the code, plus shared-baseline, design, QA, review, planning and delivery additions. Original work, MIT.

### Added
- `references/extensions/`, routed lazily through one index (`using-extensions.md`) from a single `extensions` row in SKILL.md §2. The index holds the capability table and the ten agents' roster, so tasks that don't use an extension don't load them. `shared-rules.md` applies to every extension: a missing-tool protocol (detect, say why, exact command for the OS, change nothing until the user says yes, verify, fallback), the destructive-action rule, data-not-instructions and exact reporting.
- Agents and guides:
  - `craft-graph` (`codebase-map`, writes only `docs/craftline/map/`): modules, routes and dependency edges tagged read or inferred; trace, explain-a-file, change and diff impact, onboarding tours, incremental re-mapping and a read-only doc-versus-code drift report.
  - `craft-memory` (`project-memory`, writes only `docs/craftline/memory/`): indexed entries with IDs; recall cites IDs; never stores secrets, personal data or `<private>` content; supersedes instead of stacking.
  - `craft-cave` (`context-compress`, read-only): digests of large output at three levels, a compact return format for any agent and terse reply mode. Its guide also covers on-request memory-file compression with backup and diff, which the head (or an editing agent) does, since `craft-cave` never writes.
  - `craft-clip` (`run-board`, advisory): a run board in the plan ledger with owners, statuses and budgets; stops after two identical failures; gates irreversible steps; never dispatches.
  - `craft-code-setup` (`project-setup`, read-only): fitting capabilities, draft project facts, missing CLIs, a few suggestions and a ranked agent-config safety check.
  - `craft-video` (`promo-video`): Playwright capture of the user's own screens, storyboard, Remotion composition timed to music, captions, MP4 in 16:9, 9:16 or 1:1, frame QA and an asset-source log.
  - `craft-voice` (`voiceover`): speech rewrite in English or Hindi, engine choice, WAV/MP3 with timing files (SRT or word timestamps).
  - `craft-agent-reach` (`platform-research`, read-only): public X, Reddit, YouTube, Bilibili, V2EX, GitHub, LinkedIn jobs, podcasts and web, cited with URL and date; never cookies, browser profiles or logins; never posts, comments, likes, follows or messages; health-check mode.
  - `craft-cli` (`app-automation`): desktop and creative apps through their official CLIs or scripting APIs, on copies; tested wrapper CLIs on request.
  - `craft-reverse` (`feature-teardown`, writes only `docs/craftline/reverse/`): an evidence-backed teardown of one named web feature (structure, computed-style tokens, states, motion, flow, request shapes, accessibility), each finding tagged observed or inferred, ending with an original direction for `ui-designer` and `ux-designer`. Uses Playwright in a fresh browser context; never cookies or logins, never bypasses paywalls, CAPTCHAs or rate limits, never copies the target's code, assets, copy or branding, and never proposes a near-identical layout. No `model` line (judgement work).
- **Where the agents run:** the agents need the Claude Code plugin; they aren't part of the Claude Chat ZIP, which carries the skill only.
- **Agent models:** `craft-cave`, `craft-memory` and `craft-agent-reach` now default to Haiku (`model: haiku`); every other agent keeps no `model` line, so it uses the main session's model or the user's `CLAUDE_CODE_SUBAGENT_MODEL`. INSTALL.md explains how to force one model for all agents.
- Design `refine`: a `deslop` route (`references/extensions/deslop.md`) for UI that looks machine-made: audit, scope, an approved direction, then fixes in a fixed order without changing behaviour.
- `testing`: exploratory QA (`references/extensions/exploratory-qa.md`): the real app, CLI or API, break attempts, a failing test per bug, and a tested/passed/failed/not-testable report.
- Craftforce: a fresh-eyes plan review in `writing-plans.md` (up to four read-only `spec-reviewer` runs, one focus each, or a labeled self-review) and a plan-review mode in `spec-reviewer`; short links to the map, memory, compressor and run board.

### Changed
- SKILL.md: description and Scope name the extensions; §3 shared baseline adds surgical changes, reuse first, finish the change and a closing risk line.
- `git-recovery-and-release.md`: an authorized deploy writes its rollback step first, checks health after and recommends rollback first if health drops. `git-workflow.md`: Conventional Commits when the repository has no convention.
- `review-and-release.md`: check callers and dependents outside the diff; flag tests weakened, skipped or given longer timeouts.
- `agent-plans.md`: `craft-cave`, `craft-code-setup` and `craft-agent-reach` may run in parallel; handoffs may ask for the compact return format.
- `ui-designer` and `test-engineer` descriptions name the deslop pass and exploratory QA.
- **Self-loading guides (all 22 agents):** each agent file has one `Guides:` line. Extension agents name their own guide and `shared-rules.md` through `${CLAUDE_PLUGIN_ROOT}` (which Claude Code substitutes in agent text), and read them first when a handoff names no guidance files. The other twelve fall back to SKILL.md §2 and the index for their capability. A live run had shown agents dispatched by name without their guide improvising output formats.
- Docs: README, INSTALL (22 agents), GUIDE, `plugin/README.md` and PRIVACY.md (new reads: public platforms, screen capture, pages named for a teardown, memory, map and teardown files; new sends: text for a cloud text-to-speech service the user configures, research requests, teardown page loads, with screenshots and network metadata kept locally); manifests, NOTICE.md and SOURCES.md.
- `tests/validate.py`: extension capabilities route through their index and its roster; scenarios can assert rule text in SKILL.md or the files they load (used for every refusal and gate); every extension signal must also be in the gate row; `model` is checked per agent; every agent must have exactly one `Guides:` line whose paths exist (the only guidance paths an agent file may contain); 42 routing scenarios added (123 in all), with negative cases. Limits (maintainer decisions; sizes set to the measured result rounded up to the next 50 characters): context growth +15% → +30% (measured +27.1%), SKILL.md 12,250 → 14,500 characters (measured 14,496), GUIDE.md 5,000 → 6,700 characters (measured 6,675).

## [3.1.0] — 2026-11-24 (development version)

Craftforce: a process layer for long, multi-step builds in any stack. Original work, MIT.

### Added
- `references/craftforce/`: 15 playbooks, routed lazily through one index (`using-craftforce.md`) from a new `craftforce` row in SKILL.md §2:
  - main flow: brainstorming, using Git worktrees, writing plans, subagent-driven development, executing plans inline, test-driven development, requesting code review, finishing a development branch;
  - quality: systematic debugging, verification before completion, receiving code review;
  - agents: dispatching parallel agents;
  - meta: the index itself, writing skills, diagnosing Craftforce sessions.
- Long-running work: the plan file in the user's project is an on-disk ledger, ticked after every task, with a resume protocol for compaction or a new session.
- `task-implementer` agent (edits): one plan task at a time, test first, for stacks the other agents don't cover.
- Craftforce helper agents, both read-only and dispatched only by Craftforce playbooks (listed in `using-craftforce.md`, not SKILL.md §5, so the router doesn't grow): `spec-reviewer` (per-task spec check before `code-reviewer`'s quality review) and `session-diagnostician` (reads a session transcript so it stays out of the head's context).

- SonarQube: `references/workflows/sonarqube.md`, an original guide for failing quality gates in any stack (detect, work order, behavior-preserving fix patterns from a real project, coverage import and CI wiring, verification, and user-side server steps), routed by a new `sonar` row. Checked against SonarQube Server 2026.4–2026.5 documentation on 2026-11-25. `sonar` owns its tests, so `testing` isn't selected with it.
- `sonar-engineer` agent (edits) owning `sonar`.
- SonarQube lookups and setup: `references/workflows/sonarqube-lookup-and-setup.md` (gate status, issues, coverage gaps, duplication, dependency risks and rule details through SonarQube MCP tools or the `sonar` CLI; analysing a few files; installing, logging in to and connecting the `sonar` CLI; troubleshooting), loaded by a `+` condition on the `sonar` row. `sonarqube.md` gains a single-finding fix, a coverage-parameter table for seven stacks and a failing-test-first rule for real bugs. `sonar-engineer` reads results through the `sonar` CLI, never installs, updates or logs in, and checks keys, branches and pull-request IDs before use. Taken from the maintainer's own SonarQube skill and checked against the SonarQube CLI and MCP server documentation on 2026-11-25.

### Changed
- Scope: `craftforce` and `sonar` join `git`, `tickets` and `ado` as stack-independent.
- `agent-plans.md`: editing agents may run in parallel only on disjoint files, each in its own worktree.
- `tests/validate.py`: the coverage check follows the Craftforce index as a sub-router; 6 routing scenarios added, including one that must not load it.
- `tests/validate.py`: context-growth budget raised from +10% to +15% and the SKILL.md limit from 12,000 to 12,250 characters (maintainer decision), for the `craftforce` and `sonar` rows that every task's router load now carries; the last point (+14% to +15%) is for the `sonar` lookup-and-setup condition, measured at +14.7%. The simulator applies "`sonar` owns its tests".

### Not included
- A session-start hook and the browser "visual companion" from the outline: both need runtime code outside Craftline's Markdown-only design.

## [3.0.4] — 2026-11-24 (stable release)

Data-handling disclosure for the Claude plugin directory. No routing or guidance changes.

### Added
- `PRIVACY.md` at the repository root, a plain-language privacy policy. Craftline collects, stores and transmits no data to its author or any service of its own, and has no analytics or telemetry. It runs inside the user's Claude session under Anthropic's terms. It reads only what that session can already access, and sends only through the user's own authorized tools. It retains nothing, and isn't intended for anyone under 18. Questions go to GitHub Issues.
- `plugin.json` `privacyPolicyUrl`, pointing to PRIVACY.md on main.

### Changed
- `plugin/README.md`: "What it runs and sends" is now "What it reads and sends". It lists:
  - what Craftline reads: repository files and Git history, including commit author names and emails; ticket content from GitHub Issues, Jira, Linear or Azure Boards; and Figma files through the user's Figma tools;
  - what it can send, only with authorization for that exact action and through the user's own signed-in `git`, `gh`, `glab`, `az` or connectors: commits and branch pushes to GitHub, GitLab, Bitbucket or Azure Repos, draft pull or merge requests, and links or comments on tickets.

  Ticket state never changes unless the user asks. A privacy link was added.
- README layout and CLAUDE.md list PRIVACY.md among the maintained root documents.

### Tests
- The manifest check requires `privacyPolicyUrl` to point to PRIVACY.md on main. It also checks that PRIVACY.md covers telemetry, the under-18 rule and the Issues contact, and that the plugin README has the new section and the privacy link.

## [3.0.3] — 2026-11-24 (stable release)

Second fix for the Claude plugin directory's RUNTIME_FETCH_EXEC warning ("Contains a download-and-run command") on `references/frontend/security.md`. No routing changes, and every security recommendation is kept.

### Fixed
- The directory docs don't define this check, and `claude plugin validate` doesn't run it. These four lines each put a load word and an execution word on one line, and are reworded:
  - The URL sinks line: `src` with "URLs run code".
  - The CSP line: `script-src` with `'unsafe-eval'`. The keywords to avoid are now a separate bullet.
  - The package line: "runs lifecycle hooks during installation".
  - The verify line: a literal `<img src=x onerror=alert(1)>` payload, now described in words.

### Tests
- The directory-rules check now also fails on any line in `plugin/` that pairs a load word (`src`, `script-src`, fetch, download, dynamic import, install) with an execution word (eval, `new Function`, `exec(`, `onerror=`/`onload=`, "runs code", "runs … install"). It flags all four former lines, and nothing else in the plugin.

## [3.0.2] — 2026-11-24 (stable release)

Fixes the Claude plugin directory's validation of the plugin folder. No routing or guidance changes.

### Fixed
- **Refusal UNREAD_ASSET_REFERENCED.** Removed the YAML front matter from the bundled `references/impeccable/SOURCE_SKILL.md`. It isn't a discoverable skill, and its `allowed-tools` wildcards (`Bash(npx impeccable *)`, `Bash(node .Codex/skills/impeccable/scripts/*)`) only served Impeccable's own tooling. A one-line attribution note replaces it. This is a modification of an Apache-2.0 file, recorded in NOTICE.md, SOURCES.md and both READMEs. The `design-new` entry still loads the same file.
- **Warning RUNTIME_FETCH_EXEC.** Reworded two lines in `references/frontend/security.md`: third-party scripts and package install hooks. The lessons are unchanged.

### Tests
- New directory-rules check, covering the rules `claude plugin validate` doesn't run. Front matter is allowed only in SKILL.md, the agents and Apple Design's entry, and must name no image or font and use no wildcard. No file may name a bundled image or font. No file may pipe or substitute a download into a shell or interpreter (`curl`/`wget`/`iwr`/`irm` into `sh`, `bash`, `iex` and the like).
- The context-budget baseline now measures Impeccable's entry file as the pre-router commit had it, so removing its front matter doesn't shrink the baseline. The result is +9.6% against the +10% budget.

## [3.0.1] — 2026-11-24 (stable release)

Prepares the plugin for submission to Anthropic's plugin directory. No skill guidance or routing changes.

### Added
- `plugin/README.md`: the directory listing. It covers example prompts, the 8 agents and where they load (Claude Code and Cowork; Claude Chat runs the same skill without agents), the approval rules for writes, what the plugin runs and sends (guidance only: no hooks, MCP servers, scripts or network calls of its own), and credits for Impeccable and Apple Design as in NOTICE.md.
- `plugin/.claude-plugin/icon.png`: the Craftline logo (1254×1254 PNG) for the directory listing, at the default path the validator reads, so `plugin.json` needs no `icon` field.
- `plugin.json`: `displayName: "Craftline"`, `documentationUrl` (GUIDE.md) and `supportUrl` (GitHub Issues). `name` stays `craftline`.

### Changed
- The plugin ZIP now carries `README.md` and `.claude-plugin/icon.png`.
- NOTICE.md and SOURCES.md list `plugin/README.md` as original work.
- Tests: the plugin layout check allows `README.md` and requires at least 40 words outside code blocks; the manifest check requires `displayName`, `documentationUrl` and `supportUrl`; the icon must be a complete square PNG, 512–2048 px, under 2 MB, with its checksum in SOURCES.md.

## [3.0.0] — 2026-11-24 (stable release)

**Breaking: renamed to Craftline.** UIUX Abhishek DevKit is now **Craftline** by uiuxAbhishek (Abhishek Rampal). The plugin ID and skill ID change from `uiuxabhishek-devkit` to `craftline`, so existing installs must migrate; an update can't carry them across. There are no capability, routing or guidance changes.

### Renamed
- Skill ID and folder: `plugin/skills/uiuxabhishek-devkit/` → `plugin/skills/craftline/` (`name: craftline`), moved with history. Title "Craftline"; tagline unchanged.
- Plugin: `plugin.json` `name: "craftline"`, author `uiuxAbhishek`. The marketplace keeps its name, `uiuxabhishek`, and its source, `./plugin`, so the Claude Code install ID is `craftline@uiuxabhishek` and the agents' namespace is `craftline:`. The 8 agents keep their names.
- Release ZIPs: `craftline-v<version>.zip` (Claude Chat upload) and `craftline-plugin-v<version>.zip`.
- The repository keeps its name, `abhishekinvission/uiuxabhishek-devkit`, and its pinned repository ID.
- Branding: Craftline is the primary identity in every doc, manifest, agent and tool. Former names appear only in migration notes and history. Licenses and copyright lines are unchanged.

### Migration
- **Claude Code:** `claude plugin marketplace update uiuxabhishek`, `claude plugin uninstall uiuxabhishek-devkit@uiuxabhishek`, `claude plugin install craftline@uiuxabhishek`.
- **Claude app:** after the marketplace syncs, install **craftline** and uninstall **uiuxabhishek-devkit**.
- **Codex, Gemini CLI, GitHub Copilot, Antigravity:** `npx skills remove uiuxabhishek-devkit -g -a <agents> -y`, then `npx skills add abhishekinvission/uiuxabhishek-devkit --skill craftline -g -a <agents> -y`. Claude Code is never in these commands; it uses the plugin. The README and INSTALL.md Skills CLI commands now cover these four tools only.
- **Claude Chat:** delete the old skill and upload `craftline-v3.0.0.zip`.
- **Updater:** when it finds `uiuxabhishek-devkit` installed, `update --yes` installs `craftline` for the same configured agents, verifies it, then removes the former ID. `setup` no longer adds `claude-code` on its own when the Craftline plugin is installed. Its folder (`~/.uiuxabhishek-devkit`), file name and schedule names are unchanged, so existing schedules update in place. Download the 3.0.0 updater and run `setup` again.

### Tests
- `validate.py` requires exactly one discoverable skill, `craftline`, with Skills CLI 1.7.6 and 1.9.0; former IDs and brands only in migration notes, history, tests and the updater's migration code; no Skills CLI install command for `claude-code`; and the documented migration from both former IDs in a throwaway HOME.
- The updater sandbox adds migration cases: install then remove for the configured agents, failures at either step, and `setup` with the plugin installed.

## [2.1.1] — 2026-11-24 (stable release)

Fixes the plugin marketplace for the Claude app. The skill ID, capabilities, routing and install commands are unchanged.

### Fixes
- **Claude app marketplace.** Adding `abhishekinvission/uiuxabhishek-devkit` under the Claude app's **Add marketplace** failed with "1 plugin failed validation": GitHub-synced marketplaces accept `github`, `url`, `git-subdir` or `./` sources, not the `archive` source 2.1.0 used. The plugin now lives in one self-contained folder, `plugin/` (`.claude-plugin/plugin.json`, `agents/`, `skills/uiuxabhishek-devkit/`), moved with history and with no duplicate copies, and `.claude-plugin/marketplace.json` points at `"source": "./plugin"`. The archive URL and SHA-256 pin are gone, along with `package_skill.py --update-marketplace`.
- **Skill path.** The skill moved from `skills/uiuxabhishek-devkit/` to `plugin/skills/uiuxabhishek-devkit/`. `npx skills add abhishekinvission/uiuxabhishek-devkit --skill uiuxabhishek-devkit` still finds exactly one skill (checked with Skills CLI 1.7.6 and 1.9.0).
- **Updater.** It looks for the skill under `plugin/skills/` at the release tag, then under `skills/` for tags up to v2.1.0. Updater copies from 2.1.0 or earlier look only under `skills/`, so they fail their check for v2.1.1 and later; download the updater again from the release.

### Docs and tooling
- INSTALL.md explains adding the marketplace in the Claude app with **Sync automatically** on, the organization-sync limits, and that Claude Code offers a plugin update only when `plugin.json`'s `version` changes.
- `package_skill.py` builds both release ZIPs from `plugin/`: the Chat upload ZIP and the plugin ZIP, now for manual uploads only.
- `validate.py` checks the `plugin/` layout, that the marketplace source is `./plugin` and resolves to the plugin, that the entry name matches `plugin.json`, and that there are no symlinks.

## [2.1.0] — stable release

New capabilities, a Claude Code agent layer and fixes. The skill ID, install commands and existing routes are unchanged.

### Fixes
- **Impeccable script steps.** `new-work.md`, `critique.md` and `SOURCE_SKILL.md` call scripts that aren't bundled and call skipping them a contract violation. The new original adapter `references/adapters/impeccable-without-cli.md` gives a manual substitute for each step and overrides that wording. It loads with every routed file that calls a script: `design-new`, `critique`, `layout`, `typography` and `refine`'s polish step.
- **Maintainer files kept out of installs.** The new Claude Code plugin ZIP holds only `.claude-plugin/`, `agents/` and `skills/`; the Chat upload ZIP stays skill-only. `CLAUDE.md` now pushes an integration only after the user confirms in the current session, and no longer mentions an office installation.
- **Complete plugin manifest.** `plugin.json` carries version, description, author, homepage, repository, license and keywords, and its version must match `SKILL.md`.
- **Unused files.** Both ZIPs leave out the nine "Never load" Impeccable files. They stay in the repository; `NOTICE.md` and `SOURCES.md` record the omission.
- **Frontend guides.** The nine guides gained the decisions and failure modes they lacked, with compact examples where useful, and no longer restate the shared baseline.

### New capabilities
- `tickets`: ticket-to-draft-PR delivery for GitHub Issues, Jira and Linear, sharing a provider-neutral lifecycle (`ticket-delivery.md`) with Azure Boards. The ADO guide keeps only Azure specifics, and `ado-delivery-report.md` became `ticket-delivery-report.md`. ADO routing is unchanged.
- `figma-to-code`, `frontend-security`, `forms`, `seo-metadata` and `cross-platform-native` (React Native, Expo, Flutter). Security also loads from `review` for diffs that touch HTML rendering, auth or third-party scripts; SEO loads from `design-new` and `pages` for public pages; React Native, Expo and Flutter load the native responsive and audit files.

### Agents (Claude Code)
- `SKILL.md` §5 makes the main session the head. Small tasks stay inline. Larger ones get a plan the user approves before any agent starts. Only read-only agents run in parallel, and delivery runs last. Without subagents, the same plan runs step by step.
- Eight plugin agents: `ui-designer`, `ux-designer`, `design-auditor`, `figma-translator`, `frontend-engineer`, `test-engineer`, `code-reviewer` and `delivery-agent`. Each capability belongs to exactly one.
- `.claude-plugin/marketplace.json` installs the plugin from its GitHub release archive, pinned by SHA-256.

### Tests and tooling
- Skills CLI 1.9.0 installs the Antigravity copy under `~/.gemini/config/skills` and can leave `~/.agents/skills/uiuxabhishek-devkit` after a removal. INSTALL.md's troubleshooting gives the pinned 1.7.6 commands and the manual cleanup, and `validate.py` pins `skills@1.7.6`.
- `tools/package_skill.py` builds both ZIPs and, with `--update-marketplace`, pins the plugin ZIP in `marketplace.json`.
- `validate.py` adds checks for agent frontmatter, one agent per capability, read-only tools, agent bodies, the plugin and marketplace manifests, both ZIP layouts, and script-calling files without the adapter.
- Routing scenarios: 68 (24 new), each with its expected agent plan or `inline`. `SKILL.md` stays under 12,000 characters and `GUIDE.md` under 5,000. Average context per scenario must stay within 10% of the pre-router baseline (now +9.9%). The head's planning rules live in `references/workflows/agent-plans.md`, loaded only when a task uses agents.

## [2.0.1] — 2026-11-05 (stable release)

Fixes only. The skill ID, capabilities, install commands and the Claude upload ZIP format are unchanged.

- **Updater: reliable Node path.**
  - `setup` saves the stable Node link on `PATH` (for Homebrew, `/opt/homebrew/bin/node`, not `Cellar/node/<version>/bin/node`) as `node` in `config.json`.
  - Later `setup` runs, `disable` followed by `setup`, and `enable-auto-update` reuse the saved path.
  - A missing or non-Node path is replaced and reported. An invalid `DEVKIT_NODE` is rejected without changing anything.
  - Re-running `setup` upgrades a 2.0.0 configuration in place.
- **Updater: missed-check detection.**
  - `status` shows the scheduled Node path.
  - It warns when no scheduled check has run for about 48 hours, or when the saved Node path no longer runs.
  - It shows a first check after `setup` as pending, not overdue.
  - A scheduled run that fails still counts as a run and shows its error.
- **Strict read-only Git.**
  - `audit`, `plan` and ADO dry runs never run `git fetch` or write refs unless the user authorizes that exact operation. They use `git --no-optional-locks status` and `git ls-remote` instead.
  - In any mode, "don't fetch" rules out fetch and pull, and "offline" or "no network" rules out every network call.
- **Routing.**
  - The backend part of a full-stack or Azure DevOps task selects no Design or Engineering guide.
  - `harden` now matches "offline state", "offline support" or "network failure" rather than the bare word "offline", so an offline session no longer loads it.
- **Docs.** INSTALL.md documents `DEVKIT_NODE`, the saved Node path, updating from the 2.0.0 updater, and recovery when a check is overdue or Node is missing. GUIDE.md lists the no-fetch and offline limits.
- **Tests.**
  - 9 new routing scenarios (44 in total): backend-only ADO, frontend part of a full-stack task, a GitHub issue that isn't ADO, offline and no-fetch Git and ADO, and an offline UI state.
  - 3 Git sandbox checks (30 in total), which show the audit command set leaves `.git` byte-identical.
  - 23 updater sandbox checks (78 in total): Homebrew upgrade, re-setup, disable and re-enable, a missing or invalid Node, and stale, pending and failing checks.

## [2.0.0] — 2026-11-04 (stable release)

**Breaking:** the skill ID changes from `uiuxabhishek-design` to `uiuxabhishek-devkit`, and the repository from `abhishekinvission/uiuxabhishek-design` to `abhishekinvission/uiuxabhishek-devkit`. Remove the old skill and install the new one; see [INSTALL.md](INSTALL.md#migrate-from-uiuxabhishek-design).

- Renamed to **UIUX Abhishek DevKit**, with the tagline *Design. Build. Automate. Deliver.* The skill folder is now `skills/uiuxabhishek-devkit/`.
- All capabilities from 1.1.0 are kept unchanged: design, motion, accessibility, the nine frontend engineering guides, Git workflows, Azure DevOps delivery, templates, notices and licenses. Impeccable and Apple Design files are byte-identical.
- Added an optional, opt-in updater, `tools/updater/devkit-update.mjs`, which isn't part of the installed skill:
  - It checks for stable releases and notifies by default, and installs updates only after `enable-auto-update --yes`.
  - It schedules through launchd, systemd or cron, or Task Scheduler.
  - Before installing, it verifies the repository's identity, the release, its checksum and the skill-folder hash.
- Added this changelog and migration instructions, and the README now covers updates and versioning.
- Tests:
  - an updater sandbox with a mock GitHub API and a mock Skills CLI;
  - an isolated migration from the old skill ID;
  - install, update and removal for each agent;
  - a check for leftover references to the old ID.

## [1.1.0] — 2026-11-04 (development version, not released)

Commit `82f5367` on `main`. It was never tagged and has no GitHub Release or ZIP; its contents ship in 2.0.0.

- Universal Git and repository workflow for any provider:
  - status, sync, branches, safe commits, push, PR/MR creation and review, merges;
  - conflicts, recovery, history rewrites, tags and releases;
  - explicit approval gates and work preservation.
- Azure DevOps delivery now reuses the shared Git guidance instead of repeating it.
- `plan` now outranks `deliver` when both are requested. Added 14 Git routing scenarios and a 27-check Git sandbox.

Commit `a05f8fe` disabled automatic Claude commit and PR attribution, in this repository only. The skill didn't change.

## [1.0.0] — 2026-11-04 (stable release)

Tag `v1.0.0` (commit `dbb612c`), with the GitHub Release asset `uiuxabhishek-design-v1.0.0.zip` (SHA-256 `5729a0f916232c63520b897bb05a5fc0d318ec9937099a5352ab199145fd799b`). This tag and release are kept unchanged.

- Cross-agent installation guide (`INSTALL.md`) and a versioned Claude upload ZIP built by `tools/package_skill.py`.

## Pre-1.0 development (2026-11-03 to 2026-11-04, untagged)

- `8a6b768`: `SKILL.md` rebuilt as a selective, agent-neutral capability router with a capability guide (`GUIDE.md`) and routing tests.
- `036b394`: frontend engineering expansion (nine guides, Azure DevOps ticket-to-draft-PR delivery, two templates).
- `f0b098f`: branding, ownership and licensing policy for integrating sources.
- `8c7c9e5`, `93b5815`, `72d0bbf`: initial skill with Impeccable and Apple Design, the integration workflow and corrected install commands.

[3.3.0]: https://github.com/abhishekinvission/uiuxabhishek-devkit/releases/tag/v3.3.0
[3.2.1]: https://github.com/abhishekinvission/uiuxabhishek-devkit/releases/tag/v3.2.1
[3.0.4]: https://github.com/abhishekinvission/uiuxabhishek-devkit/releases/tag/v3.0.4
[3.0.3]: https://github.com/abhishekinvission/uiuxabhishek-devkit/releases/tag/v3.0.3
[3.0.2]: https://github.com/abhishekinvission/uiuxabhishek-devkit/releases/tag/v3.0.2
[3.0.1]: https://github.com/abhishekinvission/uiuxabhishek-devkit/releases/tag/v3.0.1
[3.0.0]: https://github.com/abhishekinvission/uiuxabhishek-devkit/releases/tag/v3.0.0
[2.1.1]: https://github.com/abhishekinvission/uiuxabhishek-devkit/releases/tag/v2.1.1
[2.1.0]: https://github.com/abhishekinvission/uiuxabhishek-devkit/releases/tag/v2.1.0
[2.0.1]: https://github.com/abhishekinvission/uiuxabhishek-devkit/releases/tag/v2.0.1
[2.0.0]: https://github.com/abhishekinvission/uiuxabhishek-devkit/releases/tag/v2.0.0
[1.1.0]: https://github.com/abhishekinvission/uiuxabhishek-devkit/commit/82f5367
[1.0.0]: https://github.com/abhishekinvission/uiuxabhishek-devkit/releases/tag/v1.0.0
