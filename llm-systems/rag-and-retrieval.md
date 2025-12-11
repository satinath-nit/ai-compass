# RAG and Retrieval Systems

Retrieval-Augmented Generation (RAG) combines the power of LLMs with external knowledge retrieval. Instead of relying solely on the model's training data, RAG systems fetch relevant information at query time and include it in the prompt.

## Why RAG?

### Problems RAG Solves

1. **Knowledge cutoff**: LLMs don't know about events after training
2. **Private data**: LLMs weren't trained on your company's documents
3. **Hallucination**: Grounding responses in retrieved facts reduces fabrication
4. **Verifiability**: You can cite sources for generated answers
5. **Updates**: Change knowledge without retraining

### When to Use RAG

**Good fit:**
- Q&A over documents
- Customer support with knowledge bases
- Research assistants
- Code documentation search
- Legal/medical information retrieval

**Consider alternatives when:**
- Knowledge is simple and static (just put it in the prompt)
- Real-time data is needed (use APIs/tools instead)
- Task doesn't require external knowledge

## RAG Architecture

```mermaid
flowchart TD
    subgraph Ingestion["Document Ingestion (Offline)"]
        Docs["Documents"] --> Chunk["Chunking"]
        Chunk --> Embed["Embedding Model"]
        Embed --> Store["Vector Store"]
    end
    
    subgraph Query["Query Processing (Online)"]
        Q["User Query"] --> QEmbed["Embed Query"]
        QEmbed --> Search["Vector Search"]
        Store --> Search
        Search --> Retrieve["Retrieved Chunks"]
    end
    
    subgraph Generation["Response Generation"]
        Retrieve --> Context["Build Context"]
        Q --> Context
        Context --> Prompt["Construct Prompt"]
        Prompt --> LLM["LLM"]
        LLM --> Response["Generated Response"]
    end
    
    style Docs fill:#e3f2fd
    style Q fill:#e3f2fd
    style Response fill:#c8e6c9
    style Store fill:#fff9c4
```

### RAG Query Flow

```mermaid
sequenceDiagram
    participant User
    participant App
    participant Embedder
    participant VectorDB
    participant LLM
    
    User->>App: Ask question
    App->>Embedder: Embed query
    Embedder-->>App: Query vector
    
    App->>VectorDB: Similarity search
    VectorDB-->>App: Top K chunks
    
    App->>App: Build prompt with context
    App->>LLM: Generate with context
    LLM-->>App: Response
    App-->>User: Answer with sources
```

### Components

1. **Document Processing**: Split documents into chunks
2. **Embedding**: Convert chunks to vectors
3. **Vector Store**: Index and store embeddings
4. **Retrieval**: Find relevant chunks for a query
5. **Generation**: Use LLM to generate answer with context

## Building a RAG System

### Step 1: Document Processing

#### Chunking Strategies

**Fixed-size chunks:**
```python
def fixed_size_chunks(text, chunk_size=1000, overlap=200):
    chunks = []
    start = 0
    while start < len(text):
        end = start + chunk_size
        chunks.append(text[start:end])
        start = end - overlap
    return chunks
```

**Semantic chunking:**
```python
# Split by paragraphs, sections, or semantic boundaries
def semantic_chunks(text):
    # Split by double newlines (paragraphs)
    paragraphs = text.split('\n\n')
    
    chunks = []
    current_chunk = ""
    
    for para in paragraphs:
        if len(current_chunk) + len(para) < 1000:
            current_chunk += para + "\n\n"
        else:
            if current_chunk:
                chunks.append(current_chunk.strip())
            current_chunk = para + "\n\n"
    
    if current_chunk:
        chunks.append(current_chunk.strip())
    
    return chunks
```

**Recursive chunking:**
```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200,
    separators=["\n\n", "\n", ". ", " ", ""]
)
chunks = splitter.split_text(document)
```

#### Chunk Size Considerations

| Chunk Size | Pros | Cons |
|------------|------|------|
| Small (200-500) | More precise retrieval | May lose context |
| Medium (500-1000) | Good balance | Standard choice |
| Large (1000-2000) | More context | Less precise retrieval |

### Step 2: Embedding

Convert text chunks to vector representations.

```python
from openai import OpenAI

client = OpenAI()

def get_embedding(text, model="text-embedding-3-small"):
    response = client.embeddings.create(
        input=text,
        model=model
    )
    return response.data[0].embedding

# Embed all chunks
embeddings = [get_embedding(chunk) for chunk in chunks]
```

#### Embedding Models

| Model | Dimensions | Best For |
|-------|------------|----------|
| text-embedding-3-small | 1536 | Cost-effective, general use |
| text-embedding-3-large | 3072 | Higher quality |
| Cohere embed-v3 | 1024 | Multilingual |
| BGE-large | 1024 | Open-source option |

### Step 3: Vector Storage

Store embeddings in a vector database for efficient retrieval.

**Using Chroma (local):**
```python
import chromadb

client = chromadb.Client()
collection = client.create_collection("documents")

# Add documents
collection.add(
    documents=chunks,
    embeddings=embeddings,
    ids=[f"chunk_{i}" for i in range(len(chunks))],
    metadatas=[{"source": "doc.pdf", "page": i} for i in range(len(chunks))]
)
```

**Using Pinecone (cloud):**
```python
from pinecone import Pinecone

pc = Pinecone(api_key="your-api-key")
index = pc.Index("documents")

# Upsert vectors
vectors = [
    {
        "id": f"chunk_{i}",
        "values": embedding,
        "metadata": {"text": chunk, "source": "doc.pdf"}
    }
    for i, (chunk, embedding) in enumerate(zip(chunks, embeddings))
]
index.upsert(vectors=vectors)
```

**Using pgvector (PostgreSQL):**
```python
import psycopg2
from pgvector.psycopg2 import register_vector

conn = psycopg2.connect("postgresql://...")
register_vector(conn)

cur = conn.cursor()
cur.execute("""
    CREATE TABLE IF NOT EXISTS documents (
        id SERIAL PRIMARY KEY,
        content TEXT,
        embedding vector(1536),
        metadata JSONB
    )
""")

# Insert
cur.execute(
    "INSERT INTO documents (content, embedding, metadata) VALUES (%s, %s, %s)",
    (chunk, embedding, {"source": "doc.pdf"})
)
```

### Step 4: Retrieval

Find relevant chunks for a query.

```python
def retrieve(query, collection, top_k=5):
    # Embed the query
    query_embedding = get_embedding(query)
    
    # Search
    results = collection.query(
        query_embeddings=[query_embedding],
        n_results=top_k
    )
    
    return results['documents'][0]
```

### Step 5: Generation

Combine retrieved context with the query for the LLM.

```python
def generate_answer(query, context_chunks):
    context = "\n\n".join(context_chunks)
    
    prompt = f"""Answer the question based on the provided context.
If the answer is not in the context, say "I don't have enough information."

Context:
{context}

Question: {query}

Answer:"""
    
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=[{"role": "user", "content": prompt}]
    )
    
    return response.choices[0].message.content
```

## Advanced RAG Techniques

### Advanced RAG Pipeline

```mermaid
flowchart TD
    subgraph QueryProcessing["Query Processing"]
        Q["User Query"] --> QT["Query Transformation"]
        QT --> QE["Query Expansion"]
        QE --> HyQ["Hypothetical Answer"]
    end
    
    subgraph Retrieval["Multi-Stage Retrieval"]
        QE --> Semantic["Semantic Search"]
        QE --> Keyword["Keyword Search (BM25)"]
        Semantic --> Fusion["Score Fusion"]
        Keyword --> Fusion
        Fusion --> Rerank["Cross-Encoder Reranking"]
    end
    
    subgraph PostProcess["Post-Processing"]
        Rerank --> Compress["Contextual Compression"]
        Compress --> Dedup["Deduplication"]
        Dedup --> Context["Final Context"]
    end
    
    subgraph Generate["Generation"]
        Context --> Prompt["Prompt Construction"]
        Q --> Prompt
        Prompt --> LLM["LLM"]
        LLM --> Cite["Add Citations"]
        Cite --> Response["Final Response"]
    end
    
    style Q fill:#e3f2fd
    style Response fill:#c8e6c9
```

### Hybrid Search

Combine semantic search with keyword search (BM25).

```python
from rank_bm25 import BM25Okapi

class HybridRetriever:
    def __init__(self, chunks, embeddings):
        self.chunks = chunks
        self.embeddings = embeddings
        
        # BM25 for keyword search
        tokenized = [chunk.lower().split() for chunk in chunks]
        self.bm25 = BM25Okapi(tokenized)
    
    def search(self, query, top_k=5, alpha=0.5):
        # Semantic search
        query_embedding = get_embedding(query)
        semantic_scores = cosine_similarity([query_embedding], self.embeddings)[0]
        
        # Keyword search
        tokenized_query = query.lower().split()
        bm25_scores = self.bm25.get_scores(tokenized_query)
        
        # Normalize and combine
        semantic_norm = (semantic_scores - semantic_scores.min()) / (semantic_scores.max() - semantic_scores.min())
        bm25_norm = (bm25_scores - bm25_scores.min()) / (bm25_scores.max() - bm25_scores.min() + 1e-6)
        
        combined = alpha * semantic_norm + (1 - alpha) * bm25_norm
        
        top_indices = combined.argsort()[-top_k:][::-1]
        return [self.chunks[i] for i in top_indices]
```

### Reranking

Use a cross-encoder to rerank initial results.

```python
from sentence_transformers import CrossEncoder

reranker = CrossEncoder('cross-encoder/ms-marco-MiniLM-L-6-v2')

def retrieve_and_rerank(query, collection, initial_k=20, final_k=5):
    # Initial retrieval
    candidates = retrieve(query, collection, top_k=initial_k)
    
    # Rerank
    pairs = [[query, doc] for doc in candidates]
    scores = reranker.predict(pairs)
    
    # Sort by score
    ranked = sorted(zip(candidates, scores), key=lambda x: x[1], reverse=True)
    
    return [doc for doc, score in ranked[:final_k]]
```

### Query Transformation

Improve retrieval by transforming the query.

```python
def expand_query(query):
    """Generate multiple query variations."""
    prompt = f"""Generate 3 different versions of this search query to improve retrieval:

Original query: {query}

Variations (one per line):"""
    
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}]
    )
    
    variations = response.choices[0].message.content.strip().split('\n')
    return [query] + variations

def retrieve_with_expansion(query, collection, top_k=5):
    queries = expand_query(query)
    
    all_results = []
    for q in queries:
        results = retrieve(q, collection, top_k=top_k)
        all_results.extend(results)
    
    # Deduplicate and return top results
    seen = set()
    unique_results = []
    for r in all_results:
        if r not in seen:
            seen.add(r)
            unique_results.append(r)
    
    return unique_results[:top_k]
```

### Contextual Compression

Compress retrieved chunks to include only relevant parts.

```python
def compress_context(query, chunks):
    """Extract only the relevant parts from each chunk."""
    compressed = []
    
    for chunk in chunks:
        prompt = f"""Extract only the parts of this text that are relevant to answering the question.
If nothing is relevant, respond with "NOT_RELEVANT".

Question: {query}

Text: {chunk}

Relevant extract:"""
        
        response = client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[{"role": "user", "content": prompt}],
            max_tokens=200
        )
        
        extract = response.choices[0].message.content.strip()
        if extract != "NOT_RELEVANT":
            compressed.append(extract)
    
    return compressed
```

## Evaluation

### Metrics

**Retrieval metrics:**
- **Recall@k**: Fraction of relevant documents in top k
- **MRR**: Mean Reciprocal Rank of first relevant document
- **NDCG**: Normalized Discounted Cumulative Gain

**Generation metrics:**
- **Faithfulness**: Is the answer supported by the context?
- **Relevance**: Does the answer address the question?
- **Completeness**: Does the answer cover all aspects?

### Evaluation Framework

```python
def evaluate_rag(test_cases, rag_system):
    results = []
    
    for test in test_cases:
        # Get RAG response
        retrieved = rag_system.retrieve(test['question'])
        answer = rag_system.generate(test['question'], retrieved)
        
        # Evaluate retrieval
        relevant_retrieved = sum(1 for doc in retrieved if doc in test['relevant_docs'])
        recall = relevant_retrieved / len(test['relevant_docs'])
        
        # Evaluate generation (using LLM as judge)
        faithfulness = evaluate_faithfulness(answer, retrieved)
        relevance = evaluate_relevance(answer, test['question'])
        
        results.append({
            'question': test['question'],
            'recall': recall,
            'faithfulness': faithfulness,
            'relevance': relevance
        })
    
    return results

def evaluate_faithfulness(answer, context):
    """Check if answer is supported by context."""
    prompt = f"""Rate how well the answer is supported by the context.
Score from 1-5 where:
1 = Answer contradicts or is not supported by context
5 = Answer is fully supported by context

Context: {context}

Answer: {answer}

Score (just the number):"""
    
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}]
    )
    
    return int(response.choices[0].message.content.strip())
```

## Common Issues and Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| Irrelevant retrieval | Poor chunking | Adjust chunk size, use semantic chunking |
| Missing information | Chunks too small | Increase chunk size or overlap |
| Hallucination | Weak grounding | Improve prompt, add citations |
| Slow retrieval | Large index | Use approximate search, filter by metadata |
| High cost | Too many chunks | Reduce top_k, use compression |

## Try This

1. **Build a basic RAG**: Create a Q&A system over a PDF document
2. **Add hybrid search**: Combine semantic and keyword search
3. **Implement reranking**: Add a cross-encoder reranker
4. **Evaluate**: Create test cases and measure retrieval quality

## Further Reading

- "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks" (Lewis et al.)
- LangChain RAG documentation
- LlamaIndex documentation
- Pinecone learning center
