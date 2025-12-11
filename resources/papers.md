# Important Research Papers

A curated list of influential papers in AI/ML, organized by topic.

## How to Read Papers

1. **First pass**: Read abstract, introduction, conclusion
2. **Second pass**: Understand the method at high level
3. **Third pass**: Understand every detail, reproduce results

## Foundational Papers

### Neural Networks

**"Learning representations by back-propagating errors" (1986)**
- Authors: Rumelhart, Hinton, Williams
- Contribution: Backpropagation algorithm
- Why Read: Foundation of neural network training

**"ImageNet Classification with Deep CNNs" (2012)**
- Authors: Krizhevsky, Sutskever, Hinton
- Contribution: AlexNet, deep learning revolution
- Why Read: Started the modern deep learning era

**"Deep Residual Learning for Image Recognition" (2015)**
- Authors: He, Zhang, Ren, Sun
- Contribution: ResNet, skip connections
- Why Read: Enabled very deep networks

**"Batch Normalization" (2015)**
- Authors: Ioffe, Szegedy
- Contribution: Batch normalization technique
- Why Read: Essential training technique

### Optimization

**"Adam: A Method for Stochastic Optimization" (2014)**
- Authors: Kingma, Ba
- Contribution: Adam optimizer
- Why Read: Most widely used optimizer

**"Dropout: A Simple Way to Prevent Overfitting" (2014)**
- Authors: Srivastava et al.
- Contribution: Dropout regularization
- Why Read: Essential regularization technique

## Transformer and Attention Papers

### Core Transformer

**"Attention Is All You Need" (2017)**
- Authors: Vaswani et al.
- Contribution: Transformer architecture
- Why Read: Foundation of modern NLP and LLMs
- Link: https://arxiv.org/abs/1706.03762

**"BERT: Pre-training of Deep Bidirectional Transformers" (2018)**
- Authors: Devlin et al.
- Contribution: Bidirectional pre-training
- Why Read: Revolutionized NLP benchmarks
- Link: https://arxiv.org/abs/1810.04805

**"Language Models are Few-Shot Learners" (GPT-3, 2020)**
- Authors: Brown et al.
- Contribution: Scaling laws, in-context learning
- Why Read: Demonstrated emergent capabilities
- Link: https://arxiv.org/abs/2005.14165

### Efficient Transformers

**"FlashAttention: Fast and Memory-Efficient Attention" (2022)**
- Authors: Dao et al.
- Contribution: Efficient attention computation
- Why Read: Enables longer context windows
- Link: https://arxiv.org/abs/2205.14135

**"LoRA: Low-Rank Adaptation of Large Language Models" (2021)**
- Authors: Hu et al.
- Contribution: Efficient fine-tuning
- Why Read: Essential for practical LLM adaptation
- Link: https://arxiv.org/abs/2106.09685

## LLM Papers

### Instruction Tuning and Alignment

**"Training language models to follow instructions" (InstructGPT, 2022)**
- Authors: Ouyang et al.
- Contribution: RLHF for instruction following
- Why Read: Foundation of ChatGPT
- Link: https://arxiv.org/abs/2203.02155

**"Constitutional AI" (2022)**
- Authors: Bai et al.
- Contribution: AI self-improvement for safety
- Why Read: Alternative to RLHF
- Link: https://arxiv.org/abs/2212.08073

**"Direct Preference Optimization" (DPO, 2023)**
- Authors: Rafailov et al.
- Contribution: Simpler alternative to RLHF
- Why Read: Widely adopted alignment method
- Link: https://arxiv.org/abs/2305.18290

### Scaling and Architecture

**"Scaling Laws for Neural Language Models" (2020)**
- Authors: Kaplan et al.
- Contribution: Predictable scaling behavior
- Why Read: Guides model development decisions
- Link: https://arxiv.org/abs/2001.08361

**"LLaMA: Open and Efficient Foundation Language Models" (2023)**
- Authors: Touvron et al.
- Contribution: Efficient open-source LLM
- Why Read: Foundation for open-source LLM ecosystem
- Link: https://arxiv.org/abs/2302.13971

**"Mixtral of Experts" (2024)**
- Authors: Jiang et al.
- Contribution: Mixture of experts architecture
- Why Read: Efficient scaling approach
- Link: https://arxiv.org/abs/2401.04088

### Reasoning and Capabilities

**"Chain-of-Thought Prompting" (2022)**
- Authors: Wei et al.
- Contribution: Reasoning through intermediate steps
- Why Read: Key prompting technique
- Link: https://arxiv.org/abs/2201.11903

**"Tree of Thoughts" (2023)**
- Authors: Yao et al.
- Contribution: Deliberate problem solving
- Why Read: Advanced reasoning framework
- Link: https://arxiv.org/abs/2305.10601

**"ReAct: Synergizing Reasoning and Acting" (2022)**
- Authors: Yao et al.
- Contribution: Reasoning + action framework
- Why Read: Foundation for LLM agents
- Link: https://arxiv.org/abs/2210.03629

## RAG and Retrieval Papers

**"Retrieval-Augmented Generation for Knowledge-Intensive Tasks" (2020)**
- Authors: Lewis et al.
- Contribution: RAG architecture
- Why Read: Foundation of RAG systems
- Link: https://arxiv.org/abs/2005.11401

**"Dense Passage Retrieval" (2020)**
- Authors: Karpukhin et al.
- Contribution: Dense retrieval for QA
- Why Read: Modern retrieval approach
- Link: https://arxiv.org/abs/2004.04906

**"Lost in the Middle" (2023)**
- Authors: Liu et al.
- Contribution: LLM attention patterns in long context
- Why Read: Important for RAG design
- Link: https://arxiv.org/abs/2307.03172

## Agent Papers

**"Toolformer: Language Models Can Teach Themselves to Use Tools" (2023)**
- Authors: Schick et al.
- Contribution: Self-taught tool use
- Why Read: Foundation for tool-using agents
- Link: https://arxiv.org/abs/2302.04761

**"Generative Agents: Interactive Simulacra" (2023)**
- Authors: Park et al.
- Contribution: Believable agent behavior
- Why Read: Multi-agent simulation
- Link: https://arxiv.org/abs/2304.03442

**"AutoGPT" (2023)**
- Authors: Significant Gravitas
- Contribution: Autonomous agent framework
- Why Read: Influential agent architecture
- Link: https://github.com/Significant-Gravitas/AutoGPT

## Evaluation Papers

**"HELM: Holistic Evaluation of Language Models" (2022)**
- Authors: Liang et al.
- Contribution: Comprehensive LLM evaluation
- Why Read: Evaluation methodology
- Link: https://arxiv.org/abs/2211.09110

**"Judging LLM-as-a-Judge" (2023)**
- Authors: Zheng et al.
- Contribution: LLM evaluation analysis
- Why Read: Understanding LLM-based evaluation
- Link: https://arxiv.org/abs/2306.05685

## Safety and Alignment Papers

**"Concrete Problems in AI Safety" (2016)**
- Authors: Amodei et al.
- Contribution: AI safety research agenda
- Why Read: Framework for safety research
- Link: https://arxiv.org/abs/1606.06565

**"Red Teaming Language Models" (2022)**
- Authors: Perez et al.
- Contribution: Systematic safety testing
- Why Read: Safety evaluation methodology
- Link: https://arxiv.org/abs/2202.03286

## Where to Find Papers

| Source | Link | Notes |
|--------|------|-------|
| arXiv | arxiv.org | Preprints, free access |
| Papers With Code | paperswithcode.com | Papers + implementations |
| Semantic Scholar | semanticscholar.org | Search and recommendations |
| Google Scholar | scholar.google.com | Academic search |
| Hugging Face Papers | huggingface.co/papers | Daily paper discussions |

## Reading Lists by Topic

### Getting Started with LLMs
1. "Attention Is All You Need"
2. "BERT"
3. "GPT-3"
4. "InstructGPT"

### Building RAG Systems
1. "Dense Passage Retrieval"
2. "RAG for Knowledge-Intensive Tasks"
3. "Lost in the Middle"

### Building Agents
1. "ReAct"
2. "Toolformer"
3. "Generative Agents"

### Understanding Scaling
1. "Scaling Laws for Neural Language Models"
2. "LLaMA"
3. "Mixtral"
