[← Back to README](../README.md) | [Next: Foundations →](./01-foundations.md)

# Reading Map

This repository is designed to feel like climbing a mountain with a marked trail, not wandering through disconnected notes.

The order matters.

If you jump straight into transformers, pricing tables, or "reasoning models" without building the right foundation, many ideas will sound magical. They are not magical. They are layered.

## Intuition

The shortest honest summary of modern AI is this:

1. The world contains patterns.
2. Data captures some shadows of those patterns.
3. Models compress those shadows into parameters and internal representations.
4. At inference time, the model uses those learned structures to predict what should come next or what label best fits what it sees.

That single loop explains more of modern AI than most hype ever will.

When AI "recognizes" a dog in an image, a spoken word in audio, or the next word in a sentence, it is not reading meaning in the human sense first and then acting. It is transforming inputs into internal states and using learned statistical structure to make a decision or a generation.

## Mechanism

The repository moves through seven layers:

1. `What learning is`
   Learn the minimum foundations: data, loss, optimization, generalization, and why representation matters.
2. `How information becomes vectors`
   Understand tokens, embeddings, patching, spectrograms, and shared latent spaces.
3. `How token-based transformers work`
   Understand tokenization, context windows, attention, transformer math, and why sequence processing behaves the way it does.
4. `How models process each modality`
   Text, vision, audio, and video each have their own input pipeline, but they increasingly share architecture and objectives.
5. `How behavior is shaped after pretraining`
   Fine-tuning, preference optimization, safety systems, retrieval, tools, and post-processing all change what users experience.
6. `How systems behave in production`
   Context windows, caching, latency, inference infrastructure, and pricing determine the practical shape of intelligence.
7. `How the whole ecosystem fits together`
   Lifecycle, evaluation, agents, hardware, myths, and frontier questions explain how modern AI becomes a real deployed system rather than a neat lab idea.

## Inside the Model

As you read, keep these three core ideas active in your mind:

### 1. Representation is everything

Models cannot work directly on raw human meaning. They need machine-usable structure:

- words become tokens
- tokens become vectors
- images become patches or latent codes
- audio becomes frames, features, or tokens
- video becomes temporally ordered visual tokens

Every capability starts with representation.

### 2. Prediction is the engine

Even when a system looks like it is explaining, planning, coding, speaking, or identifying an object, the system underneath is still built on prediction-driven learning. Sometimes the target is the next token. Sometimes it is a masked region. Sometimes it is a contrastive match. Sometimes it is a reward signal. But prediction remains the core engine.

### 3. Products are more than models

Users talk about "the AI" as though it is one thing. In practice, real systems are stacks:

- the base model
- the tokenizer or modality encoder
- prompts and system instructions
- retrieval
- tools
- safety filters
- routing layers
- inference infrastructure
- billing and usage accounting

The product behavior is the result of the whole stack, not just the model weights.

## Failure and Correction

There are four common beginner mistakes this repository tries to correct early:

### Mistake 1: "AI stores facts like a database"

Not exactly. The model stores distributed statistical structure in parameters. Some facts are recoverable from that structure, but not as neatly indexed rows.

### Mistake 2: "AI sees images the way humans see images"

No. It receives pixels, patches, or encoded visual tokens, then transforms them through learned layers. The result can align with human labels, but the route is not human perception.

### Mistake 3: "If it answers fluently, it understands deeply"

Fluency is not a proof of grounded understanding. Strong surface behavior can coexist with weak causal understanding.

### Mistake 4: "Correction means the model now knows the truth"

Correction is often layered:

- better data
- better objectives
- better fine-tuning
- better retrieval
- better tool use
- better filtering
- better evaluation

No single intervention solves all failure modes.

## System Impact

The payoff for learning this sequence is practical clarity:

- you will understand why context windows matter
- you will understand why longer prompts cost more
- you will understand why audio and video are more expensive than plain text
- you will understand why cached tokens are cheaper
- you will understand why some models are fast and shallow while others are slow and strong
- you will understand why hallucinations do not disappear just because a model got bigger

## Frontier Notes

By the end of the repository, you should be able to think clearly about questions like:

- Is current AI actually reasoning, or only simulating the surface pattern of reasoning?
- What is the boundary between retrieval and memory?
- Can multimodal models build stable world models?
- How much of "thinking" is training-time compression versus test-time search?
- Are today’s systems missing embodiment, causal grounding, or something deeper?

## Suggested Pace

- If you are new: read in the exact order shown in the repository reading path.
- If you already use AI tools: start at `03`, then return to `01` and `02` when needed.
- If you care mostly about product cost and architecture: focus on `03a`, `03b`, `08`, `08c`, and `09`.
- If you care about recognition across image/audio/video: focus on `04`, `05`, `06`, and `06a`.

## Reading Philosophy

This repository is intentionally ambitious. It does not flatten the hard parts into slogans.

But it also does not assume you already speak research-paper language.

The teaching method is:

- start with intuition
- expose the mechanism
- open the box
- show where it breaks
- connect it to product behavior
- point at the frontier without pretending the frontier is settled

[← Back to README](../README.md) | [Next: Foundations →](./01-foundations.md)
