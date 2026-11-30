# Exploratory QA

**Use for:** "QA this", "test the site", "find bugs": using the real product the way people do, trying to break it, and turning every bug found into a failing test. Part of the `testing` capability; owner `test-engineer`, which still edits **test files only**. Source fixes go to `frontend-engineer` through the head.

## 1. Run the real thing
- **Web app:** in a browser through Playwright (missing-tool protocol in [shared-rules.md](shared-rules.md)), against the URL or local build the user names, with test accounts and data the user provides. Never against production data without the user's explicit OK.
- **CLI:** with real arguments, real files (copies) and its real exit codes.
- **API:** with real requests to the environment the user names; read-only methods unless the user allows writes there.

Note the build, commit and environment you tested.

## 2. Walk the flows, then try to break them
1. **Main flows first:** the paths most users take (sign-up, the core task, checkout or save), start to finish.
2. **Break attempts** on each flow:
   - empty input, whitespace only, and the shortest valid value;
   - huge input: very long text, large files, many items;
   - double submit: double-click, Enter twice, retry while pending;
   - going back mid-flow: browser Back, refresh, a second tab;
   - slow or failing network: throttled, offline, a request that errors or times out;
   - also, where relevant: keyboard only, small and large viewports, unusual characters and right-to-left text.

## 3. Every bug becomes a failing test
For each bug: the steps, expected versus actual, and evidence (screenshot, console or network error, exit code). Then write the smallest test at the right layer ([testing.md](../frontend/testing.md)) that reproduces it and **see it fail** for the right reason. Don't fix source code; hand the bug and its failing test to the head for `frontend-engineer`.

## 4. Report
Four lists: **tested**, **passed**, **failed** (each with its failing test's path and name), and **could not be tested** (each with the reason, such as "no test account for admin" or "payment sandbox unavailable").
