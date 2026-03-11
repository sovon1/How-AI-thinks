[Back: Training, Correction, and Alignment](./07-training-correction-alignment.md) | [Next: Mechanistic Interpretability](./07b-mechanistic-interpretability.md)

# Error Correction and Self-Correction

One of the most important questions in AI is not only how a model predicts, but how a wrong prediction gets repaired.

If a model hears the wrong word, reads the wrong character, or starts generating the wrong token, where does the correction happen?

The answer is: correction can happen at multiple layers, and each layer fixes a different kind of mistake.

## Intuition

Humans often imagine a model making one clean guess and then somehow "knowing" it was wrong.

Real systems are usually more mechanical than that.

A wrong word can be corrected because:

- another candidate had a slightly better probability once more context arrived
- a language prior overruled an acoustically weak interpretation
- a reranker judged one candidate more plausible than another
- a tool or retrieved source contradicted the first answer
- a verifier caught a formatting or factual error
- a post-processor normalized spelling, punctuation, or grammar

So correction is not one magical faculty. It is a stack of repair mechanisms.

## Mechanism

### 1. Correction during decoding

Before the final output is committed, the model usually has many possible next-token candidates.

For text generation, a simplified view is:

```text
context -> probability distribution over next tokens -> choose or sample -> continue
```

If the top candidates are close, even a small change in context can change which token wins.

This means some "correction" happens naturally because later context or better decoding strategy can prefer a more coherent continuation.

### 2. Correction in speech recognition

Speech systems often face acoustic ambiguity.

A waveform segment might be consistent with more than one word. The system then combines:

- acoustic evidence
- pronunciation patterns
- language-model plausibility
- surrounding context

So a misheard word can be corrected because the sentence-level interpretation makes one option much more likely than another.

Example intuition:

- acoustically weak: `their`
- acoustically weak: `there`
- broader sentence context can make one clearly better

### 3. Correction in OCR and document reading

OCR systems often confuse similar glyphs:

- `O` vs `0`
- `l` vs `I`
- `rn` vs `m`

Correction may happen through:

- character-level visual confidence
- language-model priors
- layout-aware decoding
- dictionary or schema constraints

That is why a document model can sometimes recover a word correctly even when one character looked ambiguous in the raw image.

### 4. Correction through reranking and rescoring

Many systems do not trust the first candidate blindly.

They may generate or preserve several hypotheses, then score them again using:

- a stronger language model
- a verifier model
- task-specific rules
- retrieval evidence
- external tools

This is common in:

- speech recognition
- OCR
- code generation
- reasoning systems
- agent workflows

### 5. Correction after generation

Some mistakes are fixed only after the first draft exists.

This can include:

- grammar correction
- format repair
- citation insertion
- SQL or code validation
- factual verification against sources
- self-critique and revision

At this stage the system is no longer only predicting the next token. It is checking whether the produced sequence satisfies another constraint.

## Inside the Model

### Wrong words are often probability problems, not binary failures

Inside the model, the system rarely thinks in clean human categories like:

- correct
- incorrect

Instead it often maintains graded preferences over alternatives.

A "wrong word" may simply mean:

- the wrong token had slightly higher probability at that moment
- the model lacked enough context
- the input encoding was noisy
- the decoding policy chose a locally plausible but globally weak continuation

### Beam search, sampling, and search width

One reason decoding matters is that the first locally good choice can block a better global sequence later.

Systems sometimes keep multiple candidate paths alive rather than committing too early.

This is especially important in ASR, OCR, translation, and structured generation.

### CTC and sequence alignment

Some speech systems use alignment-oriented objectives such as CTC, where the model scores possible alignments between audio frames and token sequences. Correction can emerge from choosing the highest-scoring path over the whole sequence, not just from one instant.

### Self-correction in LLMs

Large language models can sometimes revise their own mistakes by:

- seeing more context
- generating an explicit draft then critique
- using a tool
- being asked to verify against constraints
- comparing multiple candidate solutions

This can work surprisingly well, but it is not guaranteed.

Self-correction is strongest when the system has:

- an external check
- a clear rubric
- access to tools or sources
- enough compute to reconsider

### Model correction versus system correction

It is important to separate two ideas:

- `model correction`: better internal prediction because the model itself is stronger
- `system correction`: the surrounding stack catches or repairs the model's mistake

Many polished AI products rely heavily on system correction.

```mermaid
flowchart TD
    A["Noisy input or uncertain context"] --> B["Model proposes candidates"]
    B --> C["Decoding / search"]
    C --> D["Reranker / verifier / tool check"]
    D --> E["Post-processing or revision"]
    E --> F["Final corrected output"]
```

### Why correction sometimes creates new errors

Correction is not free. A system can over-correct.

Examples:

- changing an unusual but correct name into a common wrong one
- normalizing dialectal speech into standard speech incorrectly
- changing rare technical terms into more common but false ones
- making OCR text look cleaner while silently damaging the original wording

This is one of the deepest tensions in AI repair systems:

better fluency can hide worse fidelity.

## Failure and Correction

Here are the main ways wrong-word correction fails:

### Overcorrection

The system forces uncommon truth into common falsehood.

### Under-correction

The system leaves obvious mistakes in place because it lacks confidence or checking power.

### Context poisoning

If the surrounding context is wrong, the system may "correct" toward the wrong interpretation.

### Verification theater

A model may produce a polished self-correction without any real evidence that the correction is true.

### Modality mismatch

In multimodal systems, the text side may overwrite what the image, audio, or video evidence actually supports.

Correction strategies that help in practice:

- preserve n-best candidates longer
- add confidence scores
- use external tools for hard verification
- separate transcription from interpretation
- preserve raw source text when fidelity matters
- evaluate dialect and rare-term performance explicitly
- use retrieval rather than pure model memory for factual repair

## System Impact

Understanding correction changes how you design products:

- speech systems need rescoring, confidence, and diarization-aware repair
- document AI needs OCR confidence and layout-aware normalization
- chat systems need retrieval, tool checks, and verifier patterns
- coding systems benefit from compile/test feedback loops
- premium reasoning models often cost more partly because they spend more compute on revising weak first-pass answers

In other words, better correction often means more latency, more infrastructure, and sometimes more price.

## Frontier Notes

The hard research questions here are extremely important:

- Can models know when they are wrong before external feedback arrives?
- Can self-correction be trusted without verifier loops?
- How should a system balance fidelity versus readability when repairing noisy input?
- What is the best way to unify correction across text, speech, OCR, and multimodal perception?
- Can uncertainty be represented clearly enough that correction becomes principled rather than cosmetic?

If you want the advanced mental model, use this one:

**AI correction is not a single "fixing" instinct. It is a layered process of uncertainty handling, candidate comparison, constraint checking, and evidence-based revision.**

[Back: Training, Correction, and Alignment](./07-training-correction-alignment.md) | [Next: Mechanistic Interpretability](./07b-mechanistic-interpretability.md)
