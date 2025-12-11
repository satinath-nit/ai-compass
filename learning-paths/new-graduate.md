# New Graduate Learning Path

This comprehensive 6-8 week path takes you from foundational concepts to building practical AI applications. Designed for recent CS or engineering graduates who want to develop strong AI/ML skills.

## Prerequisites

Before starting this path, you should have:
- Proficiency in Python programming
- Basic understanding of data structures and algorithms
- Familiarity with command line and Git
- Comfort with basic mathematics (algebra, basic statistics)

## Week 1-2: Mathematical Foundations and ML Basics

### Goals
- Understand the mathematical concepts underlying ML
- Learn core ML algorithms and when to use them
- Build intuition for model training and evaluation

### Topics

**Week 1: Math and Data**
- Linear algebra essentials (vectors, matrices, operations)
- Probability and statistics fundamentals
- Working with data: cleaning, preprocessing, feature engineering
- Train/validation/test splits and cross-validation

**Week 2: ML Fundamentals**
- Supervised learning: classification and regression
- Key algorithms: linear models, decision trees, random forests
- Evaluation metrics and model selection
- Bias-variance tradeoff and regularization

### Resources
- [Math for ML](../foundations/math-for-ml.md)
- [Working with Data](../foundations/working-with-data.md)
- [ML Fundamentals](../foundations/ml-fundamentals.md)

### Hands-On Project
Build a classification model on a real dataset (e.g., Titanic survival, customer churn). Practice the full pipeline: data exploration, preprocessing, model training, evaluation, and iteration.

### Checkpoint Questions
1. What is the difference between L1 and L2 regularization?
2. When would you use precision vs. recall as your primary metric?
3. How do you detect and prevent data leakage?
4. What causes overfitting and how do you address it?

---

## Week 3: Deep Learning Foundations

### Goals
- Understand neural network architecture and training
- Learn about different network types (MLP, CNN, RNN)
- Gain practical experience with PyTorch or TensorFlow

### Topics
- Neural network basics: neurons, layers, activations
- Backpropagation and gradient descent
- Convolutional networks for images
- Recurrent networks for sequences
- Regularization: dropout, batch normalization

### Resources
- [Deep Learning Basics](../foundations/deep-learning-basics.md)

### Hands-On Project
Build and train a neural network for image classification (e.g., MNIST, CIFAR-10). Experiment with different architectures and hyperparameters.

### Checkpoint Questions
1. What is the purpose of activation functions?
2. How does backpropagation work?
3. Why do we use mini-batches instead of full-batch gradient descent?
4. What is the difference between batch normalization and layer normalization?

---

## Week 4: Large Language Models

### Goals
- Understand how LLMs work
- Learn effective prompting techniques
- Integrate LLMs into applications

### Topics
- Transformer architecture and attention mechanism
- Tokenization and context windows
- Pretraining, fine-tuning, and RLHF
- Prompting strategies: zero-shot, few-shot, chain-of-thought
- Understanding hallucinations and limitations

### Resources
- [LLM Fundamentals](../foundations/llm-fundamentals.md)
- [Prompt Engineering Fundamentals](../prompt-engineering/fundamentals.md)

### Hands-On Project
Build a simple chatbot or Q&A system using an LLM API. Experiment with different prompting strategies and observe how they affect output quality.

### Checkpoint Questions
1. What is self-attention and why is it important?
2. How does temperature affect LLM outputs?
3. What is the difference between fine-tuning and RAG?
4. How can you reduce hallucinations in LLM applications?

---

## Week 5: Prompt Engineering and GenAI Tools

### Goals
- Master advanced prompting techniques
- Learn to use AI coding assistants effectively
- Understand different LLM providers and their strengths

### Topics
- Advanced prompting: role prompting, structured outputs, tool use
- Prompt patterns and anti-patterns
- GitHub Copilot for code generation
- Comparing Claude, GPT, and Gemini
- Best practices for AI-assisted development

### Resources
- [Prompt Engineering](../prompt-engineering/)
- [GenAI Tools](../genai-tools/)

### Hands-On Project
Use AI coding assistants to build a small application. Document which prompts worked well and which didn't. Compare outputs from different models.

### Checkpoint Questions
1. When should you use few-shot vs. zero-shot prompting?
2. How do you get structured (JSON) output from an LLM?
3. What are the key differences between Claude and GPT-4?
4. How can you use AI assistants without becoming dependent on them?

---

## Week 6: Building AI Applications

### Goals
- Learn to build end-to-end AI applications
- Understand RAG and retrieval systems
- Practice debugging and evaluating AI systems

### Topics
- RAG architecture: embeddings, vector databases, retrieval
- Building conversational AI applications
- Evaluation strategies for LLM applications
- Debugging common issues
- Cost optimization

### Resources
- [LLM Systems](../llm-systems/)
- [Practical Skills](../practical-skills/)

### Hands-On Project
Build a RAG application that answers questions about a document collection. Implement proper evaluation to measure answer quality.

### Checkpoint Questions
1. How do you choose chunk size for RAG?
2. What metrics can you use to evaluate RAG quality?
3. How do you debug when an LLM gives wrong answers?
4. What strategies reduce API costs?

---

## Week 7: Production Considerations

### Goals
- Understand MLOps and deployment patterns
- Learn about security and responsible AI
- Prepare for real-world AI development

### Topics
- MLOps basics: versioning, CI/CD, monitoring
- Deployment patterns for AI applications
- Security considerations: prompt injection, data privacy
- Responsible AI: bias, fairness, transparency
- Documentation and maintenance

### Resources
- [Production ML/LLM](../production-ml-llm/)
- [Ethics and Responsible AI](../ethics-and-responsible-ai/)
- [Best Practices](../best-practices/)

### Hands-On Project
Take your RAG application and add production features: logging, monitoring, error handling, and basic security measures.

### Checkpoint Questions
1. What is prompt injection and how do you prevent it?
2. How do you monitor an LLM application in production?
3. What should you consider before deploying an AI feature?
4. How do you handle PII in AI applications?

---

## Week 8: Career Development and Capstone

### Goals
- Build a portfolio-worthy project
- Prepare for AI-related interviews
- Plan continued learning

### Topics
- AI career paths and roles
- Building a portfolio
- Interview preparation
- Staying current in a fast-moving field

### Resources
- [Career and Self-Development](../career-and-self-development/)

### Capstone Project
Build a complete AI application that demonstrates your skills. Ideas:
- A domain-specific chatbot with RAG
- An AI-powered code review tool
- A content analysis and summarization system
- A multi-modal application (text + images)

Document your project thoroughly with a README, architecture diagram, and demo.

---

## After Completing This Path

You should now be able to:
- Understand and apply ML/DL concepts
- Build applications using LLMs
- Use AI coding assistants effectively
- Consider production and ethical implications
- Continue learning independently

### Next Steps
1. Deepen expertise in areas that interest you most
2. Contribute to open-source AI projects
3. Build more complex portfolio projects
4. Stay current by following AI research and news
5. Consider specialization paths (ML engineering, AI product, research)

### Recommended Continued Learning
- Take on Kaggle competitions
- Read papers from major AI conferences (NeurIPS, ICML, ACL)
- Follow AI researchers and practitioners on social media
- Join AI communities and attend meetups
- Explore advanced topics: agents, multimodal, fine-tuning
