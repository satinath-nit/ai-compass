# Production RAG System

A production-ready Retrieval-Augmented Generation system with advanced features for scale, reliability, and observability.

## Project Structure

```
production-rag/
├── README.md
├── requirements.txt
├── docker-compose.yml
├── .env.example
├── src/
│   ├── __init__.py
│   ├── api/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── routes.py
│   │   └── models.py
│   ├── ingestion/
│   │   ├── __init__.py
│   │   ├── pipeline.py
│   │   ├── chunkers.py
│   │   └── processors.py
│   ├── retrieval/
│   │   ├── __init__.py
│   │   ├── vector_store.py
│   │   ├── reranker.py
│   │   └── hybrid_search.py
│   ├── generation/
│   │   ├── __init__.py
│   │   ├── llm_client.py
│   │   └── prompts.py
│   ├── evaluation/
│   │   ├── __init__.py
│   │   ├── metrics.py
│   │   └── test_sets.py
│   └── observability/
│       ├── __init__.py
│       ├── logging.py
│       ├── metrics.py
│       └── tracing.py
├── tests/
│   ├── test_ingestion.py
│   ├── test_retrieval.py
│   └── test_generation.py
└── scripts/
    ├── ingest.py
    └── evaluate.py
```

## Features

- Scalable document ingestion pipeline
- Hybrid search (semantic + keyword)
- Cross-encoder reranking
- Response streaming
- Caching layer
- Comprehensive observability
- Evaluation framework
- Docker deployment

## Quick Start

### 1. Start Infrastructure

```bash
docker-compose up -d
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Ingest Documents

```bash
python scripts/ingest.py --source ./data
```

### 4. Start API Server

```bash
uvicorn src.api.main:app --reload
```

## Code Overview

### Ingestion Pipeline

```python
from dataclasses import dataclass
from typing import Generator
import hashlib

@dataclass
class Document:
    id: str
    content: str
    metadata: dict
    embedding: list[float] | None = None

class IngestionPipeline:
    def __init__(
        self,
        chunker: "Chunker",
        embedder: "Embedder",
        vector_store: "VectorStore"
    ):
        self.chunker = chunker
        self.embedder = embedder
        self.vector_store = vector_store
    
    def ingest(self, documents: list[Document], batch_size: int = 100):
        """Ingest documents with batching and deduplication."""
        
        for batch in self._batch(documents, batch_size):
            # Chunk documents
            chunks = []
            for doc in batch:
                doc_chunks = self.chunker.chunk(doc)
                chunks.extend(doc_chunks)
            
            # Deduplicate
            unique_chunks = self._deduplicate(chunks)
            
            # Generate embeddings
            texts = [c.content for c in unique_chunks]
            embeddings = self.embedder.embed_batch(texts)
            
            for chunk, embedding in zip(unique_chunks, embeddings):
                chunk.embedding = embedding
            
            # Store
            self.vector_store.upsert(unique_chunks)
    
    def _batch(self, items: list, size: int) -> Generator:
        for i in range(0, len(items), size):
            yield items[i:i + size]
    
    def _deduplicate(self, chunks: list[Document]) -> list[Document]:
        seen = set()
        unique = []
        for chunk in chunks:
            content_hash = hashlib.md5(chunk.content.encode()).hexdigest()
            if content_hash not in seen:
                seen.add(content_hash)
                unique.append(chunk)
        return unique


class SemanticChunker:
    """Chunk documents based on semantic similarity."""
    
    def __init__(self, embedder: "Embedder", threshold: float = 0.5):
        self.embedder = embedder
        self.threshold = threshold
    
    def chunk(self, document: Document) -> list[Document]:
        # Split into sentences
        sentences = self._split_sentences(document.content)
        
        # Get embeddings
        embeddings = self.embedder.embed_batch(sentences)
        
        # Group by similarity
        chunks = []
        current_chunk = [sentences[0]]
        current_embedding = embeddings[0]
        
        for i in range(1, len(sentences)):
            similarity = self._cosine_similarity(current_embedding, embeddings[i])
            
            if similarity > self.threshold:
                current_chunk.append(sentences[i])
                # Update centroid
                current_embedding = self._average_embeddings(
                    [embeddings[j] for j in range(len(current_chunk))]
                )
            else:
                # Start new chunk
                chunks.append(Document(
                    id=f"{document.id}_chunk_{len(chunks)}",
                    content=" ".join(current_chunk),
                    metadata={**document.metadata, "chunk_index": len(chunks)}
                ))
                current_chunk = [sentences[i]]
                current_embedding = embeddings[i]
        
        # Add final chunk
        if current_chunk:
            chunks.append(Document(
                id=f"{document.id}_chunk_{len(chunks)}",
                content=" ".join(current_chunk),
                metadata={**document.metadata, "chunk_index": len(chunks)}
            ))
        
        return chunks
```

### Hybrid Search

```python
from rank_bm25 import BM25Okapi

class HybridRetriever:
    """Combine semantic and keyword search."""
    
    def __init__(
        self,
        vector_store: "VectorStore",
        embedder: "Embedder",
        alpha: float = 0.5  # Weight for semantic vs keyword
    ):
        self.vector_store = vector_store
        self.embedder = embedder
        self.alpha = alpha
        self.bm25 = None
        self.documents = []
    
    def index_for_bm25(self, documents: list[Document]):
        """Build BM25 index."""
        self.documents = documents
        tokenized = [doc.content.lower().split() for doc in documents]
        self.bm25 = BM25Okapi(tokenized)
    
    def search(self, query: str, top_k: int = 10) -> list[Document]:
        # Semantic search
        query_embedding = self.embedder.embed(query)
        semantic_results = self.vector_store.search(query_embedding, top_k * 2)
        
        # Keyword search
        tokenized_query = query.lower().split()
        bm25_scores = self.bm25.get_scores(tokenized_query)
        keyword_results = sorted(
            zip(self.documents, bm25_scores),
            key=lambda x: x[1],
            reverse=True
        )[:top_k * 2]
        
        # Combine with reciprocal rank fusion
        combined = self._reciprocal_rank_fusion(
            semantic_results,
            [doc for doc, _ in keyword_results]
        )
        
        return combined[:top_k]
    
    def _reciprocal_rank_fusion(
        self,
        list1: list[Document],
        list2: list[Document],
        k: int = 60
    ) -> list[Document]:
        """Combine rankings using RRF."""
        scores = {}
        
        for rank, doc in enumerate(list1):
            scores[doc.id] = scores.get(doc.id, 0) + self.alpha / (k + rank + 1)
        
        for rank, doc in enumerate(list2):
            scores[doc.id] = scores.get(doc.id, 0) + (1 - self.alpha) / (k + rank + 1)
        
        # Sort by combined score
        all_docs = {doc.id: doc for doc in list1 + list2}
        sorted_ids = sorted(scores.keys(), key=lambda x: scores[x], reverse=True)
        
        return [all_docs[doc_id] for doc_id in sorted_ids]


class CrossEncoderReranker:
    """Rerank results using a cross-encoder model."""
    
    def __init__(self, model_name: str = "cross-encoder/ms-marco-MiniLM-L-6-v2"):
        from sentence_transformers import CrossEncoder
        self.model = CrossEncoder(model_name)
    
    def rerank(self, query: str, documents: list[Document], top_k: int = 5) -> list[Document]:
        pairs = [(query, doc.content) for doc in documents]
        scores = self.model.predict(pairs)
        
        ranked = sorted(
            zip(documents, scores),
            key=lambda x: x[1],
            reverse=True
        )
        
        return [doc for doc, _ in ranked[:top_k]]
```

### FastAPI Application

```python
from fastapi import FastAPI, HTTPException
from fastapi.responses import StreamingResponse
from pydantic import BaseModel
import asyncio

app = FastAPI(title="Production RAG API")

class QueryRequest(BaseModel):
    query: str
    top_k: int = 5
    stream: bool = False

class QueryResponse(BaseModel):
    answer: str
    sources: list[dict]
    latency_ms: float

@app.post("/query", response_model=QueryResponse)
async def query(request: QueryRequest):
    start = time.time()
    
    # Retrieve
    documents = retriever.search(request.query, request.top_k)
    
    # Rerank
    reranked = reranker.rerank(request.query, documents)
    
    # Generate
    context = "\n\n".join([doc.content for doc in reranked])
    answer = generator.generate(request.query, context)
    
    latency = (time.time() - start) * 1000
    
    return QueryResponse(
        answer=answer,
        sources=[{"id": doc.id, "content": doc.content[:200]} for doc in reranked],
        latency_ms=latency
    )

@app.post("/query/stream")
async def query_stream(request: QueryRequest):
    async def generate():
        documents = retriever.search(request.query, request.top_k)
        reranked = reranker.rerank(request.query, documents)
        context = "\n\n".join([doc.content for doc in reranked])
        
        async for chunk in generator.generate_stream(request.query, context):
            yield f"data: {chunk}\n\n"
        
        yield "data: [DONE]\n\n"
    
    return StreamingResponse(generate(), media_type="text/event-stream")
```

### Observability

```python
import logging
from opentelemetry import trace
from prometheus_client import Counter, Histogram

# Metrics
query_counter = Counter("rag_queries_total", "Total queries", ["status"])
latency_histogram = Histogram("rag_query_latency_seconds", "Query latency")
retrieval_histogram = Histogram("rag_retrieval_count", "Documents retrieved")

# Tracing
tracer = trace.get_tracer(__name__)

class ObservableRAG:
    def __init__(self, retriever, reranker, generator):
        self.retriever = retriever
        self.reranker = reranker
        self.generator = generator
        self.logger = logging.getLogger(__name__)
    
    @latency_histogram.time()
    def query(self, query: str, top_k: int = 5) -> dict:
        with tracer.start_as_current_span("rag_query") as span:
            span.set_attribute("query", query)
            
            try:
                # Retrieve
                with tracer.start_as_current_span("retrieve"):
                    docs = self.retriever.search(query, top_k)
                    retrieval_histogram.observe(len(docs))
                    span.set_attribute("docs_retrieved", len(docs))
                
                # Rerank
                with tracer.start_as_current_span("rerank"):
                    reranked = self.reranker.rerank(query, docs)
                
                # Generate
                with tracer.start_as_current_span("generate"):
                    context = "\n\n".join([d.content for d in reranked])
                    answer = self.generator.generate(query, context)
                
                query_counter.labels(status="success").inc()
                
                return {"answer": answer, "sources": reranked}
                
            except Exception as e:
                query_counter.labels(status="error").inc()
                self.logger.error(f"Query failed: {e}")
                span.record_exception(e)
                raise
```

## Architecture

```mermaid
flowchart TD
    subgraph Ingestion
        D[Documents] --> P[Processor]
        P --> C[Chunker]
        C --> E[Embedder]
        E --> VS[Vector Store]
        C --> BM[BM25 Index]
    end
    
    subgraph Query
        Q[Query] --> HR[Hybrid Retriever]
        VS --> HR
        BM --> HR
        HR --> RR[Reranker]
        RR --> G[Generator]
        G --> A[Answer]
    end
    
    subgraph Observability
        M[Metrics]
        T[Traces]
        L[Logs]
    end
    
    Query --> Observability
    
    style VS fill:#e3f2fd
    style G fill:#c8e6c9
```

## Docker Compose

```yaml
version: '3.8'
services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - QDRANT_HOST=qdrant
    depends_on:
      - qdrant
      - redis
  
  qdrant:
    image: qdrant/qdrant:latest
    ports:
      - "6333:6333"
    volumes:
      - qdrant_data:/qdrant/storage
  
  redis:
    image: redis:alpine
    ports:
      - "6379:6379"
  
  prometheus:
    image: prom/prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml

volumes:
  qdrant_data:
```

## Exercises

1. **Add query caching**: Implement Redis caching for repeated queries
2. **Build evaluation pipeline**: Create automated evaluation with test sets
3. **Add document versioning**: Track document changes over time
4. **Implement A/B testing**: Compare different retrieval strategies

## Next Steps

- [Multi-Agent System](../multi-agent-system/) - Add agents for complex queries
- [Code Reviewer](../code-reviewer/) - Build a code-aware RAG system
