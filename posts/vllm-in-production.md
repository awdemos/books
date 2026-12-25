![vLLM in Production book cover](https://awdemos.github.io/books/assets/vllm-in-production-cover.jpg)

*25 chapters covering KV cache, V1 scheduler, quantization, parallelism, and disaggregated serving*

Getting vLLM to answer a prompt on your laptop or a single rented GPU takes minutes. Keeping it fast, affordable, and stable while real users hit it with uneven prompt lengths, long conversations, bursty traffic, and strict latency targets is a completely different job.

That gap between 'the OpenAI-compatible endpoint returned 200 OK' and 'we run this service in production without waking people up' is where most inference deployments struggle. Throughput collapses under KV cache pressure, prefill spikes wreck time-to-first-token for everyone else, and a quantization flag that looked great in a benchmark quietly hurts output quality.

**vLLM in Production** by Andrew White is written for that second phase. Across 25 chapters it connects vLLM's internal architecture, especially the V1 scheduler and KV cache subsystem, to the deployment, scaling, observability, and incident-response decisions you make on a live cluster.

> In inference serving, every performance number depends on workload shape. A configuration that wins on short isolated prompts can lose badly on long conversations with shared prefixes, which is why reproducible capacity planning matters more than benchmark folklore.

## What is inside: highlights from the book

- How vLLM actually works inside: connect the architecture overview and request lifecycle to the V1 scheduler so you understand why requests queue, batch, and preempt the way they do (Chapters 1, 2, and 7).
- KV cache, PagedAttention, and prefix caching: the memory math that governs maximum concurrency and context length, plus Automatic Prefix Caching for repeated system prompts and multi-turn workloads (Chapter 8).
- Quantization, attention backends, and kernels: evaluate quantization trade-offs honestly and pick attention backends and compilation paths based on your hardware and workload (Chapters 9 and 10).
- Multi-GPU and multi-node parallelism: tensor and pipeline parallelism, cluster deployment with Ray, and verifying cluster resources before you launch a serving fleet (Chapters 11 and 12).
- Advanced serving architectures: prefill-decode disaggregation with KV connectors and speculative decoding, with explicit notes separating reference-checked behavior from hardware-specific benchmarks (Chapters 13 and 14).
- API integration and structured outputs: wire vLLM into applications cleanly and use structured generation and constrained decoding when downstream code needs guaranteed schemas (Chapters 15 and 16).
- Production topology and routing: deployment patterns, the vLLM production stack, and routing strategies that keep tail latency predictable under load (Chapters 17 and 18).
- Capacity planning, observability, and hardening: size GPUs to real traffic rather than guesses, instrument operations with meaningful metrics, secure endpoints, and manage lifecycle changes safely (Chapters 20 through 23).
- Troubleshooting playbook and ready-to-use templates: work through failure analysis with a structured approach, backed by production-readiness checklists, an experiment template, and an incident template in the appendices (Chapter 24, Appendices A to D).

## Who this book is for

Platform engineers, ML infrastructure teams, SREs, and technical leads who are moving LLM inference from a prototype endpoint to a production service and need clear mental models for scheduling, KV cache capacity, parallelism, and operational safety.

## Get the book

- **Buy on Leanpub (purchase page):** https://leanpub.com/vllm-in-production
- **Price:** $19 minimum ($29 suggested). You choose what you pay above the minimum.
- **Formats:** DRM-free PDF and EPUB, plus a free sample you can download right now on the book page.

**[Get vLLM in Production on Leanpub ->](https://leanpub.com/vllm-in-production)**

---

About the author: **Andrew White** (NVIDIA Certified Professional) writes practical systems and AI engineering books. Find all published titles and free samples linked from [the Andrew White Books index](https://awdemos.github.io/books/).

Legal disclaimer: The NVIDIA name is a trademark of NVIDIA Corporation. This independent book is not affiliated with, endorsed by, or sponsored by NVIDIA Corporation or the vLLM project, and its content was created for educational purposes. The following content was created for educational purposes.