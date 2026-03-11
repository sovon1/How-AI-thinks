[Back: Economics, Tokens, Context, and Pricing](./09-economics-and-pricing.md) | [Next: Model Families Compared](./09b-model-families-compared.md)

# Model Lifecycle

A model is not a one-time artifact. It has a lifecycle.

That lifecycle shapes quality, risk, reliability, and business value just as much as the architecture itself.

## Intuition

People often talk about a model launch as though intelligence appears the moment weights are released.

In reality, the lifecycle starts long before release and continues long after:

- data collection
- training
- evaluation
- alignment
- deployment
- monitoring
- iteration
- retirement

If you want a realistic mental model of AI development, think lifecycle, not one-off training run.

## Mechanism

An end-to-end model lifecycle often looks like this:

```mermaid
flowchart TD
    A["Data collection and curation"] --> B["Pretraining"]
    B --> C["Post-training and alignment"]
    C --> D["Evaluation and red teaming"]
    D --> E["Deployment and routing"]
    E --> F["Monitoring and feedback"]
    F --> G["Iteration, rollback, or retirement"]
```

### Data stage

Choices about data quality, coverage, and filtering shape everything later.

### Training stage

Architecture, optimization, and compute budgets determine the raw capability envelope.

### Post-training stage

Fine-tuning and preference optimization shape how that capability appears to users.

### Deployment stage

Routing, caching, tool use, and safety layers turn a model checkpoint into a product.

### Monitoring stage

Once live, the system must be watched for:

- regressions
- abuse
- drift
- latency
- cost
- user satisfaction

## Inside the Model

### Checkpoints are not products

A checkpoint is a learned parameter state. A usable model release is a broader system event that includes policies, infrastructure, evaluation, and packaging.

### Lifecycle feedback loops matter

Post-deployment data can shape:

- new evaluations
- safety interventions
- fine-tuning runs
- routing changes
- future model designs

### Retirement is part of the lifecycle

Older models may become:

- too expensive
- too weak
- too unsafe
- too hard to maintain

So lifecycle thinking includes deprecation and migration, not only launch.

## Failure and Correction

Lifecycle failures are often organizational as much as technical:

### Weak data governance

Bad or poorly understood data creates hidden failures later.

### Shipping without eval discipline

Capability can outpace quality control.

### Monitoring gaps

A model can regress quietly in production if no one is measuring the right signals.

### Version sprawl

Too many model variants can create routing chaos and support burden.

Correction includes:

- clear release criteria
- benchmark and red-team gates
- rollback plans
- telemetry
- model cards and documentation
- deprecation policies

## System Impact

Lifecycle maturity affects:

- trust
- maintainability
- cost control
- safety posture
- release velocity

Many model failures that look like "AI problems" are actually lifecycle-management problems.

## Frontier Notes

Open questions:

- How should foundation models be versioned when behavior changes are subtle but impactful?
- What is the right balance between continuous improvement and stability?
- How can we build better feedback loops without collecting sensitive data irresponsibly?
- How should safety findings propagate into future training runs?

If you understand the lifecycle, you understand AI as a living engineering system rather than a static demo artifact.

[Back: Economics, Tokens, Context, and Pricing](./09-economics-and-pricing.md) | [Next: Model Families Compared](./09b-model-families-compared.md)
