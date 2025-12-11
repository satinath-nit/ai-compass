# Observability for AI Applications

Observability is crucial for understanding, debugging, and improving AI systems in production. This guide covers logging, monitoring, and tracing for LLM-based applications.

## Why Observability Matters

AI systems are:
- **Non-deterministic**: Same input can produce different outputs
- **Expensive**: Each call costs money
- **Slow**: Latency affects user experience
- **Opaque**: Hard to understand why outputs are what they are

Good observability helps you:
- Debug issues quickly
- Optimize costs
- Improve quality over time
- Detect problems before users do

## The Three Pillars

### 1. Logging

Capture what happened.

```python
import logging
import json
from datetime import datetime

class LLMLogger:
    def __init__(self, service_name: str):
        self.logger = logging.getLogger(service_name)
        self.logger.setLevel(logging.INFO)
    
    def log_request(self, request_id: str, model: str, messages: list, 
                    params: dict):
        self.logger.info(json.dumps({
            "event": "llm_request",
            "request_id": request_id,
            "timestamp": datetime.utcnow().isoformat(),
            "model": model,
            "message_count": len(messages),
            "params": params,
            # Don't log full messages in production (PII, cost)
            "prompt_preview": messages[-1]["content"][:100] if messages else None
        }))
    
    def log_response(self, request_id: str, response: str, 
                     tokens_used: dict, latency_ms: float):
        self.logger.info(json.dumps({
            "event": "llm_response",
            "request_id": request_id,
            "timestamp": datetime.utcnow().isoformat(),
            "response_length": len(response),
            "tokens": tokens_used,
            "latency_ms": latency_ms,
            "response_preview": response[:100]
        }))
    
    def log_error(self, request_id: str, error: Exception, context: dict):
        self.logger.error(json.dumps({
            "event": "llm_error",
            "request_id": request_id,
            "timestamp": datetime.utcnow().isoformat(),
            "error_type": type(error).__name__,
            "error_message": str(error),
            "context": context
        }))
```

### 2. Metrics

Measure what matters.

```python
from prometheus_client import Counter, Histogram, Gauge

# Request metrics
llm_requests_total = Counter(
    'llm_requests_total',
    'Total LLM requests',
    ['model', 'status']
)

llm_latency_seconds = Histogram(
    'llm_latency_seconds',
    'LLM request latency',
    ['model'],
    buckets=[0.1, 0.5, 1, 2, 5, 10, 30]
)

# Token metrics
llm_tokens_used = Counter(
    'llm_tokens_used_total',
    'Total tokens used',
    ['model', 'type']  # type: prompt, completion
)

# Cost metrics
llm_cost_dollars = Counter(
    'llm_cost_dollars_total',
    'Total cost in dollars',
    ['model']
)

# Quality metrics
llm_quality_score = Histogram(
    'llm_quality_score',
    'Response quality scores',
    ['model', 'task'],
    buckets=[1, 2, 3, 4, 5]
)

class MetricsCollector:
    def record_request(self, model: str, status: str, latency: float,
                       prompt_tokens: int, completion_tokens: int):
        llm_requests_total.labels(model=model, status=status).inc()
        llm_latency_seconds.labels(model=model).observe(latency)
        llm_tokens_used.labels(model=model, type='prompt').inc(prompt_tokens)
        llm_tokens_used.labels(model=model, type='completion').inc(completion_tokens)
        
        # Calculate cost (example rates)
        cost = self.calculate_cost(model, prompt_tokens, completion_tokens)
        llm_cost_dollars.labels(model=model).inc(cost)
    
    def calculate_cost(self, model: str, prompt_tokens: int, 
                       completion_tokens: int) -> float:
        rates = {
            "gpt-4o": {"prompt": 0.005, "completion": 0.015},
            "gpt-4o-mini": {"prompt": 0.00015, "completion": 0.0006},
        }
        rate = rates.get(model, {"prompt": 0.001, "completion": 0.002})
        return (prompt_tokens * rate["prompt"] + 
                completion_tokens * rate["completion"]) / 1000
```

### 3. Tracing

Understand the flow.

```python
from opentelemetry import trace
from opentelemetry.trace import Status, StatusCode

tracer = trace.get_tracer(__name__)

class TracedLLMClient:
    def __init__(self, client):
        self.client = client
    
    def generate(self, messages: list, **kwargs):
        with tracer.start_as_current_span("llm_generate") as span:
            # Add attributes
            span.set_attribute("llm.model", kwargs.get("model", "default"))
            span.set_attribute("llm.message_count", len(messages))
            span.set_attribute("llm.temperature", kwargs.get("temperature", 1.0))
            
            try:
                # Make the call
                with tracer.start_span("llm_api_call"):
                    response = self.client.chat.completions.create(
                        messages=messages,
                        **kwargs
                    )
                
                # Record response info
                span.set_attribute("llm.prompt_tokens", response.usage.prompt_tokens)
                span.set_attribute("llm.completion_tokens", response.usage.completion_tokens)
                span.set_attribute("llm.response_length", len(response.choices[0].message.content))
                
                return response
                
            except Exception as e:
                span.set_status(Status(StatusCode.ERROR, str(e)))
                span.record_exception(e)
                raise

# Trace a full RAG pipeline
def traced_rag_query(question: str):
    with tracer.start_as_current_span("rag_query") as span:
        span.set_attribute("question", question[:100])
        
        # Retrieval
        with tracer.start_span("retrieval"):
            docs = retriever.search(question)
            span.set_attribute("docs_retrieved", len(docs))
        
        # Generation
        with tracer.start_span("generation"):
            response = llm.generate(build_prompt(question, docs))
        
        return response
```

## Implementing Observability

### Instrumented LLM Client

```python
import time
import uuid
from dataclasses import dataclass
from typing import Optional

@dataclass
class RequestMetadata:
    request_id: str
    model: str
    start_time: float
    prompt_tokens: int = 0
    completion_tokens: int = 0
    latency_ms: float = 0
    status: str = "pending"
    error: Optional[str] = None

class ObservableLLMClient:
    def __init__(self, client, logger, metrics):
        self.client = client
        self.logger = logger
        self.metrics = metrics
    
    def generate(self, messages: list, **kwargs) -> str:
        # Create request metadata
        metadata = RequestMetadata(
            request_id=str(uuid.uuid4()),
            model=kwargs.get("model", "gpt-4o"),
            start_time=time.time()
        )
        
        # Log request
        self.logger.log_request(
            request_id=metadata.request_id,
            model=metadata.model,
            messages=messages,
            params=kwargs
        )
        
        try:
            # Make API call
            response = self.client.chat.completions.create(
                messages=messages,
                **kwargs
            )
            
            # Update metadata
            metadata.prompt_tokens = response.usage.prompt_tokens
            metadata.completion_tokens = response.usage.completion_tokens
            metadata.latency_ms = (time.time() - metadata.start_time) * 1000
            metadata.status = "success"
            
            # Log response
            content = response.choices[0].message.content
            self.logger.log_response(
                request_id=metadata.request_id,
                response=content,
                tokens_used={
                    "prompt": metadata.prompt_tokens,
                    "completion": metadata.completion_tokens
                },
                latency_ms=metadata.latency_ms
            )
            
            # Record metrics
            self.metrics.record_request(
                model=metadata.model,
                status="success",
                latency=metadata.latency_ms / 1000,
                prompt_tokens=metadata.prompt_tokens,
                completion_tokens=metadata.completion_tokens
            )
            
            return content
            
        except Exception as e:
            metadata.status = "error"
            metadata.error = str(e)
            metadata.latency_ms = (time.time() - metadata.start_time) * 1000
            
            self.logger.log_error(
                request_id=metadata.request_id,
                error=e,
                context={"model": metadata.model}
            )
            
            self.metrics.record_request(
                model=metadata.model,
                status="error",
                latency=metadata.latency_ms / 1000,
                prompt_tokens=0,
                completion_tokens=0
            )
            
            raise
```

### Dashboard Queries

**Grafana/Prometheus queries:**

```promql
# Request rate by model
rate(llm_requests_total[5m])

# Error rate
rate(llm_requests_total{status="error"}[5m]) / rate(llm_requests_total[5m])

# P95 latency
histogram_quantile(0.95, rate(llm_latency_seconds_bucket[5m]))

# Cost per hour
increase(llm_cost_dollars_total[1h])

# Tokens per request
rate(llm_tokens_used_total[5m]) / rate(llm_requests_total[5m])
```

### Alerting Rules

```yaml
groups:
  - name: llm_alerts
    rules:
      - alert: HighLLMErrorRate
        expr: rate(llm_requests_total{status="error"}[5m]) / rate(llm_requests_total[5m]) > 0.05
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High LLM error rate"
          description: "Error rate is {{ $value | humanizePercentage }}"
      
      - alert: HighLLMLatency
        expr: histogram_quantile(0.95, rate(llm_latency_seconds_bucket[5m])) > 10
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High LLM latency"
          description: "P95 latency is {{ $value }}s"
      
      - alert: HighLLMCost
        expr: increase(llm_cost_dollars_total[1h]) > 100
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High LLM cost"
          description: "Spent ${{ $value }} in the last hour"
```

## Quality Monitoring

### Automated Quality Checks

```python
class QualityMonitor:
    def __init__(self, sample_rate: float = 0.01):
        self.sample_rate = sample_rate
        self.judge = LLMJudge()
    
    def should_evaluate(self) -> bool:
        return random.random() < self.sample_rate
    
    async def evaluate_async(self, request: str, response: str, 
                             task_type: str):
        if not self.should_evaluate():
            return
        
        # Run evaluation in background
        asyncio.create_task(self._evaluate(request, response, task_type))
    
    async def _evaluate(self, request: str, response: str, task_type: str):
        try:
            scores = await self.judge.evaluate_async(
                question=request,
                response=response,
                criteria=self._get_criteria(task_type)
            )
            
            # Record metrics
            for criterion, score_data in scores.items():
                llm_quality_score.labels(
                    model="gpt-4o",
                    task=task_type
                ).observe(score_data["score"])
            
            # Alert on low quality
            avg_score = sum(s["score"] for s in scores.values()) / len(scores)
            if avg_score < 2.5:
                await self._alert_low_quality(request, response, scores)
                
        except Exception as e:
            logging.error(f"Quality evaluation failed: {e}")
    
    def _get_criteria(self, task_type: str) -> dict:
        criteria_map = {
            "qa": {
                "relevance": "Does the response answer the question?",
                "accuracy": "Is the information correct?",
                "completeness": "Is the answer complete?"
            },
            "summarization": {
                "accuracy": "Does it capture the main points?",
                "conciseness": "Is it appropriately brief?",
                "coherence": "Is it well-organized?"
            }
        }
        return criteria_map.get(task_type, {"quality": "Overall quality"})
```

### Feedback Collection

```python
class FeedbackCollector:
    def __init__(self, storage):
        self.storage = storage
    
    def record_feedback(self, request_id: str, feedback_type: str,
                        feedback_value: any, user_id: str = None):
        self.storage.save({
            "request_id": request_id,
            "feedback_type": feedback_type,
            "feedback_value": feedback_value,
            "user_id": user_id,
            "timestamp": datetime.utcnow().isoformat()
        })
        
        # Update metrics
        if feedback_type == "thumbs":
            feedback_counter.labels(
                type="thumbs",
                value="up" if feedback_value else "down"
            ).inc()
        elif feedback_type == "rating":
            feedback_rating.observe(feedback_value)
    
    def get_feedback_summary(self, time_range: str = "24h") -> dict:
        feedbacks = self.storage.query(time_range=time_range)
        
        return {
            "total": len(feedbacks),
            "thumbs_up": sum(1 for f in feedbacks if f["feedback_type"] == "thumbs" and f["feedback_value"]),
            "thumbs_down": sum(1 for f in feedbacks if f["feedback_type"] == "thumbs" and not f["feedback_value"]),
            "avg_rating": sum(f["feedback_value"] for f in feedbacks if f["feedback_type"] == "rating") / len([f for f in feedbacks if f["feedback_type"] == "rating"]) if feedbacks else 0
        }
```

## Cost Tracking

```python
class CostTracker:
    # Pricing per 1K tokens (example rates)
    PRICING = {
        "gpt-4o": {"prompt": 0.005, "completion": 0.015},
        "gpt-4o-mini": {"prompt": 0.00015, "completion": 0.0006},
        "gpt-4-turbo": {"prompt": 0.01, "completion": 0.03},
        "claude-3-5-sonnet": {"prompt": 0.003, "completion": 0.015},
    }
    
    def __init__(self):
        self.daily_costs = defaultdict(float)
        self.daily_limit = 100.0  # $100/day default
    
    def calculate_cost(self, model: str, prompt_tokens: int, 
                       completion_tokens: int) -> float:
        rates = self.PRICING.get(model, {"prompt": 0.01, "completion": 0.03})
        return (prompt_tokens * rates["prompt"] + 
                completion_tokens * rates["completion"]) / 1000
    
    def record_usage(self, model: str, prompt_tokens: int, 
                     completion_tokens: int):
        cost = self.calculate_cost(model, prompt_tokens, completion_tokens)
        today = datetime.utcnow().date().isoformat()
        self.daily_costs[today] += cost
        
        # Check limit
        if self.daily_costs[today] > self.daily_limit:
            self._alert_cost_limit_exceeded(today, self.daily_costs[today])
        
        return cost
    
    def get_daily_report(self, date: str = None) -> dict:
        date = date or datetime.utcnow().date().isoformat()
        return {
            "date": date,
            "total_cost": self.daily_costs.get(date, 0),
            "limit": self.daily_limit,
            "utilization": self.daily_costs.get(date, 0) / self.daily_limit
        }
```

## Best Practices

### What to Log

**Always log:**
- Request ID (for correlation)
- Model used
- Token counts
- Latency
- Errors with context

**Consider logging:**
- Prompt previews (truncated)
- Response previews (truncated)
- User context (anonymized)

**Never log:**
- Full prompts with PII
- API keys or secrets
- Sensitive user data

### Retention Policies

```python
RETENTION_POLICIES = {
    "request_logs": "30 days",      # Detailed logs
    "metrics": "1 year",            # Aggregated metrics
    "traces": "7 days",             # Detailed traces
    "quality_scores": "90 days",    # Quality evaluations
    "feedback": "1 year",           # User feedback
    "cost_data": "2 years",         # Cost tracking
}
```

## Try This

1. **Implement logging**: Add comprehensive logging to your LLM calls
2. **Set up metrics**: Create a dashboard with key metrics
3. **Add tracing**: Implement distributed tracing for your pipeline
4. **Create alerts**: Set up alerts for errors, latency, and cost
