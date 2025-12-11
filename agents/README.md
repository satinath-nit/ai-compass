# AI Agents

AI agents are systems that use LLMs to reason about tasks, make decisions, and take actions. Unlike simple prompt-response interactions, agents can plan multi-step solutions, use tools, and iterate based on results.

## Contents

| Document | Description |
|----------|-------------|
| [agents.md](./agents.md) | Core concepts and architecture of AI agents |
| [patterns.md](./patterns.md) | Common agent design patterns |
| [tool-design.md](./tool-design.md) | Designing tools for agents to use |
| [examples/](./examples/) | Example agent implementations |

## What Are AI Agents?

An AI agent is a system where an LLM acts as the "brain" that:
1. Receives a goal or task
2. Reasons about how to accomplish it
3. Decides which actions to take
4. Executes actions (often using tools)
5. Observes results
6. Iterates until the goal is achieved

```
User Goal → [LLM Reasoning] → Action → [Tool Execution] → Result → [LLM Reasoning] → ...
```

## When to Use Agents

**Good Use Cases**
- Tasks requiring multiple steps with dependencies
- Problems where the solution path isn't known in advance
- Situations requiring tool use (search, APIs, databases)
- Complex reasoning that benefits from iteration

**When to Avoid Agents**
- Simple, single-step tasks (just use direct prompting)
- Time-critical applications (agents add latency)
- Tasks requiring guaranteed outcomes (agents can fail unpredictably)
- When simpler approaches work well enough

## Agent vs. Pipeline

| Aspect | Agent | Pipeline |
|--------|-------|----------|
| Control flow | Dynamic, LLM-decided | Fixed, predetermined |
| Flexibility | High | Low |
| Predictability | Low | High |
| Debugging | Harder | Easier |
| Cost | Variable, potentially high | Predictable |
| Latency | Variable | Predictable |

**Rule of thumb**: Start with pipelines. Add agent capabilities only when the flexibility is needed.

## Key Challenges

1. **Reliability**: Agents can get stuck in loops or make wrong decisions
2. **Cost**: Multiple LLM calls add up quickly
3. **Latency**: Multi-step reasoning takes time
4. **Debugging**: Non-deterministic behavior is hard to debug
5. **Safety**: Agents with tool access can cause real-world effects

## Getting Started

1. Read [agents.md](./agents.md) for core concepts
2. Study [patterns.md](./patterns.md) for common approaches
3. Learn [tool-design.md](./tool-design.md) for building agent tools
4. Explore [examples/](./examples/) for practical implementations
