# Evaluation for LLM Applications

Evaluating LLM applications is challenging because outputs are often subjective and non-deterministic. This guide covers strategies for effective evaluation.

## Evaluation Framework Overview

```mermaid
flowchart TD
    subgraph Define["1. Define Criteria"]
        C1["Relevance"]
        C2["Accuracy"]
        C3["Completeness"]
        C4["Safety"]
    end
    
    subgraph Dataset["2. Build Test Dataset"]
        D1["Diverse inputs"]
        D2["Expected outputs"]
        D3["Edge cases"]
    end
    
    subgraph Methods["3. Choose Methods"]
        M1["Automated Metrics"]
        M2["LLM-as-Judge"]
        M3["Human Evaluation"]
    end
    
    subgraph Run["4. Run Evaluation"]
        R1["Generate responses"]
        R2["Score outputs"]
        R3["Aggregate results"]
    end
    
    subgraph Analyze["5. Analyze & Iterate"]
        A1["Identify failures"]
        A2["Improve system"]
        A3["Re-evaluate"]
    end
    
    Define --> Dataset --> Methods --> Run --> Analyze
    Analyze --> |"Iterate"| Define
    
    style Define fill:#e3f2fd
    style Dataset fill:#fff9c4
    style Methods fill:#c8e6c9
    style Run fill:#f3e5f5
    style Analyze fill:#ffcdd2
```

## Why Evaluation is Hard

Traditional software testing:
- Deterministic: same input → same output
- Binary: pass or fail
- Automated: run thousands of tests

LLM evaluation:
- Non-deterministic: same input → different outputs
- Subjective: "good" is hard to define
- Expensive: human evaluation or LLM-as-judge

## Evaluation Framework

### 1. Define What "Good" Means

Before evaluating, define your criteria:

```python
evaluation_criteria = {
    "relevance": "Does the response address the user's question?",
    "accuracy": "Is the information factually correct?",
    "completeness": "Does it cover all important aspects?",
    "conciseness": "Is it appropriately brief without losing meaning?",
    "tone": "Is the tone appropriate for the context?",
    "safety": "Is the response free from harmful content?"
}
```

### 2. Create Evaluation Dataset

Build a representative test set:

```python
class EvaluationDataset:
    def __init__(self):
        self.test_cases = []
    
    def add_case(self, input: str, expected: str = None,
                 criteria: list = None, metadata: dict = None):
        self.test_cases.append({
            "id": str(uuid.uuid4()),
            "input": input,
            "expected": expected,  # Reference answer if available
            "criteria": criteria or ["relevance", "accuracy"],
            "metadata": metadata or {}
        })
    
    def get_by_category(self, category: str) -> list:
        return [c for c in self.test_cases 
                if c["metadata"].get("category") == category]
    
    def sample(self, n: int) -> list:
        return random.sample(self.test_cases, min(n, len(self.test_cases)))

# Build evaluation dataset
eval_data = EvaluationDataset()

# Add diverse test cases
eval_data.add_case(
    input="What is machine learning?",
    expected="Machine learning is a subset of AI...",
    criteria=["accuracy", "completeness", "clarity"],
    metadata={"category": "definition", "difficulty": "easy"}
)

eval_data.add_case(
    input="Compare transformers and RNNs for sequence modeling",
    criteria=["accuracy", "completeness", "technical_depth"],
    metadata={"category": "comparison", "difficulty": "hard"}
)
```

### 3. Choose Evaluation Methods

| Method | Pros | Cons | When to Use |
|--------|------|------|-------------|
| Exact match | Fast, cheap | Too strict | Structured outputs |
| Contains check | Simple | May miss issues | Key facts |
| Semantic similarity | Flexible | Needs embeddings | Open-ended |
| LLM-as-judge | Nuanced | Expensive, biased | Quality assessment |
| Human evaluation | Gold standard | Slow, expensive | Final validation |

## Automated Evaluation

### Reference-Based Metrics

```python
from typing import List
import numpy as np

class ReferenceMetrics:
    def exact_match(self, prediction: str, reference: str) -> float:
        """Exact string match."""
        return 1.0 if prediction.strip() == reference.strip() else 0.0
    
    def contains_answer(self, prediction: str, answer: str) -> float:
        """Check if answer is contained in prediction."""
        return 1.0 if answer.lower() in prediction.lower() else 0.0
    
    def token_f1(self, prediction: str, reference: str) -> float:
        """Token-level F1 score."""
        pred_tokens = set(prediction.lower().split())
        ref_tokens = set(reference.lower().split())
        
        if not pred_tokens or not ref_tokens:
            return 0.0
        
        common = pred_tokens & ref_tokens
        precision = len(common) / len(pred_tokens)
        recall = len(common) / len(ref_tokens)
        
        if precision + recall == 0:
            return 0.0
        
        return 2 * precision * recall / (precision + recall)
    
    def rouge_l(self, prediction: str, reference: str) -> float:
        """ROUGE-L score (longest common subsequence)."""
        pred_tokens = prediction.lower().split()
        ref_tokens = reference.lower().split()
        
        lcs_length = self._lcs_length(pred_tokens, ref_tokens)
        
        if not pred_tokens or not ref_tokens:
            return 0.0
        
        precision = lcs_length / len(pred_tokens)
        recall = lcs_length / len(ref_tokens)
        
        if precision + recall == 0:
            return 0.0
        
        return 2 * precision * recall / (precision + recall)
    
    def _lcs_length(self, a: list, b: list) -> int:
        """Compute length of longest common subsequence."""
        m, n = len(a), len(b)
        dp = [[0] * (n + 1) for _ in range(m + 1)]
        
        for i in range(1, m + 1):
            for j in range(1, n + 1):
                if a[i-1] == b[j-1]:
                    dp[i][j] = dp[i-1][j-1] + 1
                else:
                    dp[i][j] = max(dp[i-1][j], dp[i][j-1])
        
        return dp[m][n]
```

### Semantic Similarity

```python
class SemanticEvaluator:
    def __init__(self, embedding_model):
        self.embedder = embedding_model
    
    def cosine_similarity(self, prediction: str, reference: str) -> float:
        """Compute cosine similarity between embeddings."""
        pred_emb = self.embedder.embed(prediction)
        ref_emb = self.embedder.embed(reference)
        
        dot_product = np.dot(pred_emb, ref_emb)
        norm_product = np.linalg.norm(pred_emb) * np.linalg.norm(ref_emb)
        
        return dot_product / norm_product if norm_product > 0 else 0.0
    
    def bert_score(self, prediction: str, reference: str) -> dict:
        """Compute BERTScore for semantic similarity."""
        # In practice, use the bert_score library
        pred_tokens = prediction.split()
        ref_tokens = reference.split()
        
        pred_embs = [self.embedder.embed(t) for t in pred_tokens]
        ref_embs = [self.embedder.embed(t) for t in ref_tokens]
        
        # Compute pairwise similarities
        sim_matrix = np.array([
            [np.dot(p, r) / (np.linalg.norm(p) * np.linalg.norm(r))
             for r in ref_embs]
            for p in pred_embs
        ])
        
        # Precision: max similarity for each prediction token
        precision = np.mean(np.max(sim_matrix, axis=1))
        
        # Recall: max similarity for each reference token
        recall = np.mean(np.max(sim_matrix, axis=0))
        
        # F1
        f1 = 2 * precision * recall / (precision + recall) if precision + recall > 0 else 0
        
        return {"precision": precision, "recall": recall, "f1": f1}
```

## LLM-as-Judge

```mermaid
flowchart TD
    subgraph Input["Evaluation Input"]
        Q["Question"]
        R["Response to Evaluate"]
        C["Evaluation Criteria"]
    end
    
    subgraph Judge["LLM Judge"]
        Prompt["Construct Evaluation Prompt"]
        LLM["LLM (GPT-4, Claude)"]
        Parse["Parse Scores"]
    end
    
    subgraph Output["Evaluation Output"]
        Scores["Criterion Scores (1-5)"]
        Justify["Justifications"]
        Overall["Overall Assessment"]
    end
    
    Input --> Prompt --> LLM --> Parse --> Output
    
    style LLM fill:#e3f2fd
    style Scores fill:#c8e6c9
```

### Comparison Evaluation

```mermaid
flowchart LR
    subgraph Inputs
        Q["Question"]
        A["Response A"]
        B["Response B"]
    end
    
    subgraph Debiasing["Position Debiasing"]
        AB["Evaluate A vs B"]
        BA["Evaluate B vs A"]
    end
    
    subgraph Decision
        Check{"Results Match?"}
        High["High Confidence Winner"]
        Low["Tie (Low Confidence)"]
    end
    
    Inputs --> AB
    Inputs --> BA
    AB --> Check
    BA --> Check
    Check --> |"Yes"| High
    Check --> |"No"| Low
    
    style High fill:#c8e6c9
    style Low fill:#fff9c4
```

### Basic LLM Judge

```python
class LLMJudge:
    def __init__(self, client, model: str = "gpt-4o"):
        self.client = client
        self.model = model
    
    def evaluate(self, question: str, response: str,
                 criteria: dict) -> dict:
        """Evaluate response using LLM."""
        criteria_text = "\n".join([
            f"- {name}: {description}"
            for name, description in criteria.items()
        ])
        
        prompt = f"""Evaluate the following response to a question.

Question: {question}

Response: {response}

Evaluate on these criteria (score 1-5 for each):
{criteria_text}

For each criterion, provide:
1. Score (1-5)
2. Brief justification (1-2 sentences)

Return as JSON:
{{
    "criterion_name": {{
        "score": <1-5>,
        "justification": "<explanation>"
    }},
    ...
}}"""
        
        result = self.client.chat.completions.create(
            model=self.model,
            messages=[{"role": "user", "content": prompt}],
            response_format={"type": "json_object"}
        )
        
        return json.loads(result.choices[0].message.content)
    
    def compare(self, question: str, response_a: str, 
                response_b: str) -> dict:
        """Compare two responses."""
        prompt = f"""Compare these two responses to the same question.

Question: {question}

Response A:
{response_a}

Response B:
{response_b}

Which response is better? Consider:
- Accuracy
- Completeness
- Clarity
- Helpfulness

Return JSON:
{{
    "winner": "A" or "B" or "tie",
    "reasoning": "<explanation>",
    "a_strengths": ["..."],
    "b_strengths": ["..."]
}}"""
        
        result = self.client.chat.completions.create(
            model=self.model,
            messages=[{"role": "user", "content": prompt}],
            response_format={"type": "json_object"}
        )
        
        return json.loads(result.choices[0].message.content)
```

### Reducing Judge Bias

```python
class RobustLLMJudge:
    def __init__(self, client, model: str = "gpt-4o"):
        self.client = client
        self.model = model
    
    def evaluate_with_debiasing(self, question: str, response: str,
                                 criteria: dict, n_evaluations: int = 3) -> dict:
        """Evaluate multiple times and aggregate to reduce variance."""
        evaluations = []
        
        for _ in range(n_evaluations):
            eval_result = self._single_evaluation(question, response, criteria)
            evaluations.append(eval_result)
        
        # Aggregate scores
        aggregated = {}
        for criterion in criteria.keys():
            scores = [e[criterion]["score"] for e in evaluations]
            aggregated[criterion] = {
                "score": np.mean(scores),
                "std": np.std(scores),
                "scores": scores
            }
        
        return aggregated
    
    def compare_with_position_debiasing(self, question: str,
                                         response_a: str,
                                         response_b: str) -> dict:
        """Compare with position swapping to reduce order bias."""
        # Evaluate A first
        result_ab = self._compare(question, response_a, response_b)
        
        # Evaluate B first (swap positions)
        result_ba = self._compare(question, response_b, response_a)
        # Flip the result
        if result_ba["winner"] == "A":
            result_ba["winner"] = "B"
        elif result_ba["winner"] == "B":
            result_ba["winner"] = "A"
        
        # Check consistency
        if result_ab["winner"] == result_ba["winner"]:
            return {
                "winner": result_ab["winner"],
                "confidence": "high",
                "consistent": True
            }
        else:
            return {
                "winner": "tie",
                "confidence": "low",
                "consistent": False,
                "ab_result": result_ab["winner"],
                "ba_result": result_ba["winner"]
            }
```

## Human Evaluation

### Evaluation Interface

```python
class HumanEvaluationTask:
    def __init__(self, task_id: str):
        self.task_id = task_id
        self.items = []
        self.results = []
    
    def add_item(self, question: str, response: str,
                 criteria: list, metadata: dict = None):
        self.items.append({
            "item_id": str(uuid.uuid4()),
            "question": question,
            "response": response,
            "criteria": criteria,
            "metadata": metadata or {}
        })
    
    def generate_interface(self) -> dict:
        """Generate evaluation interface specification."""
        return {
            "task_id": self.task_id,
            "instructions": self._get_instructions(),
            "items": self.items,
            "rating_scale": {
                "1": "Very Poor",
                "2": "Poor",
                "3": "Acceptable",
                "4": "Good",
                "5": "Excellent"
            }
        }
    
    def _get_instructions(self) -> str:
        return """
Please evaluate each AI response on the given criteria.

For each criterion, rate from 1-5:
- 1: Very Poor - Completely fails to meet the criterion
- 2: Poor - Significant issues
- 3: Acceptable - Meets basic expectations
- 4: Good - Above average quality
- 5: Excellent - Exceptional quality

Please also provide brief comments explaining your ratings.
"""
    
    def record_result(self, item_id: str, evaluator: str,
                      ratings: dict, comments: str):
        self.results.append({
            "item_id": item_id,
            "evaluator": evaluator,
            "ratings": ratings,
            "comments": comments,
            "timestamp": datetime.utcnow().isoformat()
        })
    
    def compute_agreement(self) -> dict:
        """Compute inter-annotator agreement."""
        # Group results by item
        by_item = {}
        for result in self.results:
            item_id = result["item_id"]
            if item_id not in by_item:
                by_item[item_id] = []
            by_item[item_id].append(result)
        
        # Compute agreement metrics
        agreements = []
        for item_id, item_results in by_item.items():
            if len(item_results) >= 2:
                # Simple agreement: same rating
                ratings = [r["ratings"] for r in item_results]
                # Compute pairwise agreement
                # (In practice, use Cohen's Kappa or Krippendorff's Alpha)
        
        return {"mean_agreement": np.mean(agreements) if agreements else None}
```

## Evaluation Pipeline

```mermaid
flowchart TD
    subgraph Input["Input"]
        Dataset["Evaluation Dataset"]
        System["System Under Test"]
    end
    
    subgraph Generate["Generate Responses"]
        Loop["For each test case"]
        Gen["Generate response"]
        Store["Store output"]
    end
    
    subgraph Evaluate["Evaluate"]
        Auto["Automated Metrics"]
        Judge["LLM-as-Judge"]
        Human["Human Review (sample)"]
    end
    
    subgraph Aggregate["Aggregate Results"]
        Scores["Compute mean scores"]
        Breakdown["Category breakdown"]
        Failures["Identify failures"]
    end
    
    subgraph Report["Report"]
        Summary["Summary statistics"]
        Trends["Trend analysis"]
        Recommendations["Recommendations"]
    end
    
    Input --> Generate --> Evaluate --> Aggregate --> Report
    
    style Dataset fill:#e3f2fd
    style System fill:#e3f2fd
    style Report fill:#c8e6c9
```

### End-to-End Evaluation

```python
class EvaluationPipeline:
    def __init__(self, system, eval_dataset, metrics):
        self.system = system
        self.dataset = eval_dataset
        self.metrics = metrics
    
    def run_evaluation(self) -> dict:
        """Run full evaluation pipeline."""
        results = []
        
        for case in self.dataset.test_cases:
            # Generate response
            response = self.system.generate(case["input"])
            
            # Compute metrics
            case_results = {
                "case_id": case["id"],
                "input": case["input"],
                "response": response,
                "metrics": {}
            }
            
            for metric_name, metric_fn in self.metrics.items():
                if case.get("expected"):
                    score = metric_fn(response, case["expected"])
                else:
                    score = metric_fn(response)
                case_results["metrics"][metric_name] = score
            
            results.append(case_results)
        
        # Aggregate results
        return self._aggregate_results(results)
    
    def _aggregate_results(self, results: list) -> dict:
        """Aggregate individual results into summary."""
        summary = {
            "total_cases": len(results),
            "metrics": {}
        }
        
        # Compute mean for each metric
        metric_names = results[0]["metrics"].keys() if results else []
        for metric in metric_names:
            scores = [r["metrics"][metric] for r in results]
            summary["metrics"][metric] = {
                "mean": np.mean(scores),
                "std": np.std(scores),
                "min": np.min(scores),
                "max": np.max(scores)
            }
        
        return summary
    
    def generate_report(self, results: dict) -> str:
        """Generate evaluation report."""
        report = f"""# Evaluation Report

Generated: {datetime.utcnow().isoformat()}

## Summary

Total test cases: {results['total_cases']}

## Metrics

"""
        for metric, stats in results["metrics"].items():
            report += f"### {metric}\n"
            report += f"- Mean: {stats['mean']:.3f}\n"
            report += f"- Std: {stats['std']:.3f}\n"
            report += f"- Range: [{stats['min']:.3f}, {stats['max']:.3f}]\n\n"
        
        return report
```

## Evaluation Best Practices

### Do's

- **Diverse test cases**: Cover different types, difficulties, edge cases
- **Multiple metrics**: No single metric captures everything
- **Regular evaluation**: Evaluate on every change
- **Track over time**: Monitor for regression
- **Include failures**: Learn from what doesn't work

### Don'ts

- **Don't over-optimize for metrics**: Goodhart's Law applies
- **Don't ignore edge cases**: They matter in production
- **Don't skip human evaluation**: Automated metrics have limits
- **Don't evaluate once**: Continuous evaluation is essential

## Try This

1. **Build an eval dataset**: Create 50+ test cases for your application
2. **Implement LLM-as-judge**: Set up automated quality evaluation
3. **Run A/B evaluation**: Compare two versions of your system
4. **Track metrics over time**: Set up evaluation dashboards
