# Sentiment Analyzer

A text classification system for sentiment analysis using LLMs.

## Project Structure

```
sentiment-analyzer/
├── README.md
├── requirements.txt
├── .env.example
├── src/
│   ├── __init__.py
│   ├── analyzer.py
│   ├── batch_processor.py
│   └── evaluator.py
├── data/
│   └── sample_reviews.json
└── examples/
    ├── basic_sentiment.py
    └── batch_analysis.py
```

## Features

- Single text sentiment analysis
- Batch processing for multiple texts
- Confidence scores
- Detailed reasoning
- Custom sentiment categories
- Evaluation metrics

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Run Analysis

```bash
python examples/basic_sentiment.py
```

## Code Overview

### Sentiment Analyzer

```python
from openai import OpenAI
from typing import Literal
from pydantic import BaseModel

class SentimentResult(BaseModel):
    sentiment: Literal["positive", "negative", "neutral"]
    confidence: float
    reasoning: str

class SentimentAnalyzer:
    def __init__(self, api_key: str):
        self.client = OpenAI(api_key=api_key)
    
    def analyze(self, text: str) -> SentimentResult:
        prompt = f"""Analyze the sentiment of the following text.

Text: {text}

Respond with JSON:
{{
    "sentiment": "positive" | "negative" | "neutral",
    "confidence": 0.0-1.0,
    "reasoning": "brief explanation"
}}"""
        
        response = self.client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[{"role": "user", "content": prompt}],
            response_format={"type": "json_object"}
        )
        
        result = json.loads(response.choices[0].message.content)
        return SentimentResult(**result)
    
    def analyze_batch(self, texts: list[str]) -> list[SentimentResult]:
        return [self.analyze(text) for text in texts]
    
    def analyze_with_categories(
        self, 
        text: str, 
        categories: list[str]
    ) -> dict:
        categories_str = ", ".join(categories)
        prompt = f"""Classify the sentiment of the following text into one of these categories: {categories_str}

Text: {text}

Respond with JSON:
{{
    "category": "<one of the categories>",
    "confidence": 0.0-1.0,
    "reasoning": "brief explanation"
}}"""
        
        response = self.client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[{"role": "user", "content": prompt}],
            response_format={"type": "json_object"}
        )
        
        return json.loads(response.choices[0].message.content)
```

### Batch Processor

```python
import asyncio
from concurrent.futures import ThreadPoolExecutor

class BatchProcessor:
    def __init__(self, analyzer: SentimentAnalyzer, max_workers: int = 5):
        self.analyzer = analyzer
        self.max_workers = max_workers
    
    def process_batch(self, texts: list[str]) -> list[SentimentResult]:
        with ThreadPoolExecutor(max_workers=self.max_workers) as executor:
            results = list(executor.map(self.analyzer.analyze, texts))
        return results
    
    def process_file(self, filepath: str) -> list[dict]:
        with open(filepath) as f:
            data = json.load(f)
        
        texts = [item["text"] for item in data]
        results = self.process_batch(texts)
        
        return [
            {**item, "sentiment": result.model_dump()}
            for item, result in zip(data, results)
        ]
```

### Evaluator

```python
from sklearn.metrics import classification_report, confusion_matrix

class SentimentEvaluator:
    def evaluate(
        self, 
        predictions: list[str], 
        ground_truth: list[str]
    ) -> dict:
        report = classification_report(
            ground_truth, 
            predictions, 
            output_dict=True
        )
        
        cm = confusion_matrix(ground_truth, predictions)
        
        return {
            "classification_report": report,
            "confusion_matrix": cm.tolist(),
            "accuracy": report["accuracy"]
        }
```

### Example Usage

```python
analyzer = SentimentAnalyzer(api_key=os.getenv("OPENAI_API_KEY"))

# Single analysis
result = analyzer.analyze("This product is amazing! Best purchase ever.")
print(f"Sentiment: {result.sentiment}")
print(f"Confidence: {result.confidence}")
print(f"Reasoning: {result.reasoning}")

# Custom categories
result = analyzer.analyze_with_categories(
    "The service was okay, nothing special.",
    categories=["very_positive", "positive", "neutral", "negative", "very_negative"]
)
print(f"Category: {result['category']}")

# Batch processing
processor = BatchProcessor(analyzer)
reviews = [
    "Great product!",
    "Terrible experience.",
    "It's fine, I guess."
]
results = processor.process_batch(reviews)
```

## Exercises

1. **Add aspect-based sentiment**: Analyze sentiment for specific aspects (price, quality, service)
2. **Implement caching**: Cache results for identical texts
3. **Add emotion detection**: Extend to detect specific emotions (joy, anger, sadness)
4. **Build a web interface**: Create a simple Flask/FastAPI endpoint

## Next Steps

- [Code Reviewer](../code-reviewer/) - Build a code analysis tool
- [Agent with Tools](../agent-with-tools/) - Create an agent that uses tools
