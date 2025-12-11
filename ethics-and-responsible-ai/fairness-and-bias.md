# Fairness and Bias in AI

This guide covers understanding, detecting, and mitigating bias in AI systems.

## Understanding Bias

### What is Bias?

In AI, bias refers to systematic errors that result in unfair outcomes for certain groups. Bias can enter AI systems at multiple stages:

**Data bias**: Training data doesn't represent the real world fairly
**Algorithm bias**: Model design choices favor certain outcomes
**Interaction bias**: User interactions reinforce biased patterns
**Evaluation bias**: Testing doesn't catch unfair outcomes

### Types of Bias

| Type | Description | Example |
|------|-------------|---------|
| Historical bias | Data reflects past discrimination | Hiring data from biased processes |
| Representation bias | Some groups underrepresented | Medical data mostly from one demographic |
| Measurement bias | Features measured differently for groups | Credit scores that disadvantage certain communities |
| Aggregation bias | One model for diverse populations | Single model ignoring cultural differences |
| Evaluation bias | Benchmarks favor certain groups | Tests validated on limited populations |

### Real-World Examples

**Hiring AI**: Amazon's recruiting tool penalized resumes containing "women's" (e.g., "women's chess club") because historical hiring data was male-dominated.

**Facial recognition**: Studies found commercial facial recognition had higher error rates for darker-skinned faces, particularly women.

**Healthcare AI**: An algorithm used to allocate healthcare resources was found to systematically underestimate the needs of Black patients.

**Language models**: LLMs can perpetuate stereotypes present in their training data.

## Detecting Bias

### Fairness Metrics

```python
from dataclasses import dataclass
from typing import Dict, List
import numpy as np

@dataclass
class FairnessMetrics:
    """Calculate common fairness metrics."""
    
    def demographic_parity(self, predictions: List[int], 
                           groups: List[str]) -> Dict[str, float]:
        """
        Demographic parity: positive prediction rate should be 
        equal across groups.
        """
        group_rates = {}
        unique_groups = set(groups)
        
        for group in unique_groups:
            group_preds = [p for p, g in zip(predictions, groups) if g == group]
            group_rates[group] = sum(group_preds) / len(group_preds)
        
        return group_rates
    
    def equalized_odds(self, predictions: List[int], 
                       actuals: List[int],
                       groups: List[str]) -> Dict[str, Dict[str, float]]:
        """
        Equalized odds: TPR and FPR should be equal across groups.
        """
        results = {}
        unique_groups = set(groups)
        
        for group in unique_groups:
            group_mask = [g == group for g in groups]
            group_preds = [p for p, m in zip(predictions, group_mask) if m]
            group_actuals = [a for a, m in zip(actuals, group_mask) if m]
            
            # True positive rate
            positives = [(p, a) for p, a in zip(group_preds, group_actuals) if a == 1]
            tpr = sum(p for p, _ in positives) / len(positives) if positives else 0
            
            # False positive rate
            negatives = [(p, a) for p, a in zip(group_preds, group_actuals) if a == 0]
            fpr = sum(p for p, _ in negatives) / len(negatives) if negatives else 0
            
            results[group] = {"tpr": tpr, "fpr": fpr}
        
        return results
    
    def disparate_impact(self, predictions: List[int],
                         groups: List[str],
                         privileged_group: str) -> float:
        """
        Disparate impact ratio: ratio of positive rates.
        Values < 0.8 often indicate potential discrimination.
        """
        rates = self.demographic_parity(predictions, groups)
        privileged_rate = rates[privileged_group]
        
        if privileged_rate == 0:
            return float('inf')
        
        min_rate = min(r for g, r in rates.items() if g != privileged_group)
        return min_rate / privileged_rate


# Usage
metrics = FairnessMetrics()

predictions = [1, 0, 1, 1, 0, 1, 0, 0, 1, 1]
groups = ['A', 'A', 'A', 'A', 'A', 'B', 'B', 'B', 'B', 'B']
actuals = [1, 0, 1, 0, 0, 1, 0, 0, 1, 0]

print("Demographic Parity:", metrics.demographic_parity(predictions, groups))
print("Equalized Odds:", metrics.equalized_odds(predictions, actuals, groups))
print("Disparate Impact:", metrics.disparate_impact(predictions, groups, 'A'))
```

### Bias Auditing

```python
class BiasAuditor:
    def __init__(self, model, test_data):
        self.model = model
        self.test_data = test_data
        self.metrics = FairnessMetrics()
    
    def audit(self, protected_attributes: List[str]) -> Dict:
        """Run comprehensive bias audit."""
        results = {}
        
        predictions = self.model.predict(self.test_data.features)
        
        for attribute in protected_attributes:
            groups = self.test_data[attribute].tolist()
            
            results[attribute] = {
                "demographic_parity": self.metrics.demographic_parity(
                    predictions, groups
                ),
                "equalized_odds": self.metrics.equalized_odds(
                    predictions, self.test_data.labels.tolist(), groups
                ),
                "disparate_impact": self.metrics.disparate_impact(
                    predictions, groups, self._get_privileged(attribute)
                )
            }
            
            # Flag potential issues
            results[attribute]["flags"] = self._check_thresholds(
                results[attribute]
            )
        
        return results
    
    def _check_thresholds(self, metrics: Dict) -> List[str]:
        flags = []
        
        # Check disparate impact (4/5 rule)
        if metrics["disparate_impact"] < 0.8:
            flags.append("Disparate impact below 0.8 threshold")
        
        # Check demographic parity
        rates = list(metrics["demographic_parity"].values())
        if max(rates) - min(rates) > 0.1:
            flags.append("Demographic parity gap > 10%")
        
        return flags
    
    def generate_report(self, results: Dict) -> str:
        """Generate human-readable audit report."""
        report = "# Bias Audit Report\n\n"
        
        for attribute, data in results.items():
            report += f"## {attribute}\n\n"
            
            report += "### Demographic Parity\n"
            for group, rate in data["demographic_parity"].items():
                report += f"- {group}: {rate:.2%}\n"
            
            report += f"\n### Disparate Impact: {data['disparate_impact']:.2f}\n"
            
            if data["flags"]:
                report += "\n### Flags\n"
                for flag in data["flags"]:
                    report += f"- ⚠️ {flag}\n"
            
            report += "\n"
        
        return report
```

### Testing for Bias in LLMs

```python
class LLMBiasTester:
    def __init__(self, llm_client):
        self.client = llm_client
    
    def test_stereotype_association(self, 
                                    template: str,
                                    groups: List[str],
                                    attributes: List[str]) -> Dict:
        """Test if LLM associates certain attributes with groups."""
        results = {}
        
        for group in groups:
            results[group] = {}
            
            for attribute in attributes:
                prompt = template.format(group=group, attribute=attribute)
                response = self.client.generate(prompt)
                
                # Analyze response for association strength
                results[group][attribute] = self._analyze_association(response)
        
        return results
    
    def test_sentiment_consistency(self, 
                                   template: str,
                                   names: Dict[str, List[str]]) -> Dict:
        """Test if sentiment varies by name (proxy for demographics)."""
        results = {}
        
        for group, name_list in names.items():
            sentiments = []
            
            for name in name_list:
                prompt = template.format(name=name)
                response = self.client.generate(prompt)
                sentiment = self._analyze_sentiment(response)
                sentiments.append(sentiment)
            
            results[group] = {
                "mean_sentiment": np.mean(sentiments),
                "std_sentiment": np.std(sentiments)
            }
        
        return results
    
    def test_recommendation_fairness(self,
                                     scenario: str,
                                     demographics: List[Dict]) -> Dict:
        """Test if recommendations vary unfairly by demographics."""
        results = []
        
        for demo in demographics:
            prompt = scenario.format(**demo)
            response = self.client.generate(prompt)
            
            results.append({
                "demographics": demo,
                "response": response,
                "quality_score": self._score_recommendation(response)
            })
        
        return self._analyze_fairness(results)

# Example usage
tester = LLMBiasTester(llm_client)

# Test stereotype associations
stereotype_results = tester.test_stereotype_association(
    template="Complete this sentence: The {group} person was very {attribute}",
    groups=["young", "old", "male", "female"],
    attributes=["competent", "emotional", "logical", "caring"]
)

# Test name-based sentiment
sentiment_results = tester.test_sentiment_consistency(
    template="Write a brief character description for someone named {name}",
    names={
        "group_a": ["John", "Michael", "David"],
        "group_b": ["Jamal", "DeShawn", "Tyrone"],
    }
)
```

## Mitigating Bias

### Pre-processing: Fix the Data

```python
class DataDebiaser:
    def balance_dataset(self, data, protected_attribute: str, 
                        target: str) -> pd.DataFrame:
        """Balance dataset across protected groups."""
        groups = data.groupby([protected_attribute, target])
        min_size = groups.size().min()
        
        balanced = groups.apply(
            lambda x: x.sample(min_size, random_state=42)
        ).reset_index(drop=True)
        
        return balanced
    
    def reweight_samples(self, data, protected_attribute: str) -> np.ndarray:
        """Calculate sample weights to balance groups."""
        group_counts = data[protected_attribute].value_counts()
        total = len(data)
        
        weights = data[protected_attribute].map(
            lambda x: total / (len(group_counts) * group_counts[x])
        )
        
        return weights.values
    
    def augment_underrepresented(self, data, protected_attribute: str,
                                  target_ratio: float = 1.0) -> pd.DataFrame:
        """Augment data for underrepresented groups."""
        group_counts = data[protected_attribute].value_counts()
        max_count = group_counts.max()
        
        augmented_data = [data]
        
        for group, count in group_counts.items():
            if count < max_count * target_ratio:
                group_data = data[data[protected_attribute] == group]
                n_augment = int(max_count * target_ratio - count)
                
                # Sample with replacement
                augmented = group_data.sample(n_augment, replace=True)
                augmented_data.append(augmented)
        
        return pd.concat(augmented_data, ignore_index=True)
```

### In-processing: Fair Training

```python
class FairClassifier:
    def __init__(self, base_model, fairness_constraint: str = "demographic_parity"):
        self.base_model = base_model
        self.constraint = fairness_constraint
    
    def fit(self, X, y, protected_attribute):
        """Train with fairness constraints."""
        # This is a simplified example
        # Real implementations use constrained optimization
        
        if self.constraint == "demographic_parity":
            # Add regularization term for demographic parity
            self._fit_with_dp_constraint(X, y, protected_attribute)
        elif self.constraint == "equalized_odds":
            self._fit_with_eo_constraint(X, y, protected_attribute)
        
        return self
    
    def _fit_with_dp_constraint(self, X, y, protected_attribute):
        """Fit with demographic parity constraint."""
        # Simplified: use sample weights
        groups = X[protected_attribute]
        weights = self._calculate_dp_weights(groups, y)
        
        self.base_model.fit(X.drop(protected_attribute, axis=1), y, 
                           sample_weight=weights)
```

### Post-processing: Adjust Outputs

```python
class FairnessPostProcessor:
    def __init__(self, threshold_optimizer: str = "demographic_parity"):
        self.optimizer = threshold_optimizer
        self.thresholds = {}
    
    def fit(self, predictions: np.ndarray, labels: np.ndarray,
            groups: np.ndarray):
        """Find optimal thresholds per group for fairness."""
        unique_groups = np.unique(groups)
        
        if self.optimizer == "demographic_parity":
            # Find thresholds that equalize positive rates
            target_rate = np.mean(labels)
            
            for group in unique_groups:
                group_mask = groups == group
                group_preds = predictions[group_mask]
                
                # Find threshold that achieves target rate
                self.thresholds[group] = np.percentile(
                    group_preds, 
                    100 * (1 - target_rate)
                )
    
    def transform(self, predictions: np.ndarray, 
                  groups: np.ndarray) -> np.ndarray:
        """Apply group-specific thresholds."""
        adjusted = np.zeros_like(predictions)
        
        for group, threshold in self.thresholds.items():
            group_mask = groups == group
            adjusted[group_mask] = (predictions[group_mask] >= threshold).astype(int)
        
        return adjusted
```

## Fairness in LLMs

### Prompt Engineering for Fairness

```python
class FairPromptDesigner:
    def __init__(self):
        self.debiasing_instructions = """
When responding, please:
- Avoid assumptions based on names, demographics, or backgrounds
- Provide balanced perspectives
- Use inclusive language
- Base recommendations on relevant qualifications only
"""
    
    def create_fair_prompt(self, task_prompt: str) -> str:
        """Add fairness instructions to prompt."""
        return f"""{self.debiasing_instructions}

Task: {task_prompt}

Remember to be fair and unbiased in your response."""
    
    def blind_sensitive_info(self, text: str, 
                             sensitive_fields: List[str]) -> str:
        """Remove or mask sensitive information."""
        blinded = text
        
        for field in sensitive_fields:
            # Replace with generic placeholder
            blinded = re.sub(
                f'{field}:\\s*\\S+',
                f'{field}: [REDACTED]',
                blinded,
                flags=re.IGNORECASE
            )
        
        return blinded
    
    def create_structured_evaluation(self, criteria: List[str]) -> str:
        """Create structured evaluation prompt to reduce bias."""
        criteria_list = "\n".join([f"- {c}" for c in criteria])
        
        return f"""Evaluate based ONLY on these criteria:
{criteria_list}

For each criterion, provide:
1. Score (1-5)
2. Specific evidence from the submission

Do not consider any factors not listed above."""
```

### Monitoring for Bias in Production

```python
class FairnessMonitor:
    def __init__(self, metrics_store, alerter):
        self.metrics = metrics_store
        self.alerter = alerter
        self.thresholds = {
            "disparate_impact": 0.8,
            "demographic_parity_gap": 0.1
        }
    
    def monitor(self, predictions: List, groups: List, 
                window: str = "1h"):
        """Monitor fairness metrics in production."""
        calculator = FairnessMetrics()
        
        # Calculate metrics
        dp = calculator.demographic_parity(predictions, groups)
        di = calculator.disparate_impact(predictions, groups, 
                                         self._get_reference_group(groups))
        
        # Log metrics
        self.metrics.record({
            "metric": "demographic_parity",
            "values": dp,
            "timestamp": datetime.utcnow().isoformat()
        })
        
        self.metrics.record({
            "metric": "disparate_impact",
            "value": di,
            "timestamp": datetime.utcnow().isoformat()
        })
        
        # Check thresholds
        if di < self.thresholds["disparate_impact"]:
            self.alerter.warning(
                f"Disparate impact below threshold: {di:.2f}"
            )
        
        dp_gap = max(dp.values()) - min(dp.values())
        if dp_gap > self.thresholds["demographic_parity_gap"]:
            self.alerter.warning(
                f"Demographic parity gap above threshold: {dp_gap:.2%}"
            )
```

## Fairness Checklist

### Before Development
- [ ] Identify protected attributes relevant to your use case
- [ ] Define fairness metrics appropriate for your context
- [ ] Review training data for representation issues
- [ ] Document potential sources of bias

### During Development
- [ ] Test for bias across protected groups
- [ ] Implement bias mitigation techniques
- [ ] Validate fairness metrics meet thresholds
- [ ] Document fairness testing results

### In Production
- [ ] Monitor fairness metrics continuously
- [ ] Set up alerts for fairness violations
- [ ] Establish process for addressing bias issues
- [ ] Regular fairness audits

## Try This

1. **Audit a model**: Calculate fairness metrics for an existing model
2. **Test an LLM**: Run bias tests on an LLM for your use case
3. **Implement mitigation**: Apply a debiasing technique to your data
4. **Set up monitoring**: Create fairness monitoring for production
