# Changelog

Notable changes per release, newest first. Dates are the day the release was cut.

## [v0.1.2] - 2026-12-03

### Added

- Built-in **MAX model tier** (Inkling 2 Mini, tuned for 8 GB GPUs) with a RAM/GPU gate and per-tier recommendation.
- Built-in models can be **installed and uninstalled from Settings**.
- Jobs: **"Re-score all"** button with a score-over threshold, live progress bar and stop button.
- Jobs: **score range filter** in the toolbar (sliders + number boxes).
- **60-day auto-archive rule** (purged 5 days later into `removed_jobs`), an Archived toggle, and status tints: applied orange / interview gold / offer green.
- Record of **which engine scored each job** (`jobs.scored_by`) with badges in the UI.
- Accessibility switches in Settings: text size, high contrast, reduce motion.
- **Gmail Reconnect** button.
- Optional revision-notes box on re-score (Light/Medium tiers) and an "AI makes mistakes, review output" disclaimer under each model.

### Changed

- Built-in model now runs a **32k-token single slot** (whole scoring prompts fit; requests queue) and is guaranteed to **die with the app** - no more orphaned llama-server processes holding VRAM.
- Gmail **email triage waits** instead of queueing behind a scoring pass (that queue caused read timeouts).
- Scoring rubric: hard vs nice-to-have requirements; adjacent tool/system experience counts as partial evidence instead of a blanket sub-50 cap.
- Score-threshold auto-hide removed in favor of the toolbar range filter.
- MAX RAM floor relaxed 16 -> 12 GB (`--cpu-moe` needs the GPU more than extra RAM).
- One shared AI-settings warning line instead of repeating it under each model tier.

### Fixed

- llama-server no longer survives an app crash/kill (Job Object kill-on-close + orphan sweep on start).
- MAX launch flags kept on the measured-stable set: GPU-offloaded experts, `--ubatch 2048` and q8-KV+flash-attention hard-crash or OOM 8 GB cards mid-scan; ngram spec-decode measured slower.

## [v0.1.1]

First tagged iteration of the staging workflow (AGENTS.md, doc-check hook).

## [v0.1.0]

Initial JobScout release: job sources + Gmail sync, resume import and tailoring, AI scoring/cover letters/replies, Claude Code engine, built-in llama.cpp model tiers.
