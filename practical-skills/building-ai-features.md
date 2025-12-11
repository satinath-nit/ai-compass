# Building AI Features

This guide covers the end-to-end process of implementing AI features in applications, from initial design through deployment.

## Feature Development Lifecycle

### 1. Define the Problem

Before writing code, clearly define:

**What problem are you solving?**
```
Bad:  "Add AI to our app"
Good: "Help users find relevant products by understanding natural language queries"
```

**What does success look like?**
```
- Users find products 30% faster
- Support tickets for "can't find product" decrease by 50%
- User satisfaction scores improve
```

**What are the constraints?**
```
- Response time < 2 seconds
- Cost < $0.01 per query
- Must work in 5 languages
- Cannot expose customer PII to external APIs
```

### 2. Choose the Right Approach

| Approach | When to Use | Complexity |
|----------|-------------|------------|
| Direct prompting | Simple, well-defined tasks | Low |
| Few-shot prompting | Need specific format/style | Low |
| RAG | Need access to private/current data | Medium |
| Fine-tuning | Need consistent specialized behavior | High |
| Agents | Complex multi-step tasks | High |

**Decision framework:**
```
Can a simple prompt solve it? → Yes → Direct prompting
                              → No  → Do you need external data?
                                        → Yes → RAG
                                        → No  → Do you need actions?
                                                  → Yes → Tools/Agents
                                                  → No  → Fine-tuning or better prompts
```

### 3. Prototype Quickly

Start with the simplest implementation that could work.

```python
# Prototype: Product search with natural language
def search_products_v1(query: str) -> list:
    """Quick prototype - just call the API."""
    response = client.chat.completions.create(
        model="gpt-4o-mini",  # Start cheap
        messages=[
            {
                "role": "system",
                "content": "Extract product search keywords from the user query. Return as JSON: {\"keywords\": [...], \"category\": \"...\"}"
            },
            {"role": "user", "content": query}
        ]
    )
    
    search_params = json.loads(response.choices[0].message.content)
    return product_db.search(**search_params)
```

### 4. Iterate Based on Feedback

Test with real queries and improve:

```python
# V2: Add examples and better error handling
def search_products_v2(query: str) -> list:
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {
                "role": "system",
                "content": """Extract product search parameters from natural language queries.

Examples:
"red running shoes under $100" → {"keywords": ["running shoes"], "color": "red", "max_price": 100}
"comfortable office chair for back pain" → {"keywords": ["office chair", "ergonomic"], "features": ["back support"]}

Return valid JSON only."""
            },
            {"role": "user", "content": query}
        ],
        response_format={"type": "json_object"}
    )
    
    try:
        search_params = json.loads(response.choices[0].message.content)
        return product_db.search(**search_params)
    except json.JSONDecodeError:
        # Fallback to basic keyword search
        return product_db.keyword_search(query)
```

## Implementation Patterns

### Pattern 1: Simple API Integration

For straightforward LLM calls.

```python
from openai import OpenAI
from tenacity import retry, stop_after_attempt, wait_exponential

client = OpenAI()

class LLMService:
    def __init__(self, model: str = "gpt-4o-mini"):
        self.model = model
        self.client = OpenAI()
    
    @retry(stop=stop_after_attempt(3), wait=wait_exponential(min=1, max=10))
    def generate(self, prompt: str, system: str = None, **kwargs) -> str:
        messages = []
        if system:
            messages.append({"role": "system", "content": system})
        messages.append({"role": "user", "content": prompt})
        
        response = self.client.chat.completions.create(
            model=self.model,
            messages=messages,
            **kwargs
        )
        
        return response.choices[0].message.content
    
    def generate_json(self, prompt: str, system: str = None) -> dict:
        response = self.generate(
            prompt, 
            system, 
            response_format={"type": "json_object"}
        )
        return json.loads(response)
```

### Pattern 2: Prompt Templates

Manage prompts separately from code.

```python
from string import Template
from pathlib import Path

class PromptManager:
    def __init__(self, prompts_dir: str = "prompts"):
        self.prompts_dir = Path(prompts_dir)
        self._cache = {}
    
    def get(self, name: str, **variables) -> str:
        if name not in self._cache:
            path = self.prompts_dir / f"{name}.txt"
            self._cache[name] = Template(path.read_text())
        
        return self._cache[name].safe_substitute(**variables)

# prompts/summarize.txt
"""
Summarize the following ${content_type} for a ${audience}.

Requirements:
- Length: ${length}
- Focus on: ${focus}

Content:
${content}
"""

# Usage
prompts = PromptManager()
prompt = prompts.get(
    "summarize",
    content_type="article",
    audience="technical team",
    length="2-3 sentences",
    focus="key technical decisions",
    content=article_text
)
```

### Pattern 3: Structured Outputs

Ensure reliable, parseable responses.

```python
from pydantic import BaseModel
from typing import List, Optional

class ProductSearchParams(BaseModel):
    keywords: List[str]
    category: Optional[str] = None
    min_price: Optional[float] = None
    max_price: Optional[float] = None
    features: Optional[List[str]] = None

def extract_search_params(query: str) -> ProductSearchParams:
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {
                "role": "system",
                "content": f"Extract search parameters from the query. Return JSON matching this schema: {ProductSearchParams.model_json_schema()}"
            },
            {"role": "user", "content": query}
        ],
        response_format={"type": "json_object"}
    )
    
    data = json.loads(response.choices[0].message.content)
    return ProductSearchParams(**data)
```

### Pattern 4: Caching

Reduce costs and latency with caching.

```python
import hashlib
from functools import lru_cache
import redis

class CachedLLM:
    def __init__(self, redis_client: redis.Redis, ttl: int = 3600):
        self.redis = redis_client
        self.ttl = ttl
        self.client = OpenAI()
    
    def _cache_key(self, model: str, messages: list) -> str:
        content = json.dumps({"model": model, "messages": messages}, sort_keys=True)
        return f"llm:{hashlib.sha256(content.encode()).hexdigest()}"
    
    def generate(self, model: str, messages: list, **kwargs) -> str:
        # Check cache
        cache_key = self._cache_key(model, messages)
        cached = self.redis.get(cache_key)
        if cached:
            return cached.decode()
        
        # Generate
        response = self.client.chat.completions.create(
            model=model,
            messages=messages,
            **kwargs
        )
        result = response.choices[0].message.content
        
        # Cache
        self.redis.setex(cache_key, self.ttl, result)
        
        return result
```

### Pattern 5: Fallback Chains

Handle failures gracefully.

```python
class LLMWithFallback:
    def __init__(self):
        self.primary = OpenAI()
        self.fallback_models = ["gpt-4o-mini", "gpt-3.5-turbo"]
    
    def generate(self, messages: list, preferred_model: str = "gpt-4o") -> str:
        models_to_try = [preferred_model] + self.fallback_models
        
        for model in models_to_try:
            try:
                response = self.primary.chat.completions.create(
                    model=model,
                    messages=messages,
                    timeout=30
                )
                return response.choices[0].message.content
            except Exception as e:
                logger.warning(f"Model {model} failed: {e}")
                continue
        
        raise RuntimeError("All models failed")
```

## Building RAG Features

### Basic RAG Implementation

```python
class RAGFeature:
    def __init__(self, vector_store, llm_client):
        self.vector_store = vector_store
        self.llm = llm_client
    
    def answer(self, question: str) -> dict:
        # Retrieve relevant documents
        docs = self.vector_store.search(question, top_k=5)
        
        # Build context
        context = "\n\n".join([
            f"[Source: {doc.metadata['source']}]\n{doc.content}"
            for doc in docs
        ])
        
        # Generate answer
        response = self.llm.chat.completions.create(
            model="gpt-4o",
            messages=[
                {
                    "role": "system",
                    "content": """Answer questions based on the provided context.
If the answer isn't in the context, say "I don't have information about that."
Always cite your sources."""
                },
                {
                    "role": "user",
                    "content": f"Context:\n{context}\n\nQuestion: {question}"
                }
            ]
        )
        
        return {
            "answer": response.choices[0].message.content,
            "sources": [doc.metadata['source'] for doc in docs]
        }
```

### Production RAG

```python
class ProductionRAG:
    def __init__(self, config):
        self.retriever = HybridRetriever(config)
        self.reranker = CrossEncoderReranker(config)
        self.llm = LLMWithFallback()
        self.cache = ResponseCache(config)
    
    async def answer(self, question: str, user_context: dict = None) -> dict:
        # Check cache
        cached = await self.cache.get(question)
        if cached:
            return cached
        
        # Retrieve with hybrid search
        candidates = await self.retriever.search(
            question,
            filters=self._build_filters(user_context),
            top_k=20
        )
        
        # Rerank
        reranked = self.reranker.rerank(question, candidates, top_k=5)
        
        # Generate with streaming
        context = self._format_context(reranked)
        
        response = await self.llm.generate_stream(
            messages=self._build_messages(question, context),
            model="gpt-4o"
        )
        
        result = {
            "answer": response,
            "sources": [doc.metadata for doc in reranked],
            "confidence": self._calculate_confidence(reranked)
        }
        
        # Cache successful responses
        if result["confidence"] > 0.7:
            await self.cache.set(question, result)
        
        return result
```

## Error Handling

### Comprehensive Error Handling

```python
from enum import Enum
from dataclasses import dataclass

class ErrorType(Enum):
    RATE_LIMIT = "rate_limit"
    TIMEOUT = "timeout"
    INVALID_RESPONSE = "invalid_response"
    CONTENT_FILTER = "content_filter"
    UNKNOWN = "unknown"

@dataclass
class LLMError:
    type: ErrorType
    message: str
    retryable: bool
    original_error: Exception = None

class RobustLLMClient:
    def generate(self, messages: list, **kwargs) -> str:
        try:
            response = self.client.chat.completions.create(
                model=kwargs.get("model", "gpt-4o"),
                messages=messages,
                **kwargs
            )
            return self._validate_response(response)
        
        except openai.RateLimitError as e:
            raise LLMError(
                type=ErrorType.RATE_LIMIT,
                message="Rate limit exceeded",
                retryable=True,
                original_error=e
            )
        
        except openai.APITimeoutError as e:
            raise LLMError(
                type=ErrorType.TIMEOUT,
                message="Request timed out",
                retryable=True,
                original_error=e
            )
        
        except openai.BadRequestError as e:
            if "content_filter" in str(e):
                raise LLMError(
                    type=ErrorType.CONTENT_FILTER,
                    message="Content was filtered",
                    retryable=False,
                    original_error=e
                )
            raise
        
        except Exception as e:
            raise LLMError(
                type=ErrorType.UNKNOWN,
                message=str(e),
                retryable=False,
                original_error=e
            )
    
    def _validate_response(self, response) -> str:
        content = response.choices[0].message.content
        
        if not content or content.strip() == "":
            raise LLMError(
                type=ErrorType.INVALID_RESPONSE,
                message="Empty response",
                retryable=True
            )
        
        return content
```

## Testing During Development

### Unit Testing Prompts

```python
import pytest

class TestProductSearch:
    def test_extracts_keywords(self):
        result = extract_search_params("red running shoes")
        assert "running shoes" in result.keywords or "shoes" in result.keywords
    
    def test_extracts_price_range(self):
        result = extract_search_params("laptop under $1000")
        assert result.max_price == 1000
    
    def test_handles_complex_query(self):
        result = extract_search_params(
            "comfortable ergonomic office chair with lumbar support under $500"
        )
        assert result.max_price == 500
        assert any("ergonomic" in k or "office chair" in k for k in result.keywords)
    
    def test_handles_empty_query(self):
        result = extract_search_params("")
        assert result.keywords == [] or result.keywords is None
```

### Integration Testing

```python
@pytest.mark.integration
class TestRAGIntegration:
    @pytest.fixture
    def rag_system(self):
        return RAGFeature(
            vector_store=TestVectorStore(),
            llm_client=OpenAI()
        )
    
    def test_answers_from_context(self, rag_system):
        # Add test document
        rag_system.vector_store.add({
            "content": "The company was founded in 2020 by Jane Smith.",
            "metadata": {"source": "about.md"}
        })
        
        result = rag_system.answer("When was the company founded?")
        
        assert "2020" in result["answer"]
        assert "about.md" in result["sources"]
    
    def test_admits_ignorance(self, rag_system):
        result = rag_system.answer("What is the meaning of life?")
        
        assert "don't have information" in result["answer"].lower()
```

## Deployment Checklist

Before deploying an AI feature:

- [ ] **Functionality**: Feature works for expected inputs
- [ ] **Edge cases**: Handles empty, long, and malformed inputs
- [ ] **Error handling**: Graceful degradation when LLM fails
- [ ] **Performance**: Meets latency requirements
- [ ] **Cost**: Within budget per request
- [ ] **Security**: No prompt injection vulnerabilities
- [ ] **Privacy**: PII handled appropriately
- [ ] **Monitoring**: Logging and metrics in place
- [ ] **Fallbacks**: Backup behavior when AI unavailable

## Try This

1. **Build a simple feature**: Implement a text summarizer with proper error handling
2. **Add caching**: Implement response caching to reduce costs
3. **Create a RAG system**: Build Q&A over a set of documents
4. **Test thoroughly**: Write unit and integration tests for your feature
