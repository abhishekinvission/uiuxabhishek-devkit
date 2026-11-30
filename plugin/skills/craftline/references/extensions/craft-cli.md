# CraftCLI: desktop and creative apps from the command line

**Use for:** getting work done in desktop and creative apps through their official command-line or scripting interfaces: Blender in background mode with Python, Inkscape's CLI, GIMP batch mode, LibreOffice headless, ffmpeg, MLT's `melt` (Kdenlive projects), Audacity scripting. Optionally, a small wrapper CLI in the project for a task that repeats. Agent: `craft-cli`.

## Rules
- **Only apps the user names.** Don't switch to a different app because it would be easier; ask.
- **Work on copies.** Copy inputs into a scratch folder (for example `.craftline/scratch/<task>/`) and write outputs there or to the path the user gives. Never modify or overwrite the user's original files; overwriting follows the destructive-action rule in [shared-rules.md](shared-rules.md).
- Missing app or wrong version: the missing-tool protocol in the same file.

## Steps
1. **Detect** the app and its version (`blender --version`, `inkscape --version`, `soffice --version`, `ffmpeg -version`, `melt --version`). Note the OS; paths and binary names differ.
2. **Choose the interface**, in this order:
   1. the official CLI or batch mode;
   2. the official scripting API (Blender Python, GIMP Script-Fu or Python, Audacity's scripting pipe);
   3. a local server or REST API the user has enabled;
   4. UI automation, only as a last resort and only with the user's OK for that task.
3. **Script it small:** one short script per step in the scratch folder, with absolute paths and clear arguments; print what it does.
4. **Verify the output:** the file exists and isn't empty; image dimensions and format; video or audio duration, codec and frame rate (`ffprobe`); page count for documents; a preview frame or thumbnail for visual results. Report each check's result.

## Wrapper CLI (on request)
For a task the user repeats, build a small CLI inside the project:
- **Subcommands** named for what they do (`render`, `export`, `convert`, `status`, `undo`), each with `--help`.
- **JSON in and out:** options as flags or a JSON file; results as one JSON object on stdout; logs on stderr.
- **Absolute paths** everywhere; resolve relative input once at the start.
- **Exit codes:** `0` on success, non-zero on any failure, with the reason in the JSON.
- **State file** (for example `.craftline/<tool>-state.json`) recording each step's inputs, outputs and status, so a run can resume and `undo` can remove what a step created.
- **Tests:** unit tests on small sample data checked into the project, one end-to-end test that drives the real app, and a short usage doc (`README` section or `--help` examples).

## Output
The handoff's format, plus the interface used and why, the scratch folder, each output file with its checks, and any wrapper's commands and tests.
