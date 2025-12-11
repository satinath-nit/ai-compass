# Transparency and Explainability in AI

This guide covers making AI systems understandable and their decisions explainable.

## Why Transparency Matters

Transparency in AI enables:
- **Trust**: Users can understand and trust AI decisions
- **Accountability**: Clear responsibility for AI outcomes
- **Debugging**: Easier to find and fix problems
- **Compliance**: Meeting regulatory requirements
- **Fairness**: Detecting and addressing bias

## Levels of Transparency

### System Transparency

Users should know:
- When they're interacting with AI
- What data is being collected
- How their data is used
- What decisions AI is making

```python
class TransparencyNotice:
    def __init__(self):
        self.notices = {}
    
    def create_notice(self, system_id: str, details: dict) -> dict:
        """Create transparency notice for an AI system."""
        notice = {
            "system_id": system_id,
            "system_name": details["name"],
            "description": details["description"],
            "ai_involvement": details["ai_involvement"],
            "data_used": details["data_used"],
            "decision_types": details["decision_types"],
            "human_oversight": details["human_oversight"],
            "contact": details["contact"],
            "last_updated": datetime.utcnow().isoformat()
        }
        
        self.notices[system_id] = notice
        return notice
    
    def get_user_facing_notice(self, system_id: str) -> str:
        """Generate user-facing transparency notice."""
        notice = self.notices.get(system_id)
        if not notice:
            return "No transparency information available."
        
        return f"""
## AI System Notice

**System**: {notice['system_name']}

**How AI is Used**: {notice['ai_involvement']}

**Data We Use**: {', '.join(notice['data_used'])}

**Decisions Made**: {', '.join(notice['decision_types'])}

**Human Oversight**: {notice['human_oversight']}

**Questions?** Contact: {notice['contact']}

Last updated: {notice['last_updated']}
"""
```

### Model Transparency

Document model characteristics:
- Architecture and capabilities
- Training data and process
- Known limitations
- Performance metrics

```python
class ModelDocumentation:
    def create_model_card(self, model_info: dict) -> dict:
        """Create comprehensive model documentation."""
        return {
            "model_details": {
                "name": model_info["name"],
                "version": model_info["version"],
                "type": model_info["type"],
                "architecture": model_info.get("architecture"),
                "parameters": model_info.get("parameters"),
                "training_date": model_info.get("training_date"),
            },
            "intended_use": {
                "primary_uses": model_info.get("primary_uses", []),
                "out_of_scope": model_info.get("out_of_scope", []),
                "users": model_info.get("intended_users", []),
            },
            "training": {
                "data_sources": model_info.get("data_sources", []),
                "data_size": model_info.get("data_size"),
                "preprocessing": model_info.get("preprocessing"),
                "training_procedure": model_info.get("training_procedure"),
            },
            "evaluation": {
                "metrics": model_info.get("metrics", {}),
                "datasets": model_info.get("eval_datasets", []),
                "results": model_info.get("eval_results", {}),
            },
            "limitations": {
                "known_limitations": model_info.get("limitations", []),
                "failure_modes": model_info.get("failure_modes", []),
                "biases": model_info.get("known_biases", []),
            },
            "ethical_considerations": {
                "risks": model_info.get("risks", []),
                "mitigations": model_info.get("mitigations", []),
            }
        }
```

### Decision Transparency

Explain individual decisions:
- What factors influenced the decision
- How confident the system is
- What alternatives were considered

## Explainability Techniques

### Feature Importance

```python
import numpy as np
from typing import List, Dict

class FeatureExplainer:
    def __init__(self, model):
        self.model = model
    
    def permutation_importance(self, X, y, n_repeats: int = 10) -> Dict:
        """Calculate feature importance via permutation."""
        baseline_score = self.model.score(X, y)
        importances = {}
        
        for feature in X.columns:
            scores = []
            
            for _ in range(n_repeats):
                X_permuted = X.copy()
                X_permuted[feature] = np.random.permutation(X_permuted[feature])
                score = self.model.score(X_permuted, y)
                scores.append(baseline_score - score)
            
            importances[feature] = {
                "mean": np.mean(scores),
                "std": np.std(scores)
            }
        
        # Sort by importance
        sorted_features = sorted(
            importances.items(), 
            key=lambda x: x[1]["mean"], 
            reverse=True
        )
        
        return dict(sorted_features)
    
    def explain_prediction(self, instance: dict) -> dict:
        """Explain a single prediction."""
        # Get prediction
        prediction = self.model.predict([instance])[0]
        probability = self.model.predict_proba([instance])[0]
        
        # Get feature contributions (simplified SHAP-like)
        contributions = self._calculate_contributions(instance)
        
        return {
            "prediction": prediction,
            "confidence": float(max(probability)),
            "feature_contributions": contributions,
            "top_factors": self._get_top_factors(contributions, n=5)
        }
    
    def _calculate_contributions(self, instance: dict) -> dict:
        """Calculate feature contributions to prediction."""
        # Simplified: compare to baseline prediction
        baseline = self.model.predict_proba([self._get_baseline()])[0]
        actual = self.model.predict_proba([instance])[0]
        
        contributions = {}
        for feature, value in instance.items():
            # Measure impact of this feature
            modified = instance.copy()
            modified[feature] = self._get_baseline_value(feature)
            modified_pred = self.model.predict_proba([modified])[0]
            
            contributions[feature] = {
                "value": value,
                "contribution": float(actual[1] - modified_pred[1])
            }
        
        return contributions
    
    def _get_top_factors(self, contributions: dict, n: int) -> list:
        """Get top contributing factors."""
        sorted_contrib = sorted(
            contributions.items(),
            key=lambda x: abs(x[1]["contribution"]),
            reverse=True
        )
        
        return [
            {
                "feature": feature,
                "value": data["value"],
                "impact": "positive" if data["contribution"] > 0 else "negative",
                "magnitude": abs(data["contribution"])
            }
            for feature, data in sorted_contrib[:n]
        ]
```

### LIME-style Explanations

```python
class LocalExplainer:
    def __init__(self, model, feature_names: list):
        self.model = model
        self.feature_names = feature_names
    
    def explain_instance(self, instance: np.ndarray, 
                         num_samples: int = 1000) -> dict:
        """Generate local explanation using perturbation."""
        # Generate perturbed samples around the instance
        perturbations = self._generate_perturbations(instance, num_samples)
        
        # Get predictions for perturbations
        predictions = self.model.predict_proba(perturbations)[:, 1]
        
        # Calculate distances (weights)
        distances = self._calculate_distances(instance, perturbations)
        weights = self._distance_to_weight(distances)
        
        # Fit interpretable model locally
        local_model = self._fit_local_model(perturbations, predictions, weights)
        
        # Extract explanation
        explanation = {
            "instance": dict(zip(self.feature_names, instance)),
            "prediction": float(self.model.predict_proba([instance])[0, 1]),
            "local_weights": dict(zip(self.feature_names, local_model.coef_)),
            "intercept": float(local_model.intercept_),
            "local_prediction": float(local_model.predict([instance])[0])
        }
        
        return explanation
    
    def _generate_perturbations(self, instance: np.ndarray, 
                                 num_samples: int) -> np.ndarray:
        """Generate perturbed samples around instance."""
        perturbations = np.random.normal(
            loc=instance, 
            scale=0.1 * np.abs(instance) + 0.01,
            size=(num_samples, len(instance))
        )
        return perturbations
    
    def _calculate_distances(self, instance: np.ndarray,
                              perturbations: np.ndarray) -> np.ndarray:
        """Calculate distances from instance to perturbations."""
        return np.sqrt(np.sum((perturbations - instance) ** 2, axis=1))
    
    def _distance_to_weight(self, distances: np.ndarray) -> np.ndarray:
        """Convert distances to weights using kernel."""
        kernel_width = 0.75 * np.sqrt(len(self.feature_names))
        return np.exp(-(distances ** 2) / (kernel_width ** 2))
    
    def _fit_local_model(self, X, y, weights):
        """Fit weighted linear model."""
        from sklearn.linear_model import Ridge
        model = Ridge(alpha=1.0)
        model.fit(X, y, sample_weight=weights)
        return model
```

### LLM Explanations

```python
class LLMExplainer:
    def __init__(self, llm_client):
        self.client = llm_client
    
    def explain_response(self, prompt: str, response: str) -> dict:
        """Ask LLM to explain its own response."""
        explanation_prompt = f"""You provided this response to a user's question.

User's question: {prompt}

Your response: {response}

Please explain:
1. What was the main intent of the user's question?
2. What key information did you use to form your response?
3. What assumptions did you make?
4. What alternative responses did you consider?
5. How confident are you in this response (1-10)?

Provide your explanation in a structured format."""
        
        explanation = self.client.generate(explanation_prompt)
        
        return {
            "original_prompt": prompt,
            "original_response": response,
            "explanation": explanation
        }
    
    def chain_of_thought_response(self, prompt: str) -> dict:
        """Generate response with explicit reasoning."""
        cot_prompt = f"""Please answer the following question. 
Show your reasoning step by step before giving your final answer.

Question: {prompt}

Think through this step by step:
1. First, identify what is being asked
2. Consider relevant information
3. Work through the logic
4. Arrive at your conclusion

Reasoning:"""
        
        response = self.client.generate(cot_prompt)
        
        # Parse reasoning and conclusion
        parts = self._parse_cot_response(response)
        
        return {
            "prompt": prompt,
            "reasoning_steps": parts.get("steps", []),
            "conclusion": parts.get("conclusion", ""),
            "full_response": response
        }
    
    def _parse_cot_response(self, response: str) -> dict:
        """Parse chain-of-thought response into steps."""
        # Simple parsing - in practice, use more robust parsing
        lines = response.strip().split('\n')
        steps = []
        conclusion = ""
        
        for line in lines:
            if line.strip().startswith(('1.', '2.', '3.', '4.', '5.')):
                steps.append(line.strip())
            elif 'conclusion' in line.lower() or 'therefore' in line.lower():
                conclusion = line.strip()
        
        if not conclusion and lines:
            conclusion = lines[-1].strip()
        
        return {"steps": steps, "conclusion": conclusion}
```

## Generating Explanations

### Natural Language Explanations

```python
class NaturalLanguageExplainer:
    def __init__(self, llm_client):
        self.client = llm_client
    
    def explain_decision(self, decision: dict, audience: str = "general") -> str:
        """Generate natural language explanation of a decision."""
        
        audience_instructions = {
            "general": "Explain in simple, non-technical terms that anyone can understand.",
            "technical": "Provide a detailed technical explanation.",
            "executive": "Focus on business impact and key factors.",
            "regulatory": "Emphasize compliance-relevant factors and documentation."
        }
        
        prompt = f"""Generate a clear explanation for this AI decision.

Decision: {decision['outcome']}
Confidence: {decision['confidence']}
Key Factors:
{self._format_factors(decision['factors'])}

{audience_instructions.get(audience, audience_instructions['general'])}

Explanation:"""
        
        return self.client.generate(prompt)
    
    def _format_factors(self, factors: list) -> str:
        """Format factors for prompt."""
        return "\n".join([
            f"- {f['name']}: {f['value']} (impact: {f['impact']})"
            for f in factors
        ])
    
    def generate_counterfactual(self, decision: dict) -> str:
        """Generate counterfactual explanation."""
        prompt = f"""The AI made this decision: {decision['outcome']}

Based on these factors:
{self._format_factors(decision['factors'])}

Explain what would need to change for a different outcome. 
Use the format: "If [factor] had been [different value], then [different outcome]."

Counterfactual explanation:"""
        
        return self.client.generate(prompt)
```

### Structured Explanations

```python
class StructuredExplanation:
    def __init__(self):
        self.template = {
            "summary": "",
            "decision": "",
            "confidence": 0,
            "key_factors": [],
            "supporting_evidence": [],
            "limitations": [],
            "alternatives_considered": [],
            "human_oversight": ""
        }
    
    def create(self, decision_data: dict) -> dict:
        """Create structured explanation from decision data."""
        explanation = self.template.copy()
        
        explanation["summary"] = self._generate_summary(decision_data)
        explanation["decision"] = decision_data["outcome"]
        explanation["confidence"] = decision_data["confidence"]
        explanation["key_factors"] = self._extract_key_factors(decision_data)
        explanation["supporting_evidence"] = decision_data.get("evidence", [])
        explanation["limitations"] = self._identify_limitations(decision_data)
        explanation["alternatives_considered"] = decision_data.get("alternatives", [])
        explanation["human_oversight"] = decision_data.get("oversight_info", "")
        
        return explanation
    
    def _generate_summary(self, data: dict) -> str:
        """Generate one-sentence summary."""
        return f"The system recommended '{data['outcome']}' with {data['confidence']:.0%} confidence based on {len(data.get('factors', []))} key factors."
    
    def _extract_key_factors(self, data: dict) -> list:
        """Extract and format key factors."""
        factors = data.get("factors", [])
        return [
            {
                "factor": f["name"],
                "value": f["value"],
                "importance": f.get("importance", "medium"),
                "direction": "supports" if f.get("impact", 0) > 0 else "opposes"
            }
            for f in sorted(factors, key=lambda x: abs(x.get("impact", 0)), reverse=True)[:5]
        ]
    
    def _identify_limitations(self, data: dict) -> list:
        """Identify limitations of the explanation."""
        limitations = []
        
        if data["confidence"] < 0.7:
            limitations.append("Moderate confidence - consider additional review")
        
        if len(data.get("factors", [])) < 3:
            limitations.append("Limited factors available for analysis")
        
        if data.get("data_quality", 1.0) < 0.8:
            limitations.append("Some input data may be incomplete or uncertain")
        
        return limitations
    
    def to_markdown(self, explanation: dict) -> str:
        """Convert explanation to markdown format."""
        md = f"""# Decision Explanation

## Summary
{explanation['summary']}

## Decision
**Outcome**: {explanation['decision']}
**Confidence**: {explanation['confidence']:.0%}

## Key Factors
"""
        for factor in explanation['key_factors']:
            md += f"- **{factor['factor']}**: {factor['value']} ({factor['direction']} decision)\n"
        
        if explanation['limitations']:
            md += "\n## Limitations\n"
            for limitation in explanation['limitations']:
                md += f"- {limitation}\n"
        
        if explanation['human_oversight']:
            md += f"\n## Human Oversight\n{explanation['human_oversight']}\n"
        
        return md
```

## Transparency in Practice

### User-Facing Explanations

```python
class UserExplanationService:
    def __init__(self, explainer, llm_client):
        self.explainer = explainer
        self.llm = llm_client
    
    def get_explanation(self, decision_id: str, 
                        detail_level: str = "summary") -> dict:
        """Get explanation at requested detail level."""
        decision = self._get_decision(decision_id)
        
        if detail_level == "summary":
            return self._summary_explanation(decision)
        elif detail_level == "detailed":
            return self._detailed_explanation(decision)
        elif detail_level == "technical":
            return self._technical_explanation(decision)
        else:
            return self._summary_explanation(decision)
    
    def _summary_explanation(self, decision: dict) -> dict:
        """Generate brief, user-friendly explanation."""
        return {
            "type": "summary",
            "text": f"This recommendation was made because {self._top_reason(decision)}.",
            "confidence": decision["confidence"],
            "can_appeal": decision.get("appealable", True)
        }
    
    def _detailed_explanation(self, decision: dict) -> dict:
        """Generate detailed explanation with factors."""
        factors = self.explainer.explain_prediction(decision["input"])
        
        return {
            "type": "detailed",
            "summary": self._summary_explanation(decision)["text"],
            "factors": factors["top_factors"],
            "what_if": self._generate_what_ifs(decision),
            "confidence": decision["confidence"],
            "data_used": decision.get("data_sources", [])
        }
    
    def _generate_what_ifs(self, decision: dict) -> list:
        """Generate what-if scenarios."""
        return [
            {
                "scenario": "If your income were 20% higher",
                "likely_outcome": "Higher approval likelihood"
            },
            {
                "scenario": "If you had 2 more years of history",
                "likely_outcome": "Increased confidence in decision"
            }
        ]
```

## Transparency Checklist

### System Level
- [ ] AI usage disclosure to users
- [ ] Data collection transparency
- [ ] Decision-making process documentation
- [ ] Human oversight mechanisms documented

### Model Level
- [ ] Model cards created
- [ ] Training data documented
- [ ] Limitations documented
- [ ] Performance metrics published

### Decision Level
- [ ] Individual explanations available
- [ ] Confidence scores provided
- [ ] Key factors identified
- [ ] Appeal/review process available

## Try This

1. **Create a model card**: Document one of your models comprehensively
2. **Implement feature importance**: Add explanation to a prediction
3. **Build user explanations**: Create user-facing explanation UI
4. **Add chain-of-thought**: Implement reasoning traces for LLM responses
