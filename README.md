<div align="center">

![kiran-plasma-ai — local LLM inference on consumer AMD](assets/hero.svg)

[![Rust](https://img.shields.io/badge/Rust-B7410E?style=flat-square&logo=rust&logoColor=white)](https://github.com/kiran-plasma-ai)
[![Vulkan](https://img.shields.io/badge/Vulkan-AC162C?style=flat-square&logo=vulkan&logoColor=white)](https://github.com/kiran-plasma-ai)
[![AMD RDNA2](https://img.shields.io/badge/AMD_RDNA2-ED1C24?style=flat-square&logo=amd&logoColor=white)](https://github.com/kiran-plasma-ai)
[![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)](https://github.com/kiran-plasma-ai)
[![MIT](https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square)](https://github.com/kiran-plasma-ai)

</div>

## Who I am

Local LLM inference on **consumer AMD hardware**. I run 35B-class MoE models on a
single 16 GB RX 6800 XT with Rust and Vulkan, keep the raw CSVs and traces behind
every number, and build the agent tooling around the server.

No H100. No vibes-based benchmarking. If it is not in a repo with the raw data,
I did not ship it.

* * *

## Featured work

### 1. Inference & measurements

| Repository | What it does |
|---|---|
| [**rx6800xt-qwen4-rustingstrata-vulkan-benchmarks**](https://github.com/kiran-plasma-ai/rx6800xt-qwen4-rustingstrata-vulkan-benchmarks) | Qwen4-35B-A3B UD-IQ2_S on RustingStrata/Vulkan: install path, exact systemd unit, flag table, log format, dated rates with a **2,212-row per-request CSV**, and an omp-vs-jcode harness comparison (22 scoped cells, kimi phase not run). |
| [**rx6800xt-qwen4-vulkan-benchmarks**](https://github.com/kiran-plasma-ai/rx6800xt-qwen4-vulkan-benchmarks) | llama.cpp Vulkan on the same card: **129K-token prompt at 964 tok/s** prefill, PLE table on CPU, 98.4 tok/s decode, SWE-bench Pro pilot. |
| [**rx6800xt-llama-cpp-benchmarks**](https://github.com/kiran-plasma-ai/rx6800xt-llama-cpp-benchmarks) | llama.cpp Vulkan for Inkling 2 Mini (26.4B MoE): build matrix, systemd units, setup notes and measured rates at depth. |
| [**bonsai-vulkan-rdna2**](https://github.com/kiran-plasma-ai/bonsai-vulkan-rdna2) | Ternary Bonsai 2.5 on RDNA2: the missing Hadamard kernel, a Vulkan build recipe, and benchmarks. |
| [**RustingStrata**](https://github.com/kiran-plasma-ai/RustingStrata) | Pure-Rust GGUF inference engine (upstream [RustingStudio](https://github.com/RustingStudio/RustingStrata)); our fork carries the gfx1030 Vulkan work in [PR #300](https://github.com/RustingStudio/RustingStrata/pull/300). |
| [**llm-visuals**](https://github.com/kiran-plasma-ai/llm-visuals) | Live truecolor terminal dashboard for a local LLM: tok/s, TTFT, GPU, context, MTP acceptance, layer and real expert routing. |

### 2. Agent tooling

| Repository | What it does |
|---|---|
| [**gg-core**](https://github.com/kiran-plasma-ai/gg-core) | One CLI to run a fleet of AI coding agents in tmux: start, steer, observe, resume sessions. libtmux-backed, state detection, clean extraction. |
| [**gg-channels**](https://github.com/kiran-plasma-ai/gg-channels) | Telegram + voice adapters for those sessions: steer tmux-managed agents from your phone, with a secret-redacting bot and a hardened WebSocket voice server. |
| [**agent-tools**](https://github.com/kiran-plasma-ai/agent-tools) | Run AI coding agents as a separate user: slice-capped systemd sessions, machinectl switching shell, fail-closed debug channel. |
| [**agent-memory**](https://github.com/kiran-plasma-ai/agent-memory) | File-first memory CLI for coding agents: ranks project files with recoll/Xapian and searches raw session logs. No vector DB, no LLM, no network at runtime. |

### 3. Utilities

| Repository | What it does |
|---|---|
| [**fd-find-shim**](https://github.com/kiran-plasma-ai/fd-find-shim) | fd-accelerated `find`: ~19x faster on large trees, all-or-nothing translation with verbatim fallback. Bash, one file, 88 differential tests. |
| [**detox-rs**](https://github.com/kiran-plasma-ai/detox-rs) | Filename remediation and MIME attachment extraction: journaled, undoable, traversal-proof, one static musl binary. |
| [**ocrpipe**](https://github.com/kiran-plasma-ai/ocrpipe) | Local OCR for Hungarian documents with a digit-safe guard layer and a crop-review workflow. |
| [**recoll**](https://github.com/kiran-plasma-ai/recoll) | Recoll 1.46.2 fork: JSON query interface, markdown filter fixes, stemming defaults. |

* * *

## The rig

| | |
|---|---|
| **GPU** | AMD Radeon RX 6800 XT 16 GB — gfx1030, RDNA2, RADV/Mesa 26.3.1, Vulkan 1.4 |
| **CPU** | AMD Ryzen 5 5600X (6C/12T) |
| **RAM** | 31 GB |
| **Stack** | RustingStrata (Rust/Vulkan), llama.cpp Vulkan, custom GLSL → SPIR-V, systemd slices |
| **Model** | Qwen4-35B-A3B UD-IQ2_S, 128K context, q4 KV, MTP drafts |

* * *

## Numbers, not vibes

| Setup | Measured |
|---|---|
| Qwen4-35B-A3B UD-IQ2_S, 128K/q4, single slot | **1,414.8 tok/s** prefill and **97.5 tok/s** decode at 32K; 1,197.5 / 96.2 at 63K |
| Two 64K slots, all experts resident | 104.5 tok/s single stream, **135.7 tok/s aggregate** |
| llama.cpp Vulkan, 129K-token prompt | **964 tok/s** prefill, 98.4 tok/s decode |
| RustingStrata engine, PLE fix | 32K prefill 1,240 → **1,297 tok/s**; 67K 926 → **1,138 tok/s** |

Each row lives in a repo above with the raw per-request CSV, the exact unit and the
launch flags. Corrections are published as commits, not edits in place.

* * *

## What I am working on

- Vulkan/gfx1030 engine work upstreamed to RustingStrata: adaptive MTP, live
  request telemetry, phase temperatures, PLE prefill fix.
- Keeping the benchmark repos reproducible: every number backed by a dated CSV
  and the systemd unit that produced it.
- Agent tooling that survives real sessions: delegation, memory, phone control.

* * *

*Every number on this page comes from a run whose logs or CSV are committed to
the linked repository. If it is not in a repo, I did not ship it.*
