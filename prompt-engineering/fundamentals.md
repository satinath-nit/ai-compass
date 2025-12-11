# Prompt Engineering Fundamentals

This guide covers the essential concepts and techniques for effective prompt engineering. Master these fundamentals before moving to advanced techniques.

## Anatomy of a Prompt

A well-structured prompt typically contains:

### 1. System Message (Context/Role)

Sets the overall behavior and context for the model.

```
You are a helpful coding assistant specializing in Python. You write clean, 
well-documented code following PEP 8 guidelines. When explaining code, you 
assume the reader has basic Python knowledge.
```

### 2. Task Description

Clearly states what you want the model to do.

```
Review the following Python function and suggest improvements for:
- Code readability
- Performance
- Error handling
```

### 3. Input Data

The specific content to process.

```
def calc(x,y):
    return x/y
```

### 4. Output Specification

How the response should be formatted.

```
Provide your review as:
1. Summary (1-2 sentences)
2. Specific issues (bullet points)
3. Improved code
```

### Complete Example

```
System: You are a senior Python developer conducting code reviews. Be constructive 
and educational in your feedback.

User: Review the following Python function and suggest improvements for code 
readability, performance, and error handling.

Function:
def calc(x,y):
    return x/y

Provide your review as:
1. Summary (1-2 sentences)
2. Specific issues (bullet points)  
3. Improved code with comments
```

## Basic Techniques

### Zero-Shot Prompting

Ask the model to perform a task without examples. Works well for straightforward tasks.

```
Translate the following English text to Spanish:

"The weather is beautiful today."
```

**When to use**: Simple, well-defined tasks where the model likely has relevant training data.

**Limitations**: May not follow specific formats or styles without examples.

### Few-Shot Prompting

Provide examples to demonstrate the desired behavior.

```
Convert these sentences to past tense:

Input: I walk to the store.
Output: I walked to the store.

Input: She runs every morning.
Output: She ran every morning.

Input: They eat breakfast together.
Output:
```

**When to use**: 
- Tasks requiring specific format or style
- Classification with custom categories
- When zero-shot doesn't produce desired results

**Tips**:
- Use 2-5 examples (more isn't always better)
- Choose diverse, representative examples
- Order can matter - put most relevant examples last

### Instruction Following

Give clear, explicit instructions about what to do.

```
Summarize the following article in exactly 3 bullet points. Each bullet point 
should be one sentence and capture a key insight. Do not include any 
introductory text.

Article: [article text]
```

**Tips**:
- Be explicit about what to include AND exclude
- Specify length constraints
- Use imperative verbs (summarize, list, explain, compare)

## Structuring Prompts

### Using Delimiters

Separate different parts of your prompt clearly.

```
Analyze the customer feedback below and identify the main complaints.

---FEEDBACK START---
[customer feedback here]
---FEEDBACK END---

List the top 3 complaints in order of frequency.
```

Common delimiters:
- Triple quotes: """text"""
- XML tags: <text>content</text>
- Markdown: ```code```
- Custom markers: ---START--- / ---END---

### Numbered Steps

Break complex tasks into steps.

```
Process this customer inquiry by following these steps:

1. Identify the customer's primary concern
2. Determine if this requires technical support or billing
3. Draft a response addressing their concern
4. Include relevant next steps

Customer inquiry: [inquiry text]
```

### Role Assignment

Give the model a specific role or persona.

```
You are an experienced data scientist explaining concepts to a junior colleague. 
Use simple language, avoid jargon, and include practical examples.

Explain what overfitting is and how to prevent it.
```

**Effective roles**:
- Expert in specific domain
- Teacher/explainer
- Devil's advocate
- Editor/reviewer

## Output Control

### Specifying Format

```
# JSON output
Respond with a JSON object containing:
- "sentiment": "positive", "negative", or "neutral"
- "confidence": number between 0 and 1
- "key_phrases": array of up to 3 important phrases

# Markdown output
Format your response using Markdown with:
- H2 headers for main sections
- Bullet points for lists
- Code blocks for any code

# Structured text
Provide your analysis in this format:
SUMMARY: [one sentence]
PROS: [bullet list]
CONS: [bullet list]
RECOMMENDATION: [one sentence]
```

### Controlling Length

```
# Specific limits
Summarize in exactly 50 words.
Provide a brief response (2-3 sentences maximum).
List up to 5 key points.

# Relative limits
Keep your response concise.
Provide a comprehensive analysis.
Give a detailed explanation with examples.
```

### Controlling Style

```
# Tone
Respond in a professional, formal tone.
Use a friendly, conversational style.
Be direct and concise, avoiding unnecessary words.

# Audience
Explain this for a 10-year-old.
Write for a technical audience familiar with machine learning.
Assume the reader has no prior knowledge of the topic.
```

## Temperature and Parameters

### Temperature

Controls randomness in outputs (typically 0-2, default around 1).

**Low temperature (0-0.3)**:
- More deterministic, focused
- Good for: factual questions, code, structured outputs
- Example: "What is the capital of France?"

**Medium temperature (0.4-0.7)**:
- Balanced creativity and coherence
- Good for: general conversation, explanations
- Example: "Explain quantum computing"

**High temperature (0.8-1.2)**:
- More creative, varied
- Good for: brainstorming, creative writing
- Example: "Write a poem about technology"

### Other Parameters

**Max tokens**: Limit response length
```python
response = client.chat.completions.create(
    model="gpt-4",
    messages=messages,
    max_tokens=500  # Limit response length
)
```

**Top-p (nucleus sampling)**: Alternative to temperature
- Lower values = more focused
- Often used instead of temperature, not with it

**Stop sequences**: End generation at specific strings
```python
response = client.chat.completions.create(
    model="gpt-4",
    messages=messages,
    stop=["END", "\n\n"]  # Stop at these sequences
)
```

## Common Tasks

### Classification

```
Classify the following customer message into one of these categories:
- Billing Issue
- Technical Support
- Feature Request
- General Inquiry
- Complaint

Message: "I've been charged twice for my subscription this month"

Category:
```

### Extraction

```
Extract the following information from the text below:
- Person names
- Company names
- Dates
- Monetary amounts

If a field is not found, write "Not found".

Text: "John Smith from Acme Corp signed a $50,000 contract on March 15, 2024."

Extracted information:
```

### Summarization

```
Summarize the following article in 3 sentences. Focus on:
1. The main topic
2. Key findings or arguments
3. Implications or conclusions

Article:
[article text]

Summary:
```

### Transformation

```
Rewrite the following paragraph to:
- Use simpler vocabulary (8th grade reading level)
- Break long sentences into shorter ones
- Maintain the original meaning

Original:
[complex paragraph]

Simplified:
```

### Generation

```
Write a product description for an e-commerce website.

Product: Wireless Bluetooth Headphones
Key features:
- 30-hour battery life
- Active noise cancellation
- Comfortable over-ear design

Requirements:
- 50-75 words
- Highlight benefits, not just features
- Include a call to action

Description:
```

## Iteration Process

### 1. Start Simple

Begin with a basic prompt and see what you get.

```
Summarize this article: [article]
```

### 2. Identify Issues

What's wrong with the output?
- Too long/short?
- Wrong format?
- Missing information?
- Incorrect tone?

### 3. Add Constraints

Address issues by adding specific instructions.

```
Summarize this article in 3 bullet points, each under 20 words. 
Focus on actionable insights for business leaders.

[article]
```

### 4. Test Variations

Try different approaches:
- Rephrase instructions
- Add/remove examples
- Change the order of instructions
- Adjust temperature

### 5. Document What Works

Keep a record of effective prompts for reuse.

## Try This

1. **Zero-shot vs Few-shot**: Take a classification task and compare results with zero-shot prompting vs. 3 examples.

2. **Format Experimentation**: Ask for the same information in different formats (JSON, bullet points, paragraph) and compare.

3. **Temperature Testing**: Generate creative content at temperatures 0.3, 0.7, and 1.0. Observe the differences.

4. **Prompt Iteration**: Start with a simple prompt, identify issues, and iterate until you get desired output.

## Further Reading

- [Advanced Techniques](./advanced-techniques.md) for chain-of-thought and more
- [Patterns](./patterns/) for reusable prompt templates
- [Anti-patterns](./anti-patterns.md) for common mistakes to avoid
