# AI Governance and Compliance

This guide covers frameworks and practices for governing AI systems and ensuring compliance with regulations and organizational policies.

## Why AI Governance Matters

AI systems present unique governance challenges:

- **Opacity**: Difficult to explain decisions
- **Bias**: Can perpetuate or amplify biases
- **Privacy**: Process sensitive data
- **Safety**: Can cause harm if misused
- **Accountability**: Unclear responsibility for AI decisions
- **Regulatory**: Increasing legal requirements

## Governance Framework

### Core Principles

```
┌─────────────────────────────────────────────────────────────┐
│                    AI Governance Framework                   │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Transparency │  │ Accountability│  │   Fairness   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Privacy    │  │    Safety    │  │   Security   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Governance Structure

```python
class AIGovernanceFramework:
    def __init__(self):
        self.policies = {}
        self.risk_assessments = {}
        self.audit_logs = []
    
    def register_ai_system(self, system_id: str, metadata: dict):
        """Register an AI system for governance."""
        registration = {
            "system_id": system_id,
            "name": metadata["name"],
            "description": metadata["description"],
            "owner": metadata["owner"],
            "risk_level": metadata.get("risk_level", "medium"),
            "data_types": metadata.get("data_types", []),
            "use_cases": metadata.get("use_cases", []),
            "registered_at": datetime.utcnow().isoformat(),
            "status": "pending_review"
        }
        
        self.systems[system_id] = registration
        return registration
    
    def assess_risk(self, system_id: str) -> dict:
        """Perform risk assessment for an AI system."""
        system = self.systems[system_id]
        
        risk_factors = {
            "data_sensitivity": self._assess_data_sensitivity(system),
            "decision_impact": self._assess_decision_impact(system),
            "automation_level": self._assess_automation_level(system),
            "bias_potential": self._assess_bias_potential(system),
            "transparency": self._assess_transparency(system),
        }
        
        overall_risk = self._calculate_overall_risk(risk_factors)
        
        assessment = {
            "system_id": system_id,
            "risk_factors": risk_factors,
            "overall_risk": overall_risk,
            "assessed_at": datetime.utcnow().isoformat(),
            "recommendations": self._generate_recommendations(risk_factors)
        }
        
        self.risk_assessments[system_id] = assessment
        return assessment
```

## Regulatory Compliance

### Key Regulations

| Regulation | Region | Key Requirements |
|------------|--------|------------------|
| EU AI Act | EU | Risk-based classification, transparency, human oversight |
| GDPR | EU | Data protection, right to explanation, consent |
| CCPA | California | Consumer data rights, opt-out |
| NYC Local Law 144 | NYC | Bias audits for hiring AI |
| NIST AI RMF | US | Risk management framework |

### Compliance Checklist

```python
class ComplianceChecker:
    def __init__(self):
        self.requirements = {
            "eu_ai_act": [
                "risk_classification",
                "transparency_documentation",
                "human_oversight_mechanism",
                "data_governance",
                "technical_documentation",
                "conformity_assessment",
            ],
            "gdpr": [
                "lawful_basis",
                "data_minimization",
                "purpose_limitation",
                "right_to_explanation",
                "data_protection_impact_assessment",
                "consent_mechanism",
            ],
            "internal": [
                "bias_testing",
                "security_review",
                "privacy_review",
                "ethics_review",
                "documentation",
            ]
        }
    
    def check_compliance(self, system_id: str, 
                         regulations: list) -> dict:
        results = {}
        
        for regulation in regulations:
            requirements = self.requirements.get(regulation, [])
            checks = {}
            
            for req in requirements:
                checks[req] = self._check_requirement(system_id, req)
            
            results[regulation] = {
                "requirements": checks,
                "compliant": all(checks.values()),
                "missing": [r for r, v in checks.items() if not v]
            }
        
        return results
    
    def generate_compliance_report(self, system_id: str) -> str:
        """Generate compliance report for auditors."""
        results = self.check_compliance(
            system_id, 
            list(self.requirements.keys())
        )
        
        report = f"""
# AI System Compliance Report

System ID: {system_id}
Generated: {datetime.utcnow().isoformat()}

## Compliance Status

"""
        for regulation, status in results.items():
            report += f"### {regulation.upper()}\n"
            report += f"Status: {'Compliant' if status['compliant'] else 'Non-Compliant'}\n"
            
            if status['missing']:
                report += f"Missing requirements: {', '.join(status['missing'])}\n"
            
            report += "\n"
        
        return report
```

## Documentation Requirements

### Model Cards

```python
class ModelCard:
    def __init__(self, model_id: str):
        self.model_id = model_id
        self.card = {}
    
    def create(self, details: dict) -> dict:
        self.card = {
            "model_details": {
                "name": details["name"],
                "version": details["version"],
                "type": details["type"],
                "description": details["description"],
                "developers": details["developers"],
                "release_date": details["release_date"],
            },
            "intended_use": {
                "primary_uses": details.get("primary_uses", []),
                "out_of_scope_uses": details.get("out_of_scope_uses", []),
                "users": details.get("users", []),
            },
            "training_data": {
                "datasets": details.get("datasets", []),
                "preprocessing": details.get("preprocessing", ""),
                "data_limitations": details.get("data_limitations", []),
            },
            "evaluation": {
                "metrics": details.get("metrics", {}),
                "evaluation_data": details.get("evaluation_data", ""),
                "results": details.get("results", {}),
            },
            "ethical_considerations": {
                "bias_analysis": details.get("bias_analysis", ""),
                "risks": details.get("risks", []),
                "mitigations": details.get("mitigations", []),
            },
            "limitations": details.get("limitations", []),
            "recommendations": details.get("recommendations", []),
        }
        
        return self.card
    
    def to_markdown(self) -> str:
        """Export model card as markdown."""
        md = f"# Model Card: {self.card['model_details']['name']}\n\n"
        
        md += "## Model Details\n"
        for key, value in self.card['model_details'].items():
            md += f"- **{key}**: {value}\n"
        
        md += "\n## Intended Use\n"
        md += f"**Primary Uses**: {', '.join(self.card['intended_use']['primary_uses'])}\n"
        md += f"**Out of Scope**: {', '.join(self.card['intended_use']['out_of_scope_uses'])}\n"
        
        md += "\n## Ethical Considerations\n"
        md += f"**Bias Analysis**: {self.card['ethical_considerations']['bias_analysis']}\n"
        md += f"**Risks**: {', '.join(self.card['ethical_considerations']['risks'])}\n"
        
        md += "\n## Limitations\n"
        for limitation in self.card['limitations']:
            md += f"- {limitation}\n"
        
        return md
```

### System Documentation

```python
class AISystemDocumentation:
    def __init__(self, system_id: str):
        self.system_id = system_id
        self.sections = {}
    
    def document_architecture(self, architecture: dict):
        self.sections["architecture"] = {
            "components": architecture["components"],
            "data_flow": architecture["data_flow"],
            "integrations": architecture["integrations"],
            "infrastructure": architecture["infrastructure"],
        }
    
    def document_data_handling(self, data_info: dict):
        self.sections["data"] = {
            "data_sources": data_info["sources"],
            "data_types": data_info["types"],
            "retention_policy": data_info["retention"],
            "access_controls": data_info["access_controls"],
            "encryption": data_info["encryption"],
        }
    
    def document_decision_process(self, process: dict):
        self.sections["decisions"] = {
            "decision_types": process["types"],
            "human_oversight": process["human_oversight"],
            "appeal_process": process["appeal_process"],
            "explanation_capability": process["explanation"],
        }
    
    def document_testing(self, testing: dict):
        self.sections["testing"] = {
            "test_datasets": testing["datasets"],
            "bias_testing": testing["bias_testing"],
            "performance_metrics": testing["metrics"],
            "edge_cases": testing["edge_cases"],
        }
    
    def export(self) -> dict:
        return {
            "system_id": self.system_id,
            "generated_at": datetime.utcnow().isoformat(),
            "sections": self.sections
        }
```

## Audit and Monitoring

### Audit Logging

```python
class AIAuditLogger:
    def __init__(self, storage):
        self.storage = storage
    
    def log_decision(self, decision: dict):
        """Log an AI-assisted decision for audit."""
        audit_record = {
            "record_id": str(uuid.uuid4()),
            "timestamp": datetime.utcnow().isoformat(),
            "system_id": decision["system_id"],
            "decision_type": decision["type"],
            "input_summary": self._summarize_input(decision["input"]),
            "output": decision["output"],
            "confidence": decision.get("confidence"),
            "model_version": decision.get("model_version"),
            "human_reviewer": decision.get("human_reviewer"),
            "human_override": decision.get("human_override", False),
        }
        
        self.storage.save(audit_record)
        return audit_record["record_id"]
    
    def log_model_change(self, change: dict):
        """Log model updates for audit trail."""
        audit_record = {
            "record_id": str(uuid.uuid4()),
            "timestamp": datetime.utcnow().isoformat(),
            "change_type": "model_update",
            "system_id": change["system_id"],
            "previous_version": change["previous_version"],
            "new_version": change["new_version"],
            "change_reason": change["reason"],
            "approved_by": change["approved_by"],
            "test_results": change.get("test_results"),
        }
        
        self.storage.save(audit_record)
    
    def query_audit_trail(self, filters: dict) -> list:
        """Query audit records for compliance review."""
        return self.storage.query(filters)
    
    def generate_audit_report(self, system_id: str, 
                              start_date: str, end_date: str) -> dict:
        """Generate audit report for a time period."""
        records = self.query_audit_trail({
            "system_id": system_id,
            "timestamp_gte": start_date,
            "timestamp_lte": end_date
        })
        
        return {
            "system_id": system_id,
            "period": {"start": start_date, "end": end_date},
            "total_decisions": len(records),
            "human_overrides": sum(1 for r in records if r.get("human_override")),
            "model_changes": sum(1 for r in records if r.get("change_type") == "model_update"),
            "records": records
        }
```

### Continuous Monitoring

```python
class GovernanceMonitor:
    def __init__(self, metrics_store, alerter):
        self.metrics = metrics_store
        self.alerter = alerter
    
    def monitor_fairness(self, system_id: str, 
                         predictions: list, 
                         protected_attributes: list):
        """Monitor for fairness issues."""
        for attribute in protected_attributes:
            # Calculate demographic parity
            groups = self._group_by_attribute(predictions, attribute)
            
            rates = {}
            for group, preds in groups.items():
                positive_rate = sum(1 for p in preds if p["outcome"]) / len(preds)
                rates[group] = positive_rate
            
            # Check for disparate impact
            max_rate = max(rates.values())
            min_rate = min(rates.values())
            
            if max_rate > 0 and min_rate / max_rate < 0.8:
                self.alerter.warning(
                    f"Potential fairness issue in {system_id}: "
                    f"Disparate impact detected for {attribute}"
                )
                
                self.metrics.record({
                    "system_id": system_id,
                    "metric": "disparate_impact",
                    "attribute": attribute,
                    "ratio": min_rate / max_rate,
                    "timestamp": datetime.utcnow().isoformat()
                })
    
    def monitor_drift(self, system_id: str, 
                      current_distribution: dict,
                      baseline_distribution: dict):
        """Monitor for data/model drift."""
        from scipy import stats
        
        for feature, current in current_distribution.items():
            baseline = baseline_distribution.get(feature)
            if baseline is None:
                continue
            
            # KS test for distribution shift
            statistic, p_value = stats.ks_2samp(baseline, current)
            
            if p_value < 0.05:
                self.alerter.warning(
                    f"Distribution drift detected in {system_id} "
                    f"for feature {feature}"
                )
                
                self.metrics.record({
                    "system_id": system_id,
                    "metric": "distribution_drift",
                    "feature": feature,
                    "ks_statistic": statistic,
                    "p_value": p_value,
                    "timestamp": datetime.utcnow().isoformat()
                })
```

## Human Oversight

### Human-in-the-Loop

```python
class HumanOversight:
    def __init__(self, review_queue, notification_service):
        self.queue = review_queue
        self.notifications = notification_service
    
    def requires_review(self, decision: dict) -> bool:
        """Determine if decision requires human review."""
        # High-impact decisions
        if decision.get("impact_level") == "high":
            return True
        
        # Low confidence
        if decision.get("confidence", 1.0) < 0.7:
            return True
        
        # Flagged by safety checks
        if decision.get("safety_flags"):
            return True
        
        # Random sampling for quality assurance
        if random.random() < 0.01:  # 1% sample
            return True
        
        return False
    
    def submit_for_review(self, decision: dict) -> str:
        """Submit decision for human review."""
        review_request = {
            "request_id": str(uuid.uuid4()),
            "decision": decision,
            "submitted_at": datetime.utcnow().isoformat(),
            "status": "pending",
            "priority": self._calculate_priority(decision),
        }
        
        self.queue.add(review_request)
        self.notifications.notify_reviewers(review_request)
        
        return review_request["request_id"]
    
    def process_review(self, request_id: str, 
                       reviewer: str, 
                       approved: bool,
                       notes: str = None):
        """Process human review decision."""
        review = self.queue.get(request_id)
        
        review["status"] = "approved" if approved else "rejected"
        review["reviewer"] = reviewer
        review["reviewed_at"] = datetime.utcnow().isoformat()
        review["notes"] = notes
        
        self.queue.update(review)
        
        return review
```

## Governance Checklist

### Before Deployment

- [ ] Risk assessment completed
- [ ] Compliance requirements identified
- [ ] Model card created
- [ ] System documentation complete
- [ ] Bias testing performed
- [ ] Human oversight mechanisms in place
- [ ] Audit logging configured
- [ ] Monitoring dashboards set up

### Ongoing

- [ ] Regular bias audits
- [ ] Drift monitoring
- [ ] Compliance reviews
- [ ] Documentation updates
- [ ] Incident response procedures
- [ ] Training for operators

## Try This

1. **Create a model card**: Document one of your AI systems
2. **Implement audit logging**: Add comprehensive audit trails
3. **Set up fairness monitoring**: Monitor for bias in production
4. **Build a compliance checklist**: Create a checklist for your organization
