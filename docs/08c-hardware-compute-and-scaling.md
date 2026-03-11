[Back: Agents, Planning, and Tool Use](./08b-agents-planning-and-tool-use.md) | [Next: Economics, Tokens, Context, and Pricing](./09-economics-and-pricing.md)

# Hardware, Compute, and Scaling

Modern AI is not only an algorithmic story. It is also a hardware story.

A model architecture can be brilliant and still be irrelevant if it cannot be trained or served efficiently.

## Intuition

AI capability scales partly because we found ways to turn massive matrix-heavy computation into industrial processes on specialized hardware.

That means intelligence is shaped by:

- chips
- memory
- interconnects
- distributed systems
- power
- cooling
- money

The hardware ceiling is often the practical ceiling.

## Mechanism

### Why GPUs and TPUs matter

Neural networks rely heavily on linear algebra. GPUs and TPUs are built to perform massive parallel numerical operations efficiently.

### Training compute

Training large models requires:

- huge batches of data
- repeated forward and backward passes
- optimizer state storage
- distributed synchronization

A rough mental model for total training work is:

```text
training_compute ~ parameters * data_tokens * constant_factors
```

The constant factors hide many details such as architecture, optimizer choice, precision, and implementation efficiency, but the big picture is that scaling model size and training data together drives compute sharply upward.

### Parallelism

Large-scale training uses multiple forms of parallelism:

- data parallelism
- model parallelism
- tensor parallelism
- pipeline parallelism

### Inference compute

Inference has different pain points:

- first-token latency
- memory bandwidth
- KV cache growth
- serving throughput

Training and inference stress hardware differently.

## Inside the Model

### FLOPs are not the whole story

Floating-point operations matter, but memory movement, kernel efficiency, and communication overhead matter too.

### Memory is often the bottleneck

Large models need to hold:

- weights
- activations
- optimizer states during training
- KV cache during inference

This is why quantization, sharding, checkpointing, and efficient kernels are so important.

### A scaling pressure sketch

```mermaid
xychart-beta
    title "Compute and Cost Rise Faster Than Comfort"
    x-axis "Model scale" [small, medium, large, frontier]
    y-axis "Relative infrastructure burden" 0 --> 20
    line [1, 4, 10, 18]
```

This graph is conceptual, but the shape matters: infrastructure burden rises quickly as ambition rises.

### Scaling laws and economics

Scaling laws suggest that more data, parameters, and compute often improve performance, but each increment comes with larger resource demands. At some point the engineering and business constraints become as important as the learning curve.

A simplified scaling-law view is often written like:

```text
L(C) ~= A * C^(-alpha) + B
```

Where:

- `L(C)` is loss as a function of compute `C`
- `A` and `B` are constants for the regime
- `alpha` controls how quickly additional compute improves performance

This captures the practical observation that more compute can keep helping, but the curve gradually flattens.

### Dense versus sparse compute

Dense models use most of the network for each token. Sparse architectures such as MoE activate only parts of the network, changing the compute-quality tradeoff.

### Throughput and latency tension

First line below represents throughput. Second line represents latency.

```mermaid
xychart-beta
    title "Higher Throughput Often Pressures Latency"
    x-axis "Batch aggressiveness" [low, medium, high, very_high]
    y-axis "Relative level" 0 --> 10
    line [2, 5, 8, 10]
    line [2, 3, 6, 9]
```

This graph is conceptual. The point is that serving systems often cannot maximize conversational responsiveness and bulk efficiency at the same time.

## Failure and Correction

Hardware and scaling create their own failure modes:

### Training instability at scale

Distributed runs can fail because of synchronization issues, bad hyperparameters, or numerical instability.

### Serving bottlenecks

A model can be strong but too slow or too expensive to deploy widely.

### Communication overhead

As clusters grow, moving data between devices can become a major bottleneck.

### Energy and availability constraints

Compute is not infinite. Power, cooling, and supply chains shape what can be trained and when.

Correction includes:

- better kernels and compilers
- lower-precision training and inference
- more efficient architectures
- scheduling and routing
- sparse activation strategies
- better cluster design

## System Impact

Hardware realities determine:

- who can train frontier models
- which models can be served cheaply
- how long context can realistically be
- whether voice and video can feel real-time
- how pricing gets set

In practice, capability, latency, and business viability all sit on top of hardware efficiency.

## Frontier Notes

Important frontier questions:

- Will algorithmic efficiency outpace raw hardware scaling?
- Can sparse and hybrid architectures dramatically lower serving cost?
- How much progress depends on better chips versus better training methods?
- Will the next leap come from more compute, better data, better architectures, or all three together?

The history of modern AI is partly the history of turning enormous computation into usable products.

[Back: Agents, Planning, and Tool Use](./08b-agents-planning-and-tool-use.md) | [Next: Economics, Tokens, Context, and Pricing](./09-economics-and-pricing.md)
