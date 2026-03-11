# How AI Thinks

An ambitious, deeply structured repository about how modern AI systems actually work.

This is not a prompt list, not a hype document, and not a shallow "AI for beginners" note dump. It is a knowledge-first reference for understanding how AI turns text, images, audio, and video into internal representations, how it predicts, how it fails, how it gets corrected, how tokens and context shape behavior, and why model usage costs what it costs.

The goal is simple: take a curious beginner to an advanced, research-aware mental model of modern AI systems.

## What This Repository Tries To Explain

- What AI is actually doing when it appears to "understand"
- How models recognize words, objects, voices, scenes, and patterns
- How text, images, audio, and video are converted into machine-usable representations
- How transformers, attention, embeddings, and multimodal alignment work
- Why models hallucinate, drift, refuse, or confidently fail
- How wrong words, wrong tokens, misheard speech, and OCR mistakes get corrected
- How correction happens through data, objectives, fine-tuning, RLHF, DPO, tool use, and guardrails
- How transformers work mathematically under the hood
- How retrieval, memory, vector search, evals, agents, and hardware shape real AI systems
- How diffusion and generative media systems create images and video
- What tokens, context windows, KV cache, batching, quantization, and prompt caching really mean
- How pricing emerges from token accounting, latency, hardware, and model architecture
- Where the current frontier is, and where current systems still fall short of real human cognition

## Reading Path

Read the repository in order if you want the cleanest path from noob to very advanced:

1. [Reading Map](./docs/00-reading-map.md)
2. [Foundations](./docs/01-foundations.md)
3. [Representations and Embeddings](./docs/02-representations-and-embeddings.md)
4. [Language Models](./docs/03-language-models.md)
5. [Tokenization and Context Deep Dive](./docs/03a-tokenization-and-context-deep-dive.md)
6. [Transformer Math Deep Dive](./docs/03b-transformer-math-deep-dive.md)
7. [Vision](./docs/04-vision.md)
8. [Audio and Speech](./docs/05-audio-and-speech.md)
9. [Video and Multimodal Models](./docs/06-video-and-multimodal.md)
10. [Diffusion and Media Generation](./docs/06a-diffusion-and-media-generation.md)
11. [Training, Correction, and Alignment](./docs/07-training-correction-alignment.md)
12. [Error Correction and Self-Correction](./docs/07a-error-correction-and-self-correction.md)
13. [Mechanistic Interpretability](./docs/07b-mechanistic-interpretability.md)
14. [Retrieval, Memory, and Vector Search](./docs/07c-retrieval-memory-and-vector-search.md)
15. [Inference Systems](./docs/08-inference-systems.md)
16. [Evals, Benchmarks, and Red Teaming](./docs/08a-evals-benchmarks-and-red-teaming.md)
17. [Agents, Planning, and Tool Use](./docs/08b-agents-planning-and-tool-use.md)
18. [Hardware, Compute, and Scaling](./docs/08c-hardware-compute-and-scaling.md)
19. [Economics, Tokens, Context, and Pricing](./docs/09-economics-and-pricing.md)
20. [Model Lifecycle](./docs/09a-model-lifecycle.md)
21. [Model Families Compared](./docs/09b-model-families-compared.md)
22. [Myths vs Reality](./docs/09c-myths-vs-reality.md)
23. [Frontier Notes](./docs/10-frontier-notes.md)
24. [Glossary](./docs/glossary.md)
25. [Pricing Snapshot: 2026-03-11](./appendix/pricing-2026-03-11.md)

## Roadmap

```mermaid
flowchart TD
    A["Beginner Curiosity"] --> B["What AI Learns"]
    B --> C["Representations and Embeddings"]
    C --> D["Language Models"]
    D --> E["Tokenization and Context"]
    E --> F["Transformer Math"]
    F --> G["Vision"]
    F --> H["Audio and Speech"]
    G --> I["Video and Multimodal Alignment"]
    H --> I
    I --> J["Diffusion and Media Generation"]
    J --> K["Training and Correction"]
    K --> L["Interpretability and Retrieval"]
    L --> M["Inference, Evals, Agents, Hardware"]
    M --> N["Economics and Model Lifecycle"]
    N --> O["Myths, Comparisons, and Frontier Questions"]
```

## Core Chapter Contract

Every core chapter follows the same structure:

- `Intuition`: beginner mental model
- `Mechanism`: what the system is doing operationally
- `Inside the Model`: advanced internal detail, math, and systems behavior
- `Failure and Correction`: where the system breaks and how people reduce the damage
- `System Impact`: what the concept changes in product behavior, cost, latency, or capability
- `Frontier Notes`: open problems, active research, and unresolved tension

This repetition is intentional. It makes the repository predictable, scannable, and useful at multiple depths.

## Repository Map

- `README.md`: entrypoint and reading order
- `docs/`: evergreen conceptual explanations
- `appendix/`: dated snapshots for fast-changing facts such as provider pricing

## What "Thinking" Means Here

This repository uses the phrase "how AI thinks" as a convenient human label, not as a claim that current models think exactly like humans.

Modern models:

- do not have human consciousness
- do not have direct sensory life
- do not understand the world in the same causal, embodied way humans do
- do perform extremely powerful pattern compression, representation building, probabilistic prediction, and control over generated outputs

The interesting question is not "is it alive?"

The interesting question is: what computations produce the behavior that looks like intelligence?

## Pricing Note

Concepts about tokens, context, caching, and cost are explained in the main docs. Exact provider numbers live in dated appendices because they change. The current snapshot in this repository is:

- [Pricing Snapshot: 2026-03-11](./appendix/pricing-2026-03-11.md)

## Start Here

If you are new, begin with [Reading Map](./docs/00-reading-map.md).

If you want the single most important concept in the whole repository, it is this:

**AI does not receive "meaning" directly. It converts the world into representations, learns statistical structure over those representations, and uses that structure to predict and generate behavior.**
