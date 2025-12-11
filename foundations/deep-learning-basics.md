# Deep Learning Basics

Deep learning is a subset of machine learning that uses neural networks with multiple layers to learn hierarchical representations of data. This guide covers the fundamental concepts you need before working with modern AI systems like LLMs.

## Neural Networks

### The Neuron

A single neuron takes multiple inputs, multiplies each by a weight, sums them up, adds a bias, and passes the result through an activation function.

```
output = activation(w1*x1 + w2*x2 + ... + wn*xn + bias)
```

```python
import numpy as np

def neuron(inputs, weights, bias, activation_fn):
    z = np.dot(inputs, weights) + bias
    return activation_fn(z)
```

### Layers

Neurons are organized into layers:

**Input Layer**: Receives the raw data. One neuron per feature.

**Hidden Layers**: Intermediate layers that learn representations. The "deep" in deep learning refers to having multiple hidden layers.

**Output Layer**: Produces the final prediction. Structure depends on the task (one neuron for regression, multiple for classification).

```python
import torch.nn as nn

# Simple neural network with 2 hidden layers
model = nn.Sequential(
    nn.Linear(10, 64),    # Input: 10 features -> 64 neurons
    nn.ReLU(),
    nn.Linear(64, 32),    # 64 -> 32 neurons
    nn.ReLU(),
    nn.Linear(32, 1)      # 32 -> 1 output
)
```

### Activation Functions

Activation functions introduce non-linearity, allowing networks to learn complex patterns.

**ReLU (Rectified Linear Unit)**: Returns max(0, x). Simple, fast, and works well in practice. The default choice for hidden layers.

```python
def relu(x):
    return np.maximum(0, x)
```

**Sigmoid**: Squashes values to (0, 1). Used for binary classification output.

```python
def sigmoid(x):
    return 1 / (1 + np.exp(-x))
```

**Softmax**: Converts a vector of values to probabilities that sum to 1. Used for multi-class classification output.

```python
def softmax(x):
    exp_x = np.exp(x - np.max(x))  # Subtract max for numerical stability
    return exp_x / exp_x.sum()
```

**Tanh**: Squashes values to (-1, 1). Sometimes used in RNNs.

**GELU**: Smooth approximation of ReLU. Used in transformers and modern architectures.

## Training Neural Networks

### Forward Pass

Data flows through the network from input to output, producing a prediction.

```python
def forward(x, weights, biases):
    # Layer 1
    z1 = np.dot(x, weights[0]) + biases[0]
    a1 = relu(z1)
    
    # Layer 2
    z2 = np.dot(a1, weights[1]) + biases[1]
    a2 = relu(z2)
    
    # Output layer
    z3 = np.dot(a2, weights[2]) + biases[2]
    output = sigmoid(z3)
    
    return output
```

### Loss Functions

The loss function measures how wrong the predictions are.

**Mean Squared Error**: For regression tasks.
```python
mse_loss = np.mean((predictions - targets) ** 2)
```

**Binary Cross-Entropy**: For binary classification.
```python
bce_loss = -np.mean(targets * np.log(predictions) + (1 - targets) * np.log(1 - predictions))
```

**Categorical Cross-Entropy**: For multi-class classification.
```python
cce_loss = -np.sum(targets * np.log(predictions))
```

### Backpropagation

Backpropagation computes gradients of the loss with respect to each weight using the chain rule. These gradients tell us how to adjust weights to reduce the loss.

The process:
1. Forward pass: Compute predictions
2. Compute loss
3. Backward pass: Compute gradients layer by layer, from output to input
4. Update weights using gradients

```python
# PyTorch handles backpropagation automatically
loss = criterion(predictions, targets)
loss.backward()  # Computes gradients
optimizer.step()  # Updates weights
```

### Gradient Descent Variants

**Batch Gradient Descent**: Computes gradients on the entire dataset. Stable but slow.

**Stochastic Gradient Descent (SGD)**: Computes gradients on one sample at a time. Fast but noisy.

**Mini-Batch Gradient Descent**: Computes gradients on small batches (typically 32-256 samples). The standard approach.

### Optimizers

**SGD with Momentum**: Accumulates past gradients to smooth updates and escape local minima.

```python
optimizer = torch.optim.SGD(model.parameters(), lr=0.01, momentum=0.9)
```

**Adam**: Combines momentum with adaptive learning rates per parameter. The most commonly used optimizer.

```python
optimizer = torch.optim.Adam(model.parameters(), lr=0.001)
```

**AdamW**: Adam with decoupled weight decay. Often preferred for transformers.

```python
optimizer = torch.optim.AdamW(model.parameters(), lr=0.001, weight_decay=0.01)
```

### Learning Rate

The learning rate controls step size during optimization. Too high causes instability; too low causes slow convergence.

**Learning Rate Schedules**: Adjust the learning rate during training.

```python
# Reduce LR when validation loss plateaus
scheduler = torch.optim.lr_scheduler.ReduceLROnPlateau(optimizer, patience=5)

# Cosine annealing
scheduler = torch.optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=100)

# Warmup + decay (common for transformers)
# Start with low LR, increase linearly, then decay
```

## Common Architectures

### Feedforward Networks (MLPs)

Fully connected layers where each neuron connects to all neurons in the next layer. Good for tabular data.

```python
class MLP(nn.Module):
    def __init__(self, input_size, hidden_sizes, output_size):
        super().__init__()
        layers = []
        prev_size = input_size
        for hidden_size in hidden_sizes:
            layers.append(nn.Linear(prev_size, hidden_size))
            layers.append(nn.ReLU())
            layers.append(nn.Dropout(0.2))
            prev_size = hidden_size
        layers.append(nn.Linear(prev_size, output_size))
        self.network = nn.Sequential(*layers)
    
    def forward(self, x):
        return self.network(x)
```

### Convolutional Neural Networks (CNNs)

Designed for grid-like data (images). Use convolution operations to detect local patterns.

**Convolution**: Slides a small filter across the input, computing dot products. Detects features like edges, textures, shapes.

**Pooling**: Reduces spatial dimensions while retaining important information. Max pooling takes the maximum value in each region.

```python
class SimpleCNN(nn.Module):
    def __init__(self, num_classes):
        super().__init__()
        self.conv_layers = nn.Sequential(
            nn.Conv2d(3, 32, kernel_size=3, padding=1),
            nn.ReLU(),
            nn.MaxPool2d(2),
            nn.Conv2d(32, 64, kernel_size=3, padding=1),
            nn.ReLU(),
            nn.MaxPool2d(2),
        )
        self.fc_layers = nn.Sequential(
            nn.Flatten(),
            nn.Linear(64 * 8 * 8, 128),
            nn.ReLU(),
            nn.Linear(128, num_classes)
        )
    
    def forward(self, x):
        x = self.conv_layers(x)
        x = self.fc_layers(x)
        return x
```

### Recurrent Neural Networks (RNNs)

Designed for sequential data. Maintain a hidden state that captures information from previous time steps.

**Vanilla RNN**: Simple but suffers from vanishing gradients for long sequences.

**LSTM (Long Short-Term Memory)**: Uses gates to control information flow, handling long-range dependencies better.

**GRU (Gated Recurrent Unit)**: Simplified version of LSTM with fewer parameters.

```python
class LSTMModel(nn.Module):
    def __init__(self, vocab_size, embedding_dim, hidden_dim, output_dim):
        super().__init__()
        self.embedding = nn.Embedding(vocab_size, embedding_dim)
        self.lstm = nn.LSTM(embedding_dim, hidden_dim, batch_first=True)
        self.fc = nn.Linear(hidden_dim, output_dim)
    
    def forward(self, x):
        embedded = self.embedding(x)
        output, (hidden, cell) = self.lstm(embedded)
        return self.fc(hidden[-1])
```

### Transformers

The architecture behind modern LLMs. Uses self-attention to process all positions in parallel while capturing relationships between any positions.

**Self-Attention**: Each position attends to all other positions, computing weighted combinations based on relevance.

**Multi-Head Attention**: Multiple attention mechanisms in parallel, each learning different relationships.

**Positional Encoding**: Since transformers process all positions in parallel, position information must be explicitly added.

```python
# Simplified attention mechanism
def attention(query, key, value):
    scores = torch.matmul(query, key.transpose(-2, -1)) / math.sqrt(key.size(-1))
    weights = torch.softmax(scores, dim=-1)
    return torch.matmul(weights, value)
```

We'll cover transformers in more detail in the LLM Fundamentals section.

## Embeddings

Embeddings are dense vector representations of discrete items (words, users, products). They capture semantic relationships in continuous space.

**Word Embeddings**: Words with similar meanings have similar vectors.

```python
# "king" - "man" + "woman" ≈ "queen"
embedding = nn.Embedding(vocab_size, embedding_dim)
word_vectors = embedding(word_indices)
```

**Learned Embeddings**: The network learns embeddings during training for the specific task.

**Pre-trained Embeddings**: Use embeddings trained on large corpora (Word2Vec, GloVe, or from LLMs).

## Regularization Techniques

### Dropout

Randomly sets neurons to zero during training, preventing co-adaptation.

```python
self.dropout = nn.Dropout(p=0.5)  # 50% dropout rate
x = self.dropout(x)  # Only active during training
```

### Batch Normalization

Normalizes layer inputs to have zero mean and unit variance. Stabilizes training and allows higher learning rates.

```python
self.bn = nn.BatchNorm1d(num_features)
x = self.bn(x)
```

### Layer Normalization

Normalizes across features for each sample. Preferred for transformers and RNNs.

```python
self.ln = nn.LayerNorm(hidden_size)
x = self.ln(x)
```

### Weight Decay

Adds L2 penalty on weights to the loss, encouraging smaller weights.

```python
optimizer = torch.optim.Adam(model.parameters(), lr=0.001, weight_decay=0.01)
```

### Early Stopping

Stop training when validation performance stops improving.

```python
best_val_loss = float('inf')
patience_counter = 0

for epoch in range(max_epochs):
    train_loss = train_one_epoch()
    val_loss = validate()
    
    if val_loss < best_val_loss:
        best_val_loss = val_loss
        patience_counter = 0
        save_checkpoint()
    else:
        patience_counter += 1
        if patience_counter >= patience:
            print("Early stopping")
            break
```

## Training Loop

A complete training loop in PyTorch:

```python
import torch
import torch.nn as nn
from torch.utils.data import DataLoader

# Setup
model = MyModel()
criterion = nn.CrossEntropyLoss()
optimizer = torch.optim.Adam(model.parameters(), lr=0.001)
train_loader = DataLoader(train_dataset, batch_size=32, shuffle=True)
val_loader = DataLoader(val_dataset, batch_size=32)

# Training loop
for epoch in range(num_epochs):
    # Training phase
    model.train()
    train_loss = 0
    for batch_x, batch_y in train_loader:
        optimizer.zero_grad()
        outputs = model(batch_x)
        loss = criterion(outputs, batch_y)
        loss.backward()
        optimizer.step()
        train_loss += loss.item()
    
    # Validation phase
    model.eval()
    val_loss = 0
    correct = 0
    with torch.no_grad():
        for batch_x, batch_y in val_loader:
            outputs = model(batch_x)
            val_loss += criterion(outputs, batch_y).item()
            predictions = outputs.argmax(dim=1)
            correct += (predictions == batch_y).sum().item()
    
    accuracy = correct / len(val_dataset)
    print(f"Epoch {epoch}: Train Loss={train_loss:.4f}, Val Loss={val_loss:.4f}, Accuracy={accuracy:.4f}")
```

## Common Challenges

### Vanishing/Exploding Gradients

Gradients can become very small or very large in deep networks.

**Solutions**:
- Use ReLU or GELU activations
- Use batch/layer normalization
- Use residual connections (skip connections)
- Careful weight initialization
- Gradient clipping

```python
torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
```

### Overfitting

Model memorizes training data instead of learning generalizable patterns.

**Solutions**:
- More training data
- Data augmentation
- Dropout
- Weight decay
- Early stopping
- Simpler architecture

### Underfitting

Model is too simple to capture patterns.

**Solutions**:
- Larger model
- Train longer
- Reduce regularization
- Better features

## Try This

1. **Build from Scratch**: Implement a simple neural network using only NumPy. Train it on a toy dataset (XOR problem or simple classification).

2. **Architecture Comparison**: Train MLPs of different depths and widths on the same dataset. Plot training and validation curves to observe overfitting.

3. **Optimizer Comparison**: Train the same model with SGD, SGD+Momentum, and Adam. Compare convergence speed and final performance.

4. **Regularization Experiment**: Train a model that overfits, then add dropout, weight decay, and early stopping one at a time. Observe the effect on the train/val gap.

## Further Reading

- "Deep Learning" by Goodfellow, Bengio, and Courville (free online)
- Fast.ai Practical Deep Learning course
- PyTorch tutorials (pytorch.org/tutorials)
- "Neural Networks and Deep Learning" by Michael Nielsen (free online)
- 3Blue1Brown's Neural Networks YouTube series
