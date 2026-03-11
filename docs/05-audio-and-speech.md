[← Vision](./04-vision.md) | [Next: Video and Multimodal Models →](./06-video-and-multimodal.md)

# Audio and Speech

Audio forces AI to understand structure across time. Unlike a still image, a sound unfolds. Meaning lives not only in local shape but also in timing, rhythm, pitch, transitions, and context.

## Intuition

When an AI system recognizes speech, it does not hear words the way you do.

It receives a waveform: pressure variations over time converted into numbers.

From there, it must discover structure like:

- phonemes
- syllables
- words
- pauses
- speaker traits
- intonation
- background noise

Speech recognition is therefore not simply "audio in, text out." It is layered pattern extraction over time-varying signals.

## Mechanism

A common speech pipeline looks like this:

```text
waveform -> framing/feature extraction -> acoustic representation -> sequence model -> token or text output
```

Systems may use:

- raw waveform encoders
- spectrograms
- learned audio tokens
- CTC-style decoding
- encoder-decoder models
- speech-language multimodal architectures

### Spectrogram intuition

A spectrogram turns sound into a time-frequency picture. This makes many speech-relevant patterns easier for models to learn.

### Recognition loop

Speech recognition must align uncertain acoustic evidence with language expectations.

That means the system often combines:

- bottom-up acoustic evidence
- top-down language priors

If a sound is ambiguous, the language model side can help choose the more plausible word sequence.

### CTC-style alignment

One classic way to train speech systems without requiring perfect frame-to-character alignment is Connectionist Temporal Classification.

In simplified form:

```text
P(y | x) = sum(pi in alignments(y)) P(pi | x)
```

Where:

- `x` is the input audio sequence
- `y` is the final transcript
- `pi` ranges over valid frame-level alignments that collapse to `y`

Then training minimizes:

```text
L_CTC = -log P(y | x)
```

This is powerful because the model does not need a human to label the exact frame boundary for every letter or token.

## Inside the Model

### Time is the hard part

Audio understanding depends on temporal structure:

- the same sound can mean different things at different durations
- coarticulation blurs clean word boundaries
- speakers vary widely
- noise changes feature quality

So audio models must learn robust temporal abstractions.

```mermaid
flowchart LR
    A["Waveform"] --> B["Frames / spectrogram / audio tokens"]
    B --> C["Audio encoder"]
    C --> D["Temporal representations"]
    D --> E["Decoder or language model"]
    E --> F["Transcript, label, or response"]
```

### Speech is not just words

Modern audio systems can model:

- speech content
- speaker identity
- emotion or prosody
- music structure
- environmental sounds
- turn-taking cues

This is why voice assistants and meeting summarizers are becoming more useful: the same model family can sometimes capture multiple layers of signal.

### Streaming constraints

Real-time speech systems must operate with partial context. They cannot always wait for the whole sentence before deciding. This creates a tradeoff:

- more delay can improve accuracy
- less delay feels better in conversation

### Error metrics

A common speech metric is word error rate:

```text
WER = (S + D + I) / N
```

Where:

- `S` is substitutions
- `D` is deletions
- `I` is insertions
- `N` is the number of reference words

This ties speech quality directly to correction behavior: mishearing, missing, or adding words all count.

### Speech generation

Text-to-speech systems reverse the flow:

```text
text -> linguistic representation -> acoustic representation -> waveform
```

Good speech synthesis needs more than correct words. It must also produce natural timing, stress, and prosody.

## Failure and Correction

Speech systems fail under:

- heavy noise
- overlapping speakers
- uncommon accents or dialects
- domain-specific vocabulary
- poor microphones
- rapid code-switching between languages

They also make a distinctive class of mistakes:

### Language-prior correction that becomes distortion

If the language prior is too strong, the model can "correct" a rare but true phrase into a common but wrong phrase.

```mermaid
xychart-beta
    title "Speech Error Rate Usually Rises With Noise"
    x-axis "Noise level" [low, moderate, high, severe]
    y-axis "Relative error rate" 0 --> 10
    line [1, 3, 6, 9]
```

Correction strategies include:

- diverse multilingual and multi-accent training data
- domain adaptation
- better voice activity detection
- speaker separation
- confidence estimation
- human review loops in high-stakes settings
- stronger alignment between acoustic and text representations

## System Impact

Audio systems expose practical engineering constraints:

- streaming inference needs low latency
- diarization matters for meetings and calls
- long recordings create memory and cost pressure
- multimodal assistants benefit from voice but pay additional compute for encoding audio
- real-time agents need interruption handling, endpointing, and turn management

## Frontier Notes

Open research questions include:

- Can one model robustly unify speech recognition, speaker understanding, translation, and response generation?
- How should models represent prosody and emotion without collapsing into shallow labels?
- Can speech models become strong enough to ground intention, uncertainty, and conversational dynamics in real time?
- What is the right balance between dedicated acoustic modeling and general multimodal foundation models?

Audio is where AI starts to look more embodied in time, even though it is still fundamentally operating on encoded signals and learned sequence structure.

[← Vision](./04-vision.md) | [Next: Video and Multimodal Models →](./06-video-and-multimodal.md)
