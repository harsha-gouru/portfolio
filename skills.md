# Skills Inventory

Each claim is backed by a public project. If a skill isn't listed here, it's because I haven't shipped public proof of it yet — that doesn't mean I haven't done it at work.

## Languages
| Language | Evidence |
|---|---|
| Python | gpu-inference-playground · peft-hybrid-paper · ai-traffic-audit · attention-residuals · ai-privacy-monitor · ane-gpu-speculative · autoresearch-ANE |
| Rust | agent-os |
| Swift | apple-fm-server · localdictate |
| Java | TDDSDD |
| TypeScript / JavaScript | llm-inspector · playlist-tidy · x402-pay-per-joke |
| Objective-C | orion-ane |
| Go | (ollama internals exploration) |

## AI / LLM systems
| Skill | Evidence |
|---|---|
| Multi-agent orchestration | agent-os (IPC + cgroups), TDDSDD (parallel headless agents) |
| LLM gateway / OpenAI-compatible APIs | apple-fm-server |
| Tool use / function calling | agent-os |
| Agent memory (vector + structured) | agent-os (SQLite + embeddings) |
| LLM router / fallback chains | agent-os (Claude → Groq → Ollama) |
| Cost/budget enforcement | agent-os |
| Prompt engineering | TDDSDD (constitution.md), agent-os |
| Fine-tuning / LoRA / PEFT | peft-hybrid-paper |
| Continual learning | peft-hybrid-paper |
| RAG primitives (embeddings, vector store) | agent-os |
| LLM evaluation & observability | llm-inspector, ai-traffic-audit |

## Inference & systems
| Skill | Evidence |
|---|---|
| KV cache, FlashAttention-2, SDPA | gpu-inference-playground |
| Quantization (fp16 / int8 / int4) | gpu-inference-playground |
| Speculative decoding | gpu-inference-playground · ane-gpu-speculative · orion-ane |
| Continuous batching (vLLM-style) | gpu-inference-playground |
| Heterogeneous compute (ANE + GPU) | ane-gpu-speculative · orion-ane |
| Apple Neural Engine | orion-ane · ane-gmlp-research · autoresearch-ANE · apple-neural-engine-notes |
| H100 / MI300X cloud GPU | gpu-inference-playground (Modal + RunPod) |

## Infrastructure & data
| Skill | Evidence |
|---|---|
| HTTP service design / API design | apple-fm-server |
| SQLite / embedded data | agent-os · ai-traffic-audit · ai-privacy-monitor |
| Vector embeddings | agent-os · llm-inspector |
| Process isolation (cgroups) | agent-os |
| IPC (Unix sockets, typed messages) | agent-os |
| Cron / persistent scheduling | agent-os |
| Modal / RunPod (cloud GPU) | gpu-inference-playground |

## Frameworks & tools
| Tool | Evidence |
|---|---|
| PyTorch · Transformers | gpu-inference-playground · llm-inspector · attention-residuals |
| FastAPI · Next.js · React | llm-inspector |
| Spring Boot | TDDSDD |
| Chrome DevTools Protocol | ai-traffic-audit · ai-privacy-monitor |
| Telegram Bot API | agent-os |
| Apple Foundation Models · CoreML · MPS | apple-fm-server · localdictate · llm-inspector |

## Research & writing
| Output | Evidence |
|---|---|
| Original ML research paper (LaTeX) | peft-hybrid-paper |
| Paper replication / re-implementation | attention-residuals |
| Public research notes | apple-neural-engine-notes · ane-gmlp-research |

## Soft skills (project-evidenced)
| Skill | Evidence |
|---|---|
| End-to-end ownership | Every project — solo design through deployment |
| Reading & implementing papers | attention-residuals, peft-hybrid-paper, ane-gmlp-research |
| Educational / teaching artifacts | llm-inspector, gpu-inference-playground |
| Privacy-first / inspectable design | ai-privacy-monitor · ai-traffic-audit · localdictate · apple-fm-server |
