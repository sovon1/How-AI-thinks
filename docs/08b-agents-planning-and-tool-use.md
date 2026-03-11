[Back: Evals, Benchmarks, and Red Teaming](./08a-evals-benchmarks-and-red-teaming.md) | [Next: Hardware, Compute, and Scaling](./08c-hardware-compute-and-scaling.md)

# Agents, Planning, and Tool Use

An agent is not just a chatbot with a bigger prompt.

An agent is a system that can take actions, observe results, update its state, and continue.

## Intuition

A single-pass model answers once.

An agent loop can:

- break a task into steps
- call tools
- inspect outputs
- recover from failure
- continue until a stopping condition is met

This often makes the system feel far more intelligent, even when the underlying base model has not changed.

## Mechanism

A simple agent loop looks like:

```text
goal -> plan -> act -> observe -> revise -> act again -> stop
```

Typical building blocks include:

- planner prompt or planner model
- tool schemas
- memory or scratchpad
- environment observations
- execution guards
- final answer synthesis

### Tool use

Tools let the model escape the limits of pure next-token generation.

Examples:

- web search
- calculator
- code execution
- database queries
- document retrieval
- browser automation

### Planning

Planning can be explicit or implicit.

- explicit: generate a step list first
- implicit: decide one action at a time

### Reflection and repair

Some agents inspect their own failed attempts and try again. This can improve performance, but it can also add cost and complexity.

## Inside the Model

### Agents are stacks, not just models

Most "agent intelligence" comes from the interaction of:

- base model capability
- tool quality
- environment feedback
- memory design
- loop policy

### Planning does not require a perfect internal planner

Even a model with imperfect internal reasoning can look much stronger when externalized planning and verification are added.

### Tool schemas matter

The model can only call tools reliably if the tool interfaces are:

- clear
- constrained
- well-described
- observable after execution

### Long-horizon tasks magnify error

Each extra step creates more chances for:

- bad assumptions
- wrong tool choice
- memory drift
- compounding mistakes

This is why agents are impressive and fragile at the same time.

## Failure and Correction

Agent systems fail in distinctive ways:

### Hallucinated tool use

The model describes a tool result it never actually obtained.

### Looping

The system repeats similar actions without making progress.

### State drift

The agent forgets what was already done or misreads the current environment.

### Overplanning

The system spends too much time thinking and not enough time acting.

Correction includes:

- explicit tool-result grounding
- step limits and budget limits
- verifier stages
- stronger memory summaries
- task-specific policies
- human handoff points

## System Impact

Agents change products profoundly:

- they can complete workflows instead of just writing text
- they often cost more because they invoke many model calls and tools
- they need stronger observability and rollback
- they raise the stakes for safety and permission control

In many cases, the "agentic" jump in value comes from orchestration, not from a brand-new intelligence substrate.

## Frontier Notes

Open questions:

- What is the right balance between planning and acting?
- How should memory be represented across long agent runs?
- Can verifier-guided agents become reliably autonomous?
- When do multi-agent systems help, and when do they just multiply error?

Agents are where AI begins to shift from response generation toward operational behavior in the world.

[Back: Evals, Benchmarks, and Red Teaming](./08a-evals-benchmarks-and-red-teaming.md) | [Next: Hardware, Compute, and Scaling](./08c-hardware-compute-and-scaling.md)
