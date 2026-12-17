# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Two unrelated-looking parts live here:

- **Godot project (root)** — a freshly created Godot 4.7 project (`project.godot`, GL Compatibility renderer, Jolt physics). It has no scenes or scripts yet; it is the target "sample game" that meeting docs are being generated for.
- **`wlk-simple/`** — a Python pipeline that turns a live spoken meeting (Japanese) into product docs: mic → WhisperLiveKit transcription → batched prompts to the Devin CLI, which writes spec/design/wireframe files. All user-facing text, comments, CLI help, and the Devin prompt are in Japanese; keep it that way. `wlk-simple/README.txt` is the user manual. Note `/wlk-simple` is listed in `.gitignore`.

## Commands (run from `wlk-simple/`)

External dependencies are hard-coded, not installed in this repo: WhisperLiveKit lives in the venv at `~/dev/wlk-test/.venv` (`wlk` binary, mlx-whisper backend), and `devin` must be on PATH and logged in (`devin auth status`).

```bash
uv pip install --python ~/dev/wlk-test/.venv/bin/python sounddevice websockets  # one-time

python3 0_start.py --check [--repo PATH]       # preflight only (deps, port 8000, git), starts nothing
python3 0_start.py                              # full pipeline, docs go to ./mock-game
python3 0_start.py --repo PATH                  # docs go to <repo>/docs, auto commit+push after each Devin run
python3 0_start.py --dry-run                    # print Devin prompts instead of running Devin
python3 0_start.py --session NAME|PATH.txt      # new or resumed session (sessions/NAME.txt); --resume = most recent
python3 3_devin.py --transcript sessions/X.txt --dry-run --from-start --once  # test prompt building, no server needed
```

Running stages individually: `bash 1_server.sh`, then `~/dev/wlk-test/.venv/bin/python 2_transcribe.py` (needs the venv Python for sounddevice/websockets), then `python3 3_devin.py`. There are no tests or linters.

## Pipeline architecture

`0_start.py` is the supervisor: it launches the `wlk` server with `SERVER_ARGS` (port 8000, `large-v3-turbo`, `--language ja --pcm-input`, plus `--pause-segmentation-seconds 1` and `--max-context-tokens 100` — the server defaults of a 5s pause and unlimited context made continuous conversation never segment and the server fall behind until it stalled; keep `1_server.sh` in sync), waits for the port, starts `2_transcribe.py` under the venv Python, then starts `3_devin.py` under the system `python3`, forwarding its CLI flags. The transcriber is restarted up to `TRANSCRIBER_RESTARTS` times; any other child exiting stops everything. Server/transcriber output goes to `logs/server.log` and `logs/transcribe.log` (`SESSION_METRICS` there shows `rtf`/`backpressure_wait_s` when diagnosing lag).

Processes communicate only through append-only files. Each meeting is a **session** in `wlk-simple/sessions/` (`resolve_session` in `0_start.py`):

- **`<name>.txt`** — transcript, written by `2_transcribe.py --out`. WhisperLiveKit keeps appending to the same `line` (keyed by start time) while speech continues and rewrites unvalidated text, so each line tracks a `done` char offset: completed sentences (`SENTENCE_ENDS`) are written as soon as more text follows them, and the rest once stable (next line, silence, or 3s unchanged). Text appended after a commit is committed later — never mark a line finished. The client connects with `ping_interval=None` (a busy server can't answer pings) and reconnects in a loop.
- **`<name>.manual.txt`** — written by `0_start.py`'s input line. Plain text / `/devin` lines are tagged `[DEVIN]` (send immediately), `/note` lines are batched normally, `/now` writes `[COMMAND] NOW` (flush pending immediately).

`3_devin.py` tails both files by byte offset (`read_new`; resets to 0 if the file shrinks), accumulates pending text, and dispatches to Devin every `--interval` seconds (default 180) once `--min-chars` is reached — or immediately on a `[DEVIN]` line, `/now`, or a `TRIGGER_WORDS` phrase in the transcript (e.g. 「ドキュメントに反映」). Input arriving during a Devin run is queued for the next run. Without `--from-start` it starts from the current end of the files. With `--state <name>.state.json` it resumes from the offsets saved after the last successful (non-dry-run) dispatch, so unsent text survives a crash; `0_start.py` passes `--from-start` when no state file exists yet.

Devin runs with `PROMPT_TEMPLATE` (in `3_devin.py`) in the workdir and must create/update `SPECIFICATION.md`, `DESIGN.md`, `wireframe.html`, `decisions.json`, `CHANGELOG.md` (`OUTPUT_FILES`). The prompt forbids Devin from using git, shell, or network. With `--git-repo`, `sync_git` commits only those output files and pushes the current branch after a successful run; it skips if unrelated changes are already staged.

Live status: `2_transcribe.py` and `3_devin.py` publish their current state (mic level, partial text, Devin phase, pending chars, last result) to `logs/status-transcribe.json` / `logs/status-devin.json` via `wlk_status.py` (stdlib-only, since it is imported by both the venv Python and system `python3`). `0_start.py` owns the terminal through its `Console` class: on a TTY it switches to the alternate screen, puts the terminal in cbreak mode and draws its own input line, with a fixed header (paths, trigger words), a scrollable log (confirmed transcript lines plus `3_devin.py` output, which is piped through `relay_output`), and a bottom live line that is overwritten with the partial transcript or the status summary. Anything that writes to the terminal while it runs must go through `CONSOLE.log`, not `print`. `4_monitor.py` is a full-screen live view of the same files for a second terminal. `devin -p` emits nothing until it finishes, so in-progress Devin activity is inferred by polling mtimes of `OUTPUT_FILES` in the workdir.

When changing defaults, note that the Devin command string is duplicated in `0_start.py` (`--devin-cmd` default) and `3_devin.py` (`DEFAULT_DEVIN_CMD`), and the wlk venv path is hard-coded in `0_start.py`, `1_server.sh`, and `2_transcribe.py`.
