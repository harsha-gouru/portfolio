# Résumé Bullets

Ready-to-paste bullets organized by theme. Pick the ones that match the role you're applying for.

---

## Multi-agent orchestration
- Built **Agent OS** (Rust, single binary): a multi-agent runtime that spawns one LLM-backed agent per project with **memory (SQLite + vector embeddings), tool use, budget enforcement, agent-to-agent IPC over Unix sockets, and cgroup isolation**. Implemented LLM router with Claude → Groq → Ollama fallback for cost-controlled production use.
- Built **TDDSDD** (Java, ⭐5 GitHub): a multi-agent system that rebuilds Spring Boot applications from specs + tests using **parallel headless Claude agents with context isolation**, orchestrated across skeleton-generation, layered-build, and compile-fix stages with automated error feedback.
- Designed agent-to-agent communication primitives (typed Unix-socket messages) so independent agents can coordinate without HTTP overhead, demonstrated by a crypto-monitoring agent triggering downstream analysis agents.

## Production LLM serving
- Built **Apple FM Server** (Swift): an OpenAI-compatible HTTP service wrapping Apple's on-device Foundation Model. Drop-in compatible with OpenAI SDK, **LangChain, LlamaIndex**, Continue.dev, and Cursor — mirroring the enterprise LLM-gateway pattern used at scale.
- Implemented **budget-aware LLM routing** that gracefully degrades from premium models to local fallbacks, enforcing hard daily caps without dropping requests.

## Inference performance & GPU systems
- Authored **GPU Inference Playground** (Python, ⭐5): benchmark suite covering KV-cache, **fp16/int8/int4 quantization, FlashAttention-2, speculative decoding, continuous batching, and multi-model comparison** on H100 and MI300X GPUs via Modal and RunPod.
- Implemented **first-of-kind speculative decoding using Apple Neural Engine as draft + GPU as verifier** — heterogeneous-compute LLM inference on Apple Silicon with a custom minGRU encoder.
- Reproduced KV-cache, FlashAttention-2, and continuous-batching speedups end-to-end with reproducible scripts and quantitative latency / throughput / memory results.

## On-device & runtime research
- Conducted hands-on research on the **Apple Neural Engine** including kernel-level execution, on-device training prototypes, and dynamic-weight pipelines — published findings as public notes (`apple-neural-engine-notes`, `ane-gmlp-research`).
- Implemented direct ANE kernel execution for Qwen3-0.6B (draft) coordinated with Qwen3.5-9B (verifier) on GPU.

## Fine-tuning & ML research
- Authored research paper *"Stop Tuning the Dynamics: LoRA Placement Determines Continual Learning Outcomes in Hybrid SSM-Attention Models"*. Empirical study on Qwen3.5 (DeltaNet+attention) and Jamba (Mamba+attention) showing **9× lower perplexity** and **5.6× parameter reduction** with attention-only LoRA placement vs all-linear baselines. Tested across 2 models × 2 hardware platforms × 3 seeds.
- Re-implemented Kimi's *Attention Residuals* in PyTorch — learned softmax attention over depth instead of uniform residual sums.

## LLM observability & evaluation
- Built **AI Traffic Audit** (Python, ⭐1): observability tooling that attaches to Chrome via the DevTools Protocol, captures AI-platform requests (ChatGPT, Claude, Gemini, Grok) into local SQLite, and classifies functional vs telemetry traffic with conversation/event/identifier extraction.
- Built **LLM Inspector** (Next.js + FastAPI + PyTorch): real-time visualizer for LLM internals — per-token probabilities, attention heatmaps over 8 layers, hidden-state activation stats, and end-to-end latency breakdown on a local Qwen3-0.6B running on Apple Silicon MPS.

## Privacy / inspectable systems
- Built **AI Privacy Monitor**: 18-command CLI that captures AI-platform telemetry locally and answers "what does this product know about me?" without depending on the vendor.
- Built **localdictate** (Swift menu-bar app): 100% on-device dictation using Apple Speech framework — zero network, zero API keys, fully offline.

## Header / summary line (drop-in)
> Software engineer with 3+ years building **local/private AI systems and agent tooling**: multi-agent orchestration runtimes (Rust, Java), production LLM serving (Swift/Python), inference optimization on H100/MI300X, and on-device ML on Apple Silicon. Author of original research on PEFT placement in hybrid SSM-attention models.

## Short bio (one-liner for top of résumé / LinkedIn)
> SWE building **agent runtimes, LLM gateways, and on-device ML infra** — open-source author of agent-os, apple-fm-server, gpu-inference-playground, and the *peft-hybrid* paper.
