# Changelog

Notable changes per release, newest first. Dates are the day the release was cut.

## [v0.1.4] - 2026-12-10

### Changed

- The built-in model **autostart gate now matches the Settings recommender**: a machine with enough VRAM (e.g. an 8 GB card running Heavy) loads its chosen tier at startup again, while a tier the machine genuinely can't run is still skipped — with a warning in the Activity log explaining the RAM/VRAM numbers instead of loading it.

## [v0.1.3] - 2026-12-10

### Added

- Jobs: **"Clean up old jobs"** — a dialog that archives postings you won't act on anymore: score below a minimum you set (default 50), or older than an age limit (default 30 days; applied jobs only go by age, with their own 45-day limit). Saved, interview and offer jobs are never touched. Jobs close to a limit are judged one by one by the AI Agent, which can keep a job you'd still want; with Claude Code or no engine the pass is rules-only and leaves borderline jobs alone. Preview shows what would go before you commit, a progress bar with Stop runs the pass, and archived jobs keep everything (scores, letters, emails) until the 5-day purge.
- Jobs: **Restore button** on archived jobs — puts a job back in your normal list; the 60-day rule may archive it again if it's still old.

### Changed

- The built-in local model **no longer autostarts on a machine that can't run it**: a tier below the machine's RAM/VRAM minimums is skipped with a warning in the Activity log instead of loading. Starting it manually in Settings still works.
- "+ Add a job" moved to its own row at the top of the Jobs pane.
- Removed the "Search in your browser" links (Indeed / ZipRecruiter / LinkedIn) from the Jobs toolbar.

### Fixed

- Built-in models that spill past VRAM/RAM could hard-crash the GPU driver (sudden reboot, no crash dump); the autostart hardware gate makes unattended loads of unfit tiers impossible.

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
