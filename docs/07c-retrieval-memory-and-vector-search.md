[Back: Mechanistic Interpretability](./07b-mechanistic-interpretability.md) | [Next: Inference Systems](./08-inference-systems.md)

# Retrieval, Memory, and Vector Search

Many people say "the model remembered it."

Often that is the wrong explanation.

Modern AI systems use several very different memory-like mechanisms, and confusing them leads to bad system design and bad intuition.

## Intuition

There are at least four different places information can appear to live:

- in the model parameters
- in the active context window
- in retrieved external documents
- in saved external memory systems

These are not interchangeable.

If the model answers a question about a company policy, the truth might be coming from:

- training-time memorization
- the current prompt
- a vector search result
- a database tool

Understanding retrieval and memory is how you stop treating all of that as "the AI just knew it."

## Mechanism

### Basic RAG pipeline

A standard retrieval-augmented generation system usually looks like:

```text
documents -> chunking -> embeddings -> vector index
query -> query embedding -> nearest-neighbor retrieval -> reranking -> injected context -> model answer
```

### Chunking

Large source documents are split into smaller pieces so retrieval can bring in only the relevant parts.

Chunk size is a major design choice:

- too small and context gets fragmented
- too large and retrieval gets noisy and expensive

### Embeddings and nearest neighbors

The query and the chunks are embedded into a shared vector space. Similar items land near one another, enabling fast semantic retrieval.

### Reranking

Nearest-neighbor search is often only the first pass. A reranker can reorder candidates using a stronger model or richer scoring logic before final context is built.

## Inside the Model

### Parameters are not a database

Model parameters can contain recoverable information, but not in the clean index-like way a database does. They are a compressed statistical structure.

### Context memory is temporary

Context-based "memory" disappears when the conversation or run no longer carries the relevant tokens.

### External memory is a system choice

If you want reliable, updateable memory, you usually need infrastructure:

- vector stores
- structured databases
- user profile memory
- knowledge graphs
- event logs

### Approximate nearest neighbor search

At scale, vector search often uses approximate methods rather than exact comparison to every vector. This is a systems tradeoff:

- slightly imperfect recall
- much faster retrieval

### Retrieval quality is more than embedding quality

RAG success depends on:

- chunking
- indexing
- metadata filters
- query rewriting
- reranking
- prompt integration
- citation discipline

Weakness at any one layer can make the whole system look unreliable.

## Failure and Correction

Retrieval systems fail in common ways:

### Wrong chunk, right topic

The system retrieves text that is semantically related but does not actually answer the question.

### Missing evidence

The relevant document is absent, badly chunked, or not surfaced.

### Retrieval overstuffing

Too many chunks are injected, drowning the answer in noise.

### Memory contamination

User-specific memory can become stale, wrong, or privacy-sensitive.

Corrections include:

- better chunking
- metadata filtering
- reranking
- query expansion and rewriting
- explicit citation checks
- freshness-aware retrieval
- memory expiration and review policies

## System Impact

Retrieval and memory change product behavior dramatically:

- they improve factual freshness without retraining
- they support personalization
- they reduce hallucination in knowledge-heavy tasks
- they create new privacy and latency constraints
- they can be cheaper than giant-context prompting if done well

For many real products, retrieval quality matters as much as base-model quality.

## Frontier Notes

Frontier questions include:

- What should live in parameters, context, retrieval, and external memory respectively?
- Can memory systems become durable without becoming noisy or invasive?
- How should long-term memory be updated, forgotten, or corrected?
- Can multimodal retrieval unify text, images, audio, and video in one robust memory layer?

Retrieval is one of the most important bridges between static pretrained intelligence and dynamic real-world usefulness.

[Back: Mechanistic Interpretability](./07b-mechanistic-interpretability.md) | [Next: Inference Systems](./08-inference-systems.md)
