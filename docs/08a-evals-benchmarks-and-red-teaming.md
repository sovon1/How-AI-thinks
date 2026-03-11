[Back: Inference Systems](./08-inference-systems.md) | [Next: Agents, Planning, and Tool Use](./08b-agents-planning-and-tool-use.md)

# Evals, Benchmarks, and Red Teaming

Without evaluation, "the model got better" is often just a story people tell themselves.

Strong AI development depends on measurement, and strong safety work depends on adversarial measurement.

## Intuition

A benchmark score is not the model.

A benchmark is one lens on the model.

Real evaluation needs multiple lenses because models can:

- improve on one task and regress on another
- overfit to public benchmarks
- sound safer without being safer
- perform well in lab prompts but fail in real use

Red teaming exists because polite evaluation misses too much.

## Mechanism

Useful evaluation usually combines:

- offline benchmarks
- task-specific internal evals
- human preference studies
- adversarial prompts
- latency and cost measurement
- regression suites

### Benchmarks

Benchmarks provide standardized comparison across models and time, but they can become saturated or contaminated.

### Task-specific evals

Teams often build private eval sets tailored to their actual product:

- customer support workflows
- coding tasks
- document extraction
- medical summarization
- multilingual instructions

### Red teaming

Red teaming means actively searching for failure:

- jailbreaks
- unsafe outputs
- policy evasions
- deception-like behavior
- privacy leaks
- self-contradiction

## Inside the Model

### What evals actually measure

An evaluation result is never "model quality" in the abstract. It is always performance relative to:

- a task definition
- a scoring rule
- a data distribution
- a prompt format
- an inference setup

That is why the same model can look brilliant or disappointing depending on the evaluation frame.

### Distribution matters

If eval data resembles training or public benchmark data too closely, scores may overstate real generalization.

### Confidence and calibration

A strong system should not only get answers right. It should also communicate uncertainty in ways that correlate with reality.

A rough calibration idea is:

```text
if the model says "80% confident" on many answers,
about 80% of those answers should actually be correct
```

A compact error summary for calibration is:

```text
ECE = sum_k (|acc(B_k) - conf(B_k)| * |B_k| / n)
```

where predictions are grouped into confidence bins `B_k`.

### Safety is not one metric

Safety evaluation spans many categories:

- harmful advice
- self-harm
- biological misuse
- harassment
- bias
- privacy
- manipulation

No single benchmark captures all of that.

### Evaluation curves matter, not just one score

First line below represents benchmark score. Second line represents robustness.

```mermaid
xychart-beta
    title "Benchmark Score vs Robustness Can Move Differently"
    x-axis "Model version" [v1, v2, v3, v4]
    y-axis "Relative score" 0 --> 10
    line [4, 6, 8, 9]
    line [4, 5, 5, 7]
```

This is a conceptual reminder: a model can improve sharply on a benchmark without improving equally on the adversarial or real-world dimension you actually care about.

## Failure and Correction

Evaluation itself fails in predictable ways:

### Benchmark chasing

Teams optimize for public scores and miss real-world quality.

### Label noise

If reference answers are weak, the eval can punish better reasoning and reward shallower outputs.

### Evaluation theater

Pretty dashboards can hide the fact that the measured tasks are not the tasks users actually care about.

### Missing adversarial coverage

If no one tries to break the system, the system often ships with obvious weaknesses.

Correction requires:

- layered eval suites
- fresh hidden test sets
- real user traffic analysis
- continuous regression tracking
- dedicated adversarial testing

## System Impact

Good evals change the whole product lifecycle:

- model selection gets sharper
- fine-tuning gets more disciplined
- safety claims become more credible
- routing policies improve
- launch decisions become less emotional

Poor evals do the opposite. They let confidence outrun reality.

## Frontier Notes

Open questions:

- How do we evaluate reasoning without rewarding verbose imitation?
- How do we detect dangerous latent capabilities before they are obvious?
- Can model-based evaluators be trusted to grade other models?
- How should multimodal and agentic systems be evaluated over long horizons?

The smarter AI becomes, the less optional serious evaluation becomes.

[Back: Inference Systems](./08-inference-systems.md) | [Next: Agents, Planning, and Tool Use](./08b-agents-planning-and-tool-use.md)
