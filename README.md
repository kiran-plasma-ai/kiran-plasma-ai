<p align="center">
  <img src="assets/hero.svg" width="100%" alt="kiran-plasma-ai — 35B-class MoE inference on one RX 6800 XT with Rust and Vulkan on RustingStrata v1.8.8. Qwen4 Q3_K: 1,612 tok/s prefill and 110.3 tok/s decode. Inkling 2 Mini with Pi LoRA: 529 tok/s prefill and 52.5 tok/s decode.">
</p>

## Who I am

Local LLM inference on **consumer AMD hardware**. I run 35B-class MoE models on a
single 16 GB RX 6800 XT with Rust and Vulkan, and commit the raw CSVs, systemd
units, and flags behind every number.

No H100. No vibes-based benchmarking.

## Run it on your card

- **[INSTALL-WORKBOOK.md](https://github.com/kiran-plasma-ai/benchmarks/blob/qwen4-inkling-runbook/followup-20261221/INSTALL-WORKBOOK.md)** — verified step-by-step install on RustingStrata **v1.8.8** (Vulkan, RX 6800 XT): build and kernel-test gates, exact model URLs and byte sizes, systemd units, `omp` client config, and benchmark commands. Every command and unit block was executed on this rig before publication.
- **[Run-book: Qwen4 & Inkling on v1.8.8](https://github.com/kiran-plasma-ai/benchmarks/blob/qwen4-inkling-runbook/followup-20261221/RUNNING-QWEN4-AND-INKLING.md)** — per-model sampling profiles (do not mix Qwen4 and Inkling settings), service flags, and how to reproduce the A/B below without silent remote fallback.

## Numbers, not vibes

**Same-card head-to-head on RustingStrata v1.8.8 (`v32`, verified 2026-12-22)** — sequential runs, exact systemd unit flags, isolated prompt caches, verified local model resolution:

| Metric | Qwen4 Q3_K (card-aligned + MTP3) | Inkling 2 Mini UD-Q3_K_XL (+ Pi LoRA) |
|---|---:|---:|
| Prefill | **1,612 tok/s** | **529 tok/s** |
| Decode (16–20K prompt, 512 out) | **110.3 tok/s** | **52.5 tok/s** |
| Pelican SVG task, wall time | **75 s** (7,308 tokens) | **374 s** (15,722 tokens) |
| Pelican decode (mean / median) | **133.2 / 138.4 tok/s** | **54.8 / 49.8 tok/s** |
| Truncations / SVG validity | **0** · valid SVG | **0** · valid SVG |

Qwen4 sustained **74–90%** MTP draft acceptance at ~99% expert-cache hit; Inkling has no MTP head. Caveats (feet-to-crank anatomy, why token count differs) are documented in the [run log](https://github.com/kiran-plasma-ai/benchmarks/blob/qwen4-inkling-runbook/followup-20261221/RUNNING-QWEN4-AND-INKLING.md).

**Controlled peaks & earlier runs** (different quants and engine builds — conditions stated per row; Ora 2.6bpw rows are historical runs of a quant we no longer run):

| Setup | Measured | Trace |
|---|---|---|
| Historical — Qwen4 Ora 2.6bpw MTP4 · v1.8.4 v22 · q4 KV · 128K (retired quant, peak controlled bench) | **1,533.3 tok/s** prefill, **255.4 tok/s** decode at pp 4K (MTP 100%); **1,437.2 / 247.5** at pp 20K | [unit + CSV](https://github.com/kiran-plasma-ai/benchmarks/tree/qwen4-ora26-v22-mtp4) |
| Historical — same retired Ora quant, 8-turn jcode pelican agent task (observational) | **31,283 output tokens in 319.9 s** wall; 110.4 tok/s weighted decode | [trace](https://github.com/kiran-plasma-ai/benchmarks/tree/qwen4-ora26-v22-mtp4) |
| Qwen4-35B-A3B UD-IQ2_S · 128K/q4 · single slot | **1,414.8 / 97.5 tok/s** prefill/decode at 32K; 1,197.5 / 96.2 at 63K | [IQ2_S branch](https://github.com/kiran-plasma-ai/benchmarks/tree/qwen4-iq2s) |
| Two 64K slots, all experts resident | 104.5 tok/s single stream, **135.7 tok/s aggregate** | [benchmarks](https://github.com/kiran-plasma-ai/benchmarks) |
| llama.cpp Vulkan baseline · Qwen4 129,001-token prompt | **964 tok/s** prefill, 73.5 tok/s decode, 10.35 Wh GPU energy | [llama.cpp repo](https://github.com/kiran-plasma-ai/rx6800xt-llama-cpp-benchmarks) |
| Inkling 2 Mini UD-Q3_K_XL + Pi LoRA · v22 | **595.6 tok/s** prefill / **55.1 tok/s** decode at pp 4K (516.8 / 41.2 at 20K) | [branch](https://github.com/kiran-plasma-ai/benchmarks/tree/inkling2-v22) |

## Repositories

**Inference & measurements**

- **[benchmarks](https://github.com/kiran-plasma-ai/benchmarks)** — consolidated branch-per-run repository (`main` is the branch map): current Qwen4 Q3_K card-aligned and Inkling 2 Mini runs, plus earlier Qwen4 IQ2_S runs — each with dated CSVs and its exact systemd unit. Earlier experiments stay archived on their own branches.
- **[rx6800xt-llama-cpp-benchmarks](https://github.com/kiran-plasma-ai/rx6800xt-llama-cpp-benchmarks)** — llama.cpp Vulkan build matrix and measured rates on the same card.
- **[bonsai-vulkan-rdna2](https://github.com/kiran-plasma-ai/bonsai-vulkan-rdna2)** — ternary Bonsai 2.5 on RDNA2: the missing Hadamard kernel, build recipe, and benchmarks.
- **[RustingStrata](https://github.com/kiran-plasma-ai/RustingStrata)** — my fork of [RustingStudio/RustingStrata](https://github.com/RustingStudio/RustingStrata). `main` (`b5fd92b`) tracks upstream main (post-v1.8.8, `317800c0`) integrated with our Vulkan work — Muse GPU KV cache, decode attention, and batch projection fusion — while adopting upstream's QSA gather (#495) and cvec (#535) over our older local versions. Earlier integration branches live as [`archive/2026-12-21-*` tags](https://github.com/kiran-plasma-ai/RustingStrata/tags).
- **[llm-visuals](https://github.com/kiran-plasma-ai/llm-visuals)** — live truecolor terminal dashboard: tok/s, TTFT, GPU, context, MTP acceptance, and expert routing.

**Agent tooling**

- **[gg-core](https://github.com/kiran-plasma-ai/gg-core)** — one CLI to run a fleet of coding agents in tmux: start, steer, observe, resume.
- **[gg-channels](https://github.com/kiran-plasma-ai/gg-channels)** — Telegram + voice adapters to steer tmux-managed agents from your phone, with a secret-redacting bot.
- **[agent-tools](https://github.com/kiran-plasma-ai/agent-tools)** — run agents as a separate user under slice-capped systemd sessions with a fail-closed debug channel.
- **[agent-memory](https://github.com/kiran-plasma-ai/agent-memory)** — file-first memory CLI backed by recoll/Xapian and session-log search; no vector DB, LLM, or network at runtime.

**Utilities**

- **[fd-find-shim](https://github.com/kiran-plasma-ai/fd-find-shim)** — fd-accelerated `find` (~19x on large trees, verbatim fallback); Bash, one file, 88 differential tests.
- **[detox-rs](https://github.com/kiran-plasma-ai/detox-rs)** — journaled, undoable filename remediation and MIME extraction in one static musl binary.
- **[ocrpipe](https://github.com/kiran-plasma-ai/ocrpipe)** — local OCR for Hungarian documents with a digit-safe guard and crop review.
- **[recoll](https://github.com/kiran-plasma-ai/recoll)** — Recoll 1.46.2 fork: JSON query interface, markdown filter fixes, stemming defaults.

## The rig

| Component | Spec |
|---|---|
| GPU | AMD Radeon RX 6800 XT 16 GB (gfx1030, RDNA2, RADV/Mesa 26.3.2, Vulkan 1.4) |
| CPU / RAM | AMD Ryzen 5 5600X (6C/12T) · 31 GB RAM |
| Stack | RustingStrata (Rust/Vulkan, GLSL → SPIR-V), llama.cpp Vulkan, systemd user slices |

## What I am working on

- **Upstreaming the Vulkan and worker fixes** to [RustingStudio/RustingStrata](https://github.com/RustingStudio/RustingStrata): five open PRs — [#570](https://github.com/RustingStudio/RustingStrata/pull/570) (string-encoded number repair in XML tool arguments), [#571](https://github.com/RustingStudio/RustingStrata/pull/571) (opt-in RDNA2 gemmi single-buffering), [#572](https://github.com/RustingStudio/RustingStrata/pull/572) (Vulkan MoE skip flag), [#573](https://github.com/RustingStudio/RustingStrata/pull/573) (decode-kernel warmup), and [#603](https://github.com/RustingStudio/RustingStrata/pull/603) (worker polling backoff); [#574](https://github.com/RustingStudio/RustingStrata/pull/574) (Inkling2 live stats) is **merged upstream**.
- **Agent tooling that survives real sessions:** delegation, durable memory, phone control.

* * *

*Every number on this page comes from a run whose logs, unit file, or CSV are committed to the linked repository. MIT licensed ([LICENSE](https://github.com/kiran-plasma-ai/kiran-plasma-ai/blob/main/LICENSE)).*
