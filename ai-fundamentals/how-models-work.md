# How AI Models Work

This guide explains what happens inside AI models, using simple analogies and diagrams.

## What is a Model?

A **model** is a mathematical function that takes input and produces output. Think of it as a very sophisticated formula.

```mermaid
flowchart LR
    I[Input] --> M[Model]
    M --> O[Output]
    
    I2["'Is this email spam?'"] --> M2["Spam Detection Model"]
    M2 --> O2["95% likely spam"]
    
    I3["Photo of a cat"] --> M3["Image Classification Model"]
    M3 --> O3["Cat: 98% confident"]
```

## The Building Block: Neurons

AI models are inspired by the human brain. The basic unit is an **artificial neuron**.

### How a Single Neuron Works

```mermaid
flowchart LR
    subgraph Inputs
        X1[Input 1]
        X2[Input 2]
        X3[Input 3]
    end
    
    subgraph Weights["Weights (importance)"]
        W1[Weight 1]
        W2[Weight 2]
        W3[Weight 3]
    end
    
    subgraph Neuron
        S[Sum weighted inputs]
        A[Activation function]
    end
    
    X1 --> |"× w1"| S
    X2 --> |"× w2"| S
    X3 --> |"× w3"| S
    S --> A
    A --> Output
```

**Simple analogy**: A neuron is like a voting system
1. Each input gets a vote (the input value)
2. Each vote has a weight (how important that input is)
3. Votes are tallied (sum of weighted inputs)
4. A decision is made (activation function)

### Example: Should I Bring an Umbrella?

```mermaid
flowchart LR
    subgraph Inputs
        C["Clouds (0.8)"]
        F["Forecast (0.9)"]
        H["Humidity (0.7)"]
    end
    
    subgraph Weights
        WC["×0.3"]
        WF["×0.5"]
        WH["×0.2"]
    end
    
    C --> |"0.8 × 0.3 = 0.24"| Sum
    F --> |"0.9 × 0.5 = 0.45"| Sum
    H --> |"0.7 × 0.2 = 0.14"| Sum
    
    Sum["Sum = 0.83"] --> Decision
    Decision["0.83 > 0.5 = YES"]
    Decision --> Output["Bring umbrella!"]
```

## Neural Networks: Layers of Neurons

A **neural network** connects many neurons in layers.

```mermaid
flowchart LR
    subgraph Input["Input Layer"]
        I1((I1))
        I2((I2))
        I3((I3))
    end
    
    subgraph Hidden1["Hidden Layer 1"]
        H1((H1))
        H2((H2))
        H3((H3))
        H4((H4))
    end
    
    subgraph Hidden2["Hidden Layer 2"]
        H5((H5))
        H6((H6))
        H7((H7))
    end
    
    subgraph Output["Output Layer"]
        O1((O1))
        O2((O2))
    end
    
    I1 --> H1 & H2 & H3 & H4
    I2 --> H1 & H2 & H3 & H4
    I3 --> H1 & H2 & H3 & H4
    
    H1 --> H5 & H6 & H7
    H2 --> H5 & H6 & H7
    H3 --> H5 & H6 & H7
    H4 --> H5 & H6 & H7
    
    H5 --> O1 & O2
    H6 --> O1 & O2
    H7 --> O1 & O2
```

**Why layers?**
- **Input layer**: Receives raw data
- **Hidden layers**: Find patterns (the "thinking")
- **Output layer**: Produces the answer

**More layers = more complex patterns**
- 1-2 layers: Simple patterns
- 10+ layers: Complex patterns (this is "deep" learning)
- 100+ layers: Very sophisticated understanding

## How Information Flows

### Forward Pass

When you give input to a model, information flows forward through the layers:

```mermaid
flowchart TD
    subgraph Step1["Step 1: Input"]
        I["Image pixels: [0.2, 0.8, 0.5, ...]"]
    end
    
    subgraph Step2["Step 2: First Hidden Layer"]
        H1["Detects edges and simple shapes"]
    end
    
    subgraph Step3["Step 3: Middle Layers"]
        H2["Combines shapes into features"]
        H3["Eyes, ears, whiskers..."]
    end
    
    subgraph Step4["Step 4: Later Layers"]
        H4["Recognizes objects"]
        H5["'This looks like a cat'"]
    end
    
    subgraph Step5["Step 5: Output"]
        O["Cat: 95%, Dog: 3%, Bird: 2%"]
    end
    
    Step1 --> Step2 --> Step3 --> Step4 --> Step5
```

## Types of Neural Networks

### Feedforward Networks

Information flows in one direction.

```mermaid
flowchart LR
    Input --> Hidden1 --> Hidden2 --> Output
```

**Used for**: Classification, regression, simple predictions

### Convolutional Neural Networks (CNNs)

Specialized for images. Looks at small regions at a time.

```mermaid
flowchart LR
    subgraph Image
        I[Full Image]
    end
    
    subgraph Conv["Convolutional Layers"]
        C1["Scan for edges"]
        C2["Scan for shapes"]
        C3["Scan for objects"]
    end
    
    subgraph FC["Fully Connected"]
        F1["Combine features"]
    end
    
    I --> C1 --> C2 --> C3 --> F1 --> Output["Cat/Dog/Bird"]
```

**Used for**: Image recognition, video analysis, medical imaging

### Recurrent Neural Networks (RNNs)

Has memory - can remember previous inputs.

```mermaid
flowchart LR
    subgraph Sequence["Input Sequence"]
        W1["The"]
        W2["cat"]
        W3["sat"]
    end
    
    subgraph RNN["RNN Processing"]
        R1["Process 'The'"]
        R2["Process 'cat' + memory of 'The'"]
        R3["Process 'sat' + memory of 'The cat'"]
    end
    
    W1 --> R1
    R1 --> |memory| R2
    W2 --> R2
    R2 --> |memory| R3
    W3 --> R3
    R3 --> Output["Predict next word"]
```

**Used for**: Text, speech, time series (older approach)

### Transformers

The architecture behind modern AI like GPT and Claude.

```mermaid
flowchart TD
    subgraph Input
        I["Input text tokens"]
    end
    
    subgraph Attention["Self-Attention"]
        A["Every word looks at every other word"]
        A1["'The' relates to 'cat'"]
        A2["'sat' relates to 'mat'"]
    end
    
    subgraph Process["Processing"]
        P["Multiple attention layers"]
        P2["Build understanding"]
    end
    
    subgraph Output
        O["Output: next token prediction"]
    end
    
    Input --> Attention --> Process --> Output
```

**Key innovation**: Attention mechanism
- Every part of the input can "attend to" every other part
- Captures long-range relationships
- Processes in parallel (fast!)

**Used for**: ChatGPT, Claude, Gemini, BERT, translation, and more

## Inside a Language Model

How does ChatGPT generate text?

```mermaid
flowchart TD
    subgraph Input
        I["'The cat sat on the'"]
    end
    
    subgraph Tokenize["1. Tokenization"]
        T["Break into tokens"]
        T2["['The', 'cat', 'sat', 'on', 'the']"]
    end
    
    subgraph Embed["2. Embedding"]
        E["Convert to numbers"]
        E2["Each token → vector of 1000s of numbers"]
    end
    
    subgraph Transform["3. Transformer Layers"]
        TR["Process through 50-100+ layers"]
        TR2["Build understanding of context"]
    end
    
    subgraph Predict["4. Prediction"]
        P["Calculate probability for each possible next word"]
        P2["mat: 45%, floor: 20%, couch: 15%..."]
    end
    
    subgraph Sample["5. Sampling"]
        S["Select next token"]
        S2["'mat' (or sample randomly)"]
    end
    
    Input --> Tokenize --> Embed --> Transform --> Predict --> Sample
    Sample --> |"Add to input, repeat"| Input
```

### The Attention Mechanism Visualized

```mermaid
flowchart LR
    subgraph Sentence["'The cat sat on the mat'"]
        W1["The"]
        W2["cat"]
        W3["sat"]
        W4["on"]
        W5["the"]
        W6["mat"]
    end
    
    subgraph Attention["Attention for 'sat'"]
        A1["The: 0.1"]
        A2["cat: 0.5 ← subject"]
        A3["sat: 0.2"]
        A4["on: 0.1"]
        A5["the: 0.05"]
        A6["mat: 0.05"]
    end
    
    W3 --> |"Which words matter?"| Attention
```

When processing "sat", the model pays most attention to "cat" (the subject doing the sitting).

## Parameters: The Model's Knowledge

A model's knowledge is stored in its **parameters** (weights).

```mermaid
flowchart TD
    subgraph Small["Small Model"]
        S1["~1 million parameters"]
        S2["Simple tasks"]
        S3["Fast, cheap"]
    end
    
    subgraph Medium["Medium Model"]
        M1["~1 billion parameters"]
        M2["Good general ability"]
        M3["Moderate cost"]
    end
    
    subgraph Large["Large Model"]
        L1["~100+ billion parameters"]
        L2["Sophisticated understanding"]
        L3["Expensive to run"]
    end
    
    Small --> Medium --> Large
```

**Scale comparison**:
- GPT-2 (2019): 1.5 billion parameters
- GPT-3 (2020): 175 billion parameters
- GPT-4 (2023): Estimated 1+ trillion parameters

## How Models "Know" Things

Models don't store facts like a database. They learn **patterns**.

```mermaid
flowchart TD
    subgraph Training["During Training"]
        T1["Sees: 'Paris is the capital of France'"]
        T2["Sees: 'The capital of France is Paris'"]
        T3["Sees: 'France's capital, Paris, is...'"]
    end
    
    subgraph Learns["Model Learns"]
        L1["Pattern: 'capital' + 'France' → 'Paris'"]
        L2["Stored in weights across millions of parameters"]
    end
    
    subgraph Query["When Asked"]
        Q1["'What is the capital of France?'"]
        Q2["Activates relevant patterns"]
        Q3["Outputs: 'Paris'"]
    end
    
    Training --> Learns --> Query
```

**Important**: The model doesn't "know" Paris is the capital. It learned that when "capital" and "France" appear together, "Paris" is statistically likely to follow.

## Key Takeaways

1. **Models are math**: Sophisticated functions with millions/billions of parameters
2. **Neurons are simple**: Each one just does weighted sums
3. **Power comes from scale**: Many simple units create complex behavior
4. **Layers build abstraction**: Early layers find simple patterns, later layers find complex ones
5. **Transformers revolutionized AI**: Attention mechanism enables modern language models
6. **Knowledge is patterns**: Models learn statistical relationships, not facts

## Try This

1. **Trace the flow**: Draw how "Hello, how are you?" would flow through a language model
2. **Think about attention**: In "The dog chased the cat", what should "chased" attend to?
3. **Consider scale**: Why might a 100B parameter model be better than a 1B parameter model?

## Next Steps

Continue to [Training Models](./training-models.md) to understand how AI learns from data.
