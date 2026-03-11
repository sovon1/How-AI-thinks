[← Reading Map](./00-reading-map.md) | [Next: Representations and Embeddings →](./02-representations-and-embeddings.md)

# Foundations

Before language models, image models, or speech systems, there is a more basic question:

What does it mean for a machine to learn from data at all?

## Intuition

A learning system is a machine that changes itself so that certain patterns in the future become easier to predict.

If that sounds abstract, it should. The abstraction matters.

Whether the input is:

- a sentence
- a chest X-ray
- a voice clip
- a video of a traffic intersection

the model is still doing a version of the same thing:

1. receiving structured input
2. turning it into internal signals
3. comparing its output to some objective
4. adjusting parameters so similar future cases go better

Learning is not magic memory. It is the gradual reshaping of a parameterized function so the function captures regularity.

## Mechanism

At minimum, modern AI training needs:

- `Data`: examples of the world or examples of desired behavior
- `Model`: a parameterized function with adjustable weights
- `Objective`: a numerical way to say "better" or "worse"
- `Optimizer`: a procedure that changes parameters to improve the objective

The training loop is conceptually simple:

```text
input -> model prediction -> loss -> parameter update -> repeat
```

The important point is that the model is not told long symbolic rules for every case. Instead, it is pushed, millions or billions of times, toward parameter settings that reduce error.

### Minimal training math

A compact way to write supervised learning is:

```text
Given data (x, y), learn parameters theta so that

f_theta(x) ~= y
```

A common training objective is the average loss over many examples:

```text
L(theta) = (1 / N) * sum(loss(f_theta(x_i), y_i))
```

Then gradient descent updates the parameters:

```text
theta_(t+1) = theta_t - eta * grad_theta L(theta_t)
```

Where:

- `theta` is the parameter set
- `N` is the number of training examples in the batch or dataset slice
- `eta` is the learning rate
- `grad_theta L` is the direction that most increases loss, so we step against it

For classification and next-token prediction, one of the most common losses is cross-entropy:

```text
L = -sum(y_i * log(p_i))
```

This strongly penalizes the model when it assigns low probability to the correct target.

### Why backpropagation matters

The reason deep learning works at all is that the model can compute how each parameter contributed to the final error.

For a tiny chain:

```text
x -> z -> y_hat -> L
```

the chain rule gives:

```text
dL/dx = (dL/dy_hat) * (dy_hat/dz) * (dz/dx)
```

This is the core of backpropagation. Error information moves backward through the computational graph so each parameter gets a learning signal.

For a very small linear example:

```text
z = wx + b
```

then:

```text
dL/dw = (dL/dz) * x
```

and

```text
dL/db = dL/dz
```

That is the basic miracle of gradient-based learning: even very large models can still receive local update signals because the global objective can be decomposed through the chain rule.

### Core Concepts

- `Parameters`: the learned numbers inside the model
- `Activations`: temporary values produced while processing a specific input
- `Loss`: a scalar penalty for being wrong or unhelpful
- `Gradient descent`: the update rule that nudges parameters toward lower loss
- `Generalization`: doing well on new data, not just memorized examples

## Inside the Model

### Learning as compression

A model can be viewed as a compression engine for regularity.

The internet, books, speech, or images contain recurring structure:

- grammar
- visual edges
- object co-occurrence
- acoustic patterns
- programming syntax
- social conventions

The model does not store every example verbatim. Instead, training pushes weights into a configuration that makes these regularities easier to reconstruct or predict.

### Distributed representation

Knowledge in neural networks is usually distributed, not stored as a single neat slot.

That means:

- a concept may live across many weights
- one weight can influence many concepts
- changing one part of the model can affect many behaviors

This is one reason neural systems can be powerful and brittle at the same time.

### Statistical, not fully causal

Most modern models are fundamentally statistical learners. They absorb patterns in how things correlate and how tokens, pixels, or sounds tend to follow one another.

That gives them remarkable power, but also a structural weakness:

they can sound causally deep while still leaning heavily on correlation.

### Optimization does not mean understanding

A lower loss does not automatically imply human-style understanding. It means the model became better at the training objective. Sometimes that creates impressive abstraction. Sometimes it creates shortcuts, heuristics, and brittle pattern exploitation.

### Scaling laws

Large model behavior is partly governed by a practical law of the last several years: more parameters, more data, and more compute often improve performance in surprisingly smooth ways.

This does not mean "bigger always wins." It means intelligence-like behavior has been strongly linked to scale, especially when architecture and optimization remain competent.

### A simple training curve picture

```mermaid
xychart-beta
    title "Typical Loss Curve During Training"
    x-axis "Training steps" [0, 1, 2, 3, 4, 5, 6]
    y-axis "Loss" 0 --> 5
    line [4.8, 3.6, 2.7, 2.1, 1.7, 1.5, 1.4]
```

This graph is conceptual, not tied to one specific model. The important idea is that useful learning often appears as a gradual reduction in loss, not as a single dramatic leap.

### A simple scale-performance sketch

```mermaid
xychart-beta
    title "More Compute Often Improves Loss, But With Diminishing Returns"
    x-axis "Relative compute budget" [1x, 2x, 4x, 8x, 16x]
    y-axis "Relative loss" 0 --> 5
    line [4.3, 3.2, 2.4, 1.9, 1.6]
```

The shape matters more than the exact numbers. Progress often continues smoothly with scale, but each extra unit of gain usually becomes more expensive.

## Failure and Correction

Foundational failure modes begin early:

### Spurious correlations

The model may learn a pattern that works in the data but is not the real causal structure.

Examples:

- background snow becomes a shortcut for "wolf"
- certain phrasing becomes a shortcut for "correct answer"
- a watermark becomes a shortcut for a diagnosis label

### Overfitting

If a system learns specific training examples too tightly, it can perform well on familiar data and poorly on new data.

### Distribution shift

Training data and real-world usage rarely match perfectly. When the environment changes, the learned regularities may stop being reliable.

### Poor objectives

If you optimize the wrong loss, you often get the wrong behavior very efficiently.

Correction at the foundation layer includes:

- better data quality
- more representative sampling
- regularization
- stronger evaluation sets
- architecture changes
- better objectives
- post-training alignment layers

## System Impact

These foundations shape everything downstream:

- better representations make later reasoning easier
- better objectives change the personality of the system
- bigger models usually cost more to train and serve
- noisy data can create subtle long-tail failures
- deployment behavior depends on both the model and the system around it

Even something that looks like a simple chatbot answer is sitting on top of these training choices.

## Frontier Notes

Several deep questions remain active:

- How much intelligence emerges from scale alone versus architectural changes?
- When does a model learn abstractions instead of shallow heuristics?
- Can we reliably distinguish memorization from generalization at scale?
- How much causal understanding can be extracted from purely predictive training?

Mechanistic interpretability, scaling research, and representation analysis all exist partly because we still do not have a complete theory for why these systems work as well as they do.

[← Reading Map](./00-reading-map.md) | [Next: Representations and Embeddings →](./02-representations-and-embeddings.md)
