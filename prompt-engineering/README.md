# Prompt Engineering

Prompt engineering is the practice of designing effective inputs to get desired outputs from Large Language Models. This section covers techniques, patterns, and best practices for crafting prompts that work.

## Contents

| Document | Description |
|----------|-------------|
| [fundamentals.md](./fundamentals.md) | Core concepts and basic techniques |
| [patterns/](./patterns/) | Common prompt patterns and templates |
| [advanced-techniques.md](./advanced-techniques.md) | Chain-of-thought, few-shot, and more |
| [anti-patterns.md](./anti-patterns.md) | Common mistakes and how to avoid them |
| [examples/](./examples/) | Real-world prompt examples |

## Why Prompt Engineering Matters

The same model can produce vastly different outputs depending on how you prompt it. Good prompts:
- Get more accurate and relevant responses
- Reduce hallucinations
- Produce consistent output formats
- Save tokens (and money)
- Enable complex reasoning

## Core Principles

### 1. Be Specific

Vague prompts get vague answers. Specify exactly what you want.

```
Bad:  "Tell me about Python"
Good: "Explain Python list comprehensions with 3 examples, suitable for someone who knows basic Python syntax"
```

### 2. Provide Context

Give the model the information it needs to respond appropriately.

```
Bad:  "Is this code correct?"
Good: "Review this Python function that calculates factorial. Check for edge cases, efficiency, and Python best practices: [code]"
```

### 3. Define the Output Format

Tell the model how to structure its response.

```
Bad:  "Analyze this data"
Good: "Analyze this sales data and provide:
      1. Top 3 insights
      2. One recommendation
      3. Any data quality issues
      Format as bullet points, max 2 sentences each."
```

### 4. Use Examples (Few-Shot)

Show the model what you want through examples.

```
Classify the sentiment:

Text: "This product exceeded my expectations!"
Sentiment: Positive

Text: "Worst purchase ever, complete waste of money"
Sentiment: Negative

Text: "It works as described, nothing special"
Sentiment: Neutral

Text: "I love how easy it is to use!"
Sentiment:
```

### 5. Iterate and Refine

Prompt engineering is iterative. Test, observe, and improve.

## Quick Reference

| Technique | When to Use | Example |
|-----------|-------------|---------|
| Zero-shot | Simple, well-defined tasks | "Translate to French: Hello" |
| Few-shot | Tasks needing specific format/style | Provide 2-3 examples first |
| Chain-of-thought | Complex reasoning | "Think step by step..." |
| Role prompting | Specific expertise needed | "You are an expert..." |
| Structured output | Need specific format | "Respond in JSON format..." |

## Getting Started

1. Start with [fundamentals.md](./fundamentals.md) for core concepts
2. Browse [patterns/](./patterns/) for reusable templates
3. Study [advanced-techniques.md](./advanced-techniques.md) for complex tasks
4. Review [anti-patterns.md](./anti-patterns.md) to avoid common mistakes
5. Explore [examples/](./examples/) for real-world applications
