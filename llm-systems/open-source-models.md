# Open Source Models

Open source LLMs provide alternatives to proprietary models, offering benefits like data privacy, customization, and cost control. This guide covers how to evaluate, deploy, and use open source models effectively.

## Why Open Source?

### Benefits

1. **Data privacy**: Keep data on your infrastructure
2. **Cost control**: No per-token API fees
3. **Customization**: Fine-tune for your use case
4. **No vendor lock-in**: Switch models freely
5. **Transparency**: Understand model behavior
6. **Offline capability**: Run without internet

### Trade-offs

1. **Infrastructure**: Need to manage compute resources
2. **Expertise**: Requires ML/DevOps knowledge
3. **Capability gap**: May lag behind frontier models
4. **Support**: Community support vs. enterprise SLAs

## Popular Open Source Models

### Text Generation

| Model | Parameters | Strengths | License |
|-------|------------|-----------|---------|
| Llama 3.1 | 8B, 70B, 405B | Strong general capability | Llama 3.1 License |
| Mistral | 7B, 8x7B | Efficient, good reasoning | Apache 2.0 |
| Qwen 2.5 | 0.5B-72B | Multilingual, coding | Apache 2.0 |
| Gemma 2 | 2B, 9B, 27B | Efficient, Google quality | Gemma License |
| Phi-3 | 3.8B, 14B | Small but capable | MIT |

### Code Generation

| Model | Parameters | Strengths |
|-------|------------|-----------|
| CodeLlama | 7B, 13B, 34B | Code completion, infilling |
| DeepSeek Coder | 1.3B-33B | Strong coding capability |
| StarCoder 2 | 3B, 7B, 15B | Multi-language support |
| Codestral | 22B | Mistral's code model |

### Multimodal

| Model | Capabilities |
|-------|--------------|
| Llama 3.2 Vision | Text + Image |
| LLaVA | Text + Image |
| Qwen-VL | Text + Image |

## Getting Started

### Using Hugging Face Transformers

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
import torch

# Load model and tokenizer
model_name = "meta-llama/Llama-3.1-8B-Instruct"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    torch_dtype=torch.bfloat16,
    device_map="auto"
)

# Generate text
messages = [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "Explain quantum computing in simple terms."}
]

input_ids = tokenizer.apply_chat_template(
    messages,
    return_tensors="pt"
).to(model.device)

outputs = model.generate(
    input_ids,
    max_new_tokens=512,
    temperature=0.7,
    do_sample=True
)

response = tokenizer.decode(outputs[0], skip_special_tokens=True)
print(response)
```

### Using Ollama (Local Deployment)

```bash
# Install Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Pull a model
ollama pull llama3.1

# Run interactively
ollama run llama3.1

# Use via API
curl http://localhost:11434/api/generate -d '{
  "model": "llama3.1",
  "prompt": "Why is the sky blue?"
}'
```

```python
# Python client
import ollama

response = ollama.chat(
    model='llama3.1',
    messages=[
        {'role': 'user', 'content': 'Why is the sky blue?'}
    ]
)
print(response['message']['content'])
```

### Using vLLM (High-Performance Serving)

```bash
# Install vLLM
pip install vllm

# Start server
python -m vllm.entrypoints.openai.api_server \
    --model meta-llama/Llama-3.1-8B-Instruct \
    --port 8000
```

```python
# Use with OpenAI-compatible client
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8000/v1",
    api_key="not-needed"
)

response = client.chat.completions.create(
    model="meta-llama/Llama-3.1-8B-Instruct",
    messages=[
        {"role": "user", "content": "Hello!"}
    ]
)
```

### Using llama.cpp (CPU/Low Resource)

```bash
# Build llama.cpp
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp
make

# Download GGUF model
# (from Hugging Face, look for GGUF versions)

# Run
./main -m models/llama-3.1-8b.gguf \
    -p "Explain machine learning:" \
    -n 256
```

```python
# Python bindings
from llama_cpp import Llama

llm = Llama(
    model_path="models/llama-3.1-8b.gguf",
    n_ctx=4096,
    n_threads=8
)

output = llm(
    "Explain machine learning:",
    max_tokens=256,
    temperature=0.7
)
print(output['choices'][0]['text'])
```

## Model Selection

### Choosing the Right Model

**Consider:**
1. **Task requirements**: What capability do you need?
2. **Hardware constraints**: What GPU/memory do you have?
3. **Latency requirements**: How fast must responses be?
4. **Quality requirements**: How good must outputs be?
5. **License**: Does it allow your use case?

### Model Size Guidelines

| GPU VRAM | Max Model Size (FP16) | With Quantization |
|----------|----------------------|-------------------|
| 8GB | ~4B parameters | ~13B (4-bit) |
| 16GB | ~8B parameters | ~30B (4-bit) |
| 24GB | ~13B parameters | ~70B (4-bit) |
| 48GB | ~25B parameters | ~70B (8-bit) |
| 80GB | ~40B parameters | ~180B (4-bit) |

### Quantization

Reduce model size with minimal quality loss:

```python
from transformers import AutoModelForCausalLM, BitsAndBytesConfig

# 4-bit quantization
quantization_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_compute_dtype=torch.bfloat16,
    bnb_4bit_quant_type="nf4"
)

model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-3.1-70B-Instruct",
    quantization_config=quantization_config,
    device_map="auto"
)
```

## Fine-Tuning

### When to Fine-Tune

**Good candidates:**
- Specific output format requirements
- Domain-specific terminology
- Consistent style/tone
- Task-specific optimization

**When to avoid:**
- Limited training data (<100 examples)
- Rapidly changing requirements
- When prompting works well enough

### LoRA Fine-Tuning

```python
from peft import LoraConfig, get_peft_model, prepare_model_for_kbit_training
from transformers import AutoModelForCausalLM, TrainingArguments
from trl import SFTTrainer

# Load base model
model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-3.1-8B",
    load_in_4bit=True,
    device_map="auto"
)
model = prepare_model_for_kbit_training(model)

# Configure LoRA
lora_config = LoraConfig(
    r=16,
    lora_alpha=32,
    target_modules=["q_proj", "v_proj", "k_proj", "o_proj"],
    lora_dropout=0.1,
    bias="none",
    task_type="CAUSAL_LM"
)

model = get_peft_model(model, lora_config)

# Training arguments
training_args = TrainingArguments(
    output_dir="./lora-llama",
    num_train_epochs=3,
    per_device_train_batch_size=4,
    gradient_accumulation_steps=4,
    learning_rate=2e-4,
    logging_steps=10,
    save_steps=100
)

# Train
trainer = SFTTrainer(
    model=model,
    train_dataset=dataset,
    args=training_args,
    max_seq_length=2048
)

trainer.train()
```

### Preparing Training Data

```python
# Format for instruction tuning
def format_example(example):
    return f"""### Instruction:
{example['instruction']}

### Input:
{example['input']}

### Response:
{example['output']}"""

# Or use chat format
def format_chat(example):
    return {
        "messages": [
            {"role": "system", "content": "You are a helpful assistant."},
            {"role": "user", "content": example['question']},
            {"role": "assistant", "content": example['answer']}
        ]
    }
```

## Deployment Options

### Local Development

**Ollama**: Easiest setup, good for development
```bash
ollama run llama3.1
```

**LM Studio**: GUI application for local models

### Production Serving

**vLLM**: High-throughput serving
```bash
python -m vllm.entrypoints.openai.api_server \
    --model meta-llama/Llama-3.1-8B-Instruct \
    --tensor-parallel-size 2 \
    --max-num-seqs 256
```

**Text Generation Inference (TGI)**: Hugging Face's solution
```bash
docker run --gpus all -p 8080:80 \
    ghcr.io/huggingface/text-generation-inference:latest \
    --model-id meta-llama/Llama-3.1-8B-Instruct
```

### Cloud Deployment

**AWS SageMaker:**
```python
from sagemaker.huggingface import HuggingFaceModel

model = HuggingFaceModel(
    model_data="s3://bucket/model.tar.gz",
    role=role,
    transformers_version="4.37",
    pytorch_version="2.1",
    py_version="py310"
)

predictor = model.deploy(
    instance_type="ml.g5.2xlarge",
    initial_instance_count=1
)
```

**Google Cloud Vertex AI:**
```python
from google.cloud import aiplatform

model = aiplatform.Model.upload(
    display_name="llama-3-8b",
    artifact_uri="gs://bucket/model",
    serving_container_image_uri="us-docker.pkg.dev/vertex-ai/prediction/pytorch-gpu.1-13:latest"
)

endpoint = model.deploy(
    machine_type="n1-standard-8",
    accelerator_type="NVIDIA_TESLA_T4",
    accelerator_count=1
)
```

## Evaluation

### Benchmarking

```python
from lm_eval import evaluator, tasks

results = evaluator.simple_evaluate(
    model="hf",
    model_args="pretrained=meta-llama/Llama-3.1-8B-Instruct",
    tasks=["hellaswag", "arc_easy", "winogrande"],
    batch_size=8
)

print(results['results'])
```

### Custom Evaluation

```python
def evaluate_model(model, test_cases):
    results = []
    
    for test in test_cases:
        output = model.generate(test['input'])
        
        # Automated metrics
        score = {
            'exact_match': output == test['expected'],
            'contains_answer': test['expected'] in output,
            'length': len(output)
        }
        
        # LLM-as-judge
        judge_score = judge_response(output, test['expected'], test['criteria'])
        score['judge_score'] = judge_score
        
        results.append(score)
    
    return aggregate_scores(results)
```

## Best Practices

### Do's

1. **Start small**: Test with smaller models first
2. **Benchmark**: Compare against your requirements
3. **Monitor**: Track latency, throughput, quality
4. **Version control**: Track model versions and configs
5. **Test thoroughly**: Evaluate on your specific use cases

### Don'ts

1. **Don't assume**: Test on your actual data
2. **Don't over-engineer**: Start simple, add complexity as needed
3. **Don't ignore licensing**: Check license terms carefully
4. **Don't skip quantization evaluation**: Test quality after quantization

## Troubleshooting

### Out of Memory

```python
# Reduce batch size
# Use gradient checkpointing
model.gradient_checkpointing_enable()

# Use quantization
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    load_in_4bit=True
)

# Offload to CPU
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    device_map="auto",
    offload_folder="offload"
)
```

### Slow Inference

```python
# Use Flash Attention
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    attn_implementation="flash_attention_2"
)

# Use vLLM for batched inference
# Use continuous batching
# Enable KV cache
```

### Poor Quality

1. Check prompt format matches model's training
2. Adjust temperature and sampling parameters
3. Try a larger model
4. Consider fine-tuning

## Further Reading

- Hugging Face Model Hub
- Ollama documentation
- vLLM documentation
- PEFT (Parameter-Efficient Fine-Tuning) documentation
- llama.cpp GitHub repository
