# Contributing to Craftline

Notes for maintainers and contributors: how the repository is laid out and how to validate and release it. For installing and using Craftline, see [README.md](README.md) and [INSTALL.md](INSTALL.md).

## Repository layout

```text
plugin/                          # The Claude Code plugin; the only thing marketplaces install
├── .claude-plugin/
│   └── plugin.json              # Plugin manifest (name, version, directory listing fields)
├── README.md                    # Plugin directory listing
├── agents/                      # 23 specialist agents (plugin only)
└── skills/craftline/
    ├── SKILL.md                 # Single entry point: intent, mode and capability router
    ├── GUIDE.md                 # User-facing capability and usage guide
    ├── NOTICE.md, LICENSE.md    # In-skill attribution and license (travel with installs)
    ├── LICENSES/                # In-skill copies of required third-party licenses and notices
    ├── templates/               # PR description and ticket delivery report templates
    └── references/              # Guidance, loaded only when relevant
        ├── design/              # Design guides: new work, refinement, audits, platforms (original)
        ├── platform-design/     # iOS and Android guidelines (third-party)
        ├── apple-design/        # Interaction and motion (third-party)
        ├── frontend/            # Frontend engineering guides (original)
        ├── craftforce/          # Process playbooks: plan, build, review, debug, finish (original)
        ├── extensions/          # Extension guides, their index and shared rules (original)
        └── workflows/           # Git workflow, ticket delivery (including Azure DevOps) and SonarQube (original)
.claude-plugin/marketplace.json  # Marketplace "uiuxabhishek"; its one plugin's source is ./plugin
.claude/settings.json            # Project settings for working on this repository
docs/craftforce/                 # Plans and specs for past and current work
docs/brand/                      # Craftline logo (not shipped: the plugin carries no images or fonts)
tools/                           # ZIP builder (Chat upload and plugin) and the optional updater (not installed)
tests/                           # Validation, routing, Git, updater and migration tests (not installed)
README.md                        # Overview and quick install
INSTALL.md                       # Installation, migration, updates, removal and troubleshooting
CONTRIBUTING.md                  # This file
CHANGELOG.md                     # Versions and releases
PRIVACY.md                       # Privacy policy (the plugin's privacyPolicyUrl)
LICENSE, LICENSES/, NOTICE.md    # License, third-party licenses and attribution
SOURCES.md                       # Provenance and checksums of bundled files
CLAUDE.md                        # Repository rules for integrating sources
.gitignore
```

This is a **guidance-only** skill. The installed skill doesn't include CLIs, binaries, hooks, scripts or credentials, and the plugin adds only Markdown agent definitions. The optional updater lives in `tools/` and is never installed with the skill.

## Maintenance

- **Validate:** `python3 tests/validate.py --cli`. It uses the Python standard library, plus Node.js and the Skills CLI for the install, migration and updater checks. It covers:
  - discovery and routing scenarios;
  - the Git and updater sandboxes;
  - links, checksums, license mirrors and the security scan;
  - the `plugin/` layout, both ZIPs, `plugin.json` and the `./plugin` marketplace source;
  - the agents and their capability mapping;
  - former names only in migration notes and history.
- **Release:**
  1. Bump `metadata.version` in `SKILL.md` and add a `CHANGELOG.md` entry.
  2. Set the same version in `plugin/.claude-plugin/plugin.json`. Claude Code users get the update only when this string changes.
  3. Run `python3 tools/package_skill.py` to build `dist/`.
  4. Attach the files from `dist/` (both ZIPs, the updater and their `.sha256` files) to a `v<version>` GitHub Release.
- **Add a source:** follow [CLAUDE.md](CLAUDE.md). Every bundled third-party file is checksummed in [SOURCES.md](SOURCES.md).
