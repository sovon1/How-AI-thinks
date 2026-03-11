[Back: Transformer Math Deep Dive](./03b-transformer-math-deep-dive.md) | [Next: Audio and Speech](./05-audio-and-speech.md)

# Vision

When a model "recognizes" an object in an image, it is not looking with human eyes. It is processing arrays of numbers that encode light intensity and color structure, then building increasingly abstract representations over them.

## Intuition

Humans can point to a dog in a photo and say, "the AI saw the dog."

That sentence is useful socially, but technically misleading.

The model begins with:

- pixel grids
- learned patches
- latent visual tokens

and only later builds representations that align with concepts like `dog`, `tail`, `street`, or `running`.

Vision is recognition through layered abstraction.

## Mechanism

A typical modern vision pipeline looks like this:

```text
image -> patches or convolutional features -> visual embeddings -> model layers -> task head or decoder
```

Depending on the system, the task might be:

- classification
- detection
- segmentation
- OCR
- captioning
- visual question answering

### Patch-based processing

In a vision transformer, the image is cut into small patches. Each patch is treated somewhat like a token in language. The model learns relationships among patches across layers.

### Recognition as hierarchical pattern building

Early layers often respond to simpler structure:

- edges
- colors
- textures

Later layers capture richer composition:

- parts
- objects
- scenes
- text in images
- spatial relations

## Inside the Model

### Images become token-like structures

One of the biggest unifications in modern AI is that vision increasingly looks transformer-like:

- divide image into units
- embed units
- model relationships between units
- decode the target output

This is conceptually parallel to language modeling, even though the input structure differs.

```mermaid
flowchart LR
    A["Pixels"] --> B["Image patches"]
    B --> C["Patch embeddings"]
    C --> D["Vision layers"]
    D --> E["Object / text / scene features"]
    E --> F["Classifier, detector, captioner, or VQA head"]
```

### Spatial understanding is partial and learned

Vision models are often good at identifying objects or producing captions, but deeper spatial reasoning can remain fragile.

For example, a model may:

- recognize `a red cup on a table`
- yet struggle with precise counting
- or make mistakes about left/right relations
- or miss a small but important visual detail

### OCR and document understanding

When models read text in images, they are performing a fusion of visual and language processing.

They must:

- detect text-like regions
- resolve shapes into characters or tokens
- integrate layout
- often use language priors to correct ambiguous characters

This is why reading scanned documents is partly a vision problem and partly a language problem.

### Grounding

Vision-language systems often need grounding: linking words to specific regions or objects in an image. This lets a model answer questions like:

- "What is the person holding?"
- "Which box contains the damaged item?"
- "Read the text on the sign."

Grounding is one step closer to usable perception than generic captioning.

## Failure and Correction

Vision systems fail for reasons both obvious and subtle:

### Shortcut learning

The model may latch onto backgrounds, watermarks, lighting, or dataset quirks instead of the object itself.

### Distribution shift

A system trained on polished images can fail on:

- blurry photos
- night scenes
- medical imaging
- unusual camera angles
- low-resource document layouts

### Fine-grained detail loss

Patching and compression can lose tiny details that matter for correctness.

### Counting and relation errors

Many models remain weaker at exact counting, dense spatial reasoning, or compositional scene logic than at broad classification.

Correction includes:

- more diverse training data
- higher-resolution pipelines
- better grounding objectives
- multimodal instruction tuning
- task-specific detectors or OCR heads
- better evaluation for long-tail visual cases

## System Impact

Vision model design changes product behavior directly:

- higher resolution improves detail but raises cost
- more patches mean more compute
- grounding improves usability in UI automation and document AI
- OCR quality strongly affects downstream agents
- multimodal chat quality depends heavily on the visual encoder, not just the language model

## Frontier Notes

Important open questions remain:

- Do vision-language models truly understand scenes, or mostly map them to strong textual summaries?
- How robust is visual grounding under occlusion, clutter, and long temporal context?
- Can models build stable object persistence across frames and viewpoints?
- How much spatial structure should be built into the architecture instead of learned from scale?

Vision models have become dramatically better, but "recognition" is still not the same as human perception. It is learned representation over light-derived numerical structure.

[Back: Transformer Math Deep Dive](./03b-transformer-math-deep-dive.md) | [Next: Audio and Speech](./05-audio-and-speech.md)
