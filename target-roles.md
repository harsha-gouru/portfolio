# Target Roles

Types of roles I'm targeting at Senior level (transitioning from SWE-3), and how my work maps to each.

---

## 1. Senior Agentic / Forward-Deployed Engineer
Builds and deploys multi-agent systems for internal business teams. Embeds with stakeholders, iterates on-site, owns end-to-end lifecycle.

**Typical responsibilities I should highlight:**
- Orchestrating multiple agents simultaneously to solve complex business problems
- Deploying production-grade agentic systems with measurable uptime/latency targets
- Translating business requirements / SOPs / operational workflows into production code
- Operating internal LLM gateways with safety, cost, and data-residency controls
- Mentoring data scientists, PMs, and offshore engineers

**My matching evidence:**
| Responsibility | Project |
|---|---|
| Multi-agent orchestration | agent-os, TDDSDD |
| LLM gateway pattern | apple-fm-server |
| Production-grade isolation, retries, budgets | agent-os |
| Spec → production-code translation | TDDSDD |
| Inference perf for real-world latency targets | gpu-inference-playground |

---

## 2. Senior Software Engineer — AI Platform / GenAI
Builds the platform layer that other engineers use to ship AI features: gateways, eval harnesses, agent SDKs, RAG pipelines.

**My matching evidence:**
| Responsibility | Project |
|---|---|
| OpenAI-compatible gateway | apple-fm-server |
| Agent runtime + SDK | agent-os |
| Inference perf benchmarks | gpu-inference-playground |
| Eval / observability tooling | llm-inspector, ai-traffic-audit |
| Fine-tuning depth | peft-hybrid-paper |

---

## 3. Senior Data Scientist — GenAI / Conversational AI
Designs and ships LLM-driven products. Builds RAG, agent orchestration, eval harnesses; partners with product on metrics.

**My matching evidence:**
| Responsibility | Project |
|---|---|
| Tool / function calling, agent orchestration | agent-os, TDDSDD |
| LLM eval frameworks, error analysis | llm-inspector, ai-traffic-audit |
| Fine-tuning (LoRA / PEFT) | peft-hybrid-paper |
| RAG primitives | agent-os (vector embeddings) |
| Production LLM integration | apple-fm-server |

---

## 4. Senior ML / Inference Engineer
Owns model-serving infra: latency, throughput, cost. Quantization, batching, kernels.

**My matching evidence:**
| Responsibility | Project |
|---|---|
| Quantization (fp16/int8/int4) | gpu-inference-playground |
| FlashAttention-2 / KV-cache / SDPA | gpu-inference-playground |
| Speculative decoding | gpu-inference-playground, ane-gpu-speculative, orion-ane |
| Continuous batching | gpu-inference-playground |
| Heterogeneous compute | ane-gpu-speculative, orion-ane |

---

## 5. Senior Solutions / Partner Engineer
Customer-facing technical role. Works with external partners to integrate APIs, debug production issues, ship reference implementations.

**My matching evidence:**
| Responsibility | Project |
|---|---|
| Reference-implementation patterns (OpenAI-API, MCP-style) | apple-fm-server |
| Multi-agent automation for partner workflows | agent-os, TDDSDD |
| Diagnostic / inspection tooling | ai-traffic-audit, llm-inspector |
