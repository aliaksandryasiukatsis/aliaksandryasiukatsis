# I build local-first software for real-world problems.

Native macOS applications, hardware integration, spatial tools, and reliable AI systems.

Most of my work starts with the same question: **what happens when hardware behaves unexpectedly, physical constraints matter, facts change over time, and software has to prove that it works?**

---

## Flagships

### 1. [PurrCore](https://github.com/aliaksandryasiukatsis/purrcore) · *macOS menu-bar companion & zero-root hardware monitor* (`Swift 6 · GPLv3`)
Keep **your own pet** running in your macOS menu bar all day (`0.0–0.1% CPU`, `~25 MB RAM`, built-in **Pet Studio**), backed by native `P`/`E` core telemetry, plain-English explanations of ~65 macOS processes, and a zero-root **Hardware & Ports** inspector (USB-C/Thunderbolt topology, E-Marker cable ratings, SSD SMART, EDID refresh diagnostics, Dock A→B checks, and honest watts).

> **[Does local AI slow down Swift?](https://github.com/aliaksandryasiukatsis/purrcore/blob/codex/mac-under-load/docs/mac-under-load-study.md)** On an M4 Mac mini, the first run took longer in all six pairs — even when we reversed the order. [Try Mac Under Load without a model](https://github.com/aliaksandryasiukatsis/purrcore/blob/codex/mac-under-load/docs/mac-under-load.md) · [Инструкция на русском](https://github.com/aliaksandryasiukatsis/purrcore/blob/codex/mac-under-load/docs/mac-under-load.md#по-русски). **Source only** (macOS 14+, Swift 6). The cask below installs the menu bar app, not this experiment.

```sh
brew install --cask aliaksandryasiukatsis/tap/purrcore
```

### 2. [Apartment Studio](https://github.com/aliaksandryasiukatsis/apartment-studio) · *2D/3D renovation feasibility simulator* (`TypeScript · Three.js · PolyForm Noncommercial 1.0.0`)
Local-first 2D/3D renovation planner with iPhone LiDAR scan cleanup (RoomPlan JSON / OBJ / PLY / GLB), verified SKU furniture catalogs, and a deterministic **Buildability Engine** (finished-space clearances, measurement uncertainty intervals, SE(2) rigid-body delivery routing, and installation kinematics). Frozen public demo (`v0.4.0`) of an active commercial product. · [Live demo →](https://aliaksandryasiukatsis.github.io/apartment-studio/)

### 3. [OMR406 Mouse for macOS](https://github.com/aliaksandryasiukatsis/omr406-mouse-macos) · *Direct HID driver utility* (`Swift 6`)
Native macOS support for the Acer OMR406 mouse, whose physical side buttons and middle-click do not emit standard macOS mouse events — solved directly at the HID layer without background bloat.

---

## Reliable AI Systems & Memory

| Project | What it solves |
| --- | --- |
| **[Memory Ledger](https://github.com/aliaksandryasiukatsis/memory-ledger)** | Append-only local SQLite temporal fact ledger for AI agents: provenance, `A → B → A` occurrence lineage, and exact conflict rollback vs retraction semantics. |
| **[MemPalace Retrieval](https://github.com/aliaksandryasiukatsis/mempalace-retrieval)** | Permission-first hybrid RAG retrieval in Python: scope filtering *before* ranking, Reciprocal Rank Fusion, stale-fact rejection, and abstention when evidence is thin. |
| **[Embedding Contract](https://github.com/aliaksandryasiukatsis/embedding-contract)** | Prevents silent vector-space corruption when switching embedding models in RAG & agent memory, with local Ollama Gemma and optional Gemini adapters. |
| **[Codex Blind Eval](https://github.com/aliaksandryasiukatsis/codex-blind-eval)** | Zero-dependency blind A/B evaluator for `AGENTS.md` / `CLAUDE.md` across Codex CLI, Claude Code, and custom LLM runners — with a [published 12-task benchmark](https://github.com/aliaksandryasiukatsis/codex-blind-eval/blob/main/benchmarks/owner-lens-ab/README.md) reporting real wins, `+21.9%` verbosity cost, and regressions. |

---

## More Native macOS Apps (`Swift 6 · Zero Electron`)

Install via [Homebrew Tap](https://github.com/aliaksandryasiukatsis/homebrew-tap):

```sh
brew tap aliaksandryasiukatsis/tap
brew install --cask purrcore cadence ambientdisplay worklight ha-pip-cam
```

| App | What it does |
| --- | --- |
| **[Cadence](https://github.com/aliaksandryasiukatsis/cadence-macos)** | Fast native Apple Music controller with instant lyrics, favorites, and zero idle wakeups. Playback stays in Music.app. |
| **[AmbientDisplay](https://github.com/aliaksandryasiukatsis/ambient-display-macos)** | Webcam-based hardware DDC auto-brightness for external monitors on macOS via BetterDisplay, with eye-friendly evening caps. |
| **[WorkLight](https://github.com/aliaksandryasiukatsis/worklight-macos)** | Menu-bar On-Air / Busy Light controller for Home Assistant RGB lamps with optional CoreAudio mic detection. |
| **[HA PiP Cam](https://github.com/aliaksandryasiukatsis/ha-pip-cam-macos)** | Always-on-top Picture-in-Picture live camera viewer for `go2rtc` / HLS streams with audio boost and Home Assistant sensors. |

---

[All repositories](https://github.com/aliaksandryasiukatsis?tab=repositories) · [Homebrew Tap](https://github.com/aliaksandryasiukatsis/homebrew-tap)
