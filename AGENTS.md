# AGENTS.md

This file provides guidance to AI coding agents when working with code in this repository.

## What this is

EEGsynth is an open-source Python toolkit for real-time processing and routing of
electrophysiological (EEG/EMG/ECG/ExG) and other signals into sound, music, visuals, and
devices (MIDI, OSC, DMX/Art-Net, audio, CV/GPIO, etc.). It is built as a set of small modules
that are "patched" together with `.ini` configuration files and communicate via Redis (control
values/messages) and/or the FieldTrip buffer (raw/sample data).

## AI-assistance policy

- The human opening a pull request is the author and is responsible for every line. Do not add
  AI co-authorship trailers to commits, and do not paste agent-written text into issues or PRs.
- Optimize for reviewer comprehension and long-term maintainability, not output volume. Keep
  changes small and directly tied to the task.

## Before coding

- State assumptions; if a request is ambiguous, list plausible readings and ask.
- Look for existing functionality first (`src/lib/EEGsynth.py`, `src/lib/` helpers, and similar
  modules under `src/module/`). Reuse the `EEGsynth.patch` / `EEGsynth.monitor` APIs instead of
  re-implementing config, Redis, or logging.
- For anything beyond a local fix, sketch the smallest design that works and agree on it before
  writing code. Preserve backward compatibility for existing patches and `.ini` files.
- Define a verifiable success criterion. For a bug fix, reproduce it (or add a minimal check)
  before changing code.

## Common commands

```bash
# editable install (from repo root)
pip install -e .

# run a patch (one process per module; each arg is a module ini file)
eegsynth buffer.ini generatesignal.ini plotsignal.ini

# run with the GUI (drag-and-drop ini files)
eegsynth --gui

# run a single module directly (for development)
python src/module/spectral/spectral.py -i src/module/spectral/spectral.ini
```

There is no project-wide automated test/lint configuration in this repo. Verify changes by
running the affected module(s) against a minimal patch (often with `generatesignal`/`buffer`/
`playback*` as inputs) and confirm `python -m py_compile` passes for changed files. Do not claim
tests passed if you did not run them.

## Repository layout

| Path | Purpose |
| --- | --- |
| `src/eegsynth/eegsynth.py` | Application entry point/GUI; launches modules as processes (`eegsynth` console script) |
| `src/module/<name>/` | One module per directory: `<name>.py`, `<name>.ini`, `README.md`, `__init__.py` |
| `src/lib/` | Shared code (`EEGsynth.py` patch/monitor/utilities, `FieldTrip.py`, `RingBuffer.py`, `EDF.py`, etc.) |
| `doc/` | User/developer documentation (installation, design, patching, module overview) |
| `patches/` | Example/working patches (including `patches/test_*` used for manual testing) |
| `pyproject.toml` | Package metadata/dependencies; version is defined here |

## Architecture

- **Modules** are small Python scripts with a consistent structure: `_setup()` (create global
  `patch` and `monitor`), `_start()` (read config, open connections), `_loop_once()`,
  `_loop_forever()` (calls `monitor.loop()` and sleeps `general.delay`), and `_stop()` for
  cleanup. The `if __name__ == '__main__'` block calls `_setup(); _start(); _loop_forever()`
  with `_stop()` on exit.
- **`__init__.py` per module** exposes an `_executable` class that runs the module as a managed
  process (used by `eegsynth.py`). New modules must follow this pattern to be launchable by the
  application.
- **`eegsynth.py` module registry**: the application imports module packages and maps module names
  to them in `_start()`. A new module must be added to the imports and the name-to-module mapping
  (and have an `__init__.py`) to be startable via the `eegsynth` command/GUI.
- **Configuration (`EEGsynth.patch`)**: reads options from the module `.ini` and command-line
  overrides (`--section-item`). `getfloat/getint/getstring` may resolve values dynamically from
  Redis (or accept constant/list/range forms) so parameters can be patched at runtime. Respect
  `scale`/`offset` semantics and existing option names/defaults.
- **State & data flow**: Redis carries control values and pub/sub messages; the FieldTrip buffer
  carries streaming signal data. Use `patch.setvalue`/`patch.get*` and `lib/FieldTrip` rather than
  bespoke protocols. Keep modules single-purpose and composable.
- **Logging/feedback**: use `monitor.info/debug/warning/error/success` (not ad-hoc prints) and
  honor `general.debug` / `general.delay`.

## Code conventions

- Follow the existing module skeleton and naming (`src/module/<name>/<name>.py`, lowercase names).
  Match the surrounding file's style; do not reformat unrelated code.
- Keep functions small and readable; prefer plain functions and module-level state as used by the
  existing modules (do not introduce new frameworks/abstractions for a local change).
- New/changed config options must be documented in the module's `README.md` and reflected in its
  `.ini` example. Do not rename or remove existing `cfg`/ini options or change defaults silently.
- Optional hardware/OS dependencies must be guarded (import in the module that needs them; fail
  with a clear message) and must not become mandatory for unrelated modules or for `eegsynth` to
  start. Do not add dependencies without a clear need; update `pyproject.toml` only when required.
- Keep the GPL license header on source files. Do not copy in code with an incompatible or unclear
  license.
- Never commit secrets, personal data, recordings, or large binaries. Generated data files
  (`*.edf`, `*.wav`, `*.log`, etc.) are ignored by `.gitignore`.

## Boundaries

Ask first before:
- renaming/removing a module, ini section/option, or changing a default behavior;
- adding a new dependency or changing supported Python versions;
- changing the `eegsynth` CLI/GUI behavior or release/packaging config.

Never:
- break existing patches by changing option names/semantics without a backward-compatible path;
- add AI co-authorship trailers or agent-written text to commits/issues/PRs;
- commit credentials, recordings, or other private data.
