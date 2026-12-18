# I build local-first software and reliable AI systems.

Native macOS applications (`Swift 6`), retrieval and temporal memory engines (`Python`), and pragmatic automation for real operational workflows.

Most of my work starts with the same question: **what happens when hardware behaves unexpectedly, facts change over time, and software has to prove that it works?**

---

## Flagship

### [PurrCore](https://github.com/aliaksandryasiukatsis/purrcore) · *macOS menu-bar companion & zero-root hardware monitor* (`Swift 6 · GPLv3`)
Keep **your own pet** running in your macOS menu bar all day (`0.0–0.1% CPU`, `~25 MB RAM`, built-in **Pet Studio**), backed by native `P`/`E` core telemetry, plain-English explanations of ~65 macOS processes, and a zero-root **Hardware & Ports** inspector (USB-C/Thunderbolt topology, E-Marker cable ratings, SSD SMART, EDID refresh diagnostics, Dock A→B checks, and honest watts).

> **[Does local AI slow down Swift?](https://github.com/aliaksandryasiukatsis/purrcore/blob/codex/mac-under-load/docs/mac-under-load-study.md)** On an M4 Mac mini, the first run took longer in all six pairs — even when we reversed the order. [Try Mac Under Load without a model](https://github.com/aliaksandryasiukatsis/purrcore/blob/codex/mac-under-load/docs/mac-under-load.md) · [Инструкция на русском](https://github.com/aliaksandryasiukatsis/purrcore/blob/codex/mac-under-load/docs/mac-under-load.md#по-русски). **Source only** (macOS 14+, Swift 6). The cask below installs the menu bar app, not this experiment.

```sh
brew install --cask aliaksandryasiukatsis/tap/purrcore
```

---

## Reliable AI Systems & Memory

| Project | What it solves |
| --- | --- |
| **[Memory Ledger](https://github.com/aliaksandryasiukatsis/memory-ledger)** | Append-only local SQLite temporal fact ledger for AI agents: provenance, `A → B → A` occurrence lineage, and exact conflict rollback vs retraction semantics. |
| **[MemPalace Retrieval](https://github.com/aliaksandryasiukatsis/mempalace-retrieval)** | Permission-first hybrid RAG retrieval in Python: scope filtering *before* ranking, Reciprocal Rank Fusion, stale-fact rejection, and abstention when evidence is thin. |
| **[Embedding Contract](https://github.com/aliaksandryasiukatsis/embedding-contract)** | Prevents silent vector-space corruption when switching embedding models in RAG & agent memory, with local Ollama Gemma and optional Gemini adapters. |
| **[Codex Blind Eval](https://github.com/aliaksandryasiukatsis/codex-blind-eval)** | Zero-dependency blind A/B evaluator for `AGENTS.md` / `CLAUDE.md` across Codex CLI, Claude Code, and custom LLM runners — with a [published 12-task benchmark](https://github.com/aliaksandryasiukatsis/codex-blind-eval/blob/main/benchmarks/owner-lens-ab/README.md) reporting real wins, `+21.9%` verbosity cost, and regressions. |

---

## Also Public (`Swift 6 · Zero Electron`)

| App | What it does |
| --- | --- |
| **[Cadence](https://github.com/aliaksandryasiukatsis/cadence-macos)** | Fast native Apple Music controller with instant lyrics, favorites, and zero idle wakeups. Playback stays in Music.app. (`brew install --cask aliaksandryasiukatsis/tap/cadence`) |

---

[All repositories](https://github.com/aliaksandryasiukatsis?tab=repositories) · [Homebrew Tap](https://github.com/aliaksandryasiukatsis/homebrew-tap)
