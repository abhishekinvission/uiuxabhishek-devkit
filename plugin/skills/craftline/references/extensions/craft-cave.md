# Craftcave: context compression

**Use for:** keeping the head's context small. Large output (logs, test runs, diffs, JSON, CSV, long documents) goes to `craft-cave` with the one question that matters, and only the relevant part comes back. Also defines the compact return format, terse reply mode and memory-file compression. The `craft-cave` agent is read-only: memory-file compression edits files, so the head does it inline or hands it to an editing agent it names, never to `craft-cave`.

## Digest
Input: the output (or its path) and the question. Return:
1. **Answer line:** the direct answer to the question, if the material supports one.
2. **Relevant lines**, in original order, with their line numbers or `path:line`.
3. **Folded:** a count of what was left out, by kind (for example "1,204 passing test lines, 37 duplicate warnings, 2 stack frames from node_modules").

Kept exactly, never reworded or shortened: code, commands, error and warning text, stack frames that point into the project, `path:line` references, numbers with their units, IDs and hashes, and every security finding. When in doubt whether a line matters, keep it.

**Levels** (the head picks; default `tight`):
- `brief`: relevant lines plus a few lines of context around each.
- `tight`: relevant lines only.
- `minimal`: the answer line, the error lines and the counts.

## Compact return format
Any Craftline agent may return results in this shape when the head asks for it:
```text
RESULT: done | partial | blocked — <one line>
CHANGED: <path> — <why>; …            (or: none)
RAN: <command> → <result>; …          (exact commands and results)
FOUND: [severity] <path:line> <finding>; …   (or: none)
ASK: <question for the head>; …        (or: none)
```
One item per `;`, no preamble, nothing folded from `RAN` or `FOUND`.

## Terse reply mode
The head switches it on when the user asks for brevity ("be terse", "short answers") and off when asked. While on:
- Answer first. No preamble, recap or sign-off.
- Never drop meaning words: not, never, no, only, except, unless, all, none.
- Keep numbers, units, code, commands, paths and error text exact.
- Return to full sentences, automatically, for a security warning, an irreversible action, or a user who seems confused; then resume terse.

## Memory-file compression (on request only; head or an editing agent, never `craft-cave`)
For instruction files such as a project's agent instructions or memory file, when the user asks:
1. **Back up** the original first, beside it with a dated suffix, and say where.
2. Shorten wording only. Keep every instruction, number, path, command and name.
3. **Diff** the result against the backup and list anything that changed meaning; restore it if so. Report the size before and after.
4. Never compress a file that holds secrets, and never rewrite the user's own prompts or quoted text unless asked.

## Output
The handoff's format, or the compact return format when asked.
