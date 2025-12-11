# Evaluation and Testing for AI Systems

Testing AI systems requires different approaches than traditional software. This guide covers strategies for evaluating and testing LLM-based applications.

## Why AI Testing is Different

Traditional tests check: "Does output equal expected?"
AI tests check: "Is output good enough?"

Challenges:
- **Non-deterministic**: Same input can produce different outputs
- **Subjective quality**: "Good" is hard to define
- **No ground truth**: Often no single correct answer
- **Emergent behavior**: Unexpected outputs from prompt interactions

## Testing Pyramid for AI

```
                    /\
                   /  \
                  / E2E \        End-to-end user flows
                 /──────\
                /        \
               / Integration\    RAG, tools, pipelines
              /──────────────\
             /                \
            /    Component     \  Individual prompts, parsers
           /────────────────────\
          /                      \
         /        Unit            \  Utilities, preprocessing
        /──────────────────────────\
```

## Unit Testing

### Testing Utilities

```python
import pytest

class TestPreprocessing:
    def test_clean_text_removes_extra_whitespace(self):
        result = clean_text("hello   world")
        assert result == "hello world"
    
    def test_truncate_respects_limit(self):
        text = "a" * 1000
        result = truncate(text, max_length=100)
        assert len(result) <= 100
    
    def test_extract_json_from_markdown(self):
        text = "Here's the data:\n```json\n{\"key\": \"value\"}\n```"
        result = extract_json(text)
        assert result == {"key": "value"}
```

### Testing Prompt Templates

```python
class TestPromptTemplates:
    def test_template_includes_all_variables(self):
        template = load_template("summarize")
        result = template.format(
            content="test content",
            length="short",
            audience="general"
        )
        
        assert "test content" in result
        assert "short" in result
        assert "general" in result
    
    def test_template_handles_special_characters(self):
        template = load_template("summarize")
        result = template.format(
            content="Content with {braces} and $dollars",
            length="short",
            audience="general"
        )
        
        assert "{braces}" in result
        assert "$dollars" in result
```

## Component Testing

### Testing Individual Prompts

```python
class TestClassificationPrompt:
    @pytest.fixture
    def classifier(self):
        return SentimentClassifier()
    
    def test_classifies_positive_sentiment(self, classifier):
        result = classifier.classify("I love this product!")
        assert result in ["positive", "very_positive"]
    
    def test_classifies_negative_sentiment(self, classifier):
        result = classifier.classify("This is terrible, waste of money")
        assert result in ["negative", "very_negative"]
    
    def test_handles_neutral_sentiment(self, classifier):
        result = classifier.classify("The product arrived on time")
        assert result == "neutral"
    
    def test_handles_empty_input(self, classifier):
        result = classifier.classify("")
        assert result is not None  # Should not crash
    
    def test_handles_long_input(self, classifier):
        long_text = "Great product! " * 1000
        result = classifier.classify(long_text)
        assert result in ["positive", "very_positive"]
```

### Testing Output Parsing

```python
class TestOutputParsing:
    def test_parses_valid_json(self):
        response = '{"name": "John", "age": 30}'
        result = parse_user_info(response)
        assert result.name == "John"
        assert result.age == 30
    
    def test_handles_json_in_markdown(self):
        response = 'Here is the info:\n```json\n{"name": "John"}\n```'
        result = parse_user_info(response)
        assert result.name == "John"
    
    def test_handles_malformed_json(self):
        response = '{"name": "John", age: 30}'  # Missing quotes
        with pytest.raises(ParseError):
            parse_user_info(response)
    
    def test_handles_missing_fields(self):
        response = '{"name": "John"}'  # Missing age
        result = parse_user_info(response)
        assert result.name == "John"
        assert result.age is None
```

## Integration Testing

### Testing RAG Systems

```python
@pytest.mark.integration
class TestRAGSystem:
    @pytest.fixture
    def rag(self):
        # Use test vector store with known documents
        return RAGSystem(vector_store=TestVectorStore())
    
    def test_retrieves_relevant_documents(self, rag):
        # Add known document
        rag.add_document({
            "content": "The company was founded in 2020 by Jane Smith.",
            "metadata": {"source": "about.md"}
        })
        
        # Query
        result = rag.query("When was the company founded?")
        
        # Check retrieval
        assert any("2020" in doc.content for doc in result.retrieved_docs)
    
    def test_generates_grounded_answer(self, rag):
        rag.add_document({
            "content": "Our return policy allows returns within 30 days.",
            "metadata": {"source": "policy.md"}
        })
        
        result = rag.query("What is the return policy?")
        
        assert "30 days" in result.answer
    
    def test_admits_ignorance_when_no_relevant_docs(self, rag):
        result = rag.query("What is the meaning of life?")
        
        assert any(phrase in result.answer.lower() for phrase in [
            "don't have information",
            "not sure",
            "cannot find"
        ])
```

### Testing Tool Use

```python
@pytest.mark.integration
class TestToolUse:
    @pytest.fixture
    def agent(self):
        return Agent(tools=[
            MockWeatherTool(),
            MockCalculatorTool()
        ])
    
    def test_selects_correct_tool(self, agent):
        result = agent.run("What's the weather in Tokyo?")
        
        assert agent.last_tool_used == "get_weather"
        assert "Tokyo" in str(agent.last_tool_args)
    
    def test_uses_tool_result_in_response(self, agent):
        # Mock returns specific weather
        agent.tools[0].mock_return = {"temp": 25, "condition": "sunny"}
        
        result = agent.run("What's the weather in Tokyo?")
        
        assert "25" in result or "sunny" in result.lower()
    
    def test_handles_tool_failure(self, agent):
        agent.tools[0].should_fail = True
        
        result = agent.run("What's the weather in Tokyo?")
        
        # Should handle gracefully
        assert "error" in result.lower() or "unable" in result.lower()
```

## Evaluation Strategies

### Automated Metrics

```python
class Evaluator:
    def evaluate_batch(self, test_cases: list) -> dict:
        results = []
        
        for case in test_cases:
            output = self.system.run(case["input"])
            
            scores = {
                "exact_match": output == case.get("expected"),
                "contains_answer": case.get("answer") in output if case.get("answer") else None,
                "format_valid": self.check_format(output, case.get("format")),
                "length_ok": self.check_length(output, case.get("max_length")),
            }
            
            results.append(scores)
        
        return self.aggregate(results)
    
    def check_format(self, output, expected_format):
        if expected_format == "json":
            try:
                json.loads(output)
                return True
            except:
                return False
        return True
    
    def check_length(self, output, max_length):
        if max_length is None:
            return True
        return len(output) <= max_length
    
    def aggregate(self, results):
        metrics = {}
        for key in results[0].keys():
            values = [r[key] for r in results if r[key] is not None]
            if values:
                metrics[key] = sum(values) / len(values)
        return metrics
```

### LLM-as-Judge

```python
class LLMJudge:
    def __init__(self, judge_model="gpt-4o"):
        self.model = judge_model
        self.client = OpenAI()
    
    def evaluate(self, question, response, criteria) -> dict:
        prompt = f"""Evaluate this response on a scale of 1-5 for each criterion.

Question: {question}
Response: {response}

Criteria:
{self._format_criteria(criteria)}

For each criterion, provide:
- Score (1-5)
- Brief justification

Return as JSON: {{"criterion_name": {{"score": N, "reason": "..."}}}}"""
        
        result = self.client.chat.completions.create(
            model=self.model,
            messages=[{"role": "user", "content": prompt}],
            response_format={"type": "json_object"}
        )
        
        return json.loads(result.choices[0].message.content)
    
    def _format_criteria(self, criteria):
        return "\n".join([
            f"- {name}: {description}"
            for name, description in criteria.items()
        ])

# Usage
judge = LLMJudge()
scores = judge.evaluate(
    question="Explain machine learning",
    response=model_response,
    criteria={
        "accuracy": "Is the information factually correct?",
        "completeness": "Does it cover the key concepts?",
        "clarity": "Is it easy to understand?",
        "relevance": "Does it answer the question asked?"
    }
)
```

### Human Evaluation

```python
class HumanEvaluation:
    def __init__(self, output_file="eval_results.jsonl"):
        self.output_file = output_file
    
    def create_eval_task(self, test_cases, system):
        """Generate evaluation tasks for human reviewers."""
        tasks = []
        
        for case in test_cases:
            output = system.run(case["input"])
            
            task = {
                "id": str(uuid.uuid4()),
                "input": case["input"],
                "output": output,
                "reference": case.get("reference"),
                "criteria": case.get("criteria", ["quality", "accuracy", "helpfulness"]),
                "scores": {}  # To be filled by human
            }
            tasks.append(task)
        
        return tasks
    
    def export_for_review(self, tasks, format="csv"):
        """Export tasks for human review."""
        if format == "csv":
            df = pd.DataFrame(tasks)
            df.to_csv("eval_tasks.csv", index=False)
        elif format == "json":
            with open("eval_tasks.json", "w") as f:
                json.dump(tasks, f, indent=2)
    
    def import_results(self, results_file):
        """Import human evaluation results."""
        with open(results_file) as f:
            return json.load(f)
    
    def compute_agreement(self, results):
        """Compute inter-annotator agreement."""
        # Cohen's Kappa or similar
        pass
```

## Test Data Management

### Creating Test Datasets

```python
class TestDataset:
    def __init__(self, name: str):
        self.name = name
        self.cases = []
    
    def add_case(self, input: str, expected: str = None, 
                 metadata: dict = None, tags: list = None):
        self.cases.append({
            "id": str(uuid.uuid4()),
            "input": input,
            "expected": expected,
            "metadata": metadata or {},
            "tags": tags or []
        })
    
    def filter_by_tag(self, tag: str):
        return [c for c in self.cases if tag in c["tags"]]
    
    def save(self, path: str):
        with open(path, "w") as f:
            json.dump({"name": self.name, "cases": self.cases}, f, indent=2)
    
    @classmethod
    def load(cls, path: str):
        with open(path) as f:
            data = json.load(f)
        dataset = cls(data["name"])
        dataset.cases = data["cases"]
        return dataset

# Create test dataset
dataset = TestDataset("sentiment_classification")

dataset.add_case(
    input="I love this product!",
    expected="positive",
    tags=["simple", "positive"]
)

dataset.add_case(
    input="The product is okay, nothing special",
    expected="neutral",
    tags=["simple", "neutral"]
)

dataset.add_case(
    input="Worst purchase ever. Complete waste of money. Never buying again.",
    expected="negative",
    tags=["complex", "negative", "multiple_sentences"]
)

dataset.save("test_data/sentiment.json")
```

### Regression Testing

```python
class RegressionTester:
    def __init__(self, baseline_file: str):
        self.baseline = self.load_baseline(baseline_file)
    
    def load_baseline(self, path):
        with open(path) as f:
            return json.load(f)
    
    def run_regression(self, system) -> dict:
        results = {
            "passed": [],
            "failed": [],
            "improved": [],
            "degraded": []
        }
        
        for case in self.baseline["cases"]:
            new_output = system.run(case["input"])
            old_output = case["baseline_output"]
            
            # Compare outputs
            comparison = self.compare(new_output, old_output, case)
            
            if comparison == "same":
                results["passed"].append(case["id"])
            elif comparison == "improved":
                results["improved"].append(case["id"])
            elif comparison == "degraded":
                results["degraded"].append(case["id"])
            else:
                results["failed"].append(case["id"])
        
        return results
    
    def compare(self, new, old, case):
        # Implement comparison logic
        # Could use exact match, semantic similarity, or LLM judge
        pass
    
    def update_baseline(self, system, output_file: str):
        """Update baseline with current system outputs."""
        for case in self.baseline["cases"]:
            case["baseline_output"] = system.run(case["input"])
        
        with open(output_file, "w") as f:
            json.dump(self.baseline, f, indent=2)
```

## Continuous Evaluation

### Monitoring in Production

```python
class ProductionEvaluator:
    def __init__(self, sample_rate: float = 0.01):
        self.sample_rate = sample_rate
        self.judge = LLMJudge()
    
    def should_evaluate(self) -> bool:
        return random.random() < self.sample_rate
    
    def evaluate_request(self, request, response):
        if not self.should_evaluate():
            return
        
        scores = self.judge.evaluate(
            question=request,
            response=response,
            criteria={
                "relevance": "Does the response address the request?",
                "quality": "Is the response high quality?"
            }
        )
        
        self.log_scores(request, response, scores)
        self.check_alerts(scores)
    
    def log_scores(self, request, response, scores):
        # Log to monitoring system
        pass
    
    def check_alerts(self, scores):
        # Alert if quality drops
        avg_score = sum(s["score"] for s in scores.values()) / len(scores)
        if avg_score < 3:
            self.send_alert(f"Low quality score: {avg_score}")
```

## Try This

1. **Build a test suite**: Create comprehensive tests for a prompt
2. **Implement LLM-as-judge**: Set up automated quality evaluation
3. **Create a regression test**: Build baseline comparisons for your system
4. **Set up monitoring**: Implement production quality tracking
