# Craftline

> **Design. Build. Automate. Deliver.**

[![Latest release](https://img.shields.io/github/v/release/abhishekinvission/uiuxabhishek-devkit?label=release)](https://github.com/abhishekinvission/uiuxabhishek-devkit/releases) · [Changelog](CHANGELOG.md)

Created and maintained by **Abhishek Rampal ([uiuxAbhishek](https://github.com/abhishekinvission))**.

Craftline is one installable skill, `craftline`, that gives coding agents senior-level judgment for UI/UX design, frontend engineering, Git and ticket delivery, plus extensions for work around the code. It works with Claude Code (as a plugin with 22 specialist agents), Codex, Gemini CLI, GitHub Copilot and Antigravity. It loads only the guidance each task needs.

## Install Craftline

### Claude Code: the plugin

```text
/plugin marketplace add abhishekinvission/uiuxabhishek-devkit
/plugin install craftline@uiuxabhishek
```

These commands work only in Claude Code (the terminal or the Desktop app's **Code** tab). In Claude Chat, upload the release ZIP instead: see [Claude.ai and Claude Desktop Chat](INSTALL.md#claudeai-and-claude-desktop-chat).

### Codex, Gemini CLI, GitHub Copilot and Antigravity: the Skills CLI

**One command installs it globally for all four:**

```bash
npx skills add abhishekinvission/uiuxabhishek-devkit --skill craftline -g -a codex -a gemini-cli -a github-copilot -a antigravity -y
```

It needs Node.js 22.20+ and Git. Restart your agent afterwards, then ask *"What can Craftline do?"* to check it's loaded.

Or install for a single tool:

| Agent | Global install |
| --- | --- |
| OpenAI Codex | `npx skills add abhishekinvission/uiuxabhishek-devkit --skill craftline -g -a codex -y` |
| Gemini CLI | `npx skills add abhishekinvission/uiuxabhishek-devkit --skill craftline -g -a gemini-cli -y` |
| GitHub Copilot | `npx skills add abhishekinvission/uiuxabhishek-devkit --skill craftline -g -a github-copilot -y` |
| Google Antigravity | `npx skills add abhishekinvission/uiuxabhishek-devkit --skill craftline -g -a antigravity -y` |

These commands install files for local coding agents; Claude Chat, verification, updates, removal and troubleshooting are in **[INSTALL.md](INSTALL.md)**.

### Migrating from earlier names

Formerly UIUX Abhishek DevKit (`uiuxabhishek-devkit`) and UIUX Abhishek Design (`uiuxabhishek-design`). To move an existing install to `craftline`, follow [INSTALL.md](INSTALL.md#migrate-to-craftline).

## What's included

| Area | Capabilities |
| --- | --- |
| **Visual craft** | Hierarchy, layout, spacing, typography, color, theming, tokens and design systems |
| **UX review** | Critiques, audits, UX copy, empty and error states, onboarding and edge cases |
| **Accessibility and platforms** | WCAG audits, keyboard and contrast, responsive web, iOS, Android, React Native, Expo and Flutter |
| **Fluid motion** | Purposeful animation, gestures, springs, sheets and reduced motion |
| **Frontend engineering** | Pages, APIs, forms, CRUD, reports, state, tests with replay proofs, code review, packages and SEO |
| **Figma to code** | Frames and tokens mapped to your own components, with a visual diff |
| **Frontend security** | XSS, CSP, tokens, CSRF, third-party scripts, secrets and dependency audits |
| **Git and repositories** | Secret-scanned commits, branches, PRs/MRs, conflicts, recovery and releases on any Git host, plus App Store and Google Play releases |
| **Ticket delivery** | GitHub Issues, Jira, Linear and Azure Boards, from ticket to **draft** PR |
| **SonarQube quality gates** | Failed-gate fixes, real tests for coverage, and coverage wiring in CI, in any stack |
| **Craftforce process** | Brainstorm, plan, build with review and TDD, debug and finish, resumable from a plan file |
| **Extensions** | Codebase maps, project memory, log digests, run boards, setup advice, promo videos, voiceovers, platform research, desktop apps and feature teardowns |
| **Agents** | 22 specialist agents in the Claude Code plugin (see [GUIDE.md](plugin/skills/craftline/GUIDE.md)) |

### How it picks what to load

Craftline loads only the guidance a task needs. Merges, force-pushes, releases, deployments and ticket writes always need your explicit approval for that exact operation.

## Using it

Describe the task in plain language. To see everything it can do, ask *"What can Craftline do?"*, which shows the built-in [capability guide](plugin/skills/craftline/GUIDE.md).

| Area | Example prompt |
| --- | --- |
| UI/UX audit | "Audit this checkout UI for accessibility and hierarchy. Read-only." |
| Typography | "The pricing headings feel cramped; fix the typography." |
| Motion | "Make this bottom sheet draggable with interruptible spring motion." |
| Frontend | "Add a settings page with its own route and keep the form state in the URL." |
| Figma | "Implement this Figma frame using our existing tokens and components." |
| Git | "My branch is behind main; sync it without losing my work." |
| Tickets | "Dry-run GitHub issue acme/shop#88." |
| Agents (Claude Code) | "Build the settings page from this Figma frame, test it and review it." It shows a plan first and waits for your approval |

## Updates and versions

- **Claude Code plugin:** `/plugin marketplace update uiuxabhishek`, then update Craftline from `/plugin`.
- **Skills CLI:** `npx skills update craftline -g -y`.
- **Claude Chat:** updates are manual: delete the old skill and upload the new release ZIP.
- **Optional updater:** daily notifications of new stable releases; see [INSTALL.md](INSTALL.md#optional-update-notifications-and-automatic-updates).

Want to contribute or maintain Craftline? See [CONTRIBUTING.md](CONTRIBUTING.md).

## Third-Party Licenses & Credits

Craftline's original work is © Abhishek Rampal and licensed under the [MIT License](LICENSE). That covers the routing, architecture, documentation, frontend, Git and ticket-delivery guides, the Impeccable adapter, the Craftforce playbooks, the plugin agents, templates and tooling. Bundled third-party material is **not** owned by Abhishek Rampal. It stays the work of its authors and is redistributed under its original licenses:

- **[Impeccable](https://github.com/pbakaus/impeccable)** by Paul Bakaus: [Apache License 2.0](LICENSES/IMPECCABLE_APACHE-2.0.txt), with its [upstream NOTICE](LICENSES/IMPECCABLE_NOTICE.md). Modified for Craftline: the YAML front matter of its entry file, `SOURCE_SKILL.md`, was removed (see [NOTICE.md](NOTICE.md)).
- **[platform-design-skills](https://github.com/ehmo/platform-design-skills)** by ehmo: [MIT](LICENSES/PLATFORM_DESIGN_SKILLS_MIT.txt). Impeccable's iOS and Android references are derived from it.
- **[Apple Design](https://github.com/emilkowalski/skills)** by Emil Kowalski: [MIT](LICENSES/APPLE_DESIGN_MIT.txt).

Craftline is independent and isn't affiliated with or endorsed by these authors, or by Apple Inc., Google or Microsoft. Apple, Azure DevOps and other trademarks belong to their owners. See [NOTICE.md](NOTICE.md) for full attribution and [SOURCES.md](SOURCES.md) for provenance. Keep `LICENSE`, `NOTICE.md` and `LICENSES/` when you redistribute.
