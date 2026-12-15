# Craftline

**Design. Build. Automate. Deliver.** Craftline by uiuxAbhishek (Abhishek Rampal) is one router skill for UI/UX design, accessibility, motion, frontend engineering, Figma to code, frontend security, tests, Git on any provider, SonarQube quality gates, ticket-to-draft-PR delivery from GitHub Issues, Jira, Linear or Azure Boards, and Craftforce: a brainstorm → plan → build → review → verified-finish process for any stack. It reads your request, picks the matching guide and loads only that, so a small task stays small.

## Install

In Claude Code 2.1.275 or later:

```text
/plugin install craftline --marketplace abhishekinvission/uiuxabhishek-devkit
```

On earlier versions, add the marketplace first:

```text
/plugin marketplace add abhishekinvission/uiuxabhishek-devkit
/plugin install craftline@uiuxabhishek
```

## Try asking

- "Audit the checkout page for accessibility and visual hierarchy."
- "Redesign this settings screen so it feels calmer, using our design system."
- "Add a spring animation to this bottom sheet that respects reduced motion."
- "Build the orders page from this Figma frame and wire it to the API."
- "Review this branch for XSS, token handling and release readiness."
- "Take Azure Boards item 4821 to a draft pull request."
- "Brainstorm the CSV export feature, write the plan, then run it with subagents."
- "SonarQube shows 0% coverage and 11 hotspots; get the quality gate passing."

## Agents

In Claude Code and Cowork, the main session plans larger tasks and hands parts to 23 specialist agents:

| Agent | Role |
| --- | --- |
| `ui-designer` | Edits visual UI: layout, typography, color, design systems, responsive styling, motion |
| `ux-designer` | Edits flows and words: UX copy, onboarding, empty states, error and loading states |
| `design-auditor` | Read-only accessibility, UI and UX reviews |
| `figma-translator` | Read-only: turns a Figma frame into an implementation spec |
| `frontend-engineer` | Edits frontend code: pages, APIs, forms, state, SEO, performance |
| `test-engineer` | Writes and fixes tests, editing test files only |
| `code-reviewer` | Read-only correctness, release-readiness and frontend security review |
| `delivery-agent` | Git and ticket work: branches, commits, pushes, draft PRs |
| `task-implementer` | Edits code for one Craftforce plan task at a time, test first: design, frontend and the code that supports them |
| `spec-reviewer` | Read-only: checks each Craftforce task does exactly what its plan says |
| `session-diagnostician` | Read-only: reads a session transcript to explain what went wrong |
| `sonar-engineer` | Fixes SonarQube quality-gate failures and single findings: bugs, hotspots, code smells, coverage and its wiring; reads results through the `sonar` CLI |
| `craft-graph` | Maps the codebase (modules, routes, dependency edges); traces, change impact, onboarding tours, drift reports; writes only `docs/craftline/map/` |
| `craft-memory` | Keeps project decisions and conventions in `docs/craftline/memory/`, recalled with entry IDs |
| `craft-cave` | Read-only: digests large logs, test runs and diffs down to what answers the question |
| `craft-clip` | Advisory: keeps a run board in the plan file and flags loops and repeated failures |
| `craft-code-setup` | Read-only: recommends capabilities, project facts and missing tools; ranks agent-config risks |
| `craft-video` | Builds promo videos from your real screens with Remotion, in 16:9, 9:16 or 1:1 |
| `craft-voice` | Voiceovers with the text-to-speech engine you choose, plus timing files |
| `craft-agent-reach` | Read-only research on public X, Reddit, YouTube, Bilibili, V2EX, GitHub, LinkedIn jobs and podcasts; no logins or cookies |
| `craft-cli` | Drives desktop and creative apps you name through their official CLIs, on copies |
| `craft-reverse` | Studies how one web feature works (structure, tokens, states, motion, flow, requests) and writes an original direction; never copies code, assets or copy; writes only `docs/craftline/reverse/` |
| `craft-concise` | Read-only: tightens drafts it is given (handoffs, reports, PR text), keeping every essential |

For long Craftforce plans, each task gets a fresh agent and two reviews (`spec-reviewer`, then `code-reviewer`), and progress is ticked in a plan file in your project, so the work picks up where it stopped after compaction or in a new session.

Claude Chat on claude.ai doesn't load plugin agents. There, the same skill runs every step itself in the conversation, one step at a time, with the same guidance.

## It asks before writing

- Reviews, audits and plans change nothing.
- "Build" or "fix" edits files in scope and runs your project's own checks. It commits only when you ask, and never pushes.
- Pushing, opening a pull request or updating a ticket happens only when you name that step. Pull requests open as drafts.
- Merging, deploying, force-pushing, deleting branches and changing ticket state each need you to name that exact operation.
- For larger tasks it shows a plan and waits for your approval before any agent starts.

## What it reads and sends

**Craftline itself** is guidance files and agents only. It has no hooks, MCP servers, scripts or network calls of its own. It retains nothing and sends nothing to its author.

**What it reads** in your workspace:

- Your repository's files and Git history, including commit author names and emails.
- When you ask: ticket content from GitHub Issues, Jira, Linear or Azure Boards.
- When you ask: Figma files, through your connected Figma tools.
- When you ask: SonarQube results, through your configured scanner, API token or connector.
- When you ask: public pages, posts, videos' subtitles and transcripts, and job listings on the platforms and sites you name, through public pages, official CLIs or an official API key you provide for the session. Never cookies, browser profiles or logins.
- When you ask for a video: screens of the URLs or builds you give, captured in a browser.
- When you ask for a feature teardown: the web pages you name, opened in a fresh browser with no cookies or logins, or the screenshots, recordings and network exports you provide.
- When you ask: project memory and codebase-map files it keeps in your repository (`docs/craftline/`).
- When it edits UI and a browser tool is available: the screens it changed, rendered from your local or named build at 375 and 1280 px and viewed as local screenshots; nothing is sent.
- When you ask to diagnose a session: that session's local transcript files. They stay on your machine; a bug report is only drafted, with secrets and personal data redacted, and is never posted unless you ask.

**What it can send.** It sends only when you authorize that exact action, and only through your own signed-in tools (`git`, `gh`, `glab`, `az`, or your connectors):

- Commits and branch pushes to your Git host: GitHub, GitLab, Bitbucket or Azure Repos.
- Draft pull requests or merge requests.
- Links or comments on tickets.
- A SonarQube analysis run with your own configured scanner, which uploads results to your SonarQube server.
- The content of files you ask SonarQube to analyse, sent to your own SonarQube service.
- Text you ask to have voiced, sent to a cloud text-to-speech service you choose, with an API key you provide for the session (you're told before the first request). A local engine sends nothing.
- Search queries and read requests to the public sites and official APIs you ask it to research. It never posts, comments, likes, follows or messages.
- For a feature teardown: the page loads and feature interactions on the site you name. Screenshots and network metadata (endpoints, methods, payload shapes; no personal data) are recorded locally in `docs/craftline/reverse/`, never sent anywhere.
- When you approve adding a tool: your package manager's request to its registry.
- For exploratory QA: requests to the app, CLI or API environment you name (writes there only if you allow them).

It never changes a ticket's state unless you ask.

Privacy: [PRIVACY.md](https://github.com/abhishekinvission/uiuxabhishek-devkit/blob/main/PRIVACY.md)

## Credits and licenses

Craftline's original work is © 2026 Abhishek Rampal under the MIT License. It bundles:

- **platform-design-skills** by ehmo, under the MIT License: its iOS and Android guidelines, with their front matter removed for Craftline and the text unchanged.
- **Apple Design** by Emil Kowalski, under the MIT License, unmodified.

They remain the work of their authors. Craftline is an independent project, not affiliated with or endorsed by them, Apple, Google or Microsoft.

- Repository: <https://github.com/abhishekinvission/uiuxabhishek-devkit>
- License: [LICENSE.md](skills/craftline/LICENSE.md) and third-party licenses in [LICENSES/](skills/craftline/LICENSES/)
- Notice and full attribution: [NOTICE.md](skills/craftline/NOTICE.md)
- Privacy: [PRIVACY.md](https://github.com/abhishekinvission/uiuxabhishek-devkit/blob/main/PRIVACY.md)
- Issues: <https://github.com/abhishekinvission/uiuxabhishek-devkit/issues>
