[← Back to README](../README.md) | [Pricing Snapshot →](../appendix/pricing-2026-03-11.md)

# Glossary

This glossary is intentionally practical. Definitions aim for clarity first and formal precision second.

## A

`Agent`
: A system that uses a model plus tools, memory, and iterative control loops to take actions and react to results.

`Activation`
: A temporary value produced inside the model while processing a specific input.

`Alignment`
: Methods used to steer model behavior toward preferred, safer, or more useful outputs.

`Attention`
: A mechanism that lets a model weight which parts of the input or context matter most for the current computation.

`Approximate Nearest Neighbor (ANN)`
: A fast retrieval method that finds vectors close to a query without checking every vector exactly.

`Backpropagation`
: The process of sending error information backward through a computational graph so each parameter can receive a gradient update signal.

## B

`Beam Search`
: A decoding strategy that keeps several candidate sequences alive instead of committing to one token path too early.

`Batching`
: Serving multiple requests or multiple sequences together to use hardware more efficiently.

`Bias`
: A systematic skew in data or model behavior that can produce unfair or inaccurate outputs.

`Byte Pair Encoding (BPE)`
: A common tokenization approach that breaks text into reusable subword units.

## C

`Cached Tokens`
: Tokens whose previously computed processing can be reused more cheaply than fresh computation.

`Calibration`
: How well the model’s confidence matches actual correctness.

`Context Window`
: The maximum amount of input and generated history the model can attend to during one run.

`Contrastive Learning`
: A training style that pulls related items together in representation space and pushes unrelated items apart.

`CTC`
: Connectionist Temporal Classification, an objective often used in speech systems to align frame-level input with output token sequences.

`Cross-Entropy`
: A loss function that penalizes a model for assigning low probability to the correct answer.

## D

`Diffusion Model`
: A generative model that learns to reverse noise and gradually turn noisy samples into structured outputs such as images or video.

`DPO`
: Direct Preference Optimization, a way to align models using preference data without a full reinforcement learning loop.

`Distribution Shift`
: A mismatch between the data the model learned from and the data it later sees in the real world.

## E

`Edit Distance`
: A measure of how many insertions, deletions, or substitutions are needed to turn one string into another.

`Embedding`
: A learned vector representation of text, image patches, audio segments, or other inputs.

`Encoder`
: A model component that transforms raw or lightly processed input into a richer representation.

`Evaluation`
: A test or benchmark used to measure model quality, safety, speed, or reliability.

`Expected Calibration Error (ECE)`
: A summary of how far a model's confidence estimates are from its actual accuracy across confidence buckets.

## F

`Fine-tuning`
: Additional training after pretraining, often to specialize the model or shape its behavior.

`Foundation Model`
: A large, broadly trained model that can be adapted to many downstream tasks.

## G

`Generalization`
: The ability to perform well on new, unseen examples rather than only memorized cases.

`Gradient`
: Information about how a small change in a parameter would change the loss.

`Grounding`
: Connecting model outputs to external evidence, tools, data, or the physical world.

## H

`Hallucination`
: A confident but unsupported or incorrect model output.

`Hidden State`
: The internal representation the model maintains while processing input.

## I

`InfoNCE`
: A contrastive loss that teaches a model to score matching pairs higher than competing negative pairs.

`Inference`
: Running a trained model to produce an output for a new input.

`Interpretability`
: The study of what models represent internally and how those internal computations produce behavior.

## K

`KV Cache`
: Stored key/value tensors from previous tokens that let a transformer avoid recomputing past work during generation.

## L

`Latent Space`
: A learned internal space where the model represents concepts or structure in vector form.

`Loss`
: A numerical measure of how wrong or suboptimal a model output is.

`Logit`
: A raw score produced by a model before softmax turns it into a probability.

## M

`Mechanistic Interpretability`
: A research program focused on reverse-engineering model circuits and internal computational features.

`Model Card`
: A structured description of a model's intended use, limits, evaluation results, and known risks.

`Mixture of Experts (MoE)`
: An architecture where only a subset of expert sub-networks is activated for a given token or request.

`Multimodal`
: A system that can process or generate across more than one modality such as text, image, audio, or video.

## O

`Objective`
: The training target the model is optimized to improve.

`Optimizer`
: The algorithm that updates model parameters to reduce loss.

## P

`Parameter`
: A learned numerical weight inside the model.

`Patch`
: A small region of an image treated as a unit for processing in many vision transformers.

`Positional Encoding`
: Information that tells the model where a token or patch appears in the sequence or structure.

`Pretraining`
: Large-scale initial training on broad data before specialization.

`Prompt Caching`
: Reusing computation for repeated prompt segments to reduce cost and latency.

`Prompt Dilution`
: A failure mode where too much context weakens the effect of the most important instruction or evidence.

## Q

`Quantization`
: Reducing numerical precision of model weights or activations to save memory and accelerate inference.

## R

`RAG`
: Retrieval-Augmented Generation, where the model pulls in external information at inference time.

`Reasoning Tokens`
: Provider-specific term often used for output-side internal thinking or reasoning-related generation that still consumes budget and cost.

`Representation`
: The machine-usable internal form of an input.

`Reranking`
: Scoring multiple candidate outputs again after initial generation so the system can choose the strongest one.

`Residual Stream`
: The running internal representation that passes through transformer layers via residual connections.

`Rescoring`
: Re-evaluating candidate outputs with additional evidence, a stronger model, or a different objective.

`RLHF`
: Reinforcement Learning from Human Feedback, a post-training method that uses human preference judgments to shape model behavior.

`RLAIF`
: Reinforcement Learning from AI Feedback, where model-generated judgments help replace or scale human preference signals.

## S

`Scaling Law`
: An empirical pattern showing how performance changes as data, parameters, and compute increase.

`Semantic Search`
: Finding relevant items by meaning similarity instead of exact keyword matching.

`Softmax`
: A function that turns raw scores into a probability distribution over possible outputs.

`Spectrogram`
: A time-frequency representation often used in audio and speech systems.

`Sparse Autoencoder`
: A model used to decompose dense neural activations into sparser features that may be easier to interpret.

`Supervised Fine-Tuning (SFT)`
: Fine-tuning on labeled or curated input-output examples.

## T

`Temperature`
: A decoding control that influences output randomness.

`Token`
: A unit of model input or output, often a subword or byte-level segment rather than a whole word.

`Tokenizer`
: The component that converts raw text into model-readable token units.

`Throughput`
: How much work a system can process over time, often measured in tokens or requests per second.

## V

`Vector Database`
: A system optimized for storing embeddings and retrieving nearest neighbors efficiently.

`Verifier`
: A model or rule-based checker that judges whether a generated output satisfies a constraint or appears correct.

## W

`Weights`
: Another common term for learned model parameters.

`Word Error Rate (WER)`
: A speech-recognition metric equal to substitutions plus deletions plus insertions divided by the number of reference words.

[← Back to README](../README.md) | [Pricing Snapshot →](../appendix/pricing-2026-03-11.md)
