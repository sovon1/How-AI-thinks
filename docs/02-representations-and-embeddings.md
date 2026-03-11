[← Foundations](./01-foundations.md) | [Next: Language Models →](./03-language-models.md)

# Representations and Embeddings

If you understand this file, you understand one of the deepest truths in AI:

**the model never receives "meaning" directly. It receives representations.**

## Intuition

A machine cannot work directly with a word like `river`, a cat photo, or a spoken sentence in raw human form.

It needs numbers.

But not just any numbers. It needs numbers arranged so that useful relationships become computationally visible.

That is the job of representations.

An embedding is a dense vector that places an item into a learned geometric space. In a good space:

- similar things land near each other
- different things land farther apart
- useful directions encode useful distinctions

The model does not "see a word" first and then convert it. The conversion is the start of its experience.

## Mechanism

### Text

For text models, the usual path is:

```text
characters -> tokenizer -> token IDs -> embedding vectors -> model layers
```

The tokenizer breaks text into units that can be words, subwords, punctuation, or byte-level pieces. Each token ID maps to a learned vector.

### Images

For images, the path is often:

```text
pixels -> patches or latent codes -> visual embeddings -> model layers
```

The model does not begin with "dog," "car," or "face." It begins with numerical structure derived from pixels.

### Audio

For audio, the path may be:

```text
waveform -> frames/spectrogram/features/audio tokens -> embeddings -> model layers
```

### Video

For video, the system must represent both visual content and time:

```text
frames + temporal order -> spatiotemporal tokens -> multimodal layers
```

## Inside the Model

### Geometry as knowledge interface

Embeddings turn symbolic-looking inputs into geometry.

That means the model can use:

- distance
- angle
- clustering
- projection
- attention scores

as ways of computing over meaning-like structure.

Cosine similarity, dot products, and learned projections are not side details. They are how the system operationalizes relatedness.

Two common similarity views are:

```text
dot(u, v) = sum(u_i * v_i)
```

and

```text
cosine_similarity(u, v) = dot(u, v) / (||u|| * ||v||)
```

Cosine similarity asks whether two vectors point in similar directions even if their magnitudes differ.

### Position matters

Embeddings alone are not enough. Sequence models also need position information. Otherwise:

`dog bites man`

and

`man bites dog`

would look identical as bags of tokens.

So modern models combine content representation with position or order representation.

### Shared latent spaces

In multimodal AI, an especially powerful idea is the shared latent space.

A text description of a cat, an image of a cat, and maybe the sound of a cat can be mapped into representations that partially align. Once alignment is learned, the model can:

- caption images
- retrieve images from text
- answer questions about video
- ground language in non-text inputs

You can think of that alignment pressure as trying to make semantically related items land closer together than unrelated items:

```text
similar_pair_distance < dissimilar_pair_distance
```

That simple inequality is part of the intuition behind contrastive learning.

A more explicit contrastive training style often looks like:

```text
InfoNCE = -log( exp(sim(q, k_plus) / tau) / sum_j exp(sim(q, k_j) / tau) )
```

Where:

- `q` is a query representation
- `k_plus` is the matching positive item
- `k_j` are candidate items including negatives
- `sim` is a similarity function such as cosine similarity
- `tau` is a temperature parameter

This objective rewards the model for pulling true matches closer than competing distractors.

### Superposition and entanglement

In advanced analysis, internal features are not always clean, one-concept-per-neuron units. Multiple concepts can be represented in overlapping ways. This is one reason interpretability is hard: internal structure is often distributed and entangled.

### Representations are learned, not handcrafted

Older AI often relied on manually designed features. Modern deep learning mostly learns its own useful representations from data and objective signals. This is a major reason it scaled so well.

### A geometry sketch

```mermaid
flowchart LR
    A["Token: river"] --> D["Embedding space"]
    B["Image: river scene"] --> D
    C["Audio: river sound"] --> D
    D --> E["Nearby vectors: water, stream, lake"]
```

## Failure and Correction

Representations can fail in subtle ways:

### Polysemy

One token or phrase can carry multiple meanings. The model must use context to place it correctly.

### Domain mismatch

An embedding space trained on generic internet data may behave badly on medical, legal, dialectal, or domain-specific content.

### Retrieval errors

If embeddings are used for semantic search, near-neighbor retrieval can still surface wrong or weakly related results.

### Shortcut features

Visual or acoustic encoders can overvalue easy shortcuts instead of robust semantics.

Correction includes:

- better training data
- contrastive learning
- multimodal alignment
- domain-specific fine-tuning
- representation probing
- retrieval evaluation
- interpretability tooling

## System Impact

Representations power many practical systems:

- semantic search
- vector databases
- recommendation systems
- image-text retrieval
- memory systems
- retrieval-augmented generation
- clustering and anomaly detection

If embeddings are good, everything built on top feels smarter.

If embeddings are weak, downstream systems look unstable, irrelevant, or "confused."

## Frontier Notes

The frontier questions here are profound:

- What concepts are really encoded in high-dimensional spaces?
- Can we isolate reusable "features" that correspond to interpretable ideas?
- How much of reasoning is really geometry plus attention?
- Can one shared space robustly unify text, vision, audio, and action?

Modern interpretability research often begins here, because to explain model behavior you first need to understand what its internal states are representing at all.

[← Foundations](./01-foundations.md) | [Next: Language Models →](./03-language-models.md)
