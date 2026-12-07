# Craftline — Notice

**Craftline** (`craftline`) by uiuxAbhishek (Abhishek Rampal), formerly UIUX Abhishek DevKit (`uiuxabhishek-devkit`) and UIUX Abhishek Design (`uiuxabhishek-design`)
Created and maintained by Abhishek Rampal (uiuxAbhishek) — <https://github.com/abhishekinvission/uiuxabhishek-devkit>

## Ownership

- **Original work.** The routing `SKILL.md`, integration architecture, documentation, maintenance policy, the frontend engineering guides (`references/frontend/`), the ticket, Azure DevOps, Git and SonarQube workflow guides (`references/workflows/`), the design guides (`references/design/`), the Craftforce process playbooks (`references/craftforce/`), the extension guides (`references/extensions/`), `templates/`, the Claude Code plugin agents, README and manifests (`plugin/agents/`, `plugin/README.md`, `plugin/.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`), and the repository's packaging, test and optional updater tooling (`tools/`, `tests/`; not part of the installed skill) were written for this project. They are © 2026 Abhishek Rampal and licensed under the MIT License (`LICENSE` in the repository, `LICENSE.md` inside the skill).
- **Third-party work.** Material under `references/platform-design/` and `references/apple-design/` comes from the sources below. It remains the work of its respective authors and is redistributed under their original licenses. Bundling, renaming, reorganising or routing to this material does not transfer its copyright or ownership to Abhishek Rampal or anyone else.

## Third-party sources

- **platform-design-skills** by ehmo — <https://github.com/ehmo/platform-design-skills> — MIT (`LICENSES/PLATFORM_DESIGN_SKILLS_MIT.txt`). Bundled directly since 4.0.0: its iOS and Android guidelines at commit `38dad6e1e3c7`, as `references/platform-design/ios-guidelines.txt` and `references/platform-design/android-guidelines.txt`. Modified for Craftline on 2026-12-07 by Abhishek Rampal: each file was renamed from `skills/<platform>/SKILL.md` to a plain-text `.txt` file (so its code samples are never read as command syntax) and its YAML front matter (`name`, `description`, `license`, `metadata`) was removed, so the plugin directory accepts it and it isn't discovered as a separate skill. The guideline text is otherwise unchanged.
- **Apple Design** by Emil Kowalski — <https://github.com/emilkowalski/skills> — MIT (`LICENSES/APPLE_DESIGN_MIT.txt`). Markdown content is unmodified; the entry-point file was renamed from `SKILL.md` to `SOURCE_SKILL.md`.

## Disclaimers

Craftline is an independent project. It is not affiliated with, sponsored by or endorsed by the upstream authors, Apple Inc., Google or Microsoft. Apple and other trademarks belong to their respective owners; the Apple Design reference describes publicly presented design principles and does not imply any association.

Only Markdown guidance and templates are bundled. Upstream CLIs, scripts, hooks, binaries and install tooling are not included, and this package is not a replacement for the original projects. Azure DevOps and Azure Boards are trademarks of Microsoft. No Azure credentials or connectors are included.

When redistributing, keep this notice, the license file (`LICENSE` or `LICENSE.md`) and the `LICENSES/` directory.
