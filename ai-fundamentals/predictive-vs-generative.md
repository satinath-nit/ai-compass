# Predictive vs Generative AI

This guide explains the two major paradigms in AI and when to use each.

## The Big Picture

```mermaid
flowchart TD
    AI[Artificial Intelligence] --> Predictive["Predictive AI"]
    AI --> Generative["Generative AI"]
    
    Predictive --> P1["Analyzes existing data"]
    Predictive --> P2["Makes predictions/classifications"]
    Predictive --> P3["'What will happen?'"]
    
    Generative --> G1["Creates new content"]
    Generative --> G2["Produces text, images, code"]
    Generative --> G3["'What could exist?'"]
    
    style Predictive fill:#e3f2fd
    style Generative fill:#f3e5f5
```

## Predictive AI

**Predictive AI** analyzes data to make predictions or classifications about existing things.

### What It Does

```mermaid
flowchart LR
    subgraph Input["Input Data"]
        I1["Historical sales data"]
        I2["Customer behavior"]
        I3["Sensor readings"]
    end
    
    subgraph Model["Predictive Model"]
        M["Finds patterns"]
    end
    
    subgraph Output["Predictions"]
        O1["Future sales forecast"]
        O2["Churn probability"]
        O3["Equipment failure risk"]
    end
    
    Input --> Model --> Output
```

### Common Use Cases

| Use Case | Input | Output |
|----------|-------|--------|
| Spam detection | Email content | Spam or not spam |
| Credit scoring | Financial history | Approval probability |
| Medical diagnosis | Symptoms, tests | Disease likelihood |
| Demand forecasting | Historical sales | Future demand |
| Fraud detection | Transaction data | Fraud probability |
| Recommendation | User behavior | Suggested items |

### How It Works

```mermaid
flowchart TD
    subgraph Training["Training Phase"]
        T1["Collect historical data with outcomes"]
        T2["'Customer A churned after 6 months'"]
        T3["'Customer B stayed for 3 years'"]
        T4["Model learns patterns that predict outcomes"]
    end
    
    subgraph Inference["Prediction Phase"]
        I1["New customer data comes in"]
        I2["Model applies learned patterns"]
        I3["Outputs: '73% likely to churn'"]
    end
    
    Training --> Inference
```

### Types of Predictive Tasks

```mermaid
flowchart TD
    Predictive["Predictive AI Tasks"] --> Classification
    Predictive --> Regression
    Predictive --> Ranking
    Predictive --> Anomaly
    
    Classification --> C1["Categorize into groups"]
    Classification --> C2["Email: spam/not spam"]
    Classification --> C3["Image: cat/dog/bird"]
    
    Regression --> R1["Predict a number"]
    Regression --> R2["House price: $450,000"]
    Regression --> R3["Temperature: 72°F"]
    
    Ranking --> RK1["Order by relevance"]
    Ranking --> RK2["Search results"]
    Ranking --> RK3["Recommendations"]
    
    Anomaly --> A1["Find unusual patterns"]
    Anomaly --> A2["Fraud detection"]
    Anomaly --> A3["Equipment failure"]
```

## Generative AI

**Generative AI** creates new content that didn't exist before.

### What It Does

```mermaid
flowchart LR
    subgraph Input["Input Prompt"]
        I1["'Write a poem about AI'"]
        I2["'Create an image of a sunset'"]
        I3["'Generate code for a login form'"]
    end
    
    subgraph Model["Generative Model"]
        M["Creates new content"]
    end
    
    subgraph Output["Generated Content"]
        O1["Original poem"]
        O2["New image"]
        O3["Working code"]
    end
    
    Input --> Model --> Output
```

### Common Use Cases

| Use Case | Input | Output |
|----------|-------|--------|
| Chatbots | User question | Conversational response |
| Content writing | Topic/prompt | Articles, emails, stories |
| Image generation | Text description | New images |
| Code generation | Description/context | Working code |
| Music creation | Style/mood | Original music |
| Video generation | Script/description | Video content |

### How It Works

```mermaid
flowchart TD
    subgraph Training["Training Phase"]
        T1["Learn from massive amounts of content"]
        T2["Text: trillions of words"]
        T3["Images: billions of images"]
        T4["Learn patterns of what 'good' content looks like"]
    end
    
    subgraph Generation["Generation Phase"]
        G1["Receive prompt"]
        G2["Generate content token by token"]
        G3["Each step: 'What should come next?'"]
        G4["Output: coherent new content"]
    end
    
    Training --> Generation
```

### Types of Generative Models

```mermaid
flowchart TD
    GenAI["Generative AI Types"] --> LLM
    GenAI --> ImageGen
    GenAI --> AudioGen
    GenAI --> VideoGen
    
    LLM --> L1["Large Language Models"]
    LLM --> L2["GPT, Claude, Gemini"]
    LLM --> L3["Text, code, reasoning"]
    
    ImageGen --> I1["Image Generation"]
    ImageGen --> I2["DALL-E, Midjourney, Stable Diffusion"]
    ImageGen --> I3["Text-to-image"]
    
    AudioGen --> A1["Audio Generation"]
    AudioGen --> A2["Music, speech, sound effects"]
    AudioGen --> A3["Text-to-speech, voice cloning"]
    
    VideoGen --> V1["Video Generation"]
    VideoGen --> V2["Sora, Runway"]
    VideoGen --> V3["Text-to-video"]
```

## Side-by-Side Comparison

```mermaid
flowchart LR
    subgraph Predictive["Predictive AI"]
        P1["Input: Customer data"]
        P2["Output: 'Will churn: 73%'"]
        P3["Task: Analyze & predict"]
    end
    
    subgraph Generative["Generative AI"]
        G1["Input: 'Write retention email'"]
        G2["Output: Full email text"]
        G3["Task: Create new content"]
    end
    
    Predictive -.-> |"Can work together"| Generative
```

### Key Differences

| Aspect | Predictive AI | Generative AI |
|--------|--------------|---------------|
| **Goal** | Analyze and predict | Create new content |
| **Output** | Numbers, categories, scores | Text, images, audio, video |
| **Question** | "What will happen?" | "What could exist?" |
| **Data need** | Labeled historical data | Large content corpus |
| **Evaluation** | Accuracy, precision, recall | Quality, coherence, creativity |
| **Determinism** | Usually deterministic | Often non-deterministic |
| **Examples** | Fraud detection, forecasting | ChatGPT, DALL-E |

## When to Use Each

### Use Predictive AI When:

```mermaid
flowchart TD
    Q1{"Do you need to classify or predict?"} --> |Yes| Predictive
    Q2{"Is there a 'right answer'?"} --> |Yes| Predictive
    Q3{"Do you have labeled historical data?"} --> |Yes| Predictive
    Q4{"Do you need consistent, repeatable results?"} --> |Yes| Predictive
    
    Predictive["Use Predictive AI"]
```

**Examples**:
- "Will this customer churn?"
- "Is this transaction fraudulent?"
- "What will sales be next quarter?"
- "Which products should we recommend?"

### Use Generative AI When:

```mermaid
flowchart TD
    Q1{"Do you need to create new content?"} --> |Yes| Generative
    Q2{"Is the task creative or open-ended?"} --> |Yes| Generative
    Q3{"Do you need natural language interaction?"} --> |Yes| Generative
    Q4{"Is there no single 'right answer'?"} --> |Yes| Generative
    
    Generative["Use Generative AI"]
```

**Examples**:
- "Write a marketing email"
- "Explain this code"
- "Create an image of a product"
- "Summarize this document"

## Combining Both Approaches

The most powerful systems often combine both:

```mermaid
flowchart TD
    subgraph Combined["Combined System Example"]
        Input["Customer contacts support"]
        
        subgraph Predictive["Predictive AI"]
            P1["Classify: billing issue"]
            P2["Predict: high churn risk"]
            P3["Score: VIP customer"]
        end
        
        subgraph Generative["Generative AI"]
            G1["Generate personalized response"]
            G2["Include relevant solutions"]
            G3["Appropriate tone for VIP"]
        end
        
        Output["Tailored, effective response"]
    end
    
    Input --> Predictive
    Predictive --> Generative
    Generative --> Output
```

### Real-World Combined Examples

**E-commerce**:
1. Predictive: Recommend products based on behavior
2. Generative: Write personalized product descriptions

**Healthcare**:
1. Predictive: Diagnose condition from symptoms
2. Generative: Explain diagnosis in patient-friendly language

**Finance**:
1. Predictive: Detect fraudulent transactions
2. Generative: Generate investigation reports

**Customer Service**:
1. Predictive: Route to right department, predict satisfaction
2. Generative: Draft responses, summarize conversations

## The Evolution

```mermaid
timeline
    title AI Paradigm Evolution
    2000s : Predictive AI dominates
          : Classification, regression
          : Structured data focus
    2010s : Deep learning for prediction
          : Image classification
          : Speech recognition
    2017 : Transformers invented
         : Foundation for GenAI
    2020s : Generative AI explosion
          : ChatGPT, DALL-E
          : Multimodal models
    Future : Unified models
           : Predict AND generate
           : Reasoning + creation
```

## Key Takeaways

1. **Predictive AI answers questions**: "What will happen?" "What category is this?"
2. **Generative AI creates content**: "Write this" "Create that" "Explain this"
3. **Different strengths**: Predictive for analysis, Generative for creation
4. **Often combined**: Best systems use both approaches
5. **Choose based on task**: What do you need - a prediction or new content?

## Try This

1. **Classify tasks**: For each scenario, decide if it needs Predictive or Generative AI:
   - Detecting spam emails
   - Writing spam filter rules documentation
   - Predicting customer lifetime value
   - Creating personalized marketing messages

2. **Design a system**: How would you combine both for a job application screening system?

3. **Consider trade-offs**: When might you prefer a predictive approach even if generative could work?

## Next Steps

You've completed the AI Fundamentals section! You now understand:
- What AI is and its history
- How models work internally
- How training happens
- The difference between predictive and generative AI

Continue to [Key Terminology](./key-terminology.md) for a vocabulary reference, or move on to [Foundations](../foundations/) for deeper technical content.
