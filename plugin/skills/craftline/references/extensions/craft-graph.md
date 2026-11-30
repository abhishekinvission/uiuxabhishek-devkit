# CraftGraph: codebase map

**Use for:** a map of a project (modules, entry points, routes, key components, services, data flow and dependency edges) and questions answered from it: explain a node or file, trace a path, what a change affects, an onboarding tour, or where docs and code disagree. Any stack. Agent: `craft-graph`.

## What it writes
Only `docs/craftline/map/`, and only in `implement` or `deliver`. In `audit` and `plan`, return the answer in the reply and write nothing.
- `map.md`: key areas, hot spots (most-connected or most-changed files), surprising links, and 5–10 suggested questions.
- `map.json`: `{"sha": "<commit the map was built from>", "built": "<ISO date>", "nodes": [{"id", "kind", "path", "summary"}], "edges": [{"from", "to", "kind", "evidence", "at"}]}`. `kind` on a node is one of module, entry, route, component, service, store, external; on an edge one of imports, calls, renders, routes-to, reads, writes, emits.

Every edge has `evidence`: **`read`** (seen in the code; `at` is `path:line`) or **`inferred`** (resolved by reasoning, such as a dynamic import, dependency injection or a string-built route; `at` names the clue). Never present an inferred edge as read.

Source code is never edited. A map is a reading aid, not a source of truth: where it and the code disagree, the code wins.

## Build
1. Record `git rev-parse HEAD`. Note uncommitted changes; they aren't in the map.
2. Use a parser or dependency tool when one is present (tree-sitter, ctags, dependency-cruiser, madge). Missing: the shared missing-tool protocol, or fall back to Grep and Glob over imports, exports, route tables and service registrations. Say which you used.
3. Find entry points first (package `main`/`bin`, app bootstrap, route tables, CLI commands, workers), then walk outward.
4. Group files into areas a newcomer would name. Keep generated, vendored and build-output folders out.
5. Write both files; the JSON and the Markdown must describe the same graph.

**Incremental:** read `sha` from `map.json`, list files changed since it (`git diff --name-only <sha>..HEAD`), re-map those and their direct neighbours, drop nodes for deleted files, and update `sha`. If the stored commit no longer exists, rebuild.

## Questions
Answer from the map, then confirm each hop in the code before stating it as fact.
- **Explain a node:** what it is, what it exposes, who uses it, what it depends on.
- **Path between two nodes:** the shortest chain of edges.
- **Trace:** a hop-by-hop path, one line per hop, each with `path:line` and its evidence tag.
- **Explain one file:** purpose, what it exposes, who calls it, what it depends on, and anything surprising (side effects at import, global state, circular use).
- **Change impact** ("what breaks if I change X") and **diff impact:** everything that depends on the changed nodes, including callers and dependents outside the diff, grouped by confidence (read before inferred).
- **Onboarding tour:** files in foundations-first order (config and types, core domain, services, screens, edges), each with two lines on why it matters. Match the reader: plain language and outcomes for product people; signatures, data shapes and edge cases for engineers. Ask which when it isn't clear.

## Drift report (read-only)
Compare design docs, plans, READMEs and ADRs with the current code. Report each mismatch as one line: **doc says X, code does Y, at `path:line`** (and the doc's `path:line`). Don't decide which side is wrong or fix either; the user decides. Group by document; end with the count checked and the count that matched.

## Output
The handoff's format, plus: the commit the answer is based on, which files were written (or "none"), and how many edges are read versus inferred.
