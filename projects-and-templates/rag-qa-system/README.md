# RAG Q&A System

A Retrieval-Augmented Generation system for answering questions over your documents.

## Project Structure

```
rag-qa-system/
├── README.md
├── requirements.txt
├── .env.example
├── src/
│   ├── __init__.py
│   ├── document_loader.py
│   ├── embeddings.py
│   ├── vector_store.py
│   ├── retriever.py
│   └── qa_chain.py
├── data/
│   └── .gitkeep
└── examples/
    ├── basic_rag.py
    └── pdf_qa.py
```

## Features

- PDF and text document loading
- Chunking with overlap
- Vector storage with ChromaDB
- Semantic search retrieval
- Context-aware answer generation
- Source citation

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Set Up Environment

```bash
cp .env.example .env
# Add your OpenAI API key
```

### 3. Add Documents

Place your documents in the `data/` folder.

### 4. Run the Q&A System

```bash
python examples/basic_rag.py
```

## Code Overview

### Document Processing

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_community.document_loaders import PyPDFLoader, TextLoader

class DocumentProcessor:
    def __init__(self, chunk_size: int = 1000, chunk_overlap: int = 200):
        self.splitter = RecursiveCharacterTextSplitter(
            chunk_size=chunk_size,
            chunk_overlap=chunk_overlap,
            separators=["\n\n", "\n", ". ", " ", ""]
        )
    
    def load_pdf(self, path: str) -> list:
        loader = PyPDFLoader(path)
        documents = loader.load()
        return self.splitter.split_documents(documents)
    
    def load_text(self, path: str) -> list:
        loader = TextLoader(path)
        documents = loader.load()
        return self.splitter.split_documents(documents)
    
    def load_directory(self, path: str) -> list:
        all_docs = []
        for file in Path(path).glob("**/*"):
            if file.suffix == ".pdf":
                all_docs.extend(self.load_pdf(str(file)))
            elif file.suffix in [".txt", ".md"]:
                all_docs.extend(self.load_text(str(file)))
        return all_docs
```

### Vector Store

```python
import chromadb
from openai import OpenAI

class VectorStore:
    def __init__(self, collection_name: str = "documents"):
        self.client = chromadb.Client()
        self.collection = self.client.create_collection(collection_name)
        self.openai = OpenAI()
    
    def get_embedding(self, text: str) -> list:
        response = self.openai.embeddings.create(
            input=text,
            model="text-embedding-3-small"
        )
        return response.data[0].embedding
    
    def add_documents(self, documents: list):
        for i, doc in enumerate(documents):
            embedding = self.get_embedding(doc.page_content)
            self.collection.add(
                ids=[f"doc_{i}"],
                embeddings=[embedding],
                documents=[doc.page_content],
                metadatas=[doc.metadata]
            )
    
    def search(self, query: str, top_k: int = 5) -> list:
        query_embedding = self.get_embedding(query)
        results = self.collection.query(
            query_embeddings=[query_embedding],
            n_results=top_k
        )
        return results
```

### Q&A Chain

```python
class QAChain:
    def __init__(self, vector_store: VectorStore):
        self.vector_store = vector_store
        self.client = OpenAI()
    
    def answer(self, question: str, top_k: int = 5) -> dict:
        # Retrieve relevant documents
        results = self.vector_store.search(question, top_k)
        
        # Build context
        context = "\n\n".join(results["documents"][0])
        
        # Generate answer
        prompt = f"""Answer the question based on the provided context.
If the answer is not in the context, say "I don't have enough information."

Context:
{context}

Question: {question}

Answer:"""
        
        response = self.client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[{"role": "user", "content": prompt}]
        )
        
        return {
            "answer": response.choices[0].message.content,
            "sources": results["metadatas"][0]
        }
```

### Example Usage

```python
# Initialize components
processor = DocumentProcessor()
vector_store = VectorStore()
qa = QAChain(vector_store)

# Load and index documents
docs = processor.load_directory("./data")
vector_store.add_documents(docs)

# Ask questions
result = qa.answer("What is the main topic of these documents?")
print(f"Answer: {result['answer']}")
print(f"Sources: {result['sources']}")
```

## Architecture

```mermaid
flowchart TD
    subgraph Ingestion
        D[Documents] --> L[Loader]
        L --> C[Chunker]
        C --> E[Embedder]
        E --> V[Vector Store]
    end
    
    subgraph Query
        Q[Question] --> QE[Query Embedder]
        QE --> S[Search]
        V --> S
        S --> R[Retrieved Chunks]
        R --> P[Prompt Builder]
        Q --> P
        P --> LLM[LLM]
        LLM --> A[Answer]
    end
```

## Exercises

1. **Add reranking**: Implement a cross-encoder reranker for better retrieval
2. **Hybrid search**: Combine semantic search with BM25 keyword search
3. **Query expansion**: Generate multiple query variations for better recall
4. **Streaming answers**: Implement streaming response generation

## Next Steps

- [Production RAG](../production-rag/) - Scale your RAG system
- [Multi-Doc Summarizer](../multi-doc-summarizer/) - Summarize multiple documents
