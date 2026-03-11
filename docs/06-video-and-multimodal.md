[← Audio and Speech](./05-audio-and-speech.md) | [Next: Diffusion and Media Generation →](./06a-diffusion-and-media-generation.md)

# Video and Multimodal Models

Video is where many separate AI ideas collide at once:

- vision
- time
- language
- memory
- event structure
- cross-modal alignment

It is also where current systems start to reveal both their power and their limits most clearly.

## Intuition

A single image can tell you what is present.

A video can tell you what changes, what persists, what causes what, and what unfolds over time.

That makes video understanding much closer to world modeling than static recognition.

A multimodal model extends this further. It tries to combine:

- text
- image
- audio
- video

inside one coordinated representational system.

## Mechanism

Video models usually cannot process every pixel of every frame at full density for long clips. That would be too expensive.

So practical systems use compression and selection:

- frame sampling
- spatial patching
- temporal pooling
- latent encoding
- memory compression

Then the model builds spatiotemporal representations.

```text
video frames + optional audio -> visual/audio tokens -> temporal modeling -> multimodal fusion -> answer, caption, action, or summary
```

### Multimodal alignment

To answer questions about an image or video, the system must align language with non-language inputs.

Examples:

- text asks: "What happens after the person opens the door?"
- model must map those words to relevant frames and event structure

This alignment can be learned through paired data:

- image + caption
- video + transcript
- audio + text
- video + QA labels

## Inside the Model

### Time creates memory pressure

A large image is already expensive. A long video is many images plus order plus events.

So video models often use hierarchical processing:

- local encoding within frames
- temporal aggregation across short windows
- compression into higher-level summaries
- optional cross-attention with text prompts

```mermaid
flowchart LR
    A["Frames + audio"] --> B["Patch / audio tokenization"]
    B --> C["Short-range encoders"]
    C --> D["Temporal aggregation"]
    D --> E["Multimodal fusion with text"]
    E --> F["Caption, QA, retrieval, or action prediction"]
```

### Event representation

Strong video understanding needs more than object recognition. It needs event structure:

- who did what
- in what order
- with what consequence
- over what duration

This is one reason video remains hard. Event structure is closer to causal modeling than simple labeling.

### Shared spaces across modalities

Modern multimodal systems often learn spaces where text, image, audio, and video can partially meet. This supports:

- image captioning
- visual QA
- audio-conditioned response
- video retrieval from natural language
- document and UI understanding

### Why multimodal feels more "intelligent"

When a system can read a chart, listen to speech, inspect an image, summarize a video, and answer in language, users naturally feel it understands the world more deeply.

Sometimes that is justified. Sometimes the system is still stitching strong modality-specific pattern recognition into a coherent-seeming output without robust world modeling underneath.

## Failure and Correction

Video and multimodal systems fail in characteristic ways:

### Temporal drift

The model may lose track of what happened earlier in a long sequence.

### Cross-modal mismatch

The language answer may describe a visually plausible event that did not actually occur in the frames.

### Compression loss

Sampling or pooling can erase small but critical details.

### Weak causal inference

The model may narrate event order convincingly while misunderstanding why the event happened.

Correction includes:

- better paired data
- stronger temporal objectives
- retrieval over segmented moments
- grounding to specific regions and timestamps
- verifier systems
- external tools for transcription, OCR, and detection before fusion

## System Impact

Video and multimodal systems are expensive because they add:

- more input tokens or latent units
- more encoder compute
- more memory pressure
- more latency

This affects product design directly:

- uploads may be limited in size or duration
- responses may summarize instead of exhaustively analyze
- providers may compress media aggressively before inference
- multimodal pricing is often more complex than plain text pricing

## Frontier Notes

The frontier here is close to the frontier of machine perception itself:

- Can a model track objects and intentions over long videos?
- Can it build persistent, reusable world state?
- Can one model fuse speech, vision, and language without losing precision?
- Will multimodal pretraining produce stronger planning and agent behavior?

If text models revealed how far next-token prediction can go, multimodal models are asking the next question:

how far can representation learning go when the training signal includes much more of the world?

[← Audio and Speech](./05-audio-and-speech.md) | [Next: Diffusion and Media Generation →](./06a-diffusion-and-media-generation.md)
