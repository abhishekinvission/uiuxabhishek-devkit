# Extensions (index)

**Use for:** work around the code rather than in it: mapping a codebase, project memory, compressing large output, coordinating a long run, recommending a project setup, promo videos, voiceover, design and frontend research from public sources, driving design and media apps from the command line, and tightening Craftline's own drafts. For Craftline work in the user's project.

## The one rule
Load the **one** row whose signals match, plus [shared-rules.md](shared-rules.md). Never load the whole folder. Craftline's modes, gates and shared baseline ([SKILL.md](../../SKILL.md) §1, §3) beat anything here.

## Capabilities
Bare names are in `references/extensions/`.

| ID | Route |
| --- | --- |
| `codebase-map` | codebase map, dependency graph, trace the call path, what does changing, codebase tour, explain this file, drift report → `craft-graph.md` + `shared-rules.md` |
| `project-memory` | project memory, what did we decide, remember this decision → `craft-memory.md` + `shared-rules.md` |
| `context-compress` | digest the log, compress this output, be terse, terse replies, compress the memory file → `craft-cave.md` + `shared-rules.md` |
| `run-board` | update the run board, coordinate the run, runaway loop → `craft-clip.md` + `shared-rules.md` |
| `project-setup` | recommend setup, agent config, mcp config → `craft-code-setup.md` + `shared-rules.md` |
| `promo-video` | promo video, product video, remotion, storyboard → `craft-video.md` + `shared-rules.md` |
| `voiceover` | voiceover, text to speech, tts → `craft-voice.md` + `shared-rules.md` |
| `platform-research` | reddit, youtube transcript, youtube subtitles, bilibili, v2ex, x posts, linkedin jobs, podcast, platform research → `craft-agent-reach.md` + `shared-rules.md` |
| `app-automation` | blender, inkscape, gimp, libreoffice, kdenlive, melt, audacity, ffmpeg, wrapper cli, desktop app → `craft-cli.md` + `shared-rules.md` |
| `feature-teardown` | how does this feature work on, feature teardown, reverse engineer this feature, study this competitor feature, how did they build → `craft-reverse.md` + `shared-rules.md` |
| `concise-text` | tighten this draft, tighten this prompt, tighten this report → `craft-concise.md` + `shared-rules.md` |

## Agents
The head dispatches these per [agent-plans.md](../workflows/agent-plans.md); agents never start agents. Small tasks run inline from the guide.

- `craft-graph` (writes map only): codebase-map
- `craft-memory` (writes memory only): project-memory
- `craft-cave` (read-only): context-compress
- `craft-clip` (writes run board only): run-board
- `craft-code-setup` (read-only): project-setup
- `craft-video` (edits): promo-video
- `craft-voice` (edits): voiceover
- `craft-agent-reach` (read-only): platform-research
- `craft-cli` (edits): app-automation
- `craft-reverse` (writes teardowns only): feature-teardown
- `craft-concise` (read-only): concise-text
