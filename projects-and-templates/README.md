# Projects and Templates

Starter projects and templates to help you build AI applications.

## Starter Projects

### Beginner Projects

| Project | Description | Skills Practiced |
|---------|-------------|------------------|
| [chatbot-starter](./chatbot-starter/) | Simple conversational chatbot | API integration, prompting |
| [rag-qa-system](./rag-qa-system/) | Question answering with documents | RAG, embeddings, retrieval |
| [sentiment-analyzer](./sentiment-analyzer/) | Text sentiment classification | Classification, API usage |

### Intermediate Projects

| Project | Description | Skills Practiced |
|---------|-------------|------------------|
| [agent-with-tools](./agent-with-tools/) | Agent that uses external tools | Agent patterns, tool design |
| [multi-doc-summarizer](./multi-doc-summarizer/) | Summarize multiple documents | Chunking, synthesis |
| [code-reviewer](./code-reviewer/) | AI-powered code review | Code analysis, prompting |

### Advanced Projects

| Project | Description | Skills Practiced |
|---------|-------------|------------------|
| [multi-agent-system](./multi-agent-system/) | Collaborative agent team | Multi-agent, orchestration |
| [production-rag](./production-rag/) | Production-ready RAG system | MLOps, monitoring, evaluation |

## Templates

### Project Templates

| Template | Description |
|----------|-------------|
| [llm-app-template](./templates/llm-app-template/) | Basic LLM application structure |
| [rag-template](./templates/rag-template/) | RAG system boilerplate |
| [agent-template](./templates/agent-template/) | Agent application starter |
| [fastapi-llm](./templates/fastapi-llm/) | FastAPI backend for LLM apps |

### Documentation Templates

| Template | Description |
|----------|-------------|
| [model-card](./templates/model-card.md) | Document your models |
| [prompt-library](./templates/prompt-library.md) | Organize your prompts |
| [evaluation-report](./templates/evaluation-report.md) | Report evaluation results |
| [incident-postmortem](./templates/incident-postmortem.md) | AI incident analysis |

## Quick Start: Chatbot Starter

```python
# chatbot-starter/main.py
from openai import OpenAI

client = OpenAI()

def chat(user_message: str, history: list = None) -> str:
    """Simple chatbot with conversation history."""
    history = history or []
    
    messages = [
        {"role": "system", "content": "You are a helpful assistant."}
    ]
    messages.extend(history)
    messages.append({"role": "user", "content": user_message})
    
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=messages
    )
    
    return response.choices[0].message.content

# Usage
if __name__ == "__main__":
    history = []
    while True:
        user_input = input("You: ")
        if user_input.lower() == "quit":
            break
        
        response = chat(user_input, history)
        print(f"Assistant: {response}")
        
        history.append({"role": "user", "content": user_input})
        history.append({"role": "assistant", "content": response})
```

## Quick Start: RAG System

```python
# rag-qa-system/main.py
from openai import OpenAI
import numpy as np

client = OpenAI()

class SimpleRAG:
    def __init__(self):
        self.documents = []
        self.embeddings = []
    
    def add_document(self, text: str):
        """Add a document to the knowledge base."""
        embedding = self._embed(text)
        self.documents.append(text)
        self.embeddings.append(embedding)
    
    def query(self, question: str, top_k: int = 3) -> str:
        """Answer a question using retrieved context."""
        # Retrieve relevant documents
        query_embedding = self._embed(question)
        similarities = [
            np.dot(query_embedding, doc_emb)
            for doc_emb in self.embeddings
        ]
        top_indices = np.argsort(similarities)[-top_k:][::-1]
        context = "\n\n".join([self.documents[i] for i in top_indices])
        
        # Generate answer
        response = client.chat.completions.create(
            model="gpt-4o",
            messages=[
                {"role": "system", "content": f"Answer based on this context:\n\n{context}"},
                {"role": "user", "content": question}
            ]
        )
        
        return response.choices[0].message.content
    
    def _embed(self, text: str) -> list:
        """Get embedding for text."""
        response = client.embeddings.create(
            model="text-embedding-3-small",
            input=text
        )
        return response.data[0].embedding

# Usage
if __name__ == "__main__":
    rag = SimpleRAG()
    
    # Add documents
    rag.add_document("Python is a programming language created by Guido van Rossum.")
    rag.add_document("Machine learning is a subset of artificial intelligence.")
    rag.add_document("RAG stands for Retrieval-Augmented Generation.")
    
    # Query
    answer = rag.query("What is RAG?")
    print(answer)
```

## Model Card Template

```markdown
# Model Card: [Model Name]

## Model Details
- **Model type**: [e.g., Fine-tuned LLM, Classification model]
- **Base model**: [e.g., GPT-4, Llama 2]
- **Version**: [e.g., 1.0.0]
- **Date**: [Release date]

## Intended Use
- **Primary use case**: [Description]
- **Users**: [Who should use this]
- **Out of scope**: [What it shouldn't be used for]

## Training Data
- **Dataset**: [Description of training data]
- **Size**: [Number of examples]
- **Preprocessing**: [How data was prepared]

## Evaluation
- **Metrics**: [What was measured]
- **Results**: [Performance numbers]
- **Test set**: [Description of evaluation data]

## Limitations
- [Known limitation 1]
- [Known limitation 2]

## Ethical Considerations
- [Bias considerations]
- [Safety considerations]
```

## Contributing Projects

Have a project idea? See [CONTRIBUTING.md](../CONTRIBUTING.md) for how to add new projects and templates.
