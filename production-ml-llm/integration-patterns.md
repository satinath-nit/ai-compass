# Integration Patterns for AI/ML Systems

This guide covers common patterns for integrating AI and ML capabilities into existing applications and architectures.

## Overview

Integrating AI into production systems requires careful consideration of latency, reliability, cost, and user experience. This document covers proven patterns for different integration scenarios.

## Integration Architecture Overview

```mermaid
flowchart TD
    subgraph Client["Client Layer"]
        Web["Web App"]
        Mobile["Mobile App"]
        API["API Clients"]
    end
    
    subgraph Gateway["API Gateway"]
        Auth["Authentication"]
        Rate["Rate Limiting"]
        Route["Routing"]
    end
    
    subgraph Services["Service Layer"]
        App["Application Services"]
        AI["AI Services"]
        Cache["Cache Layer"]
    end
    
    subgraph ML["ML Infrastructure"]
        Models["Model Serving"]
        Vector["Vector DB"]
        Queue["Task Queue"]
    end
    
    Client --> Gateway
    Gateway --> Services
    Services --> ML
    
    style AI fill:#e3f2fd
    style Models fill:#e3f2fd
```

## Pattern 1: Synchronous API Integration

Direct API calls to AI services with immediate responses.

### Architecture

```mermaid
sequenceDiagram
    participant User
    participant App as Application
    participant AI as AI Service
    participant Model as Model Server
    
    User->>App: Request
    App->>AI: Process with AI
    AI->>Model: Inference
    Model-->>AI: Result
    AI-->>App: AI Response
    App-->>User: Final Response
    
    Note over App,Model: Latency: 100ms - 2s typical
```

### When to Use
- Real-time user interactions
- Chatbots and conversational AI
- Content generation on demand
- Classification and routing decisions

### Implementation Considerations

```mermaid
flowchart LR
    subgraph Challenges
        C1["Latency sensitivity"]
        C2["Error handling"]
        C3["Timeout management"]
        C4["Cost per request"]
    end
    
    subgraph Solutions
        S1["Streaming responses"]
        S2["Graceful degradation"]
        S3["Circuit breakers"]
        S4["Response caching"]
    end
    
    C1 --> S1
    C2 --> S2
    C3 --> S3
    C4 --> S4
```

### Code Example

```python
import asyncio
from typing import AsyncGenerator

class AIIntegration:
    def __init__(self, client, timeout: float = 30.0):
        self.client = client
        self.timeout = timeout
        self.circuit_breaker = CircuitBreaker(
            failure_threshold=5,
            recovery_timeout=60
        )
    
    async def generate_response(
        self, 
        prompt: str,
        stream: bool = True
    ) -> AsyncGenerator[str, None]:
        if not self.circuit_breaker.allow_request():
            yield "[Service temporarily unavailable]"
            return
        
        try:
            async with asyncio.timeout(self.timeout):
                if stream:
                    async for chunk in self.client.stream(prompt):
                        yield chunk
                else:
                    result = await self.client.complete(prompt)
                    yield result
            self.circuit_breaker.record_success()
        except asyncio.TimeoutError:
            self.circuit_breaker.record_failure()
            yield "[Request timed out]"
        except Exception as e:
            self.circuit_breaker.record_failure()
            yield f"[Error: {str(e)}]"
```

## Pattern 2: Asynchronous Processing

Queue-based processing for non-real-time AI tasks.

### Architecture

```mermaid
flowchart LR
    subgraph Ingestion
        API["API Endpoint"]
        Valid["Validation"]
    end
    
    subgraph Queue["Message Queue"]
        Q1["Priority Queue"]
        Q2["Standard Queue"]
        Q3["Batch Queue"]
    end
    
    subgraph Workers["Worker Pool"]
        W1["Worker 1"]
        W2["Worker 2"]
        W3["Worker N"]
    end
    
    subgraph Storage
        DB["Database"]
        S3["Object Storage"]
        Notify["Notifications"]
    end
    
    API --> Valid --> Queue
    Queue --> Workers
    Workers --> Storage
```

### When to Use
- Batch processing of documents
- Large-scale content generation
- Background analysis tasks
- Non-time-sensitive operations

### Processing Flow

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Queue
    participant Worker
    participant Storage
    participant Webhook
    
    Client->>API: Submit job
    API->>Queue: Enqueue task
    API-->>Client: Job ID (202 Accepted)
    
    Queue->>Worker: Dequeue task
    Worker->>Worker: Process with AI
    Worker->>Storage: Store results
    Worker->>Webhook: Notify completion
    
    Client->>API: Poll status / Receive webhook
    API-->>Client: Results ready
```

## Pattern 3: Sidecar Pattern

AI capabilities as a sidecar container alongside main application.

### Architecture

```mermaid
flowchart TB
    subgraph Pod["Kubernetes Pod"]
        subgraph Main["Main Container"]
            App["Application"]
        end
        
        subgraph Sidecar["AI Sidecar"]
            Model["Local Model"]
            Cache["Embedding Cache"]
        end
        
        App <--> |"localhost"| Sidecar
    end
    
    subgraph External
        LLM["External LLM API"]
        Vector["Vector Database"]
    end
    
    Sidecar --> LLM
    Sidecar --> Vector
```

### When to Use
- Low-latency embedding generation
- Local model inference
- Hybrid local/cloud AI
- Privacy-sensitive processing

## Pattern 4: Event-Driven AI

AI processing triggered by system events.

### Architecture

```mermaid
flowchart LR
    subgraph Events["Event Sources"]
        E1["User Actions"]
        E2["Data Changes"]
        E3["Scheduled Jobs"]
        E4["External Webhooks"]
    end
    
    subgraph Bus["Event Bus"]
        Kafka["Kafka / EventBridge"]
    end
    
    subgraph Processors["AI Processors"]
        P1["Classification"]
        P2["Enrichment"]
        P3["Analysis"]
        P4["Generation"]
    end
    
    subgraph Actions["Downstream Actions"]
        A1["Update Database"]
        A2["Send Notification"]
        A3["Trigger Workflow"]
    end
    
    Events --> Bus
    Bus --> Processors
    Processors --> Actions
```

### Event Processing Pipeline

```mermaid
flowchart TD
    Event["Incoming Event"] --> Filter["Event Filter"]
    Filter --> |"Relevant"| Enrich["Data Enrichment"]
    Filter --> |"Irrelevant"| Drop["Drop"]
    
    Enrich --> AI["AI Processing"]
    AI --> Validate["Validate Output"]
    
    Validate --> |"Valid"| Publish["Publish Result"]
    Validate --> |"Invalid"| Retry["Retry / DLQ"]
    
    Publish --> Downstream["Downstream Systems"]
```

## Pattern 5: Gateway Pattern

Centralized AI gateway for multiple consumers.

### Architecture

```mermaid
flowchart TD
    subgraph Consumers
        C1["Service A"]
        C2["Service B"]
        C3["Service C"]
    end
    
    subgraph Gateway["AI Gateway"]
        Auth["Authentication"]
        Route["Smart Routing"]
        Cache["Response Cache"]
        Transform["Request Transform"]
        Monitor["Monitoring"]
    end
    
    subgraph Providers["AI Providers"]
        P1["OpenAI"]
        P2["Anthropic"]
        P3["Local Models"]
        P4["Fallback"]
    end
    
    Consumers --> Gateway
    Gateway --> Providers
```

### Benefits
- Centralized authentication and rate limiting
- Provider abstraction and failover
- Cost tracking and optimization
- Consistent logging and monitoring

### Routing Logic

```mermaid
flowchart TD
    Request["Incoming Request"] --> Classify["Classify Request Type"]
    
    Classify --> |"Simple"| Fast["Fast/Cheap Model"]
    Classify --> |"Complex"| Smart["Smart Model"]
    Classify --> |"Sensitive"| Local["Local Model"]
    
    Fast --> Check["Check Cache"]
    Smart --> Check
    Local --> Check
    
    Check --> |"Hit"| Return["Return Cached"]
    Check --> |"Miss"| Process["Process Request"]
    
    Process --> Store["Cache Result"]
    Store --> Return
```

## Pattern 6: RAG Integration

Retrieval-Augmented Generation for knowledge-enhanced responses.

### Architecture

```mermaid
flowchart TD
    subgraph Ingestion["Document Ingestion"]
        Docs["Documents"]
        Chunk["Chunking"]
        Embed["Embedding"]
        Store["Vector Store"]
    end
    
    subgraph Query["Query Processing"]
        Q["User Query"]
        QEmbed["Query Embedding"]
        Search["Similarity Search"]
        Rerank["Reranking"]
    end
    
    subgraph Generation["Response Generation"]
        Context["Build Context"]
        Prompt["Construct Prompt"]
        LLM["LLM Generation"]
        Response["Final Response"]
    end
    
    Docs --> Chunk --> Embed --> Store
    Q --> QEmbed --> Search
    Store --> Search --> Rerank
    Rerank --> Context --> Prompt --> LLM --> Response
```

### RAG Query Flow

```mermaid
sequenceDiagram
    participant User
    participant App
    participant Embedder
    participant VectorDB
    participant Reranker
    participant LLM
    
    User->>App: Question
    App->>Embedder: Embed query
    Embedder-->>App: Query vector
    
    App->>VectorDB: Similarity search (top 20)
    VectorDB-->>App: Candidate chunks
    
    App->>Reranker: Rerank candidates
    Reranker-->>App: Top 5 relevant chunks
    
    App->>LLM: Query + Context
    LLM-->>App: Generated answer
    App-->>User: Answer with sources
```

## Pattern 7: Human-in-the-Loop

AI with human oversight and intervention.

### Architecture

```mermaid
flowchart TD
    Input["Input"] --> AI["AI Processing"]
    AI --> Confidence{"Confidence Check"}
    
    Confidence --> |"High > 0.9"| Auto["Auto-approve"]
    Confidence --> |"Medium 0.7-0.9"| Review["Human Review Queue"]
    Confidence --> |"Low < 0.7"| Escalate["Escalate to Expert"]
    
    Review --> Human["Human Decision"]
    Escalate --> Expert["Expert Decision"]
    
    Human --> |"Approve"| Output["Output"]
    Human --> |"Reject"| Feedback["Feedback Loop"]
    Expert --> Output
    
    Feedback --> Retrain["Model Improvement"]
    Auto --> Output
```

### Review Workflow

```mermaid
stateDiagram-v2
    [*] --> Pending: AI generates output
    Pending --> InReview: Assigned to reviewer
    InReview --> Approved: Reviewer approves
    InReview --> Rejected: Reviewer rejects
    InReview --> NeedsEdit: Requires changes
    NeedsEdit --> InReview: Resubmitted
    Approved --> Published: Auto-publish
    Rejected --> [*]: Discarded
    Published --> [*]
```

## Pattern 8: Caching Strategies

Optimizing AI costs and latency through intelligent caching.

### Cache Architecture

```mermaid
flowchart TD
    Request["Request"] --> Hash["Semantic Hash"]
    Hash --> L1{"L1: Exact Match"}
    
    L1 --> |"Hit"| Return["Return Cached"]
    L1 --> |"Miss"| L2{"L2: Semantic Similar"}
    
    L2 --> |"Hit > 0.95"| Adapt["Adapt Cached Response"]
    L2 --> |"Miss"| Generate["Generate New"]
    
    Generate --> Store["Store in Cache"]
    Adapt --> Return
    Store --> Return
```

### Cache Layers

```mermaid
flowchart LR
    subgraph L1["L1: Request Cache"]
        RC["Exact request match"]
        RC2["TTL: 1 hour"]
    end
    
    subgraph L2["L2: Semantic Cache"]
        SC["Similar query match"]
        SC2["TTL: 24 hours"]
    end
    
    subgraph L3["L3: Embedding Cache"]
        EC["Pre-computed embeddings"]
        EC2["TTL: 7 days"]
    end
    
    L1 --> L2 --> L3
```

## Choosing the Right Pattern

```mermaid
flowchart TD
    Start["Integration Need"] --> RT{"Real-time required?"}
    
    RT --> |"Yes"| Latency{"Latency < 100ms?"}
    RT --> |"No"| Async["Async Processing"]
    
    Latency --> |"Yes"| Sidecar["Sidecar Pattern"]
    Latency --> |"No"| Sync["Sync API"]
    
    Sync --> Multi{"Multiple consumers?"}
    Multi --> |"Yes"| Gateway["Gateway Pattern"]
    Multi --> |"No"| Direct["Direct Integration"]
    
    Async --> Volume{"High volume?"}
    Volume --> |"Yes"| Event["Event-Driven"]
    Volume --> |"No"| Queue["Queue-Based"]
```

## Best Practices

### Error Handling

```mermaid
flowchart TD
    Error["Error Occurs"] --> Type{"Error Type"}
    
    Type --> |"Transient"| Retry["Retry with backoff"]
    Type --> |"Rate Limit"| Queue["Queue for later"]
    Type --> |"Invalid Input"| Reject["Reject with message"]
    Type --> |"Service Down"| Fallback["Use fallback"]
    
    Retry --> |"Max retries"| Fallback
    Fallback --> Degrade["Graceful degradation"]
```

### Monitoring Points

```mermaid
flowchart LR
    subgraph Metrics["Key Metrics"]
        M1["Latency (p50, p95, p99)"]
        M2["Error rate"]
        M3["Token usage"]
        M4["Cache hit rate"]
        M5["Cost per request"]
    end
    
    subgraph Alerts["Alert Conditions"]
        A1["Latency > threshold"]
        A2["Error rate > 1%"]
        A3["Cost spike"]
        A4["Quality degradation"]
    end
    
    Metrics --> Alerts
```

## Key Takeaways

1. **Match pattern to requirements**: Real-time needs sync, batch needs async
2. **Plan for failure**: Circuit breakers, fallbacks, graceful degradation
3. **Cache aggressively**: Semantic caching can dramatically reduce costs
4. **Monitor everything**: Latency, errors, costs, and quality metrics
5. **Start simple**: Begin with direct integration, evolve as needed

## Next Steps

- [Deployment Patterns](./deployment-patterns.md) for production deployment strategies
- [Monitoring and Alerting](./monitoring-and-alerting.md) for observability
- [Cost Optimization](./cost-optimization.md) for managing AI costs
