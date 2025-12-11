# Multi-Document Summarizer

Summarize multiple documents into a coherent, comprehensive summary using map-reduce techniques.

## Project Structure

```
multi-doc-summarizer/
├── README.md
├── requirements.txt
├── .env.example
├── src/
│   ├── __init__.py
│   ├── document_loader.py
│   ├── summarizer.py
│   ├── strategies/
│   │   ├── __init__.py
│   │   ├── map_reduce.py
│   │   ├── refine.py
│   │   └── stuff.py
│   └── output_formatter.py
├── data/
│   └── .gitkeep
└── examples/
    ├── basic_summary.py
    └── compare_strategies.py
```

## Features

- Multiple summarization strategies (stuff, map-reduce, refine)
- Support for various document formats
- Customizable summary length
- Key points extraction
- Comparison across documents
- Export to multiple formats

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Add Documents

Place your documents in the `data/` folder.

### 3. Run Summarization

```bash
python examples/basic_summary.py
```

## Code Overview

### Summarization Strategies

```python
from abc import ABC, abstractmethod
from openai import OpenAI

class SummarizationStrategy(ABC):
    def __init__(self, client: OpenAI):
        self.client = client
    
    @abstractmethod
    def summarize(self, documents: list[str], max_length: int) -> str:
        pass

class StuffStrategy(SummarizationStrategy):
    """Concatenate all documents and summarize at once.
    Best for small document sets that fit in context."""
    
    def summarize(self, documents: list[str], max_length: int = 500) -> str:
        combined = "\n\n---\n\n".join(documents)
        
        response = self.client.chat.completions.create(
            model="gpt-4o",
            messages=[{
                "role": "user",
                "content": f"""Summarize the following documents in approximately {max_length} words.
Focus on the main themes and key points across all documents.

Documents:
{combined}

Summary:"""
            }]
        )
        return response.choices[0].message.content

class MapReduceStrategy(SummarizationStrategy):
    """Summarize each document, then combine summaries.
    Best for large document sets."""
    
    def summarize(self, documents: list[str], max_length: int = 500) -> str:
        # Map: Summarize each document
        summaries = []
        for doc in documents:
            response = self.client.chat.completions.create(
                model="gpt-4o-mini",
                messages=[{
                    "role": "user",
                    "content": f"Summarize this document in 2-3 paragraphs:\n\n{doc}"
                }]
            )
            summaries.append(response.choices[0].message.content)
        
        # Reduce: Combine summaries
        combined_summaries = "\n\n---\n\n".join(summaries)
        response = self.client.chat.completions.create(
            model="gpt-4o",
            messages=[{
                "role": "user",
                "content": f"""Combine these summaries into a single coherent summary of approximately {max_length} words.
Identify common themes and synthesize the information.

Individual Summaries:
{combined_summaries}

Combined Summary:"""
            }]
        )
        return response.choices[0].message.content

class RefineStrategy(SummarizationStrategy):
    """Iteratively refine summary with each new document.
    Best for maintaining coherence across many documents."""
    
    def summarize(self, documents: list[str], max_length: int = 500) -> str:
        # Start with first document
        response = self.client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[{
                "role": "user",
                "content": f"Summarize this document:\n\n{documents[0]}"
            }]
        )
        current_summary = response.choices[0].message.content
        
        # Refine with each subsequent document
        for doc in documents[1:]:
            response = self.client.chat.completions.create(
                model="gpt-4o",
                messages=[{
                    "role": "user",
                    "content": f"""Refine the existing summary by incorporating information from the new document.
Keep the summary coherent and approximately {max_length} words.

Existing Summary:
{current_summary}

New Document:
{doc}

Refined Summary:"""
                }]
            )
            current_summary = response.choices[0].message.content
        
        return current_summary
```

### Main Summarizer

```python
class MultiDocSummarizer:
    def __init__(self, api_key: str):
        self.client = OpenAI(api_key=api_key)
        self.strategies = {
            "stuff": StuffStrategy(self.client),
            "map_reduce": MapReduceStrategy(self.client),
            "refine": RefineStrategy(self.client)
        }
    
    def summarize(
        self, 
        documents: list[str], 
        strategy: str = "map_reduce",
        max_length: int = 500
    ) -> str:
        if strategy not in self.strategies:
            raise ValueError(f"Unknown strategy: {strategy}")
        
        return self.strategies[strategy].summarize(documents, max_length)
    
    def extract_key_points(self, documents: list[str], num_points: int = 10) -> list[str]:
        combined = "\n\n".join(documents)
        
        response = self.client.chat.completions.create(
            model="gpt-4o",
            messages=[{
                "role": "user",
                "content": f"""Extract the {num_points} most important key points from these documents.
Return as a numbered list.

Documents:
{combined}

Key Points:"""
            }]
        )
        
        # Parse numbered list
        content = response.choices[0].message.content
        points = [line.strip() for line in content.split("\n") if line.strip()]
        return points
    
    def compare_documents(self, documents: list[str]) -> dict:
        combined = "\n\n---\n\n".join([f"Document {i+1}:\n{doc}" for i, doc in enumerate(documents)])
        
        response = self.client.chat.completions.create(
            model="gpt-4o",
            messages=[{
                "role": "user",
                "content": f"""Compare and contrast these documents. Identify:
1. Common themes
2. Unique points in each document
3. Contradictions or disagreements

Documents:
{combined}

Respond in JSON format."""
            }],
            response_format={"type": "json_object"}
        )
        
        return json.loads(response.choices[0].message.content)
```

### Example Usage

```python
summarizer = MultiDocSummarizer(api_key=os.getenv("OPENAI_API_KEY"))

# Load documents
documents = [
    open("data/doc1.txt").read(),
    open("data/doc2.txt").read(),
    open("data/doc3.txt").read()
]

# Summarize with different strategies
summary = summarizer.summarize(documents, strategy="map_reduce", max_length=300)
print("Summary:", summary)

# Extract key points
key_points = summarizer.extract_key_points(documents, num_points=5)
print("Key Points:", key_points)

# Compare documents
comparison = summarizer.compare_documents(documents)
print("Comparison:", comparison)
```

## Strategy Comparison

| Strategy | Best For | Pros | Cons |
|----------|----------|------|------|
| Stuff | Small docs (<10k tokens total) | Simple, preserves context | Limited by context window |
| Map-Reduce | Large doc sets | Scalable, parallel | May lose cross-doc connections |
| Refine | Sequential docs | Maintains coherence | Slower, order-dependent |

## Exercises

1. **Add hierarchical summarization**: Create summaries at different detail levels
2. **Implement clustering**: Group similar documents before summarizing
3. **Add citation tracking**: Track which summary points come from which documents
4. **Build a web interface**: Create a drag-and-drop document summarizer

## Next Steps

- [Production RAG](../production-rag/) - Build a production-ready system
- [Code Reviewer](../code-reviewer/) - Summarize code changes
