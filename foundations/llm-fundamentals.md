# LLM Fundamentals

Large Language Models (LLMs) have transformed AI capabilities, enabling natural language understanding and generation at unprecedented levels. This guide covers how LLMs work, their key concepts, and how to use them effectively.

## What Are LLMs?

LLMs are neural networks trained on massive amounts of text data to predict the next token in a sequence. Through this simple objective, they learn grammar, facts, reasoning patterns, and even coding abilities.

Key characteristics:
- **Scale**: Billions of parameters trained on trillions of tokens
- **Generative**: Produce text by predicting one token at a time
- **Few-shot learners**: Can perform new tasks with just a few examples
- **General purpose**: Single model handles many different tasks

## The Transformer Architecture

LLMs are built on the transformer architecture, introduced in the 2017 paper "Attention Is All You Need."

### Self-Attention

The core innovation of transformers. Each token attends to all other tokens, computing relevance scores.

```
Attention(Q, K, V) = softmax(QK^T / sqrt(d_k)) * V
```

Where:
- Q (Query): What am I looking for?
- K (Key): What do I contain?
- V (Value): What information do I provide?

This allows the model to capture relationships between any positions in the sequence, regardless of distance.

### Multi-Head Attention

Multiple attention mechanisms run in parallel, each learning different types of relationships (syntactic, semantic, positional, etc.).

```python
# Conceptually
head_1 = Attention(Q*W_q1, K*W_k1, V*W_v1)
head_2 = Attention(Q*W_q2, K*W_k2, V*W_v2)
...
output = Concat(head_1, head_2, ...) * W_o
```

### Transformer Block

A transformer block consists of:
1. Multi-head self-attention
2. Add & normalize (residual connection + layer norm)
3. Feed-forward network (two linear layers with activation)
4. Add & normalize

LLMs stack many of these blocks (GPT-3 has 96 layers).

### Positional Encoding

Since attention processes all positions in parallel, position information must be explicitly added. Methods include:
- Sinusoidal encodings (original transformer)
- Learned position embeddings
- Rotary Position Embeddings (RoPE) - used in modern LLMs

## Tokenization

LLMs don't process raw text; they work with tokens. Tokenization converts text into a sequence of integers.

### Subword Tokenization

Modern LLMs use subword tokenization (BPE, WordPiece, SentencePiece), which:
- Handles any text (no out-of-vocabulary words)
- Balances vocabulary size with sequence length
- Common words are single tokens; rare words are split

```python
# Example tokenization (conceptual)
"Hello, world!" -> ["Hello", ",", " world", "!"] -> [15496, 11, 995, 0]
"unhappiness" -> ["un", "happiness"] -> [403, 42066]
```

### Token Limits

Each model has a maximum context length (number of tokens it can process):
- GPT-3.5: 4K-16K tokens
- GPT-4: 8K-128K tokens
- Claude: 100K-200K tokens

Understanding tokenization helps you:
- Estimate costs (pricing is per token)
- Manage context length
- Understand model behavior (tokens ≠ words)

```python
# Rough estimate: 1 token ≈ 4 characters or 0.75 words in English
# But varies significantly by language and content
```

## Training Paradigms

### Pretraining

The model learns from massive text corpora by predicting the next token. This phase:
- Requires enormous compute (millions of dollars)
- Uses trillions of tokens from the internet, books, code
- Results in a base model with broad knowledge

### Fine-tuning

Adapts the pretrained model to specific tasks or behaviors:

**Supervised Fine-tuning (SFT)**: Train on examples of desired input-output pairs.

**Instruction Tuning**: Fine-tune on diverse instruction-following examples to make the model helpful.

### RLHF (Reinforcement Learning from Human Feedback)

Aligns the model with human preferences:
1. Collect human comparisons of model outputs
2. Train a reward model to predict human preferences
3. Use RL to optimize the LLM against the reward model

This is how models like ChatGPT become helpful, harmless, and honest.

### RAG (Retrieval-Augmented Generation)

Instead of relying solely on knowledge encoded in weights, RAG retrieves relevant information at inference time:
1. Query a knowledge base (vector database)
2. Include retrieved context in the prompt
3. Model generates response using the context

Benefits:
- Up-to-date information
- Reduced hallucination
- Verifiable sources
- Domain-specific knowledge without fine-tuning

## Using LLMs

### The Prompt

The prompt is your input to the model. It typically includes:

**System Message**: Sets the model's behavior, role, and constraints.
```
You are a helpful coding assistant. You write clean, well-documented Python code.
```

**User Message**: The actual request or question.
```
Write a function to calculate the Fibonacci sequence.
```

**Assistant Message**: Previous model responses (for multi-turn conversations).

### Key Parameters

**Temperature**: Controls randomness. Lower (0-0.3) for factual/deterministic tasks; higher (0.7-1.0) for creative tasks.

**Top-p (Nucleus Sampling)**: Only considers tokens whose cumulative probability exceeds p. Alternative to temperature.

**Max Tokens**: Maximum length of the response.

**Stop Sequences**: Strings that signal the model to stop generating.

```python
response = client.chat.completions.create(
    model="gpt-4",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "Explain quantum computing briefly."}
    ],
    temperature=0.7,
    max_tokens=500
)
```

### Prompting Strategies

**Zero-shot**: Ask directly without examples.
```
Classify this review as positive or negative: "Great product, fast shipping!"
```

**Few-shot**: Provide examples before the actual task.
```
Classify these reviews:
Review: "Terrible quality" -> Negative
Review: "Love it!" -> Positive
Review: "Fast shipping, great product!" -> ?
```

**Chain-of-Thought**: Ask the model to reason step by step.
```
Solve this problem step by step: If a train travels 120 miles in 2 hours...
```

We cover prompting in detail in the prompt-engineering section.

## Understanding Model Behavior

### Hallucinations

LLMs can generate plausible-sounding but incorrect information. They don't "know" what they know.

**Causes**:
- Training data contained errors
- Model generalizes incorrectly
- No grounding in external truth

**Mitigation**:
- Use RAG for factual queries
- Ask for sources/citations
- Verify important claims
- Use lower temperature for factual tasks

### Context Window

The model can only "see" text within its context window. It has no memory between conversations unless you include previous messages.

**Implications**:
- Long documents may need to be chunked
- Important information should be positioned strategically
- Conversation history consumes context space

### Biases

LLMs reflect biases in their training data. They may:
- Perpetuate stereotypes
- Have cultural blind spots
- Favor certain viewpoints

Always review outputs for bias, especially in sensitive applications.

## Common Use Cases

### Text Generation
- Content creation
- Code generation
- Creative writing
- Summarization

### Analysis
- Sentiment analysis
- Classification
- Entity extraction
- Question answering

### Transformation
- Translation
- Paraphrasing
- Format conversion
- Code conversion

### Conversation
- Chatbots
- Customer support
- Tutoring
- Brainstorming

## Choosing a Model

Consider these factors:

**Capability**: Does the model handle your task well? Test with representative examples.

**Context Length**: How much text do you need to process at once?

**Cost**: Pricing varies significantly. Balance capability with budget.

**Latency**: How fast do you need responses?

**Privacy**: Can you send your data to external APIs? Consider on-premise options.

**Customization**: Do you need fine-tuning capabilities?

### Model Comparison (as of 2024)

| Model | Strengths | Context | Best For |
|-------|-----------|---------|----------|
| GPT-4 | Reasoning, coding, broad knowledge | 128K | Complex tasks, coding |
| Claude | Long context, safety, analysis | 200K | Document analysis, safety-critical |
| Gemini | Multimodal, Google integration | 1M+ | Multimodal tasks |
| Llama | Open source, customizable | 8K-128K | On-premise, fine-tuning |

## Costs and Optimization

### Token-Based Pricing

Most APIs charge per token (input + output). Typical ranges:
- Input: $0.001-0.03 per 1K tokens
- Output: $0.002-0.06 per 1K tokens

### Cost Optimization

**Prompt Engineering**: Shorter, more efficient prompts reduce costs.

**Caching**: Cache responses for repeated queries.

**Model Selection**: Use smaller/cheaper models when possible.

**Batching**: Process multiple requests together when latency allows.

**Output Limits**: Set appropriate max_tokens to avoid overly long responses.

```python
# Example: Use cheaper model for simple tasks
if is_simple_query(query):
    model = "gpt-3.5-turbo"  # Cheaper
else:
    model = "gpt-4"  # More capable
```

## Try This

1. **Tokenization Exploration**: Use a tokenizer (tiktoken for OpenAI, or Hugging Face tokenizers) to see how different texts are tokenized. Compare English vs. code vs. other languages.

2. **Temperature Experiment**: Generate responses to the same prompt with temperatures 0, 0.5, and 1.0. Observe how outputs differ.

3. **Context Window Test**: Test how a model handles information at different positions in a long context. Does it recall information from the beginning as well as the end?

4. **Hallucination Detection**: Ask the model about obscure topics or made-up entities. Observe when it confidently generates incorrect information.

## Further Reading

- "Attention Is All You Need" - Original transformer paper
- OpenAI's GPT-4 Technical Report
- Anthropic's Constitutional AI paper
- Hugging Face NLP Course (free)
- Andrej Karpathy's "Let's build GPT" YouTube video
- "What Is ChatGPT Doing... and Why Does It Work?" by Stephen Wolfram
