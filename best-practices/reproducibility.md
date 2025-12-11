# Reproducibility in AI Systems

Reproducibility is essential for debugging, collaboration, and scientific rigor. This guide covers practices for building reproducible AI systems.

## Why Reproducibility Matters

Reproducibility enables:
- **Debugging**: Reproduce issues to fix them
- **Collaboration**: Others can build on your work
- **Validation**: Verify results are real
- **Compliance**: Meet audit requirements
- **Iteration**: Compare changes fairly

## Challenges in AI Reproducibility

| Challenge | Description | Impact |
|-----------|-------------|--------|
| Randomness | Random initialization, sampling | Different results each run |
| Data drift | Data changes over time | Can't reproduce with new data |
| Environment | Different packages, versions | Code breaks on other machines |
| Hardware | GPU differences | Numerical differences |
| External APIs | LLM API changes | Different outputs over time |

## Reproducibility Practices

### 1. Version Control Everything

```python
# What to version control
version_controlled = {
    "code": "All source code",
    "configs": "Configuration files",
    "prompts": "Prompt templates",
    "requirements": "Dependencies with versions",
    "documentation": "READMEs, docs",
    "tests": "Test files and fixtures"
}

# What NOT to version control (use .gitignore)
not_version_controlled = {
    "data": "Large datasets (use DVC)",
    "models": "Model weights (use model registry)",
    "secrets": "API keys, credentials",
    "outputs": "Generated files",
    "cache": "Temporary files"
}
```

### 2. Pin Dependencies

```python
# requirements.txt - Pin exact versions
"""
openai==1.12.0
langchain==0.1.0
numpy==1.24.3
pandas==2.0.3
scikit-learn==1.3.0
torch==2.1.0
transformers==4.36.0
"""

# Or use poetry for better dependency management
# pyproject.toml
"""
[tool.poetry.dependencies]
python = "^3.10"
openai = "1.12.0"
langchain = "0.1.0"
numpy = "1.24.3"
"""
```

### 3. Set Random Seeds

```python
import random
import numpy as np
import torch

def set_seed(seed: int = 42):
    """Set random seeds for reproducibility."""
    random.seed(seed)
    np.random.seed(seed)
    torch.manual_seed(seed)
    torch.cuda.manual_seed_all(seed)
    
    # For fully deterministic behavior (may impact performance)
    torch.backends.cudnn.deterministic = True
    torch.backends.cudnn.benchmark = False

# Use at the start of your script
set_seed(42)

# For LLM calls, use temperature=0
response = client.chat.completions.create(
    model="gpt-4o",
    messages=messages,
    temperature=0,  # Deterministic
    seed=42  # If supported by API
)
```

### 4. Version Data

```bash
# Using DVC (Data Version Control)

# Initialize DVC
dvc init

# Track data files
dvc add data/training_data.csv
dvc add data/evaluation_set.json

# Commit DVC files to git
git add data/training_data.csv.dvc data/evaluation_set.json.dvc
git commit -m "Add training and evaluation data"

# Push data to remote storage
dvc push
```

```python
# Data versioning in code
class DataVersion:
    def __init__(self, data_path: str):
        self.path = data_path
        self.version = self._compute_hash()
        self.metadata = self._load_metadata()
    
    def _compute_hash(self) -> str:
        """Compute hash of data file."""
        import hashlib
        with open(self.path, 'rb') as f:
            return hashlib.sha256(f.read()).hexdigest()[:12]
    
    def _load_metadata(self) -> dict:
        """Load or create metadata."""
        meta_path = f"{self.path}.meta.json"
        if os.path.exists(meta_path):
            with open(meta_path) as f:
                return json.load(f)
        return {}
    
    def save_metadata(self, metadata: dict):
        """Save metadata alongside data."""
        meta_path = f"{self.path}.meta.json"
        metadata["version"] = self.version
        metadata["created_at"] = datetime.utcnow().isoformat()
        with open(meta_path, 'w') as f:
            json.dump(metadata, f, indent=2)
```

### 5. Version Prompts

```python
class PromptVersioning:
    def __init__(self, prompts_dir: str = "prompts"):
        self.prompts_dir = Path(prompts_dir)
        self.prompts_dir.mkdir(exist_ok=True)
    
    def save_prompt(self, name: str, template: str, 
                    metadata: dict = None) -> str:
        """Save prompt with version."""
        version = self._compute_version(template)
        
        prompt_data = {
            "name": name,
            "version": version,
            "template": template,
            "metadata": metadata or {},
            "created_at": datetime.utcnow().isoformat()
        }
        
        # Save to versioned file
        filename = f"{name}_v{version}.json"
        with open(self.prompts_dir / filename, 'w') as f:
            json.dump(prompt_data, f, indent=2)
        
        # Update latest pointer
        latest_path = self.prompts_dir / f"{name}_latest.json"
        with open(latest_path, 'w') as f:
            json.dump({"version": version, "file": filename}, f)
        
        return version
    
    def load_prompt(self, name: str, version: str = "latest") -> dict:
        """Load prompt by name and version."""
        if version == "latest":
            latest_path = self.prompts_dir / f"{name}_latest.json"
            with open(latest_path) as f:
                latest = json.load(f)
            version = latest["version"]
        
        filename = f"{name}_v{version}.json"
        with open(self.prompts_dir / filename) as f:
            return json.load(f)
    
    def _compute_version(self, template: str) -> str:
        """Compute version hash from template."""
        import hashlib
        return hashlib.sha256(template.encode()).hexdigest()[:8]
```

### 6. Log Experiments

```python
import mlflow

class ExperimentLogger:
    def __init__(self, experiment_name: str):
        mlflow.set_experiment(experiment_name)
    
    def log_run(self, params: dict, metrics: dict, 
                artifacts: dict = None):
        """Log an experiment run."""
        with mlflow.start_run():
            # Log parameters
            mlflow.log_params(params)
            
            # Log metrics
            mlflow.log_metrics(metrics)
            
            # Log artifacts
            if artifacts:
                for name, path in artifacts.items():
                    mlflow.log_artifact(path)
            
            # Log environment
            mlflow.log_param("python_version", sys.version)
            mlflow.log_param("timestamp", datetime.utcnow().isoformat())
    
    def log_llm_call(self, prompt: str, response: str,
                     model: str, params: dict):
        """Log LLM API call for reproducibility."""
        with mlflow.start_run(nested=True):
            mlflow.log_param("model", model)
            mlflow.log_params(params)
            mlflow.log_text(prompt, "prompt.txt")
            mlflow.log_text(response, "response.txt")

# Usage
logger = ExperimentLogger("my_experiment")

logger.log_run(
    params={
        "model": "gpt-4o",
        "temperature": 0,
        "prompt_version": "v1.2.3"
    },
    metrics={
        "accuracy": 0.85,
        "latency_ms": 1200
    },
    artifacts={
        "evaluation_results": "results/eval.json"
    }
)
```

### 7. Containerization

```dockerfile
# Dockerfile for reproducible environment
FROM python:3.10-slim

# Set environment variables
ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1

# Install system dependencies
RUN apt-get update && apt-get install -y \
    git \
    && rm -rf /var/lib/apt/lists/*

# Set working directory
WORKDIR /app

# Copy requirements first (for caching)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Set random seed
ENV RANDOM_SEED=42

# Run application
CMD ["python", "main.py"]
```

```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build: .
    environment:
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - RANDOM_SEED=42
    volumes:
      - ./data:/app/data
      - ./outputs:/app/outputs
```

### 8. Configuration Management

```python
from dataclasses import dataclass
from typing import Optional
import yaml

@dataclass
class ModelConfig:
    name: str
    temperature: float = 0.0
    max_tokens: int = 1000
    seed: Optional[int] = 42

@dataclass
class DataConfig:
    train_path: str
    eval_path: str
    version: str

@dataclass
class ExperimentConfig:
    name: str
    model: ModelConfig
    data: DataConfig
    random_seed: int = 42
    
    @classmethod
    def from_yaml(cls, path: str) -> 'ExperimentConfig':
        with open(path) as f:
            config = yaml.safe_load(f)
        
        return cls(
            name=config['name'],
            model=ModelConfig(**config['model']),
            data=DataConfig(**config['data']),
            random_seed=config.get('random_seed', 42)
        )
    
    def to_yaml(self, path: str):
        config = {
            'name': self.name,
            'model': {
                'name': self.model.name,
                'temperature': self.model.temperature,
                'max_tokens': self.model.max_tokens,
                'seed': self.model.seed
            },
            'data': {
                'train_path': self.data.train_path,
                'eval_path': self.data.eval_path,
                'version': self.data.version
            },
            'random_seed': self.random_seed
        }
        with open(path, 'w') as f:
            yaml.dump(config, f, default_flow_style=False)
```

```yaml
# config/experiment_v1.yaml
name: baseline_experiment
random_seed: 42

model:
  name: gpt-4o
  temperature: 0.0
  max_tokens: 1000
  seed: 42

data:
  train_path: data/train_v1.json
  eval_path: data/eval_v1.json
  version: "1.0.0"
```

## LLM-Specific Reproducibility

### Handling API Variability

```python
class ReproducibleLLM:
    def __init__(self, client, cache_dir: str = ".llm_cache"):
        self.client = client
        self.cache_dir = Path(cache_dir)
        self.cache_dir.mkdir(exist_ok=True)
    
    def generate(self, messages: list, **kwargs) -> str:
        """Generate with caching for reproducibility."""
        # Create cache key
        cache_key = self._cache_key(messages, kwargs)
        cache_path = self.cache_dir / f"{cache_key}.json"
        
        # Check cache
        if cache_path.exists():
            with open(cache_path) as f:
                cached = json.load(f)
            return cached["response"]
        
        # Generate
        response = self.client.chat.completions.create(
            messages=messages,
            temperature=0,  # Deterministic
            **kwargs
        )
        result = response.choices[0].message.content
        
        # Cache
        with open(cache_path, 'w') as f:
            json.dump({
                "messages": messages,
                "kwargs": kwargs,
                "response": result,
                "timestamp": datetime.utcnow().isoformat()
            }, f)
        
        return result
    
    def _cache_key(self, messages: list, kwargs: dict) -> str:
        content = json.dumps({"messages": messages, "kwargs": kwargs}, sort_keys=True)
        return hashlib.sha256(content.encode()).hexdigest()[:16]
```

### Snapshot Testing

```python
class SnapshotTester:
    def __init__(self, snapshots_dir: str = "snapshots"):
        self.snapshots_dir = Path(snapshots_dir)
        self.snapshots_dir.mkdir(exist_ok=True)
    
    def test_or_update(self, name: str, output: str, 
                       update: bool = False) -> bool:
        """Test output against snapshot or update snapshot."""
        snapshot_path = self.snapshots_dir / f"{name}.txt"
        
        if update or not snapshot_path.exists():
            # Update snapshot
            with open(snapshot_path, 'w') as f:
                f.write(output)
            return True
        
        # Compare with snapshot
        with open(snapshot_path) as f:
            expected = f.read()
        
        if output == expected:
            return True
        else:
            # Show diff
            import difflib
            diff = difflib.unified_diff(
                expected.splitlines(),
                output.splitlines(),
                lineterm=''
            )
            print('\n'.join(diff))
            return False

# Usage in tests
def test_summarization():
    tester = SnapshotTester()
    
    response = llm.generate("Summarize: " + test_document)
    
    assert tester.test_or_update("summarization_test", response)
```

## Reproducibility Checklist

### Code
- [ ] All code in version control
- [ ] Dependencies pinned with versions
- [ ] Configuration externalized
- [ ] Random seeds set

### Data
- [ ] Data versioned (DVC or similar)
- [ ] Data preprocessing documented
- [ ] Train/test splits reproducible

### Experiments
- [ ] Experiments logged
- [ ] Parameters recorded
- [ ] Results saved
- [ ] Environment captured

### Documentation
- [ ] README with setup instructions
- [ ] Configuration documented
- [ ] Results documented

## Try This

1. **Add seed setting**: Ensure all random operations use seeds
2. **Version your prompts**: Implement prompt versioning
3. **Set up experiment logging**: Use MLflow or similar
4. **Create reproducible environment**: Containerize your application
