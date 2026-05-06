# Projects

Curated list of my open-source work, grouped by theme. Each entry: what it does, the technical surface, and what it demonstrates.

---

## Theme 1 — Multi-agent orchestration & agent runtimes

### [agent-os](https://github.com/harsha-gouru/agent-os) — Rust
**Personal AI agent orchestrator.** A single Rust binary (`agentd`, ~5MB) that turns each project directory into an autonomous LLM-backed agent.

- **Per-project agents** with cgroup-isolated CPU/RAM/GPU limits
- **Real memory**: SQLite + vector embeddings, live mid-session
- **Persistent cron scheduler** with context-aware retries and delivery guarantees
- **Agent-to-agent IPC** over Unix sockets (typed messages, not HTTP)
- **LLM router** with Claude → Groq → Ollama fallback chain
- **Budget enforcement** — graceful degradation to cheaper models, hard daily caps
- **Telegram channel bridge** for human-in-loop notifications
- **CLI** (`agsh`): `agent ls / ask / spawn / logs / budget / pipe`

Demonstrates: multi-agent orchestration · production-grade isolation · LLM gateway pattern · budget/cost control · agent memory.

### [TDDSDD](https://github.com/harsha-gouru/TDDSDD) — Java · ⭐5
**Multi-agent TDD/SDD scaffold.** Rebuilds Spring Boot apps from `spec.md` + tests using **multiple headless Claude agents with context isolation**.

Three orchestrated stages, each a parallel agent:
1. **Skeleton generator** — parses tests → generates compilable stubs
2. **Layered builder** — fills implementations layer-by-layer (Service → Controller) with parallel agents
3. **Compilation fixer** — compile → feed errors → fix → repeat until tests pass

Includes a `constitution.md` defining hard rules every agent must follow.

Demonstrates: multi-agent orchestration · context isolation · spec-to-production-code translation · feedback-loop agent design.

---

## Theme 2 — Production LLM serving & gateways

### [apple-fm-server](https://github.com/harsha-gouru/apple-fm-server) — Swift · ⭐1
**OpenAI-compatible HTTP server for Apple's on-device Foundation Model.** Drop-in compatible with OpenAI SDK, LangChain, LlamaIndex, Continue.dev, Cursor.

```bash
curl http://localhost:11535/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"apple-fm-on-device","messages":[{"role":"user","content":"Hello!"}]}'
```

Demonstrates: enterprise LLM-gateway pattern · OpenAI-API contract design · on-device serving · zero-cloud-dependency architecture.

### [localdictate](https://github.com/harsha-gouru/localdictate) — Swift
**100% on-device dictation** for macOS. Hold Right Option, speak, release — transcript pastes at cursor. Built on Apple Speech framework. No network, no API keys.

Demonstrates: zero-dependency Swift apps · accessibility-tier UX · privacy-first design.

---

## Theme 3 — Inference systems & GPU performance

### [gpu-inference-playground](https://github.com/harsha-gouru/gpu-inference-playground) — Python · ⭐5
**Benchmark suite for LLM inference techniques** on H100 / MI300X via Modal & RunPod.

| Script | What it tests |
|---|---|
| `01_kv_cache.py` | KV cache on/off, speedup across sequence lengths |
| `02_quantization.py` | fp16 vs int8 vs int4 — speed/memory/quality |
| `03_batched_inference.py` | Throughput scaling batch 1→16 |
| `04_flash_attention.py` | FlashAttention-2 vs SDPA vs eager |
| `05_speculative_decoding.py` | Draft+verify with model pairs |
| `06_continuous_batching.py` | vLLM continuous vs sequential |
| `07_model_comparison.py` | Same prompts across models |

Demonstrates: production inference perf engineering · quantization · multi-cloud GPU (NVIDIA + AMD).

### [ane-gpu-speculative](https://github.com/harsha-gouru/ane-gpu-speculative) — Python
**First speculative decoding using Apple Neural Engine as draft + GPU as verifier.** Heterogeneous-compute LLM inference on Apple Silicon with custom minGRU encoder.

Demonstrates: heterogeneous compute · novel inference architectures · Apple Silicon runtime research.

---

## Theme 4 — On-device & Apple Neural Engine research

### [orion-ane](https://github.com/harsha-gouru/orion-ane) — Objective-C
Direct ANE kernel execution for speculative decoding on Apple Silicon — Qwen3-0.6B on Neural Engine + Qwen3.5-9B GPU verify.

### [ane-gmlp-research](https://github.com/harsha-gouru/ane-gmlp-research)
Research notes on **training a custom gated MLP directly on the ANE.** Architecture decisions, results, and observations from an on-device training prototype.

### [autoresearch-ANE](https://github.com/harsha-gouru/autoresearch-ANE) — Python
LLM training on Apple's Neural Engine — native Obj-C, private APIs, zero GPU. Dynamic weight pipeline for training without kernel recompilation.

### [apple-neural-engine-notes](https://github.com/harsha-gouru/apple-neural-engine-notes)
Hands-on findings from model execution, training, and hybrid runtimes on the ANE. Public-facing observations only — no private API names, no binaries.

Demonstrates: deep Apple Silicon runtime expertise · on-device training research · low-level kernel work.

---

## Theme 5 — Fine-tuning & continual learning research

### [peft-hybrid-paper](https://github.com/harsha-gouru/peft-hybrid-paper) — Python
**Original research paper:** *"Stop Tuning the Dynamics: LoRA Placement Determines Continual Learning Outcomes in Hybrid SSM-Attention Models."*

Empirical study on Qwen3.5 (DeltaNet + attention) and Jamba (Mamba + attention):

| Strategy | Result |
|---|---|
| Attention-only LoRA | **9× lower perplexity**, 5.6× fewer trainable params |
| SSM-only LoRA | Catastrophic failure |
| Both / All-linear | Baseline (worse) |

Tested across 2 models × 2 hardware platforms × 3 seeds. Key insight: SSM and attention layers play fundamentally different roles in hybrid models — adapt attention for plasticity, leave SSM alone for stability.

Demonstrates: original ML research · LoRA / PEFT depth · empirical methodology.

### [attention-residuals](https://github.com/harsha-gouru/attention-residuals) — Python
PyTorch reimplementation of Kimi's Attention Residuals (AttnRes) — learned softmax attention over depth instead of uniform residual sums.

Demonstrates: paper replication · transformer-architecture depth.

---

## Theme 6 — LLM observability & evaluation

### [ai-traffic-audit](https://github.com/harsha-gouru/ai-traffic-audit) — Python · ⭐1
**Local tool for auditing browser-based AI traffic.** Attaches to Chrome via Chrome DevTools Protocol; records ChatGPT / Claude / Gemini / Grok requests into local SQLite. Classifies functional vs telemetry, extracts analytics events, IDs, message content, protocol hints, performance signals.

Demonstrates: production-grade observability · CDP tooling · privacy/telemetry analysis.

### [ai-privacy-monitor](https://github.com/harsha-gouru/ai-privacy-monitor) — Python
Tracks what AI platforms track about *you*. Captures ChatGPT / Claude / Gemini / Grok telemetry to local SQLite. 18-command privacy analysis CLI.

### [llm-inspector](https://github.com/harsha-gouru/llm-inspector) — TypeScript
**Real-time LLM internals tracer.** Next.js + FastAPI + PyTorch on Qwen3-0.6B running on Apple Silicon MPS.

Surfaces: per-token probabilities, attention heatmaps (8 key layers), hidden-state activation stats, full next-token distribution, latency breakdown.

Demonstrates: ML observability tooling · model-internals understanding · educational/eval primitives.

---

## Theme 7 — Misc / applied AI

### [playlist-tidy](https://github.com/harsha-gouru/playlist-tidy) — TypeScript
Local-first Apple Music playlist organizer. AI-powered naming, grouping, recommendations. Drag-and-drop + IndexedDB persistence.

### [x402-pay-per-joke](https://github.com/harsha-gouru/x402-pay-per-joke) — JavaScript
Micropayment-powered joke API using the **x402 protocol on Base**. Pay 0.001 USDC per joke via auto-handled HTTP 402 responses.

Demonstrates: payment-gated APIs · L2 / Base familiarity · novel-protocol exploration.

---

## Project sourcebook

Pinned suggestions if you can only show six on a profile:

1. **agent-os** — multi-agent orchestrator with budget, memory, IPC, fallback router
2. **TDDSDD** — multi-agent code generation from specs
3. **apple-fm-server** — OpenAI-compatible LLM gateway
4. **gpu-inference-playground** — production inference perf benchmarks
5. **peft-hybrid-paper** — original research, measurable results
6. **ai-traffic-audit** — observability tooling
