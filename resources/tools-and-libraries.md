# Tools and Libraries

A curated list of tools and libraries for AI/ML development.

## LLM Frameworks

### Application Frameworks

**LangChain**
- Purpose: Building LLM applications
- Features: Chains, agents, RAG, memory
- Language: Python, JavaScript
- Link: https://langchain.com/
- Best For: Complex LLM applications

**LlamaIndex**
- Purpose: Data framework for LLMs
- Features: Data ingestion, indexing, RAG
- Language: Python
- Link: https://llamaindex.ai/
- Best For: RAG applications

**Haystack**
- Purpose: NLP framework
- Features: Pipelines, retrieval, QA
- Language: Python
- Link: https://haystack.deepset.ai/
- Best For: Search and QA systems

**Semantic Kernel**
- Purpose: LLM orchestration
- Features: Plugins, planners, memory
- Language: Python, C#, Java
- Link: https://github.com/microsoft/semantic-kernel
- Best For: Enterprise applications

### Agent Frameworks

**AutoGen**
- Purpose: Multi-agent conversations
- Features: Agent orchestration, code execution
- Language: Python
- Link: https://github.com/microsoft/autogen
- Best For: Multi-agent systems

**CrewAI**
- Purpose: AI agent teams
- Features: Role-based agents, task management
- Language: Python
- Link: https://crewai.com/
- Best For: Collaborative agent workflows

**LangGraph**
- Purpose: Stateful agent workflows
- Features: Graph-based orchestration
- Language: Python
- Link: https://langchain-ai.github.io/langgraph/
- Best For: Complex agent logic

## LLM APIs and Providers

### Commercial APIs

| Provider | Models | Link |
|----------|--------|------|
| OpenAI | GPT-4, GPT-4o, o1 | platform.openai.com |
| Anthropic | Claude 3.5, Claude 3 | anthropic.com |
| Google | Gemini Pro, Gemini Ultra | ai.google.dev |
| Cohere | Command, Embed | cohere.com |
| Mistral | Mistral Large, Mixtral | mistral.ai |

### Open Source Model Hosting

**Hugging Face**
- Purpose: Model hub and inference
- Features: Thousands of models, inference API
- Link: https://huggingface.co/

**Ollama**
- Purpose: Local LLM running
- Features: Easy setup, many models
- Link: https://ollama.ai/

**vLLM**
- Purpose: High-throughput LLM serving
- Features: PagedAttention, continuous batching
- Link: https://vllm.ai/

**Text Generation Inference (TGI)**
- Purpose: Production LLM serving
- Features: Optimized inference, Hugging Face integration
- Link: https://github.com/huggingface/text-generation-inference

## Deep Learning Frameworks

### Core Frameworks

**PyTorch**
- Purpose: Deep learning framework
- Features: Dynamic graphs, research-friendly
- Link: https://pytorch.org/
- Best For: Research and production

**TensorFlow**
- Purpose: Deep learning framework
- Features: Production deployment, TensorBoard
- Link: https://tensorflow.org/
- Best For: Production systems

**JAX**
- Purpose: High-performance ML
- Features: Automatic differentiation, XLA
- Link: https://github.com/google/jax
- Best For: Research, TPU training

### High-Level APIs

**Hugging Face Transformers**
- Purpose: Transformer models
- Features: Pre-trained models, fine-tuning
- Link: https://huggingface.co/transformers/
- Best For: NLP tasks

**PyTorch Lightning**
- Purpose: PyTorch training framework
- Features: Organized training, distributed
- Link: https://lightning.ai/
- Best For: Structured PyTorch projects

**Keras**
- Purpose: High-level neural network API
- Features: Simple API, multiple backends
- Link: https://keras.io/
- Best For: Quick prototyping

## Vector Databases

| Database | Type | Best For | Link |
|----------|------|----------|------|
| Pinecone | Managed | Production, scale | pinecone.io |
| Weaviate | Open source | Hybrid search | weaviate.io |
| Milvus | Open source | Large scale | milvus.io |
| Qdrant | Open source | Performance | qdrant.tech |
| Chroma | Open source | Development | trychroma.com |
| pgvector | PostgreSQL extension | Existing Postgres | github.com/pgvector |

## MLOps Tools

### Experiment Tracking

**MLflow**
- Purpose: ML lifecycle management
- Features: Tracking, models, registry
- Link: https://mlflow.org/

**Weights & Biases**
- Purpose: Experiment tracking
- Features: Visualization, collaboration
- Link: https://wandb.ai/

**Neptune**
- Purpose: Experiment tracking
- Features: Metadata management
- Link: https://neptune.ai/

### Model Serving

**BentoML**
- Purpose: Model serving
- Features: Packaging, deployment
- Link: https://bentoml.com/

**Seldon Core**
- Purpose: ML deployment
- Features: Kubernetes-native
- Link: https://seldon.io/

**Ray Serve**
- Purpose: Scalable model serving
- Features: Distributed, Python-native
- Link: https://ray.io/

### Pipeline Orchestration

**Airflow**
- Purpose: Workflow orchestration
- Features: DAGs, scheduling
- Link: https://airflow.apache.org/

**Prefect**
- Purpose: Data workflow orchestration
- Features: Modern Python, observability
- Link: https://prefect.io/

**Kubeflow**
- Purpose: ML on Kubernetes
- Features: Pipelines, notebooks
- Link: https://kubeflow.org/

## Data Tools

### Data Processing

**Pandas**
- Purpose: Data manipulation
- Link: https://pandas.pydata.org/

**Polars**
- Purpose: Fast data processing
- Link: https://pola.rs/

**DuckDB**
- Purpose: Analytical SQL
- Link: https://duckdb.org/

### Data Versioning

**DVC**
- Purpose: Data version control
- Link: https://dvc.org/

**LakeFS**
- Purpose: Data lake versioning
- Link: https://lakefs.io/

## Evaluation Tools

**RAGAS**
- Purpose: RAG evaluation
- Features: Faithfulness, relevance metrics
- Link: https://ragas.io/

**DeepEval**
- Purpose: LLM evaluation
- Features: Multiple metrics, CI integration
- Link: https://deepeval.ai/

**Promptfoo**
- Purpose: Prompt testing
- Features: A/B testing, regression
- Link: https://promptfoo.dev/

## Development Tools

### IDEs and Extensions

**VS Code + Extensions**
- GitHub Copilot
- Python extension
- Jupyter extension

**JupyterLab**
- Purpose: Interactive development
- Link: https://jupyter.org/

**Cursor**
- Purpose: AI-native IDE
- Link: https://cursor.sh/

### Code Quality

**Ruff**
- Purpose: Python linting
- Link: https://ruff.rs/

**Black**
- Purpose: Python formatting
- Link: https://black.readthedocs.io/

**mypy**
- Purpose: Type checking
- Link: https://mypy-lang.org/

## Monitoring and Observability

**LangSmith**
- Purpose: LLM observability
- Features: Tracing, evaluation
- Link: https://smith.langchain.com/

**Langfuse**
- Purpose: LLM observability (open source)
- Features: Tracing, analytics
- Link: https://langfuse.com/

**Arize**
- Purpose: ML observability
- Features: Monitoring, troubleshooting
- Link: https://arize.com/

**WhyLabs**
- Purpose: AI observability
- Features: Data and model monitoring
- Link: https://whylabs.ai/

## Tool Selection Guide

| Use Case | Recommended Tools |
|----------|------------------|
| LLM Application | LangChain or LlamaIndex |
| RAG System | LlamaIndex + Pinecone/Qdrant |
| Multi-Agent | AutoGen or CrewAI |
| Model Training | PyTorch + Lightning |
| Experiment Tracking | MLflow or W&B |
| Model Serving | vLLM or BentoML |
| LLM Monitoring | LangSmith or Langfuse |
