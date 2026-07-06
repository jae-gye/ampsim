# CLAUDE.md — ampsim

Guitar amp-simulator hobby project: a traditional (non-neural) amp sim now, a neural amp sim later. **Primary goal: learning and fun, not productivity.** Faithful amp cloning is NOT required — exotic / weird / unique tone is an encouraged target.

Fuller narrative context lives in the Notion page "Notion: Amp Sim" (not reachable from here — this file is self-contained).

## How to work with me on this project
- This is a **learning project.** For the core DSP (waveshapers, filters, tone stack, cab IR), explain the concept and the gotchas and let me write the code myself. Do not auto-generate the DSP blocks I'm trying to learn.
- Fair game to write for me: boilerplate and plumbing — file I/O, JUCE project scaffolding, build config, data-loading, environment setup.
- Keep changes small and reviewable; explain tradeoffs. Assume entry-level Audio-ML / DSP (MSc starts Sept 2026).

## Current status
- **Phase 0** — offline sound design in Python. Chain: DI WAV → gain → waveshaper → tone filter → cab IR. No real-time, no plugin yet.
- Immediate next step: first `gain(x, db)` block, run on a DI recording.

## Environment
- Server **sym8** (Linux container), user `jae.gye`. Home persists across restarts.
- conda at `~/userdata/miniconda3`; env **`ampsim`** (Python 3.11).
- Repo root: `~/userdata/ampsim` (this file's location). GitHub = source of truth; SSH auth via `~/.ssh/id_ed25519`.
- Python deps: numpy, scipy, soundfile, matplotlib, sounddevice.
- VS Code Remote-SSH: **open the repo folder, not `~`** — indexing `miniconda3` under home caused OOM crashes.

## Repo layout
- `python/` — DSP prototyping and (later) neural training.
- `plugin/` — JUCE C++ project (added at Phase 2).
- `shared/` — test DI files, IRs, exported models, notes.

## Conventions
- Audio = 1-D float arrays in roughly [-1, 1]; default sample rate 48 kHz.
- Each DSP block is a plain function: array in → array out.
- Any nonlinearity needs **oversampling (4–8×)** to control aliasing — unless aliasing is a deliberate effect.
- Decomposition: nonlinear "amp" part + a separate **linear cab as an IR convolution** (true for trad and neural).

## Git hygiene
- Solo project — commit to `main`.
- Do NOT commit: large audio, model checkpoints, build artifacts, the conda env. Commit `environment.yml` instead.
- Linux (sym8, CUDA) and Mac (Apple Silicon, MPS) need different ML deps — don't expect one identical env.

## Later phases (context, not current)
- **Phase 1** — real-time-shaped: block-based processing, state carried across buffers, oversampling.
- **Phase 2** — JUCE plugin → build AU, pass `auval`, load in Logic Pro (Mac only; AU-only; Xcode required).
- **Phase 3** — neural bridge: small nets (WaveNet dilated conv, or LSTM/GRU), ESR loss + pre-emphasis, train on GPU (sym8 / school server).