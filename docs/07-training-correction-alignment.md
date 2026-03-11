[Back: Diffusion and Media Generation](./06a-diffusion-and-media-generation.md) | [Next: Error Correction and Self-Correction](./07a-error-correction-and-self-correction.md)

# Training, Correction, and Alignment

Modern AI systems are not born in one step. They are shaped in layers.

What users see as "the model" is often the result of several training stages and several correction systems working together.

## Intuition

Pretraining creates broad capability.

Post-training shapes behavior.

System design constrains how that behavior reaches the user.

If pretraining is where the model learns the statistical structure of language and the world-like patterns in data, correction and alignment are where humans try to make that competence more useful, more safe, more controllable, and less self-destructive.

## Mechanism

### 1. Pretraining

The model learns from large-scale data by predicting missing or next elements. For language models, that is often next-token prediction. For multimodal models, it can also include contrastive, masked, or reconstruction objectives.

Pretraining gives:

- broad pattern recognition
- basic world knowledge
- language fluency
- reusable internal features

### 2. Supervised Fine-Tuning (SFT)

The model is further trained on curated examples of desired behavior.

This teaches:

- format following
- instruction following
- style consistency
- domain specialization

### 3. Preference Optimization

Humans or models compare outputs, and the system is optimized toward preferred ones.

Common approaches:

- `RLHF`: reinforcement learning from human feedback
- `DPO`: direct preference optimization
- `RLAIF`: reinforcement learning from AI feedback

### 4. Runtime control layers

Even after training, systems still rely on:

- system prompts
- safety classifiers
- retrieval
- tool use
- policy filters
- output validators

These are part of correction too.

## Inside the Model

### Pretraining does not equal obedience

A pretrained model may be powerful but hard to steer. It can know many patterns without reliably following the user’s requested format or safety boundary.

SFT and preference tuning help convert raw capability into product behavior.

### Why alignment is not just moral filtering

Alignment includes:

- harmlessness and safety
- honesty and uncertainty behavior
- instruction following
- refusal behavior
- tool-use discipline
- grounded citation habits
- style and helpfulness

So alignment is not only about blocking bad content. It is about shaping the interaction policy of the model.

### The correction stack is layered

One useful mental model:

```mermaid
flowchart TD
    A["Raw pretraining data"] --> B["Pretraining"]
    B --> C["Supervised fine-tuning"]
    C --> D["Preference optimization"]
    D --> E["System prompts and policies"]
    E --> F["Retrieval / tools / validators"]
    F --> G["User-visible behavior"]
```

At every stage, new failure modes can be reduced or introduced.

For a dedicated runtime view of how wrong outputs get repaired across text, OCR, speech, and multimodal systems, continue to [Error Correction and Self-Correction](./07a-error-correction-and-self-correction.md).

### Tool use as correction

A model that answers from its weights alone is more likely to hallucinate than a model that:

- searches a knowledge source
- runs code
- checks a calculator
- queries a database
- reads a retrieved document

Tool use is not only a capability boost. It is often a truthfulness boost.

### Evals are the steering wheel

Without evaluation, teams cannot tell whether a correction method actually improved the system.

Useful evals measure:

- factuality
- safety
- instruction following
- latency
- cost
- long-context retrieval quality
- multilingual robustness
- tool-use correctness

## Failure and Correction

Alignment can fail in both directions:

### Under-alignment

The model is unsafe, wildly hallucination-prone, or easy to manipulate.

### Over-alignment

The model becomes evasive, overly apologetic, too refusal-heavy, or less useful for benign expert work.

### Reward hacking

If the optimization signal is narrow, the model may learn to look good on the metric without actually becoming better.

### Style substitution

A model can learn to sound cautious without actually improving truthfulness.

### Post-training regressions

A tuning run can improve one dimension while damaging another:

- better refusal, worse creativity
- better instruction following, worse calibration
- better coding format, worse multilingual robustness

Correction therefore has to be iterative:

- build evals
- run training changes
- measure gains and regressions
- add runtime safeguards
- keep auditing edge cases

## System Impact

Training and alignment choices determine:

- how helpful the model feels
- how often it hallucinates
- whether it follows format
- whether it over-refuses
- whether tools improve or complicate the response path
- how expensive the overall system becomes

In many products, the "quality" users feel is partly model intelligence and partly post-training and runtime design quality.

## Frontier Notes

The biggest frontier questions here are not solved:

- Can we make models honest when they are uncertain, not just fluent when they are rewarded?
- Can we align more capable models without losing too much usefulness?
- Can model self-critique be trusted, or does it mostly add polished rationalization?
- How much should correction happen in training versus at inference time with tools and verifiers?

Alignment is the engineering and scientific effort to make strong generative systems behave in ways humans can actually live with.

[Back: Diffusion and Media Generation](./06a-diffusion-and-media-generation.md) | [Next: Error Correction and Self-Correction](./07a-error-correction-and-self-correction.md)
