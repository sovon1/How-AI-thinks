[← Representations and Embeddings](./02-representations-and-embeddings.md) | [Next: Tokenization and Context Deep Dive →](./03a-tokenization-and-context-deep-dive.md)

# Language Models

Language models are the most visible face of modern AI, but their public surface hides a specific and surprisingly disciplined machine underneath.

They do not ingest "sentences" the way humans do. They ingest token sequences, transform them through layers, and produce distributions over what should come next.

## Intuition

A language model is a prediction engine over sequences.

Its most famous training task is simple to state:

> Given the tokens so far, predict the next token.

That sounds too small to create chat, coding, summarization, translation, or reasoning-like behavior. Yet when the scale becomes large enough, that simple pressure forces the model to learn:

- syntax
- semantics
- style
- long-range dependencies
- latent world knowledge
- common reasoning patterns
- code structure
- dialogue conventions

The model is not taught "what a joke is" in one hand-coded rule. It learns that some patterns of tokens continue other patterns in useful ways.

## Mechanism

### Step 1: Tokenization

Text is broken into tokens, which are often subword pieces rather than full words.

Examples:

- `unbelievable` might split into pieces
- punctuation can be its own token
- spaces can matter
- rare words may split more than common words

This matters because models do not bill, cache, or attend by "word." They do so by token.

### Step 2: Embedding and position

Each token becomes a vector. Positional information is added so the model knows order.

### Step 3: Transformer layers

The token vectors pass through many layers. In each layer, attention lets each position selectively use information from other positions.

### Step 4: Next-token distribution

At the output, the model produces probabilities over the vocabulary for the next token.

Those probabilities are usually computed from logits:

```text
p_i = exp(z_i) / sum_j exp(z_j)
```

where `z_i` is the logit for token `i`. This is the softmax function.

Generation then repeats:

```text
context -> next token -> append -> recompute/update -> next token
```

### A minimal attention sketch

```text
for each token position i:
  compare token i to all relevant prior tokens
  compute weights for which prior positions matter
  mix information from those positions
  update the representation at position i
```

### A tiny softmax example

Suppose the next-token logits are:

```text
[2.0, 1.0, 0.0]
```

After softmax, the probabilities become approximately:

```text
[0.67, 0.24, 0.09]
```

So the model does not store one single next answer. It stores a distribution over plausible next answers.

## Inside the Model

### Attention is selective information flow

Attention is often described as "the model looks at important words." That is a beginner-friendly picture, but the deeper truth is:

attention is a differentiable routing mechanism over contextual information.

It helps the model decide which prior information is most useful for forming the next internal state.

```mermaid
flowchart LR
    A["Raw text"] --> B["Tokenizer"]
    B --> C["Token IDs"]
    C --> D["Embeddings + Position"]
    D --> E["Transformer Layers"]
    E --> F["Next-token logits"]
    F --> G["Sampling / decoding"]
    G --> H["Generated text"]
```

### Why next-token prediction becomes so powerful

To predict text well, the model must internalize many hidden structures:

- grammar to maintain local correctness
- discourse to stay coherent over paragraphs
- world regularities to continue factual-looking content
- reasoning traces to continue analytical patterns
- code conventions to continue valid programs

This does not guarantee true human-style understanding, but it creates a lot of competence.

### Context is temporary working memory

The context window is where the model "sees" the current conversation or prompt. It is not permanent memory in the human sense.

What is inside context can strongly influence the next output. What falls outside context may be unavailable unless:

- it was encoded into long-term parameters during training
- it is reintroduced via retrieval
- it is stored in an external memory system

### Why models sometimes seem to reason

Some model behavior looks like reasoning because the model has learned patterns of decomposition:

- restating the problem
- generating intermediate steps
- comparing alternatives
- checking constraints
- revising a draft

Sometimes this reflects genuine useful internal computation. Sometimes it is mostly learned reasoning style. Often it is a mix.

### Decoding changes behavior

The same base probabilities can produce different outputs depending on decoding choices:

- lower temperature makes output more conservative
- higher temperature increases diversity
- top-k and top-p trim low-probability options
- stop rules and format constraints change the final shape

Generation behavior is not only about the model. It is also about how we read from the model.

```mermaid
xychart-beta
    title "Example Next-token Probability Distribution"
    x-axis "Candidate tokens" [token_1, token_2, token_3, token_4]
    y-axis "Probability" 0 --> 1
    bar [0.62, 0.21, 0.11, 0.06]
```

## Failure and Correction

Language models fail in ways that are structurally tied to their design:

### Hallucination

The model can generate fluent but unsupported content because fluency and factual grounding are different skills.

### Context confusion

Long prompts can contain contradictory instructions or evidence. The model may overweight recent or highly salient text.

### Tokenization artifacts

Odd spacing, special characters, repeated delimiters, or rare string patterns can create brittle behavior.

### Overimitation

The model may imitate patterns from training data even when those patterns are low quality, biased, or unsafe.

Correction layers include:

- better pretraining data
- supervised fine-tuning
- preference optimization such as RLHF or DPO
- retrieval grounding
- tool use
- verifier models
- structured decoding
- safety filtering

## System Impact

Understanding language models explains many real product behaviors:

- why longer chats cost more
- why long prompts increase latency
- why system prompts matter
- why cached prefixes can reduce cost
- why some models are fast but shallow
- why reasoning-focused models may spend more tokens before answering
- why tool use can improve accuracy more than asking for a longer raw completion

## Frontier Notes

Open questions around language models are still live:

- Are current models building genuine abstract world models or mostly sophisticated token predictors?
- How much "reasoning" happens inside activations versus in the visible generated chain?
- Can language-first training alone produce robust causal understanding?
- Will memory, tools, and multimodal grounding matter more than just making models bigger?

Language models are extraordinary. They are not magic. Their power comes from representations, attention, scale, and optimization layered into a system that became far more general than many people expected.

[← Representations and Embeddings](./02-representations-and-embeddings.md) | [Next: Tokenization and Context Deep Dive →](./03a-tokenization-and-context-deep-dive.md)
