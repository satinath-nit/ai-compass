# AI/ML Interview Preparation

This guide covers how to prepare for and succeed in AI/ML interviews.

## Interview Process Overview

### Typical AI/ML Interview Pipeline

```
Application → Recruiter Screen → Technical Screen → Onsite → Offer
   (1 week)      (30 min)          (1 hour)       (4-6 hours)  (1 week)
```

### Common Interview Types

| Type | Duration | Focus |
|------|----------|-------|
| Recruiter Screen | 30 min | Background, motivation, logistics |
| Technical Screen | 45-60 min | Coding + ML basics |
| ML System Design | 45-60 min | Designing ML systems |
| Coding Interview | 45-60 min | Data structures, algorithms |
| ML Deep Dive | 45-60 min | ML theory and practice |
| Behavioral | 30-45 min | Past experiences, culture fit |

## Technical Preparation

### Coding Interviews

**Data Structures to Know**:
- Arrays and strings
- Hash tables
- Trees and graphs
- Heaps and priority queues
- Stacks and queues

**Algorithms to Know**:
- Sorting and searching
- Dynamic programming
- BFS/DFS
- Two pointers
- Sliding window

**ML-Specific Coding**:
```python
# Example: Implement k-means clustering
def kmeans(X: np.ndarray, k: int, max_iters: int = 100) -> tuple:
    """
    K-means clustering implementation.
    
    Args:
        X: Data points (n_samples, n_features)
        k: Number of clusters
        max_iters: Maximum iterations
        
    Returns:
        centroids: Cluster centers
        labels: Cluster assignments
    """
    n_samples, n_features = X.shape
    
    # Initialize centroids randomly
    idx = np.random.choice(n_samples, k, replace=False)
    centroids = X[idx]
    
    for _ in range(max_iters):
        # Assign points to nearest centroid
        distances = np.sqrt(((X[:, np.newaxis] - centroids) ** 2).sum(axis=2))
        labels = np.argmin(distances, axis=1)
        
        # Update centroids
        new_centroids = np.array([
            X[labels == i].mean(axis=0) if (labels == i).sum() > 0 
            else centroids[i]
            for i in range(k)
        ])
        
        # Check convergence
        if np.allclose(centroids, new_centroids):
            break
            
        centroids = new_centroids
    
    return centroids, labels
```

**Practice Resources**:
- LeetCode (focus on medium difficulty)
- HackerRank ML challenges
- Kaggle competitions

### ML Theory Questions

**Fundamentals**:

Q: Explain the bias-variance tradeoff.
```
Bias: Error from overly simplistic assumptions (underfitting)
Variance: Error from sensitivity to training data (overfitting)

Total Error = Bias² + Variance + Irreducible Error

High bias → Model too simple, misses patterns
High variance → Model too complex, fits noise

Balance through:
- Model complexity selection
- Regularization
- Cross-validation
- Ensemble methods
```

Q: How does gradient descent work?
```
1. Initialize parameters randomly
2. Compute loss on training data
3. Compute gradient of loss w.r.t. parameters
4. Update parameters: θ = θ - α * ∇L(θ)
5. Repeat until convergence

Variants:
- Batch GD: Use all data each step
- Stochastic GD: Use one sample each step
- Mini-batch GD: Use subset each step

Optimizers: SGD, Adam, RMSprop, etc.
```

Q: Explain regularization.
```
Regularization prevents overfitting by adding penalty for complexity.

L1 (Lasso): λ * Σ|w|
- Encourages sparsity
- Feature selection

L2 (Ridge): λ * Σw²
- Encourages small weights
- More stable

Dropout (neural networks):
- Randomly zero activations during training
- Ensemble effect

Early stopping:
- Stop training when validation loss increases
```

**Deep Learning**:

Q: Explain the transformer architecture.
```
Key components:
1. Self-attention: Relates all positions in sequence
   - Query, Key, Value projections
   - Attention(Q,K,V) = softmax(QK^T/√d)V

2. Multi-head attention: Multiple attention patterns
   - Concatenate heads, project

3. Feed-forward network: Position-wise MLP
   - Two linear layers with activation

4. Layer normalization: Stabilize training

5. Positional encoding: Inject position information

Advantages:
- Parallelizable (unlike RNNs)
- Long-range dependencies
- Scalable
```

Q: How do LLMs work?
```
Training:
1. Pre-training: Predict next token on large corpus
   - Learn language patterns, facts, reasoning
   
2. Fine-tuning: Adapt to specific tasks
   - Instruction tuning for following directions
   - RLHF for alignment with human preferences

Inference:
1. Tokenize input text
2. Process through transformer layers
3. Output probability distribution over vocabulary
4. Sample or select next token
5. Repeat until done

Key concepts:
- Context window: Maximum input length
- Temperature: Controls randomness
- Top-p/Top-k: Sampling strategies
```

### ML System Design

**Framework for ML System Design**:

```
1. Clarify Requirements (5 min)
   - What is the goal?
   - What are the constraints?
   - What data is available?
   - What are the success metrics?

2. High-Level Design (10 min)
   - Overall architecture
   - Key components
   - Data flow

3. Deep Dive (20 min)
   - Model selection
   - Feature engineering
   - Training pipeline
   - Serving infrastructure

4. Evaluation & Iteration (10 min)
   - Offline metrics
   - Online metrics
   - A/B testing
   - Monitoring
```

**Example: Design a Content Recommendation System**

```
Requirements:
- Recommend articles to users
- 10M users, 1M articles
- Real-time recommendations
- Optimize for engagement

High-Level Design:
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   User      │────▶│  Candidate  │────▶│   Ranking   │
│   Request   │     │  Generation │     │   Model     │
└─────────────┘     └─────────────┘     └─────────────┘
                           │                   │
                    ┌──────┴──────┐     ┌──────┴──────┐
                    │   Content   │     │    User     │
                    │   Embeddings│     │   Features  │
                    └─────────────┘     └─────────────┘

Candidate Generation:
- Collaborative filtering for similar users
- Content-based for similar articles
- Trending/popular articles
- Generate ~1000 candidates

Ranking Model:
- Features: user history, article features, context
- Model: Gradient boosted trees or neural network
- Output: Engagement probability

Serving:
- Pre-compute embeddings
- Cache popular recommendations
- Real-time feature lookup
- A/B testing framework

Metrics:
- Offline: AUC, NDCG
- Online: CTR, time spent, return rate
```

### LLM-Specific Questions

Q: How would you build a RAG system?
```
Components:
1. Document Processing
   - Chunk documents (500-1000 tokens)
   - Generate embeddings
   - Store in vector database

2. Retrieval
   - Embed user query
   - Search for similar chunks
   - Rerank results

3. Generation
   - Construct prompt with context
   - Generate response with LLM
   - Include source attribution

Optimizations:
- Hybrid search (semantic + keyword)
- Query expansion
- Chunk overlap
- Metadata filtering

Evaluation:
- Retrieval: Recall@k, MRR
- Generation: Faithfulness, relevance
- End-to-end: User satisfaction
```

Q: How do you evaluate LLM outputs?
```
Automated Metrics:
- BLEU, ROUGE (reference-based)
- Perplexity (model confidence)
- BERTScore (semantic similarity)

LLM-as-Judge:
- Use another LLM to evaluate
- Define clear criteria
- Multiple evaluations for reliability

Human Evaluation:
- Relevance, accuracy, helpfulness
- A/B testing with users
- Expert review for specialized domains

Task-Specific:
- Accuracy for classification
- Exact match for extraction
- Code execution for coding
```

## Behavioral Interviews

### STAR Method

**S**ituation: Set the context
**T**ask: Describe your responsibility
**A**ction: Explain what you did
**R**esult: Share the outcome

### Common Questions

**Tell me about a challenging ML project.**
```
Situation: Our recommendation system had declining engagement.

Task: I was responsible for diagnosing and improving the system.

Action: 
- Analyzed user behavior data
- Identified cold-start problem for new users
- Implemented hybrid approach with content-based fallback
- A/B tested changes

Result:
- 15% improvement in engagement for new users
- Reduced cold-start period from 2 weeks to 3 days
- Approach adopted across other products
```

**Tell me about a time you disagreed with a teammate.**
```
Situation: Teammate wanted to use complex deep learning model.

Task: I believed simpler model would be better for our constraints.

Action:
- Gathered data on latency requirements
- Ran experiments comparing approaches
- Presented findings objectively
- Proposed hybrid solution

Result:
- We used simpler model with deep learning for specific cases
- Met latency requirements
- Maintained good relationship with teammate
```

### Questions to Ask

**About the Role**:
- What does a typical day/week look like?
- What are the biggest challenges?
- How is success measured?

**About the Team**:
- How is the team structured?
- What's the collaboration like with other teams?
- How are decisions made?

**About Growth**:
- What learning opportunities are there?
- How do people grow in this role?
- What's the path to promotion?

## Interview Day Tips

### Before the Interview

- [ ] Research the company and team
- [ ] Review your resume and projects
- [ ] Prepare questions to ask
- [ ] Test your setup (for virtual)
- [ ] Get good sleep

### During the Interview

- **Think out loud**: Share your reasoning
- **Ask clarifying questions**: Don't assume
- **Start simple**: Then optimize
- **Manage time**: Don't get stuck
- **Be honest**: Say when you don't know

### After the Interview

- Send thank you notes
- Reflect on what went well/poorly
- Note questions for future prep
- Follow up appropriately

## Practice Plan

### 4-Week Preparation Plan

**Week 1: Foundations**
- Review ML fundamentals
- Practice 10 coding problems
- Review your past projects

**Week 2: Deep Dive**
- Study system design
- Practice 15 coding problems
- Mock interview (coding)

**Week 3: Integration**
- Practice ML system design
- Practice 15 coding problems
- Mock interview (ML design)

**Week 4: Polish**
- Review weak areas
- Practice behavioral questions
- Mock interview (full loop)
- Rest before interviews

## Try This

1. **Explain concepts**: Practice explaining ML concepts out loud
2. **Mock interviews**: Do at least 3 mock interviews
3. **Time yourself**: Practice under time pressure
4. **Review failures**: Learn from rejected solutions
