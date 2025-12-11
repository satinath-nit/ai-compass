# RAG Application Template

A template for building Retrieval-Augmented Generation applications.

## Project Structure

```
your-rag-app/
├── README.md
├── pyproject.toml
├── .env.example
├── src/
│   └── your_rag/
│       ├── __init__.py
│       ├── main.py
│       ├── config.py
│       ├── ingestion/
│       │   ├── __init__.py
│       │   ├── loader.py
│       │   ├── chunker.py
│       │   └── embedder.py
│       ├── retrieval/
│       │   ├── __init__.py
│       │   ├── vector_store.py
│       │   └── retriever.py
│       ├── generation/
│       │   ├── __init__.py
│       │   ├── llm.py
│       │   └── prompts.py
│       └── api/
│           ├── __init__.py
│           └── routes.py
├── data/
│   └── .gitkeep
├── tests/
│   └── __init__.py
└── scripts/
    ├── ingest.py
    └── query.py
```

## Quick Start

### 1. Setup

```bash
cp .env.example .env
pip install -e .
```

### 2. Ingest Documents

```bash
python scripts/ingest.py --source ./data
```

### 3. Query

```bash
python scripts/query.py "What is...?"
```

## Configuration

```python
# src/your_rag/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    # LLM
    openai_api_key: str
    model_name: str = "gpt-4o-mini"
    
    # Embeddings
    embedding_model: str = "text-embedding-3-small"
    embedding_dimension: int = 1536
    
    # Chunking
    chunk_size: int = 1000
    chunk_overlap: int = 200
    
    # Retrieval
    top_k: int = 5
    
    # Vector Store
    vector_store_path: str = "./vector_store"
    
    class Config:
        env_file = ".env"

settings = Settings()
```

## Core Components

### Document Loader

```python
# src/your_rag/ingestion/loader.py
from pathlib import Path
from dataclasses import dataclass

@dataclass
class Document:
    content: str
    metadata: dict
    source: str

class DocumentLoader:
    def load_file(self, path: str) -> Document:
        with open(path) as f:
            content = f.read()
        return Document(
            content=content,
            metadata={"source": path},
            source=path
        )
    
    def load_directory(self, path: str) -> list[Document]:
        documents = []
        for file_path in Path(path).glob("**/*"):
            if file_path.is_file() and file_path.suffix in [".txt", ".md"]:
                documents.append(self.load_file(str(file_path)))
        return documents
```

### Chunker

```python
# src/your_rag/ingestion/chunker.py
from ..config import settings

class RecursiveChunker:
    def __init__(
        self,
        chunk_size: int = settings.chunk_size,
        chunk_overlap: int = settings.chunk_overlap
    ):
        self.chunk_size = chunk_size
        self.chunk_overlap = chunk_overlap
        self.separators = ["\n\n", "\n", ". ", " ", ""]
    
    def chunk(self, document: Document) -> list[Document]:
        chunks = self._split(document.content, self.separators)
        return [
            Document(
                content=chunk,
                metadata={**document.metadata, "chunk_index": i},
                source=document.source
            )
            for i, chunk in enumerate(chunks)
        ]
    
    def _split(self, text: str, separators: list[str]) -> list[str]:
        # Implementation of recursive splitting
        pass
```

### Vector Store

```python
# src/your_rag/retrieval/vector_store.py
import chromadb
from ..config import settings

class VectorStore:
    def __init__(self, collection_name: str = "documents"):
        self.client = chromadb.PersistentClient(path=settings.vector_store_path)
        self.collection = self.client.get_or_create_collection(collection_name)
    
    def add(self, documents: list[Document], embeddings: list[list[float]]):
        self.collection.add(
            ids=[f"doc_{i}" for i in range(len(documents))],
            embeddings=embeddings,
            documents=[d.content for d in documents],
            metadatas=[d.metadata for d in documents]
        )
    
    def search(self, query_embedding: list[float], top_k: int = 5) -> list[dict]:
        results = self.collection.query(
            query_embeddings=[query_embedding],
            n_results=top_k
        )
        return results
```

### RAG Chain

```python
# src/your_rag/generation/llm.py
from openai import OpenAI
from ..config import settings

class RAGChain:
    def __init__(self, retriever, llm_client):
        self.retriever = retriever
        self.llm = llm_client
    
    def query(self, question: str) -> dict:
        # Retrieve
        documents = self.retriever.search(question)
        
        # Build context
        context = "\n\n".join([doc["content"] for doc in documents])
        
        # Generate
        prompt = f"""Answer based on the context below.
If the answer isn't in the context, say "I don't know."

Context:
{context}

Question: {question}

Answer:"""
        
        answer = self.llm.complete(prompt)
        
        return {
            "answer": answer,
            "sources": documents
        }
```

## API

```python
# src/your_rag/api/routes.py
from fastapi import APIRouter
from pydantic import BaseModel

router = APIRouter()

class QueryRequest(BaseModel):
    question: str

class QueryResponse(BaseModel):
    answer: str
    sources: list[dict]

@router.post("/query", response_model=QueryResponse)
async def query(request: QueryRequest):
    result = rag_chain.query(request.question)
    return QueryResponse(**result)
```

## Customization Checklist

- [ ] Configure chunk size for your documents
- [ ] Choose appropriate embedding model
- [ ] Customize the RAG prompt
- [ ] Add document preprocessing if needed
- [ ] Implement caching for embeddings
- [ ] Add evaluation metrics
