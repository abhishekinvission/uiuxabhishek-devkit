# CraftCodeSetup: setup recommendations

**Use for:** "what should this project use?": a read-only scan that recommends which Craftline capabilities and agents fit, drafts the project facts, lists missing command-line tools, suggests a few additions, and checks the agent configuration for risks. **Never writes.** The head applies anything only after the user approves it. Agent: `craft-code-setup`.

## Scan
Read, don't change. Note where each fact came from (`path` or command).
- **Stack and package manager:** manifests and lockfiles (`package.json` with `pnpm-lock.yaml`, `yarn.lock` or `package-lock.json`; `pyproject.toml`; `go.mod`; `Cargo.toml`; `pom.xml` or `build.gradle`; `*.csproj`), framework config files.
- **Commands:** build, test, lint, format and type-check scripts from the manifest, `Makefile` or task runner.
- **CI:** `.github/workflows/`, `.gitlab-ci.yml`, `azure-pipelines.yml`, `bitbucket-pipelines.yml`, others.
- **Git host:** `git remote -v` (GitHub, GitLab, Bitbucket, Azure Repos).
- **Tracker hints:** issue keys in recent commit messages and branch names (`ABC-123`, `AB#123`, `#123`), PR templates, tracker URLs in docs.
- **SonarQube:** `sonar-project.properties` or scanner settings in the build file.
- **Figma:** `figma.com` links in docs or components, design-token exports.
- **Agent configuration:** `CLAUDE.md` and other instruction files, `.claude/settings.json` (hooks, permissions), `.mcp.json`, `.claude/agents/`, `.claude/commands/`. Read only the structure the safety check needs (hook commands, server names and launch commands, permission rules, import lines), with targeted queries; replace any `env`, header or credential value with `<masked>` in the query itself. Never load a whole settings, MCP or instruction file into context, and never to look for secrets (see [Secret detection](#secret-detection)).
- **Tools on this machine:** `command -v gh glab az sonar node python3` and the project's own runners.

## Return
1. **Fit:** the Craftline capabilities and agents this project would use, each with the evidence (for example "`tickets` + `delivery-agent`: Jira keys in 9 of the last 20 commits").
2. **Draft project facts:** a short section the user could paste into their instructions: stack, package manager, exact build/test/lint commands, base branch, commit convention, design system, tracker, CI.
3. **Missing tools:** each tool the fitting capabilities need but `command -v` didn't find, why, and the exact command for this OS. On macOS with Homebrew: `brew install gh`, `brew install glab`, `brew install azure-cli`. Other systems: the tool's official instructions for that OS. SonarQube's CLI: [sonarqube-lookup-and-setup.md](../workflows/sonarqube-lookup-and-setup.md). Follow the missing-tool protocol in [shared-rules.md](shared-rules.md); this agent only lists them.
4. **Suggestions:** at most two per category (hooks, agents, commands), each tied to something found in the scan, with the risk it adds. Skip a category with nothing worth suggesting. Never suggest adding an MCP server; existing ones are only reviewed in the safety check.

## Agent-config safety check
Ranked High, Medium, Low; each finding with `path:line`, why it matters and the fix:
- **Hooks that run shell commands:** what each runs and when; High if it runs on every tool call, pipes network content into a shell, or edits files outside the project.
- **MCP servers and their permissions:** each server, how it's started, the tools and scopes it exposes, write access, and whether its version is pinned.
- **Overly broad tool allowlists:** allow rules such as all of `Bash`, wildcard shell commands, or write access to the whole home folder.
- **Instruction files that pull in untrusted content:** imports of remote URLs, files from dependencies or generated folders, or text that tells the agent to follow instructions found in tickets or web pages.
- **Secrets in config files:** tokens, keys or passwords in settings, `.mcp.json`, hook commands or instruction files, found only by [Secret detection](#secret-detection).

## Secret detection
Never open, read or print a secret value. Run a pattern scan (key and token formats, private key blocks, high-entropy values assigned to names like key, secret, token or password) whose output is masked before it reaches you: only `path:line`, the kind, and the value masked to its last 4 characters (for example `ghp_••••3f9a`). Report those three things only. If masking can't be guaranteed, report the file and line without any value.

## Output
The handoff's format with the four Return parts and the safety check. State plainly that nothing was changed.
