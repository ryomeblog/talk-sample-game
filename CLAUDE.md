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
python3 3_devin.py --dry-run --from-start --once  # test prompt building against existing transcript.txt, no server needed
```

Running stages individually: `bash 1_server.sh`, then `~/dev/wlk-test/.venv/bin/python 2_transcribe.py` (needs the venv Python for sounddevice/websockets), then `python3 3_devin.py`. There are no tests or linters.

## Pipeline architecture

`0_start.py` is the supervisor: it launches the `wlk` server (port 8000, `large-v3-turbo`, `--language ja --pcm-input`), waits for the port, starts `2_transcribe.py` under the venv Python, then starts `3_devin.py` under the system `python3`, forwarding its CLI flags. If any child exits, all are stopped. Server/transcriber output goes to `logs/server.log` and `logs/transcribe.log`; the orchestrator prints to the terminal. The supervisor's stdin loop handles manual input (see below).

Processes communicate only through append-only files in `wlk-simple/`:

- **`transcript.txt`** — written by `2_transcribe.py`. WhisperLiveKit's `lines` are not final (text grows/rewrites), so a line is only appended once it's stable (next line started, silence, or 3s unchanged).
- **`manual-input.txt`** — written by `0_start.py`'s stdin loop. Plain text / `/devin` lines are tagged `[DEVIN]` (send immediately), `/note` lines are batched normally, `/now` writes `[COMMAND] NOW` (flush pending immediately).

`3_devin.py` tails both files by byte offset (`read_new`; resets to 0 if the file shrinks), accumulates pending text, and dispatches to Devin every `--interval` seconds (default 180) once `--min-chars` is reached — or immediately on a `[DEVIN]` line, `/now`, or a `TRIGGER_WORDS` phrase in the transcript (e.g. 「ドキュメントに反映」). Input arriving during a Devin run is queued for the next run. Without `--from-start` it starts from the current end of the files.

Devin runs with `PROMPT_TEMPLATE` (in `3_devin.py`) in the workdir and must create/update `SPECIFICATION.md`, `DESIGN.md`, `wireframe.html`, `decisions.json`, `CHANGELOG.md` (`OUTPUT_FILES`). The prompt forbids Devin from using git, shell, or network. With `--git-repo`, `sync_git` commits only those output files and pushes the current branch after a successful run; it skips if unrelated changes are already staged.

When changing defaults, note that the Devin command string is duplicated in `0_start.py` (`--devin-cmd` default) and `3_devin.py` (`DEFAULT_DEVIN_CMD`), and the wlk venv path is hard-coded in `0_start.py`, `1_server.sh`, and `2_transcribe.py`.
