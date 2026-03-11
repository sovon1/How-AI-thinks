[Back: Video and Multimodal Models](./06-video-and-multimodal.md) | [Next: Training, Correction, and Alignment](./07-training-correction-alignment.md)

# Diffusion and Media Generation

Recognition is only half of modern AI. The other half is generation.

If you want to understand how systems create images, audio textures, and increasingly video, diffusion models are one of the most important concepts to learn.

## Intuition

Diffusion models learn to reverse noise.

That sounds strange until you picture the basic process:

1. take a real image
2. gradually corrupt it with noise
3. train a model to predict how to undo that corruption
4. at generation time, start from noise and repeatedly denoise into structure

Instead of predicting the next token, a diffusion model predicts how a noisy sample should move toward a data-like sample.

## Mechanism

### Forward process

The training setup defines a sequence of increasingly noisy versions of real data.

```text
clean image -> slightly noisy -> noisier -> mostly noise
```

A common simplified formulation is:

```text
x_t = sqrt(alpha_t) * x_0 + sqrt(1 - alpha_t) * epsilon
```

Where:

- `x_0` is the clean sample
- `x_t` is the noisy version at timestep `t`
- `epsilon` is random noise
- `alpha_t` controls how much original signal remains

### Reverse process

The model learns to predict noise or denoised structure at different timesteps. By applying the reverse steps repeatedly, the system turns random noise into a coherent sample.

One common training objective is to predict the injected noise:

```text
L = E[ || epsilon - epsilon_theta(x_t, t, c) ||^2 ]
```

Here the model `epsilon_theta` tries to recover the noise given the noisy sample `x_t`, timestep `t`, and optional conditioning `c`.

### Conditioning

To generate something specific, the model is conditioned on additional information:

- a text prompt
- an image
- a mask
- audio
- a previous video frame

This is how text-to-image and image-to-image generation work.

### Latent diffusion

Many practical systems do not denoise raw pixels directly. They first compress images into a lower-dimensional latent space, run diffusion there, and decode back to pixel space. This cuts compute dramatically.

## Inside the Model

### Score-based intuition

At a deeper level, diffusion models learn something like the direction in which random samples should move to become more data-like.

### Guidance

A major practical trick is guidance:

- classifier guidance
- classifier-free guidance

Guidance steers samples more strongly toward prompt-consistent outputs, though aggressive guidance can reduce diversity or create artifacts.

A common classifier-free guidance form is:

```text
epsilon_guided = epsilon_uncond + s * (epsilon_cond - epsilon_uncond)
```

Where:

- `epsilon_uncond` is the unconditioned noise prediction
- `epsilon_cond` is the prompt-conditioned noise prediction
- `s` is the guidance scale

As `s` rises, the sample usually follows the prompt more strongly, but may become less diverse or more artifact-prone.

### A noise schedule picture

```mermaid
xychart-beta
    title "Signal Fades as Diffusion Timestep Increases"
    x-axis "Timestep" [0, 1, 2, 3, 4, 5]
    y-axis "Relative signal level" 0 --> 10
    line [10, 8, 6, 4, 2, 1]
```

Generation runs the opposite direction: from high noise toward usable structure.

### Why diffusion feels controllable

Because generation is iterative, there are many points where conditioning can shape the sample. This makes diffusion useful for:

- editing
- inpainting
- style transfer
- controlled synthesis

### Video generation

Video generation adds temporal consistency as a major problem. A model must create frames that are individually plausible and also coherent across time.

That means preserving:

- object identity
- motion continuity
- scene consistency
- camera logic

### Diffusion versus autoregressive generation

Autoregressive models generate sequentially, often in token order. Diffusion models generate by iterative denoising. Both are generative, but they operate through different computational metaphors.

## Failure and Correction

Generative media systems fail in recognizable ways:

### Prompt drift

The generated image or video partially ignores the prompt or only loosely follows it.

### Spatial and temporal artifacts

Hands, text in images, exact object counts, or frame-to-frame consistency can break.

### Mode collapse and sameness

Outputs can become too stylistically narrow.

### Unsafe or copyrighted outputs

Training data and prompting can create policy and intellectual-property issues.

Correction includes:

- stronger conditioning
- better prompt encoding
- safety filters
- watermarking or provenance systems
- temporal consistency losses
- editing loops and human guidance

## System Impact

Diffusion changes products in important ways:

- image and video generation often bill differently than text
- iterative denoising creates latency
- editing workflows become possible, not just one-shot generation
- prompt engineering interacts with conditioning strength and guidance
- multimodal assistants can move from describing media to creating media

## Frontier Notes

Key open questions:

- Will diffusion remain dominant for image and video generation, or will autoregressive and hybrid models catch up?
- How can temporal consistency in video be made much stronger?
- Can controllability improve without reducing creativity?
- How should generated media carry provenance and authenticity signals?

Diffusion models are one of the clearest examples that AI is not only learning to classify the world. It is learning to synthesize new samples from learned structure.

[Back: Video and Multimodal Models](./06-video-and-multimodal.md) | [Next: Training, Correction, and Alignment](./07-training-correction-alignment.md)
