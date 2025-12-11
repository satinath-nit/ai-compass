# How AI Models Are Trained

This guide explains how AI learns from data, from basic concepts to modern techniques.

## What is Training?

**Training** is the process of adjusting a model's parameters so it produces correct outputs.

```mermaid
flowchart LR
    subgraph Before["Before Training"]
        B1["Random parameters"]
        B2["Garbage output"]
    end
    
    subgraph Training["Training Process"]
        T1["Show examples"]
        T2["Measure errors"]
        T3["Adjust parameters"]
        T4["Repeat millions of times"]
    end
    
    subgraph After["After Training"]
        A1["Tuned parameters"]
        A2["Useful output"]
    end
    
    Before --> Training --> After
```

## The Training Loop

Every AI model learns through this basic cycle:

```mermaid
flowchart TD
    subgraph Step1["1. Forward Pass"]
        F1["Feed input through model"]
        F2["Get prediction"]
    end
    
    subgraph Step2["2. Calculate Loss"]
        L1["Compare prediction to correct answer"]
        L2["Measure how wrong we are"]
    end
    
    subgraph Step3["3. Backward Pass"]
        B1["Calculate gradients"]
        B2["Find which parameters caused the error"]
    end
    
    subgraph Step4["4. Update Weights"]
        U1["Adjust parameters slightly"]
        U2["Reduce the error"]
    end
    
    Step1 --> Step2 --> Step3 --> Step4
    Step4 --> |"Repeat"| Step1
```

### Analogy: Learning to Throw Darts

```mermaid
flowchart TD
    subgraph Throw["1. Throw dart"]
        T["Make an attempt"]
    end
    
    subgraph See["2. See where it landed"]
        S["Measure distance from bullseye"]
    end
    
    subgraph Analyze["3. Analyze"]
        A["Too far left? Too high?"]
    end
    
    subgraph Adjust["4. Adjust"]
        AD["Aim slightly right, lower"]
    end
    
    Throw --> See --> Analyze --> Adjust
    Adjust --> |"Try again"| Throw
```

## Types of Learning

### Supervised Learning

The model learns from labeled examples (input + correct answer).

```mermaid
flowchart LR
    subgraph Data["Training Data"]
        D1["Image of cat → Label: 'cat'"]
        D2["Image of dog → Label: 'dog'"]
        D3["Image of bird → Label: 'bird'"]
    end
    
    subgraph Process["Training"]
        P1["Model sees image"]
        P2["Makes prediction"]
        P3["Compares to label"]
        P4["Adjusts if wrong"]
    end
    
    subgraph Result["Trained Model"]
        R1["Can classify new images"]
    end
    
    Data --> Process --> Result
```

**Examples**:
- Email spam detection (emails labeled spam/not spam)
- Image classification (images labeled with categories)
- Sentiment analysis (text labeled positive/negative)

### Unsupervised Learning

The model finds patterns without labels.

```mermaid
flowchart LR
    subgraph Data["Unlabeled Data"]
        D1["Customer purchase data"]
        D2["No labels provided"]
    end
    
    subgraph Process["Training"]
        P1["Model finds patterns"]
        P2["Groups similar items"]
    end
    
    subgraph Result["Discovered Clusters"]
        R1["Group A: Budget shoppers"]
        R2["Group B: Premium buyers"]
        R3["Group C: Occasional visitors"]
    end
    
    Data --> Process --> Result
```

**Examples**:
- Customer segmentation
- Anomaly detection
- Topic discovery in documents

### Self-Supervised Learning

The model creates its own labels from the data.

```mermaid
flowchart TD
    subgraph Original["Original Text"]
        O["The cat sat on the mat"]
    end
    
    subgraph Task["Self-Created Task"]
        T1["Input: 'The cat sat on the ___'"]
        T2["Label: 'mat'"]
    end
    
    subgraph Learning["Model Learns"]
        L["Predict masked/next words"]
    end
    
    Original --> Task --> Learning
```

**This is how ChatGPT and similar models are trained!**

### Reinforcement Learning

The model learns from rewards and penalties.

```mermaid
flowchart LR
    subgraph Agent["AI Agent"]
        A["Takes action"]
    end
    
    subgraph Environment["Environment"]
        E["Responds to action"]
    end
    
    subgraph Feedback["Feedback"]
        F["Reward or penalty"]
    end
    
    Agent --> |"Action"| Environment
    Environment --> |"New state"| Agent
    Environment --> Feedback
    Feedback --> |"Learn from outcome"| Agent
```

**Examples**:
- Game playing (AlphaGo)
- Robotics
- RLHF (Reinforcement Learning from Human Feedback) for ChatGPT

## Training Large Language Models

Modern LLMs like GPT are trained in stages:

```mermaid
flowchart TD
    subgraph Stage1["Stage 1: Pre-training"]
        P1["Massive text data (internet)"]
        P2["Learn to predict next word"]
        P3["Weeks/months of training"]
        P4["Learns language, facts, patterns"]
    end
    
    subgraph Stage2["Stage 2: Fine-tuning"]
        F1["Smaller, curated dataset"]
        F2["Learn specific task or style"]
        F3["Days of training"]
    end
    
    subgraph Stage3["Stage 3: RLHF"]
        R1["Human feedback"]
        R2["Learn what humans prefer"]
        R3["Become helpful and safe"]
    end
    
    Stage1 --> Stage2 --> Stage3
```

### Pre-training: Learning Language

```mermaid
flowchart TD
    subgraph Data["Training Data"]
        D1["Books"]
        D2["Wikipedia"]
        D3["Websites"]
        D4["Code"]
        D5["Conversations"]
    end
    
    subgraph Task["Task: Predict Next Token"]
        T1["'The quick brown' → ?"]
        T2["Model predicts: 'fox'"]
        T3["Correct! Reinforce."]
    end
    
    subgraph Scale["Scale"]
        S1["Trillions of tokens"]
        S2["Thousands of GPUs"]
        S3["Months of training"]
        S4["Millions of dollars"]
    end
    
    Data --> Task
    Task --> Scale
```

### Fine-tuning: Specialization

```mermaid
flowchart LR
    subgraph Base["Pre-trained Model"]
        B["General language ability"]
    end
    
    subgraph FT["Fine-tuning Options"]
        F1["Medical texts → Medical AI"]
        F2["Legal documents → Legal AI"]
        F3["Code → Coding assistant"]
        F4["Instructions → Helpful assistant"]
    end
    
    Base --> FT
```

### RLHF: Learning from Humans

```mermaid
flowchart TD
    subgraph Generate["1. Generate Responses"]
        G1["Model produces multiple answers"]
        G2["Response A, B, C, D"]
    end
    
    subgraph Rank["2. Human Ranking"]
        R1["Humans rank responses"]
        R2["B > A > D > C"]
    end
    
    subgraph Reward["3. Train Reward Model"]
        RM["Learn what humans prefer"]
    end
    
    subgraph Optimize["4. Optimize with RL"]
        O1["Model learns to produce"]
        O2["responses humans prefer"]
    end
    
    Generate --> Rank --> Reward --> Optimize
    Optimize --> |"Iterate"| Generate
```

## Key Training Concepts

### Loss Function

Measures how wrong the model is.

```mermaid
flowchart LR
    subgraph Prediction
        P["Model says: 'dog'"]
    end
    
    subgraph Truth
        T["Correct answer: 'cat'"]
    end
    
    subgraph Loss
        L["Loss = how different"]
        L2["High loss = very wrong"]
        L3["Low loss = close to correct"]
    end
    
    Prediction --> Loss
    Truth --> Loss
```

**Goal**: Minimize the loss function

### Gradient Descent

How the model improves:

```mermaid
flowchart TD
    subgraph Landscape["Loss Landscape (like a valley)"]
        H["Start: High on hill (high loss)"]
        M["Middle: Walking downhill"]
        L["Goal: Valley bottom (low loss)"]
    end
    
    subgraph Process["Gradient Descent"]
        P1["1. Calculate slope (gradient)"]
        P2["2. Take step downhill"]
        P3["3. Repeat until valley"]
    end
    
    H --> M --> L
```

**Analogy**: Finding the lowest point while blindfolded
- Feel which direction goes down (gradient)
- Take a small step that direction
- Repeat until you can't go lower

### Learning Rate

How big each step is:

```mermaid
flowchart LR
    subgraph TooHigh["Learning Rate Too High"]
        H1["Big jumps"]
        H2["Overshoots minimum"]
        H3["Never converges"]
    end
    
    subgraph TooLow["Learning Rate Too Low"]
        L1["Tiny steps"]
        L2["Takes forever"]
        L3["Might get stuck"]
    end
    
    subgraph JustRight["Learning Rate Just Right"]
        R1["Balanced steps"]
        R2["Steady progress"]
        R3["Finds minimum"]
    end
```

### Epochs and Batches

```mermaid
flowchart TD
    subgraph Dataset["Full Dataset: 1 million examples"]
        D["All training data"]
    end
    
    subgraph Batch["Batch: 32 examples"]
        B["Small subset processed together"]
    end
    
    subgraph Epoch["Epoch: 1 full pass"]
        E["See every example once"]
        E2["~31,250 batches"]
    end
    
    subgraph Training["Full Training"]
        T["Multiple epochs"]
        T2["e.g., 10 epochs = see data 10 times"]
    end
    
    Dataset --> Batch --> Epoch --> Training
```

## Overfitting vs Underfitting

```mermaid
flowchart LR
    subgraph Under["Underfitting"]
        U1["Model too simple"]
        U2["Doesn't learn patterns"]
        U3["Bad on training AND test data"]
    end
    
    subgraph Good["Good Fit"]
        G1["Model learns real patterns"]
        G2["Generalizes well"]
        G3["Good on both datasets"]
    end
    
    subgraph Over["Overfitting"]
        O1["Model memorizes training data"]
        O2["Doesn't generalize"]
        O3["Great on training, bad on test"]
    end
    
    Under --> Good --> Over
```

**Analogy**: Studying for an exam
- **Underfitting**: Didn't study enough, fail everything
- **Good fit**: Understood concepts, can solve new problems
- **Overfitting**: Memorized answers, can't handle new questions

## Training Infrastructure

Training large models requires massive resources:

```mermaid
flowchart TD
    subgraph Hardware["Hardware"]
        H1["Thousands of GPUs"]
        H2["High-speed networking"]
        H3["Massive storage"]
    end
    
    subgraph Data["Data"]
        D1["Terabytes of text"]
        D2["Cleaned and processed"]
        D3["Diverse sources"]
    end
    
    subgraph Time["Time & Cost"]
        T1["Weeks to months"]
        T2["Millions of dollars"]
        T3["Megawatts of power"]
    end
    
    Hardware --> Training["Training Run"]
    Data --> Training
    Time --> Training
```

**GPT-4 training estimated**:
- 10,000+ GPUs
- 3+ months
- $100+ million

## Key Takeaways

1. **Training is iterative**: Predict → measure error → adjust → repeat
2. **Data is crucial**: Quality and quantity of training data matters enormously
3. **Scale matters**: More data + more compute = better models (usually)
4. **Multiple stages**: Pre-training → fine-tuning → RLHF
5. **Generalization is the goal**: Model should work on new data, not just memorize
6. **It's expensive**: Training frontier models costs millions

## Try This

1. **Think about data**: What data would you need to train a model to detect fake news?
2. **Consider overfitting**: How would you know if your model memorized instead of learned?
3. **Estimate scale**: If one training example takes 1ms, how long for 1 trillion examples?

## Next Steps

Continue to [Predictive vs Generative AI](./predictive-vs-generative.md) to understand the two major paradigms.
