# Cost Optimization for AI Systems

AI systems, especially those using LLM APIs, can become expensive quickly. This guide covers strategies for managing and optimizing costs.

## Understanding AI Costs

### LLM API Pricing

Typical pricing models (as of 2024):

| Model | Input (per 1M tokens) | Output (per 1M tokens) |
|-------|----------------------|------------------------|
| GPT-4o | $5.00 | $15.00 |
| GPT-4o-mini | $0.15 | $0.60 |
| Claude 3.5 Sonnet | $3.00 | $15.00 |
| Claude 3 Haiku | $0.25 | $1.25 |
| Gemini 1.5 Pro | $3.50 | $10.50 |
| Gemini 1.5 Flash | $0.075 | $0.30 |

### Cost Calculation

```python
class CostCalculator:
    PRICING = {
        "gpt-4o": {"input": 5.00, "output": 15.00},
        "gpt-4o-mini": {"input": 0.15, "output": 0.60},
        "claude-3-5-sonnet": {"input": 3.00, "output": 15.00},
        "claude-3-haiku": {"input": 0.25, "output": 1.25},
    }
    
    def calculate(self, model: str, input_tokens: int, 
                  output_tokens: int) -> float:
        rates = self.PRICING.get(model, {"input": 1.0, "output": 2.0})
        
        input_cost = (input_tokens / 1_000_000) * rates["input"]
        output_cost = (output_tokens / 1_000_000) * rates["output"]
        
        return input_cost + output_cost
    
    def estimate_monthly(self, model: str, requests_per_day: int,
                         avg_input_tokens: int, avg_output_tokens: int) -> float:
        daily_cost = self.calculate(
            model, 
            requests_per_day * avg_input_tokens,
            requests_per_day * avg_output_tokens
        )
        return daily_cost * 30

# Example
calc = CostCalculator()

# Single request cost
cost = calc.calculate("gpt-4o", input_tokens=1000, output_tokens=500)
print(f"Single request: ${cost:.4f}")

# Monthly estimate
monthly = calc.estimate_monthly(
    "gpt-4o",
    requests_per_day=10000,
    avg_input_tokens=1000,
    avg_output_tokens=500
)
print(f"Monthly estimate: ${monthly:.2f}")
```

## Cost Optimization Strategies

### 1. Model Selection

Choose the right model for the task.

```python
class SmartModelSelector:
    def __init__(self):
        self.task_models = {
            "simple_classification": "gpt-4o-mini",
            "simple_extraction": "gpt-4o-mini",
            "summarization": "gpt-4o-mini",
            "complex_reasoning": "gpt-4o",
            "code_generation": "gpt-4o",
            "creative_writing": "gpt-4o",
        }
    
    def select_model(self, task: str, complexity: str = "auto") -> str:
        if complexity == "simple":
            return "gpt-4o-mini"
        elif complexity == "complex":
            return "gpt-4o"
        else:
            return self.task_models.get(task, "gpt-4o-mini")
    
    def estimate_savings(self, task: str, requests: int,
                         avg_tokens: int) -> dict:
        cheap_model = "gpt-4o-mini"
        expensive_model = "gpt-4o"
        
        calc = CostCalculator()
        
        cheap_cost = calc.calculate(cheap_model, avg_tokens, avg_tokens // 2) * requests
        expensive_cost = calc.calculate(expensive_model, avg_tokens, avg_tokens // 2) * requests
        
        return {
            "cheap_model": cheap_model,
            "cheap_cost": cheap_cost,
            "expensive_model": expensive_model,
            "expensive_cost": expensive_cost,
            "savings": expensive_cost - cheap_cost,
            "savings_percent": (expensive_cost - cheap_cost) / expensive_cost * 100
        }
```

### 2. Caching

Cache responses to avoid redundant API calls.

```python
import hashlib
import redis
from typing import Optional

class LLMCache:
    def __init__(self, redis_client: redis.Redis, 
                 default_ttl: int = 3600):
        self.redis = redis_client
        self.default_ttl = default_ttl
        self.hits = 0
        self.misses = 0
    
    def _cache_key(self, prompt: str, model: str, params: dict) -> str:
        # Create deterministic key
        content = json.dumps({
            "prompt": prompt,
            "model": model,
            "temperature": params.get("temperature", 1),
            "max_tokens": params.get("max_tokens")
        }, sort_keys=True)
        return f"llm:{hashlib.sha256(content.encode()).hexdigest()}"
    
    def get(self, prompt: str, model: str, params: dict) -> Optional[str]:
        key = self._cache_key(prompt, model, params)
        cached = self.redis.get(key)
        
        if cached:
            self.hits += 1
            return cached.decode()
        
        self.misses += 1
        return None
    
    def set(self, prompt: str, model: str, params: dict, 
            response: str, ttl: int = None):
        # Only cache deterministic requests
        if params.get("temperature", 1) > 0:
            return
        
        key = self._cache_key(prompt, model, params)
        self.redis.setex(key, ttl or self.default_ttl, response)
    
    def get_stats(self) -> dict:
        total = self.hits + self.misses
        return {
            "hits": self.hits,
            "misses": self.misses,
            "hit_rate": self.hits / total if total > 0 else 0
        }

class CachedLLMClient:
    def __init__(self, client, cache: LLMCache):
        self.client = client
        self.cache = cache
    
    def generate(self, prompt: str, model: str = "gpt-4o", **params) -> str:
        # Check cache
        cached = self.cache.get(prompt, model, params)
        if cached:
            return cached
        
        # Generate
        response = self.client.chat.completions.create(
            model=model,
            messages=[{"role": "user", "content": prompt}],
            **params
        )
        result = response.choices[0].message.content
        
        # Cache
        self.cache.set(prompt, model, params, result)
        
        return result
```

### 3. Prompt Optimization

Reduce token usage through efficient prompts.

```python
class PromptOptimizer:
    def __init__(self):
        self.tokenizer = tiktoken.encoding_for_model("gpt-4o")
    
    def count_tokens(self, text: str) -> int:
        return len(self.tokenizer.encode(text))
    
    def optimize_prompt(self, prompt: str) -> str:
        optimizations = [
            self._remove_redundant_whitespace,
            self._shorten_instructions,
            self._remove_unnecessary_examples,
        ]
        
        for optimization in optimizations:
            prompt = optimization(prompt)
        
        return prompt
    
    def _remove_redundant_whitespace(self, text: str) -> str:
        # Remove extra whitespace
        import re
        text = re.sub(r'\n{3,}', '\n\n', text)
        text = re.sub(r' {2,}', ' ', text)
        return text.strip()
    
    def _shorten_instructions(self, text: str) -> str:
        # Replace verbose phrases with concise ones
        replacements = {
            "Please provide": "Provide",
            "I would like you to": "",
            "Can you please": "",
            "It would be great if you could": "",
            "Make sure to": "",
        }
        for old, new in replacements.items():
            text = text.replace(old, new)
        return text
    
    def _remove_unnecessary_examples(self, text: str) -> str:
        # If more than 3 examples, keep only 3
        # (Implementation depends on prompt structure)
        return text
    
    def compare(self, original: str, optimized: str) -> dict:
        original_tokens = self.count_tokens(original)
        optimized_tokens = self.count_tokens(optimized)
        
        return {
            "original_tokens": original_tokens,
            "optimized_tokens": optimized_tokens,
            "tokens_saved": original_tokens - optimized_tokens,
            "reduction_percent": (original_tokens - optimized_tokens) / original_tokens * 100
        }
```

### 4. Batching

Batch multiple requests to reduce overhead.

```python
import asyncio
from typing import List

class BatchProcessor:
    def __init__(self, client, batch_size: int = 10, 
                 max_wait_ms: int = 100):
        self.client = client
        self.batch_size = batch_size
        self.max_wait_ms = max_wait_ms
        self.queue = asyncio.Queue()
        self.results = {}
    
    async def process(self, prompt: str) -> str:
        # Create unique ID for this request
        request_id = str(uuid.uuid4())
        
        # Add to queue
        await self.queue.put((request_id, prompt))
        
        # Wait for result
        while request_id not in self.results:
            await asyncio.sleep(0.01)
        
        result = self.results.pop(request_id)
        return result
    
    async def batch_worker(self):
        while True:
            batch = []
            
            # Collect batch
            try:
                while len(batch) < self.batch_size:
                    item = await asyncio.wait_for(
                        self.queue.get(),
                        timeout=self.max_wait_ms / 1000
                    )
                    batch.append(item)
            except asyncio.TimeoutError:
                pass
            
            if not batch:
                continue
            
            # Process batch
            prompts = [p for _, p in batch]
            responses = await self._process_batch(prompts)
            
            # Store results
            for (request_id, _), response in zip(batch, responses):
                self.results[request_id] = response
    
    async def _process_batch(self, prompts: List[str]) -> List[str]:
        # Process all prompts concurrently
        tasks = [
            self.client.generate(prompt)
            for prompt in prompts
        ]
        return await asyncio.gather(*tasks)
```

### 5. Request Throttling

Control request rate to manage costs.

```python
import asyncio
from collections import deque
import time

class CostThrottler:
    def __init__(self, hourly_budget: float, 
                 cost_calculator: CostCalculator):
        self.hourly_budget = hourly_budget
        self.calculator = cost_calculator
        self.costs = deque()  # (timestamp, cost) pairs
    
    def _cleanup_old_costs(self):
        cutoff = time.time() - 3600  # 1 hour ago
        while self.costs and self.costs[0][0] < cutoff:
            self.costs.popleft()
    
    def get_current_spend(self) -> float:
        self._cleanup_old_costs()
        return sum(cost for _, cost in self.costs)
    
    def can_proceed(self, estimated_cost: float) -> bool:
        current = self.get_current_spend()
        return current + estimated_cost <= self.hourly_budget
    
    def record_cost(self, cost: float):
        self.costs.append((time.time(), cost))
    
    async def wait_for_budget(self, estimated_cost: float):
        while not self.can_proceed(estimated_cost):
            # Wait until oldest cost expires
            if self.costs:
                wait_time = self.costs[0][0] + 3600 - time.time()
                if wait_time > 0:
                    await asyncio.sleep(min(wait_time, 60))
            else:
                break

class ThrottledLLMClient:
    def __init__(self, client, throttler: CostThrottler):
        self.client = client
        self.throttler = throttler
    
    async def generate(self, prompt: str, model: str = "gpt-4o", 
                       **params) -> str:
        # Estimate cost
        estimated_tokens = len(prompt.split()) * 1.3  # Rough estimate
        estimated_cost = self.throttler.calculator.calculate(
            model, int(estimated_tokens), int(estimated_tokens * 0.5)
        )
        
        # Wait if over budget
        await self.throttler.wait_for_budget(estimated_cost)
        
        # Make request
        response = await self.client.generate(prompt, model, **params)
        
        # Record actual cost
        actual_cost = self.throttler.calculator.calculate(
            model, response.usage.prompt_tokens, response.usage.completion_tokens
        )
        self.throttler.record_cost(actual_cost)
        
        return response
```

### 6. Output Length Control

Limit output tokens to control costs.

```python
class OutputController:
    def __init__(self, client):
        self.client = client
    
    def generate_with_limit(self, prompt: str, max_output_tokens: int,
                            model: str = "gpt-4o") -> str:
        # Add instruction to be concise
        controlled_prompt = f"""{prompt}

Keep your response concise and under {max_output_tokens // 4} words."""
        
        response = self.client.chat.completions.create(
            model=model,
            messages=[{"role": "user", "content": controlled_prompt}],
            max_tokens=max_output_tokens
        )
        
        return response.choices[0].message.content
    
    def summarize_if_long(self, text: str, threshold: int = 1000) -> str:
        """Summarize long inputs before processing."""
        if len(text.split()) <= threshold:
            return text
        
        summary = self.client.chat.completions.create(
            model="gpt-4o-mini",  # Use cheap model for summarization
            messages=[{
                "role": "user",
                "content": f"Summarize this text, preserving key information:\n\n{text}"
            }],
            max_tokens=500
        )
        
        return summary.choices[0].message.content
```

## Cost Monitoring

### Budget Alerts

```python
class BudgetMonitor:
    def __init__(self, daily_budget: float, alerter):
        self.daily_budget = daily_budget
        self.alerter = alerter
        self.daily_spend = 0
        self.last_reset = datetime.now().date()
    
    def record_spend(self, amount: float):
        # Reset if new day
        today = datetime.now().date()
        if today > self.last_reset:
            self.daily_spend = 0
            self.last_reset = today
        
        self.daily_spend += amount
        
        # Check thresholds
        utilization = self.daily_spend / self.daily_budget
        
        if utilization >= 1.0:
            self.alerter.critical(
                f"Daily budget exceeded: ${self.daily_spend:.2f} / ${self.daily_budget:.2f}"
            )
        elif utilization >= 0.8:
            self.alerter.warning(
                f"80% of daily budget used: ${self.daily_spend:.2f} / ${self.daily_budget:.2f}"
            )
        elif utilization >= 0.5:
            self.alerter.info(
                f"50% of daily budget used: ${self.daily_spend:.2f} / ${self.daily_budget:.2f}"
            )
    
    def get_remaining_budget(self) -> float:
        return max(0, self.daily_budget - self.daily_spend)
```

### Cost Dashboard Metrics

```python
# Prometheus metrics for cost tracking
from prometheus_client import Counter, Gauge

COST_TOTAL = Counter(
    'ai_cost_dollars_total',
    'Total cost in dollars',
    ['model', 'task']
)

TOKENS_TOTAL = Counter(
    'ai_tokens_total',
    'Total tokens used',
    ['model', 'type']
)

BUDGET_REMAINING = Gauge(
    'ai_budget_remaining_dollars',
    'Remaining budget in dollars',
    ['period']
)

CACHE_SAVINGS = Counter(
    'ai_cache_savings_dollars',
    'Money saved by caching',
    ['model']
)

def record_request_cost(model: str, task: str, 
                        prompt_tokens: int, completion_tokens: int,
                        was_cached: bool):
    calc = CostCalculator()
    cost = calc.calculate(model, prompt_tokens, completion_tokens)
    
    if was_cached:
        CACHE_SAVINGS.labels(model=model).inc(cost)
    else:
        COST_TOTAL.labels(model=model, task=task).inc(cost)
        TOKENS_TOTAL.labels(model=model, type='prompt').inc(prompt_tokens)
        TOKENS_TOTAL.labels(model=model, type='completion').inc(completion_tokens)
```

## Cost Optimization Checklist

- [ ] **Model selection**: Use cheapest model that meets quality requirements
- [ ] **Caching**: Cache deterministic requests
- [ ] **Prompt optimization**: Minimize token usage in prompts
- [ ] **Output limits**: Set appropriate max_tokens
- [ ] **Batching**: Batch requests where possible
- [ ] **Throttling**: Implement budget-based throttling
- [ ] **Monitoring**: Track costs in real-time
- [ ] **Alerts**: Set up budget alerts
- [ ] **Review**: Regularly review and optimize

## Try This

1. **Implement caching**: Add a caching layer and measure savings
2. **Optimize prompts**: Reduce token count by 20% without quality loss
3. **Set up cost monitoring**: Create a dashboard tracking daily costs
4. **Compare models**: Test cheaper models on your tasks
