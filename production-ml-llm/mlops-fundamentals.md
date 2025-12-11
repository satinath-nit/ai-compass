# MLOps Fundamentals

MLOps (Machine Learning Operations) applies DevOps principles to machine learning systems. This guide covers the core concepts and practices for operationalizing ML and LLM systems.

## What is MLOps?

MLOps is a set of practices that combines Machine Learning, DevOps, and Data Engineering to deploy and maintain ML systems in production reliably and efficiently.

### Traditional Software vs ML Systems

| Aspect | Traditional Software | ML Systems |
|--------|---------------------|------------|
| Behavior | Defined by code | Defined by code + data + model |
| Testing | Deterministic | Probabilistic |
| Versioning | Code only | Code + data + model + config |
| Debugging | Stack traces | Model behavior analysis |
| Updates | Deploy new code | Retrain, evaluate, deploy |

## Core MLOps Practices

### 1. Version Control Everything

**Code versioning** (standard Git):
```bash
git init
git add .
git commit -m "Initial model implementation"
```

**Data versioning** (DVC example):
```bash
# Initialize DVC
dvc init

# Track data files
dvc add data/training_data.csv

# Push to remote storage
dvc push
```

**Model versioning**:
```python
import mlflow

# Log model with MLflow
with mlflow.start_run():
    mlflow.log_params({
        "model_type": "random_forest",
        "n_estimators": 100,
        "max_depth": 10
    })
    
    mlflow.log_metrics({
        "accuracy": 0.95,
        "f1_score": 0.93
    })
    
    mlflow.sklearn.log_model(model, "model")
```

**Prompt versioning** (for LLMs):
```python
class PromptVersion:
    def __init__(self, version: str, template: str, metadata: dict):
        self.version = version
        self.template = template
        self.metadata = metadata
        self.created_at = datetime.utcnow()
    
    def to_dict(self):
        return {
            "version": self.version,
            "template": self.template,
            "metadata": self.metadata,
            "created_at": self.created_at.isoformat()
        }

# Store prompts with versions
prompts = {
    "summarize_v1": PromptVersion(
        version="1.0.0",
        template="Summarize the following text:\n\n{text}",
        metadata={"author": "team", "task": "summarization"}
    ),
    "summarize_v2": PromptVersion(
        version="2.0.0",
        template="Provide a concise summary of the following text. Focus on key points.\n\n{text}",
        metadata={"author": "team", "task": "summarization", "improvement": "added focus instruction"}
    )
}
```

### 2. Automated Pipelines

**Training pipeline**:
```python
from prefect import flow, task

@task
def load_data(path: str):
    return pd.read_csv(path)

@task
def preprocess(data):
    # Feature engineering, cleaning
    return processed_data

@task
def train_model(data, params):
    model = RandomForestClassifier(**params)
    model.fit(data.X, data.y)
    return model

@task
def evaluate(model, test_data):
    predictions = model.predict(test_data.X)
    return {
        "accuracy": accuracy_score(test_data.y, predictions),
        "f1": f1_score(test_data.y, predictions)
    }

@task
def register_model(model, metrics, threshold=0.9):
    if metrics["accuracy"] >= threshold:
        mlflow.sklearn.log_model(model, "production_model")
        return True
    return False

@flow
def training_pipeline(data_path: str, params: dict):
    data = load_data(data_path)
    processed = preprocess(data)
    train, test = split_data(processed)
    model = train_model(train, params)
    metrics = evaluate(model, test)
    registered = register_model(model, metrics)
    return {"metrics": metrics, "registered": registered}
```

**LLM evaluation pipeline**:
```python
@flow
def llm_evaluation_pipeline(prompt_version: str, test_cases: list):
    prompt = load_prompt(prompt_version)
    
    results = []
    for case in test_cases:
        # Generate response
        response = generate(prompt, case["input"])
        
        # Evaluate
        scores = evaluate_response(
            response=response,
            expected=case.get("expected"),
            criteria=case.get("criteria")
        )
        
        results.append({
            "input": case["input"],
            "response": response,
            "scores": scores
        })
    
    # Aggregate metrics
    metrics = aggregate_scores(results)
    
    # Log results
    log_evaluation(prompt_version, metrics, results)
    
    return metrics
```

### 3. Continuous Integration/Deployment

**CI for ML** (.github/workflows/ml-ci.yml):
```yaml
name: ML CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'
      
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install pytest pytest-cov
      
      - name: Run unit tests
        run: pytest tests/unit --cov=src
      
      - name: Run model tests
        run: pytest tests/model --cov=src
      
      - name: Check code quality
        run: |
          ruff check src/
          mypy src/

  evaluate:
    runs-on: ubuntu-latest
    needs: test
    steps:
      - uses: actions/checkout@v3
      
      - name: Run evaluation
        run: python scripts/evaluate.py
      
      - name: Check metrics threshold
        run: python scripts/check_metrics.py
```

**CD for ML**:
```yaml
name: ML CD

on:
  workflow_run:
    workflows: ["ML CI"]
    types: [completed]
    branches: [main]

jobs:
  deploy:
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to staging
        run: |
          # Deploy model to staging
          python scripts/deploy.py --env staging
      
      - name: Run integration tests
        run: pytest tests/integration
      
      - name: Deploy to production
        if: success()
        run: |
          python scripts/deploy.py --env production
```

### 4. Feature Stores

Feature stores provide centralized management of ML features.

```python
from feast import FeatureStore, Entity, Feature, FeatureView
from feast.types import Float32, Int64

# Define entities
customer = Entity(
    name="customer_id",
    value_type=Int64,
    description="Customer identifier"
)

# Define feature view
customer_features = FeatureView(
    name="customer_features",
    entities=[customer],
    ttl=timedelta(days=1),
    features=[
        Feature(name="total_purchases", dtype=Float32),
        Feature(name="avg_order_value", dtype=Float32),
        Feature(name="days_since_last_order", dtype=Int64),
    ],
    source=customer_data_source
)

# Use features
store = FeatureStore(repo_path=".")

# Get features for training
training_df = store.get_historical_features(
    entity_df=entity_df,
    features=[
        "customer_features:total_purchases",
        "customer_features:avg_order_value",
    ]
).to_df()

# Get features for inference
online_features = store.get_online_features(
    features=[
        "customer_features:total_purchases",
        "customer_features:avg_order_value",
    ],
    entity_rows=[{"customer_id": 12345}]
).to_dict()
```

### 5. Model Registry

```python
import mlflow
from mlflow.tracking import MlflowClient

client = MlflowClient()

# Register model
model_uri = f"runs:/{run_id}/model"
model_version = mlflow.register_model(model_uri, "ProductRecommender")

# Transition to staging
client.transition_model_version_stage(
    name="ProductRecommender",
    version=model_version.version,
    stage="Staging"
)

# After validation, promote to production
client.transition_model_version_stage(
    name="ProductRecommender",
    version=model_version.version,
    stage="Production"
)

# Load production model
model = mlflow.pyfunc.load_model("models:/ProductRecommender/Production")
```

## LLMOps: MLOps for LLMs

LLM applications have unique operational needs.

### Prompt Management

```python
class PromptRegistry:
    def __init__(self, storage):
        self.storage = storage
    
    def register(self, name: str, version: str, template: str, 
                 metadata: dict = None):
        prompt = {
            "name": name,
            "version": version,
            "template": template,
            "metadata": metadata or {},
            "created_at": datetime.utcnow().isoformat(),
            "status": "draft"
        }
        self.storage.save(f"{name}/{version}", prompt)
        return prompt
    
    def promote(self, name: str, version: str, stage: str):
        prompt = self.storage.get(f"{name}/{version}")
        prompt["status"] = stage
        prompt["promoted_at"] = datetime.utcnow().isoformat()
        self.storage.save(f"{name}/{version}", prompt)
        
        if stage == "production":
            self.storage.set_alias(f"{name}/production", f"{name}/{version}")
    
    def get_production(self, name: str):
        return self.storage.get(f"{name}/production")
```

### Provider Abstraction

```python
from abc import ABC, abstractmethod

class LLMProvider(ABC):
    @abstractmethod
    def generate(self, messages: list, **kwargs) -> str:
        pass

class OpenAIProvider(LLMProvider):
    def __init__(self):
        self.client = OpenAI()
    
    def generate(self, messages: list, **kwargs) -> str:
        response = self.client.chat.completions.create(
            model=kwargs.get("model", "gpt-4o"),
            messages=messages,
            **kwargs
        )
        return response.choices[0].message.content

class AnthropicProvider(LLMProvider):
    def __init__(self):
        self.client = Anthropic()
    
    def generate(self, messages: list, **kwargs) -> str:
        response = self.client.messages.create(
            model=kwargs.get("model", "claude-3-5-sonnet-20241022"),
            messages=messages,
            **kwargs
        )
        return response.content[0].text

class LLMRouter:
    def __init__(self, providers: dict, default: str = "openai"):
        self.providers = providers
        self.default = default
    
    def generate(self, messages: list, provider: str = None, **kwargs) -> str:
        provider_name = provider or self.default
        return self.providers[provider_name].generate(messages, **kwargs)

# Usage
router = LLMRouter({
    "openai": OpenAIProvider(),
    "anthropic": AnthropicProvider()
})

# Can switch providers easily
response = router.generate(messages, provider="anthropic")
```

### Caching Layer

```python
import hashlib
import redis

class LLMCache:
    def __init__(self, redis_client: redis.Redis, ttl: int = 3600):
        self.redis = redis_client
        self.ttl = ttl
    
    def _cache_key(self, messages: list, params: dict) -> str:
        content = json.dumps({
            "messages": messages,
            "params": {k: v for k, v in params.items() 
                      if k not in ["stream"]}
        }, sort_keys=True)
        return f"llm:{hashlib.sha256(content.encode()).hexdigest()}"
    
    def get(self, messages: list, params: dict) -> str | None:
        key = self._cache_key(messages, params)
        cached = self.redis.get(key)
        return cached.decode() if cached else None
    
    def set(self, messages: list, params: dict, response: str):
        key = self._cache_key(messages, params)
        self.redis.setex(key, self.ttl, response)

class CachedLLM:
    def __init__(self, provider: LLMProvider, cache: LLMCache):
        self.provider = provider
        self.cache = cache
    
    def generate(self, messages: list, **kwargs) -> str:
        # Check cache
        cached = self.cache.get(messages, kwargs)
        if cached:
            return cached
        
        # Generate
        response = self.provider.generate(messages, **kwargs)
        
        # Cache (only for deterministic requests)
        if kwargs.get("temperature", 1) == 0:
            self.cache.set(messages, kwargs, response)
        
        return response
```

## Infrastructure Patterns

### Containerization

```dockerfile
# Dockerfile for ML service
FROM python:3.10-slim

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY src/ ./src/
COPY models/ ./models/

# Run service
CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ml-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: ml-service
  template:
    metadata:
      labels:
        app: ml-service
    spec:
      containers:
      - name: ml-service
        image: ml-service:latest
        resources:
          requests:
            memory: "2Gi"
            cpu: "1"
          limits:
            memory: "4Gi"
            cpu: "2"
        env:
        - name: MODEL_PATH
          value: "/models/production"
        - name: OPENAI_API_KEY
          valueFrom:
            secretKeyRef:
              name: llm-secrets
              key: openai-api-key
        ports:
        - containerPort: 8000
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8000
          initialDelaySeconds: 5
          periodSeconds: 5
```

## Try This

1. **Set up version control**: Implement versioning for your prompts and models
2. **Build a pipeline**: Create an automated evaluation pipeline
3. **Implement caching**: Add a caching layer to reduce costs
4. **Create a registry**: Build a simple prompt/model registry
