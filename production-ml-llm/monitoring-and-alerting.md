# Monitoring and Alerting for AI Systems

Effective monitoring is critical for maintaining reliable AI systems in production. This guide covers strategies for monitoring ML and LLM applications.

## What to Monitor

### System Metrics

Standard infrastructure metrics:

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| CPU Usage | Processor utilization | > 80% sustained |
| Memory Usage | RAM utilization | > 85% |
| Disk I/O | Storage operations | High latency |
| Network | Bandwidth, connections | Saturation |
| Container Health | Pod status, restarts | Restart count > 3 |

### Application Metrics

AI-specific application metrics:

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| Request Rate | Requests per second | Anomaly detection |
| Error Rate | Failed requests / total | > 1% |
| Latency (P50, P95, P99) | Response time distribution | P95 > 5s |
| Throughput | Successful requests/sec | Below baseline |
| Queue Depth | Pending requests | > 100 |

### AI-Specific Metrics

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| Token Usage | Tokens per request | Anomaly |
| Cost per Request | $ per API call | > budget |
| Model Latency | Time in model inference | > SLA |
| Quality Score | Output quality metric | < threshold |
| Hallucination Rate | Factual errors detected | > 5% |
| Cache Hit Rate | Cached responses / total | < 30% |

## Implementing Monitoring

### Metrics Collection

```python
from prometheus_client import Counter, Histogram, Gauge, start_http_server

# Define metrics
REQUEST_COUNT = Counter(
    'ai_requests_total',
    'Total AI requests',
    ['model', 'endpoint', 'status']
)

REQUEST_LATENCY = Histogram(
    'ai_request_latency_seconds',
    'Request latency in seconds',
    ['model', 'endpoint'],
    buckets=[0.1, 0.25, 0.5, 1.0, 2.5, 5.0, 10.0]
)

TOKEN_USAGE = Counter(
    'ai_tokens_total',
    'Total tokens used',
    ['model', 'type']  # type: prompt, completion
)

COST_TOTAL = Counter(
    'ai_cost_dollars_total',
    'Total cost in dollars',
    ['model']
)

QUALITY_SCORE = Histogram(
    'ai_quality_score',
    'Response quality score',
    ['model', 'task'],
    buckets=[1, 2, 3, 4, 5]
)

ACTIVE_REQUESTS = Gauge(
    'ai_active_requests',
    'Currently processing requests',
    ['model']
)

class MetricsMiddleware:
    def __init__(self, app):
        self.app = app
    
    async def __call__(self, request, call_next):
        model = request.headers.get('X-Model', 'default')
        endpoint = request.url.path
        
        ACTIVE_REQUESTS.labels(model=model).inc()
        start_time = time.time()
        
        try:
            response = await call_next(request)
            status = 'success' if response.status_code < 400 else 'error'
        except Exception as e:
            status = 'error'
            raise
        finally:
            latency = time.time() - start_time
            
            REQUEST_COUNT.labels(
                model=model, 
                endpoint=endpoint, 
                status=status
            ).inc()
            
            REQUEST_LATENCY.labels(
                model=model, 
                endpoint=endpoint
            ).observe(latency)
            
            ACTIVE_REQUESTS.labels(model=model).dec()
        
        return response
```

### Structured Logging

```python
import structlog
from datetime import datetime

# Configure structured logging
structlog.configure(
    processors=[
        structlog.stdlib.filter_by_level,
        structlog.stdlib.add_logger_name,
        structlog.stdlib.add_log_level,
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.JSONRenderer()
    ],
    wrapper_class=structlog.stdlib.BoundLogger,
    context_class=dict,
    logger_factory=structlog.stdlib.LoggerFactory(),
)

logger = structlog.get_logger()

class AILogger:
    def __init__(self, service_name: str):
        self.logger = structlog.get_logger().bind(service=service_name)
    
    def log_request(self, request_id: str, model: str, 
                    prompt_tokens: int, user_id: str = None):
        self.logger.info(
            "ai_request_started",
            request_id=request_id,
            model=model,
            prompt_tokens=prompt_tokens,
            user_id=user_id
        )
    
    def log_response(self, request_id: str, completion_tokens: int,
                     latency_ms: float, cost: float):
        self.logger.info(
            "ai_request_completed",
            request_id=request_id,
            completion_tokens=completion_tokens,
            latency_ms=latency_ms,
            cost_dollars=cost
        )
    
    def log_error(self, request_id: str, error_type: str, 
                  error_message: str, context: dict = None):
        self.logger.error(
            "ai_request_failed",
            request_id=request_id,
            error_type=error_type,
            error_message=error_message,
            context=context or {}
        )
    
    def log_quality(self, request_id: str, quality_score: float,
                    evaluation_details: dict):
        self.logger.info(
            "ai_quality_evaluated",
            request_id=request_id,
            quality_score=quality_score,
            details=evaluation_details
        )
```

### Distributed Tracing

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

# Setup tracing
trace.set_tracer_provider(TracerProvider())
tracer = trace.get_tracer(__name__)

otlp_exporter = OTLPSpanExporter(endpoint="http://jaeger:4317")
trace.get_tracer_provider().add_span_processor(
    BatchSpanProcessor(otlp_exporter)
)

class TracedAIService:
    def __init__(self, llm_client):
        self.llm = llm_client
        self.tracer = trace.get_tracer(__name__)
    
    async def process_request(self, request: dict) -> dict:
        with self.tracer.start_as_current_span("ai_request") as span:
            span.set_attribute("request.type", request.get("type"))
            span.set_attribute("request.model", request.get("model"))
            
            # Preprocessing
            with self.tracer.start_span("preprocess"):
                processed = self.preprocess(request)
            
            # LLM call
            with self.tracer.start_span("llm_call") as llm_span:
                response = await self.llm.generate(processed)
                llm_span.set_attribute("tokens.prompt", response.prompt_tokens)
                llm_span.set_attribute("tokens.completion", response.completion_tokens)
            
            # Postprocessing
            with self.tracer.start_span("postprocess"):
                result = self.postprocess(response)
            
            span.set_attribute("response.success", True)
            return result
```

## Dashboards

### Key Dashboard Panels

**Request Overview:**
```promql
# Request rate
rate(ai_requests_total[5m])

# Error rate
rate(ai_requests_total{status="error"}[5m]) / rate(ai_requests_total[5m])

# Success rate
rate(ai_requests_total{status="success"}[5m]) / rate(ai_requests_total[5m])
```

**Latency:**
```promql
# P50 latency
histogram_quantile(0.50, rate(ai_request_latency_seconds_bucket[5m]))

# P95 latency
histogram_quantile(0.95, rate(ai_request_latency_seconds_bucket[5m]))

# P99 latency
histogram_quantile(0.99, rate(ai_request_latency_seconds_bucket[5m]))
```

**Cost:**
```promql
# Cost per hour
increase(ai_cost_dollars_total[1h])

# Cost by model
sum by (model) (increase(ai_cost_dollars_total[1h]))

# Projected daily cost
increase(ai_cost_dollars_total[1h]) * 24
```

**Quality:**
```promql
# Average quality score
avg(ai_quality_score)

# Quality score distribution
histogram_quantile(0.5, rate(ai_quality_score_bucket[1h]))
```

### Grafana Dashboard JSON

```json
{
  "title": "AI Service Dashboard",
  "panels": [
    {
      "title": "Request Rate",
      "type": "graph",
      "targets": [
        {
          "expr": "sum(rate(ai_requests_total[5m]))",
          "legendFormat": "Total"
        },
        {
          "expr": "sum(rate(ai_requests_total{status='error'}[5m]))",
          "legendFormat": "Errors"
        }
      ]
    },
    {
      "title": "Latency Percentiles",
      "type": "graph",
      "targets": [
        {
          "expr": "histogram_quantile(0.50, rate(ai_request_latency_seconds_bucket[5m]))",
          "legendFormat": "P50"
        },
        {
          "expr": "histogram_quantile(0.95, rate(ai_request_latency_seconds_bucket[5m]))",
          "legendFormat": "P95"
        },
        {
          "expr": "histogram_quantile(0.99, rate(ai_request_latency_seconds_bucket[5m]))",
          "legendFormat": "P99"
        }
      ]
    },
    {
      "title": "Hourly Cost",
      "type": "stat",
      "targets": [
        {
          "expr": "sum(increase(ai_cost_dollars_total[1h]))",
          "legendFormat": "Cost"
        }
      ]
    },
    {
      "title": "Token Usage",
      "type": "graph",
      "targets": [
        {
          "expr": "sum(rate(ai_tokens_total{type='prompt'}[5m]))",
          "legendFormat": "Prompt Tokens"
        },
        {
          "expr": "sum(rate(ai_tokens_total{type='completion'}[5m]))",
          "legendFormat": "Completion Tokens"
        }
      ]
    }
  ]
}
```

## Alerting

### Alert Rules

```yaml
groups:
  - name: ai_service_alerts
    rules:
      # High error rate
      - alert: AIHighErrorRate
        expr: |
          sum(rate(ai_requests_total{status="error"}[5m])) 
          / sum(rate(ai_requests_total[5m])) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High AI error rate"
          description: "Error rate is {{ $value | humanizePercentage }}"
      
      # High latency
      - alert: AIHighLatency
        expr: |
          histogram_quantile(0.95, rate(ai_request_latency_seconds_bucket[5m])) > 10
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High AI latency"
          description: "P95 latency is {{ $value }}s"
      
      # Cost spike
      - alert: AICostSpike
        expr: |
          increase(ai_cost_dollars_total[1h]) > 50
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "AI cost spike detected"
          description: "Spent ${{ $value }} in the last hour"
      
      # Low quality
      - alert: AILowQuality
        expr: |
          avg(ai_quality_score) < 3
        for: 15m
        labels:
          severity: warning
        annotations:
          summary: "Low AI quality scores"
          description: "Average quality score is {{ $value }}"
      
      # Rate limit approaching
      - alert: AIRateLimitApproaching
        expr: |
          sum(rate(ai_requests_total[1m])) > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Approaching rate limit"
          description: "Current rate: {{ $value }} req/min"
```

### Alert Routing

```yaml
# alertmanager.yml
route:
  receiver: 'default'
  routes:
    - match:
        severity: critical
      receiver: 'pagerduty'
      continue: true
    - match:
        severity: warning
      receiver: 'slack'

receivers:
  - name: 'default'
    email_configs:
      - to: 'team@company.com'
  
  - name: 'pagerduty'
    pagerduty_configs:
      - service_key: '<pagerduty-key>'
  
  - name: 'slack'
    slack_configs:
      - api_url: '<slack-webhook>'
        channel: '#ai-alerts'
        title: '{{ .GroupLabels.alertname }}'
        text: '{{ .Annotations.description }}'
```

## Anomaly Detection

### Statistical Anomaly Detection

```python
import numpy as np
from scipy import stats

class AnomalyDetector:
    def __init__(self, window_size: int = 100):
        self.window_size = window_size
        self.history = []
    
    def add_value(self, value: float) -> bool:
        self.history.append(value)
        
        if len(self.history) < self.window_size:
            return False
        
        # Keep only recent history
        self.history = self.history[-self.window_size:]
        
        # Calculate z-score
        mean = np.mean(self.history[:-1])
        std = np.std(self.history[:-1])
        
        if std == 0:
            return False
        
        z_score = (value - mean) / std
        
        # Flag if more than 3 standard deviations
        return abs(z_score) > 3
    
    def detect_trend(self) -> str:
        if len(self.history) < 10:
            return "insufficient_data"
        
        # Linear regression
        x = np.arange(len(self.history))
        slope, _, r_value, _, _ = stats.linregress(x, self.history)
        
        if r_value ** 2 < 0.5:
            return "no_trend"
        elif slope > 0:
            return "increasing"
        else:
            return "decreasing"

# Usage
latency_detector = AnomalyDetector()
cost_detector = AnomalyDetector()

def check_metrics(latency: float, cost: float):
    if latency_detector.add_value(latency):
        alert("Latency anomaly detected", latency)
    
    if cost_detector.add_value(cost):
        alert("Cost anomaly detected", cost)
```

### ML-Based Anomaly Detection

```python
from sklearn.ensemble import IsolationForest
import pandas as pd

class MLAnomalyDetector:
    def __init__(self, contamination: float = 0.1):
        self.model = IsolationForest(
            contamination=contamination,
            random_state=42
        )
        self.is_trained = False
    
    def train(self, historical_data: pd.DataFrame):
        """Train on historical metrics."""
        features = self._extract_features(historical_data)
        self.model.fit(features)
        self.is_trained = True
    
    def detect(self, current_metrics: dict) -> bool:
        if not self.is_trained:
            return False
        
        features = self._metrics_to_features(current_metrics)
        prediction = self.model.predict([features])[0]
        
        return prediction == -1  # -1 indicates anomaly
    
    def _extract_features(self, data: pd.DataFrame) -> np.ndarray:
        return data[['latency', 'error_rate', 'token_count', 'cost']].values
    
    def _metrics_to_features(self, metrics: dict) -> list:
        return [
            metrics.get('latency', 0),
            metrics.get('error_rate', 0),
            metrics.get('token_count', 0),
            metrics.get('cost', 0)
        ]
```

## Runbooks

### High Error Rate Runbook

```markdown
# High Error Rate Runbook

## Symptoms
- Error rate > 5% for 5+ minutes
- Alert: AIHighErrorRate

## Diagnosis Steps

1. Check error types in logs:
   ```
   grep "ai_request_failed" /var/log/ai-service.log | tail -100
   ```

2. Check provider status:
   - OpenAI: https://status.openai.com
   - Anthropic: https://status.anthropic.com

3. Check rate limits:
   ```promql
   sum(rate(ai_requests_total{status="rate_limited"}[5m]))
   ```

4. Check recent deployments:
   ```
   kubectl rollout history deployment/ai-service
   ```

## Resolution Steps

### If provider issue:
1. Enable fallback provider
2. Notify users of degraded service

### If rate limit:
1. Increase rate limit if possible
2. Enable request queuing
3. Scale down non-critical traffic

### If code issue:
1. Rollback to previous version
2. Investigate and fix

## Escalation
- After 15 minutes: Page on-call engineer
- After 30 minutes: Page engineering manager
```

## Try This

1. **Set up basic monitoring**: Implement metrics collection for your AI service
2. **Create a dashboard**: Build a Grafana dashboard with key metrics
3. **Configure alerts**: Set up alerting for error rate and latency
4. **Build anomaly detection**: Implement statistical anomaly detection
