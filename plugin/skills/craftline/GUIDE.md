# Craftline: what you can ask for

**Design. Build. Automate. Deliver.** Describe the task in plain language; the skill loads only the guidance it needs.

## Capabilities

| Area | Covers | Example |
| --- | --- | --- |
| New visual work | landing pages, redesigns, visual identity, UX planning | "Plan the UX for a new onboarding flow." |
| Visual refinement | layout, typography, color, UX copy, polish, bolder or quieter, a deslop pass for UI that looks machine-made | "The pricing headings feel cramped; fix the typography." |
| Product UI | dashboards, settings, data-dense screens | "Make this settings screen easier to scan." |
| Quality | accessibility audits, critiques, edge and error states, responsive, UI performance | "Audit checkout for keyboard and contrast issues, read-only." |
| Native and cross-platform | iOS, Android, React Native, Expo, Flutter | "Fix keyboard handling on the React Native login screen." |
| Motion | animation, gestures, springs, sheets, reduced motion | "Make the bottom sheet draggable with spring dismissal." |
| Design systems | tokens, component extraction, documentation | "Extract our button styles into tokens." |
| Frontend engineering | pages, APIs, CRUD, reports, state, tests and exploratory QA, code review, packages, microfrontends | "Add an admin users table with pagination and edit forms." |
| Forms | validation, error summaries, multi-step, autosave, upload, autofill | "Add a multi-step claim form with autosave." |
| Figma to code | frames and tokens mapped to your components, with a visual diff | "Implement this Figma frame with our components." |
| Frontend security | XSS, CSP, tokens, CSRF, third-party scripts, secrets, dependency audits | "Check the comment widget for XSS and add a CSP." |
| SEO and metadata | titles, canonical URLs, social cards, structured data, sitemaps, hreflang | "Add Open Graph metadata and a sitemap." |
| Git | status, sync, branches, commits, PRs/MRs, conflicts, recovery, tags and releases on any host | "My branch is behind main; sync it without losing my work." |
| Ticket delivery | GitHub Issues, Jira, Linear, Azure Boards: ticket → change → draft PR | "Dry-run GitHub issue acme/shop#88." |
| SonarQube (any stack) | failed quality gates: bugs, hotspots, code smells, coverage and its CI wiring | "Sonar shows 0% coverage; fix the gate." |
| Craftforce (any stack) | brainstorm → worktree → task plan with a fresh-eyes review → agent or inline build with TDD and reviews → verified finish; root-cause debugging | "Brainstorm the export feature, then plan it for subagents." |
| Codebase map | modules, routes and dependency edges; traces, change impact, onboarding tours, doc-versus-code drift | "Map the codebase: what does changing the cart store affect?" |
| Project memory | decisions, conventions and gotchas kept in files, recalled with IDs | "What did we decide about date formats?" |
| Context and runs | digests of large logs and diffs, terse replies, a run board for long agent runs | "Digest this CI log: why did the build fail?" |
| Project setup | which capabilities fit, project facts, missing CLIs, agent-config safety check | "Recommend setup for this project and audit our agent config." |
| Video and voice | code-drawn promo videos (16:9, 9:16, 1:1) and voiceovers with timing files | "Make a 20-second 9:16 promo of the billing screens." |
| Platform research | public X, Reddit, YouTube, Bilibili, V2EX, GitHub, LinkedIn jobs, podcasts; cited, read-only, no logins | "Summarize the launch talk's YouTube transcript, with sources." |
| Feature teardown | how a web feature works, with evidence, turned into an original direction | "Feature teardown: how does the date picker work on our staging site?" |
| Desktop apps | Blender, Inkscape, GIMP, LibreOffice, ffmpeg, melt, Audacity through their CLIs, on copies; wrapper CLIs | "Convert these docs to PDF with LibreOffice." |

## Control what it may do

| Say | It will |
| --- | --- |
| "audit", "review", "read-only", "dry run" | report findings only; Git checks don't fetch or change refs |
| "don't fetch", "offline" | work from local Git state; "offline" also means no network calls |
| "plan", "spec" | write a plan, with no edits |
| "build", "fix", "add" | edit files in scope and run your checks; no commit, push or PR |
| "commit", "push the branch", "open a draft PR", with your authorization | only what you named; PRs open as **drafts** |

It never merges, deploys, force-pushes, deletes or moves branches and tags, rewrites published history, discards work or changes ticket state unless you ask for that exact operation. Owning the repository isn't asking.

## Git and tickets

- Works on any Git host and stack. It checks the real state first (uncommitted work, branches, remotes, protection, signed-in tools) and gives manual steps when a provider tool is missing. Risky steps get a backup and undo instructions.
- Tickets are read live with `gh`, a signed-in Jira, Linear or Azure DevOps connector, or `az devops`; otherwise it asks you to paste the ticket. No tracker named: it asks which. A bare ticket ID or URL is a **dry run**; say "implement" for local changes, or "deliver" plus authorization for a draft PR.

## Agents (Claude Code)

With the Claude Code plugin, the main session can hand parts of a larger task to `ui-designer`, `ux-designer`, `design-auditor`, `figma-translator`, `frontend-engineer`, `test-engineer`, `code-reviewer`, `delivery-agent`, `task-implementer`, `sonar-engineer`, `spec-reviewer` and `session-diagnostician`, plus ten extension agents: `craft-graph`, `craft-memory`, `craft-cave`, `craft-clip`, `craft-code-setup`, `craft-video`, `craft-voice`, `craft-agent-reach`, `craft-cli` and `craft-reverse`. Small tasks stay direct. Long plans run one fresh agent per task, tracked in a plan file so work resumes after compaction. Bigger ones get a plan first (who does what, in what order, which writes need your authorization), and nothing starts until you approve it. Read-only checks may run in parallel; delivery always runs last. Other tools run the same plan one step at a time.

## Good to know

- It follows your framework, design system and conventions and never imposes a style or library.
- Before every commit and push it runs a local secret scan; App Store and Google Play releases are prepared for you to submit.
- Design work follows ten built-in rules (spacing, contrast, touch targets, states), checked at 375 and 1280 px when possible.
- Missing tools: it says why each is needed, gives the exact command for your OS, and changes nothing until you say yes.
- Updates for every install type (plugin, Skills CLI, Claude Chat, update notifications): INSTALL.md (github.com/abhishekinvission/uiuxabhishek-devkit).
- Credits and licenses: [NOTICE.md](NOTICE.md).
