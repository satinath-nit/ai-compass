# Software Engineering for AI

Building AI systems requires solid software engineering foundations. This guide covers the essential practices and tools you need to develop, test, and maintain AI projects effectively.

## Version Control with Git

Git is essential for tracking changes, collaborating with others, and maintaining reproducibility in AI projects.

### Basic Workflow

```bash
# Clone a repository
git clone https://github.com/username/repo.git

# Create a branch for your work
git checkout -b feature/add-new-model

# Stage and commit changes
git add model.py
git commit -m "Add transformer model implementation"

# Push to remote
git push origin feature/add-new-model

# Create a pull request for review
```

### Best Practices for AI Projects

**Commit Frequently**: Small, focused commits make it easier to track what changed and why.

**Write Meaningful Commit Messages**: Describe what and why, not how.
```
Good: "Fix data leakage in validation split"
Bad: "Update code"
```

**Use Branches**: Keep main/master stable. Develop features in branches.

**Don't Commit Large Files**: Use Git LFS for large files, or better yet, store data and models separately.

```bash
# .gitignore for AI projects
*.pkl
*.h5
*.pt
*.pth
data/
models/
__pycache__/
.ipynb_checkpoints/
wandb/
mlruns/
```

### Tracking Experiments

Git alone isn't enough for ML experiments. Consider:
- Experiment tracking tools (MLflow, Weights & Biases)
- DVC (Data Version Control) for data and model versioning
- Clear naming conventions for experiment branches

## Environment Management

Reproducibility requires consistent environments across development, testing, and production.

### Virtual Environments

Isolate project dependencies to avoid conflicts.

```bash
# Using venv (built into Python)
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# Using conda
conda create -n myproject python=3.10
conda activate myproject
```

### Dependency Management

**requirements.txt**: Simple list of dependencies.
```
numpy==1.24.0
pandas==2.0.0
torch==2.0.0
transformers==4.30.0
```

**pyproject.toml + Poetry**: Modern dependency management with lock files.
```toml
[tool.poetry.dependencies]
python = "^3.10"
numpy = "^1.24.0"
torch = "^2.0.0"
```

**conda environment.yml**: For conda environments.
```yaml
name: myproject
channels:
  - conda-forge
  - pytorch
dependencies:
  - python=3.10
  - pytorch
  - numpy
  - pip:
    - transformers
```

### Best Practices

1. **Pin versions**: Specify exact versions for reproducibility
2. **Separate dev dependencies**: Testing and linting tools shouldn't be in production
3. **Document setup**: Include clear instructions in README
4. **Use lock files**: Ensure everyone gets the same versions

```bash
# Generate requirements from current environment
pip freeze > requirements.txt

# Install from requirements
pip install -r requirements.txt
```

## Project Structure

A well-organized project structure makes code easier to understand and maintain.

### Recommended Structure

```
my_ai_project/
├── README.md
├── pyproject.toml
├── .gitignore
├── .env.example
├── src/
│   └── my_project/
│       ├── __init__.py
│       ├── data/
│       │   ├── __init__.py
│       │   ├── loader.py
│       │   └── preprocessing.py
│       ├── models/
│       │   ├── __init__.py
│       │   ├── base.py
│       │   └── transformer.py
│       ├── training/
│       │   ├── __init__.py
│       │   ├── trainer.py
│       │   └── callbacks.py
│       └── utils/
│           ├── __init__.py
│           └── helpers.py
├── tests/
│   ├── __init__.py
│   ├── test_data.py
│   └── test_models.py
├── notebooks/
│   └── exploration.ipynb
├── configs/
│   └── default.yaml
├── scripts/
│   ├── train.py
│   └── evaluate.py
└── docs/
    └── getting_started.md
```

### Key Principles

**Separate concerns**: Data loading, model definition, training logic, and utilities should be in different modules.

**Configuration files**: Don't hardcode hyperparameters. Use config files (YAML, JSON) or argument parsers.

**Scripts vs. modules**: Entry points (train.py, evaluate.py) should be thin wrappers around library code.

**Notebooks for exploration**: Use notebooks for experimentation, but move production code to modules.

## Testing

Testing is often neglected in AI projects but is crucial for reliability.

### Types of Tests

**Unit Tests**: Test individual functions and classes.
```python
def test_tokenizer():
    tokenizer = MyTokenizer()
    tokens = tokenizer.encode("Hello world")
    assert len(tokens) > 0
    assert tokenizer.decode(tokens) == "Hello world"
```

**Integration Tests**: Test components working together.
```python
def test_model_training():
    model = MyModel()
    data = create_dummy_data()
    trainer = Trainer(model, data)
    initial_loss = trainer.evaluate()
    trainer.train(epochs=1)
    final_loss = trainer.evaluate()
    assert final_loss < initial_loss
```

**Data Tests**: Validate data quality and assumptions.
```python
def test_data_no_nulls():
    df = load_training_data()
    assert df.isnull().sum().sum() == 0

def test_data_distribution():
    df = load_training_data()
    assert df['label'].value_counts().min() > 100  # No class too rare
```

### Testing Framework

```python
# Using pytest
# tests/test_model.py

import pytest
from my_project.models import MyModel

@pytest.fixture
def model():
    return MyModel(hidden_size=64)

def test_model_forward(model):
    input_tensor = torch.randn(2, 10)
    output = model(input_tensor)
    assert output.shape == (2, 5)

def test_model_backward(model):
    input_tensor = torch.randn(2, 10)
    output = model(input_tensor)
    loss = output.sum()
    loss.backward()
    assert model.linear.weight.grad is not None
```

Run tests:
```bash
pytest tests/
pytest tests/ -v  # Verbose
pytest tests/ --cov=src  # With coverage
```

## Debugging

Debugging AI code requires specific techniques beyond traditional debugging.

### Print Debugging

Simple but effective. Add strategic print statements.
```python
def forward(self, x):
    print(f"Input shape: {x.shape}")
    x = self.layer1(x)
    print(f"After layer1: {x.shape}, mean={x.mean():.4f}")
    # ...
```

### Using Debuggers

```python
# Insert breakpoint
import pdb; pdb.set_trace()

# Or in Python 3.7+
breakpoint()
```

Common pdb commands:
- `n`: Next line
- `s`: Step into function
- `c`: Continue
- `p variable`: Print variable
- `l`: List code around current line

### Debugging Neural Networks

**Check shapes**: Most errors are shape mismatches.
```python
def forward(self, x):
    assert x.dim() == 2, f"Expected 2D input, got {x.dim()}D"
    # ...
```

**Check for NaN/Inf**: Numerical instability causes silent failures.
```python
def check_tensor(tensor, name):
    if torch.isnan(tensor).any():
        raise ValueError(f"NaN detected in {name}")
    if torch.isinf(tensor).any():
        raise ValueError(f"Inf detected in {name}")
```

**Gradient checking**: Verify gradients are flowing.
```python
for name, param in model.named_parameters():
    if param.grad is not None:
        print(f"{name}: grad mean={param.grad.mean():.6f}")
    else:
        print(f"{name}: no gradient!")
```

**Overfit on small data**: If the model can't overfit a tiny dataset, something is wrong.
```python
# Debug: try to overfit on 10 samples
small_data = data[:10]
for epoch in range(1000):
    loss = train_step(model, small_data)
    if epoch % 100 == 0:
        print(f"Epoch {epoch}: loss={loss:.4f}")
# Loss should approach 0
```

## Logging

Proper logging is essential for debugging and monitoring.

### Python Logging

```python
import logging

# Configure logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('training.log'),
        logging.StreamHandler()
    ]
)

logger = logging.getLogger(__name__)

# Use in code
logger.info("Starting training")
logger.debug(f"Batch size: {batch_size}")
logger.warning("Learning rate seems high")
logger.error("Failed to load checkpoint")
```

### Logging Levels

- **DEBUG**: Detailed information for debugging
- **INFO**: General information about progress
- **WARNING**: Something unexpected but not critical
- **ERROR**: Something failed
- **CRITICAL**: Program cannot continue

### Experiment Logging

For ML experiments, log:
- Hyperparameters
- Training metrics (loss, accuracy per epoch)
- Validation metrics
- Model checkpoints
- Environment info (Python version, package versions, GPU)

```python
# Using a simple approach
experiment_log = {
    'hyperparameters': {
        'learning_rate': 0.001,
        'batch_size': 32,
        'epochs': 100
    },
    'metrics': [],
    'environment': {
        'python': sys.version,
        'torch': torch.__version__
    }
}

for epoch in range(epochs):
    train_loss = train_epoch()
    val_loss = validate()
    experiment_log['metrics'].append({
        'epoch': epoch,
        'train_loss': train_loss,
        'val_loss': val_loss
    })

with open('experiment_log.json', 'w') as f:
    json.dump(experiment_log, f)
```

## Code Quality

### Linting

Use linters to catch errors and enforce style.

```bash
# Install
pip install flake8 black isort mypy

# Run
flake8 src/
black src/
isort src/
mypy src/
```

### Type Hints

Type hints improve readability and catch errors.

```python
from typing import List, Optional, Tuple
import torch
from torch import Tensor

def process_batch(
    inputs: Tensor,
    labels: Tensor,
    mask: Optional[Tensor] = None
) -> Tuple[Tensor, float]:
    """Process a batch and return predictions and loss."""
    # ...
    return predictions, loss
```

### Documentation

Document your code for others (and future you).

```python
def train_model(
    model: nn.Module,
    train_loader: DataLoader,
    epochs: int = 10,
    learning_rate: float = 0.001
) -> Dict[str, List[float]]:
    """
    Train a model on the provided data.
    
    Args:
        model: The neural network to train
        train_loader: DataLoader providing training batches
        epochs: Number of training epochs
        learning_rate: Learning rate for optimizer
    
    Returns:
        Dictionary containing training history with keys:
        - 'loss': List of loss values per epoch
        - 'accuracy': List of accuracy values per epoch
    
    Example:
        >>> model = MyModel()
        >>> loader = DataLoader(dataset, batch_size=32)
        >>> history = train_model(model, loader, epochs=5)
        >>> print(history['loss'])
    """
    # Implementation
```

## Configuration Management

### Using Config Files

```yaml
# configs/experiment.yaml
model:
  name: transformer
  hidden_size: 256
  num_layers: 4
  dropout: 0.1

training:
  batch_size: 32
  learning_rate: 0.001
  epochs: 100
  early_stopping_patience: 10

data:
  train_path: data/train.csv
  val_path: data/val.csv
  max_length: 512
```

```python
import yaml

with open('configs/experiment.yaml') as f:
    config = yaml.safe_load(f)

model = Transformer(
    hidden_size=config['model']['hidden_size'],
    num_layers=config['model']['num_layers']
)
```

### Environment Variables

For sensitive information (API keys, paths).

```python
import os
from dotenv import load_dotenv

load_dotenv()  # Load from .env file

api_key = os.getenv('OPENAI_API_KEY')
data_path = os.getenv('DATA_PATH', 'data/')  # With default
```

```bash
# .env file (don't commit this!)
OPENAI_API_KEY=sk-...
DATA_PATH=/mnt/data/
```

## Try This

1. **Set Up a Project**: Create a new AI project with proper structure, virtual environment, and Git repository. Include a .gitignore and requirements.txt.

2. **Write Tests**: For an existing model or data processing function, write unit tests that verify correct behavior.

3. **Debug a Bug**: Intentionally introduce a bug (wrong shape, NaN values) and practice using debugging techniques to find it.

4. **Add Logging**: Add proper logging to a training script, including hyperparameters, metrics, and checkpoints.

## Further Reading

- "Clean Code" by Robert C. Martin
- "The Pragmatic Programmer" by Hunt and Thomas
- Real Python tutorials on testing and debugging
- PyTorch documentation on debugging
- "Effective Python" by Brett Slatkin
