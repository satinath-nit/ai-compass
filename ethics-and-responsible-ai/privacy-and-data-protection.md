# Privacy and Data Protection in AI

This guide covers protecting user privacy when building and deploying AI systems.

## Privacy Challenges in AI

### Why Privacy Matters

AI systems often process sensitive data:
- Personal information (names, addresses, identifiers)
- Behavioral data (browsing history, purchases, interactions)
- Sensitive categories (health, finances, beliefs)
- Biometric data (face, voice, fingerprints)

Privacy violations can cause:
- Identity theft and fraud
- Discrimination and profiling
- Reputational harm
- Loss of autonomy
- Legal penalties

### AI-Specific Privacy Risks

| Risk | Description | Example |
|------|-------------|---------|
| Training data leakage | Model memorizes and reveals training data | LLM outputs verbatim training text |
| Inference attacks | Determining if data was in training set | Membership inference attacks |
| Model inversion | Reconstructing training data from model | Recovering faces from facial recognition |
| Attribute inference | Inferring sensitive attributes | Predicting health conditions from behavior |
| Re-identification | Linking anonymized data to individuals | Combining datasets to identify people |

## Privacy Principles

### Data Minimization

Collect and process only necessary data.

```python
class DataMinimizer:
    def __init__(self, required_fields: list):
        self.required_fields = set(required_fields)
    
    def minimize(self, data: dict) -> dict:
        """Keep only required fields."""
        return {k: v for k, v in data.items() if k in self.required_fields}
    
    def validate_collection(self, requested_fields: list) -> dict:
        """Validate data collection request."""
        unnecessary = set(requested_fields) - self.required_fields
        
        return {
            "approved_fields": list(self.required_fields & set(requested_fields)),
            "rejected_fields": list(unnecessary),
            "reason": "Data minimization - only collecting necessary data"
        }

# Example
minimizer = DataMinimizer(required_fields=["query", "timestamp"])

user_data = {
    "query": "How do I reset my password?",
    "timestamp": "2024-01-15T10:30:00Z",
    "user_id": "12345",
    "ip_address": "192.168.1.1",
    "browser": "Chrome"
}

minimized = minimizer.minimize(user_data)
# Result: {"query": "...", "timestamp": "..."}
```

### Purpose Limitation

Use data only for specified purposes.

```python
class PurposeLimiter:
    def __init__(self):
        self.purposes = {}
        self.data_purposes = {}
    
    def register_purpose(self, purpose_id: str, description: str,
                         allowed_data: list):
        """Register a data processing purpose."""
        self.purposes[purpose_id] = {
            "description": description,
            "allowed_data": set(allowed_data)
        }
    
    def record_data_purpose(self, data_id: str, purpose_id: str):
        """Record the purpose for which data was collected."""
        if data_id not in self.data_purposes:
            self.data_purposes[data_id] = set()
        self.data_purposes[data_id].add(purpose_id)
    
    def can_use_data(self, data_id: str, purpose_id: str) -> bool:
        """Check if data can be used for a purpose."""
        if data_id not in self.data_purposes:
            return False
        return purpose_id in self.data_purposes[data_id]
    
    def validate_processing(self, data_fields: list, 
                            purpose_id: str) -> dict:
        """Validate data processing against purpose."""
        purpose = self.purposes.get(purpose_id)
        if not purpose:
            return {"allowed": False, "reason": "Unknown purpose"}
        
        requested = set(data_fields)
        allowed = purpose["allowed_data"]
        
        if requested <= allowed:
            return {"allowed": True}
        else:
            return {
                "allowed": False,
                "reason": "Data fields exceed purpose scope",
                "excess_fields": list(requested - allowed)
            }
```

### Consent Management

```python
class ConsentManager:
    def __init__(self, storage):
        self.storage = storage
    
    def request_consent(self, user_id: str, purposes: list) -> dict:
        """Create consent request."""
        request = {
            "request_id": str(uuid.uuid4()),
            "user_id": user_id,
            "purposes": purposes,
            "created_at": datetime.utcnow().isoformat(),
            "status": "pending"
        }
        
        self.storage.save(f"consent_requests/{request['request_id']}", request)
        return request
    
    def record_consent(self, user_id: str, purpose: str, 
                       granted: bool, metadata: dict = None):
        """Record user's consent decision."""
        consent = {
            "user_id": user_id,
            "purpose": purpose,
            "granted": granted,
            "timestamp": datetime.utcnow().isoformat(),
            "metadata": metadata or {}
        }
        
        self.storage.save(f"consents/{user_id}/{purpose}", consent)
        return consent
    
    def check_consent(self, user_id: str, purpose: str) -> bool:
        """Check if user has consented to purpose."""
        consent = self.storage.get(f"consents/{user_id}/{purpose}")
        return consent and consent.get("granted", False)
    
    def withdraw_consent(self, user_id: str, purpose: str):
        """Process consent withdrawal."""
        self.record_consent(user_id, purpose, granted=False)
        
        # Trigger data deletion if required
        self._handle_withdrawal(user_id, purpose)
    
    def get_user_consents(self, user_id: str) -> list:
        """Get all consents for a user."""
        return self.storage.list(f"consents/{user_id}/")
```

## Privacy-Preserving Techniques

### Data Anonymization

```python
import hashlib
from typing import Dict, List

class DataAnonymizer:
    def __init__(self, salt: str):
        self.salt = salt
    
    def pseudonymize(self, identifier: str) -> str:
        """Replace identifier with pseudonym."""
        return hashlib.sha256(
            f"{self.salt}{identifier}".encode()
        ).hexdigest()[:16]
    
    def generalize(self, value: any, field_type: str) -> any:
        """Generalize specific values."""
        generalizers = {
            "age": lambda x: f"{(x // 10) * 10}-{(x // 10) * 10 + 9}",
            "zipcode": lambda x: x[:3] + "**",
            "date": lambda x: x[:7],  # Keep only year-month
            "salary": lambda x: f"{(x // 10000) * 10000}-{(x // 10000) * 10000 + 9999}"
        }
        
        generalizer = generalizers.get(field_type, lambda x: x)
        return generalizer(value)
    
    def suppress(self, data: dict, fields_to_suppress: list) -> dict:
        """Remove sensitive fields."""
        return {k: v for k, v in data.items() if k not in fields_to_suppress}
    
    def anonymize_dataset(self, data: List[Dict], 
                          config: dict) -> List[Dict]:
        """Anonymize a dataset according to configuration."""
        anonymized = []
        
        for record in data:
            anon_record = record.copy()
            
            # Pseudonymize identifiers
            for field in config.get("pseudonymize", []):
                if field in anon_record:
                    anon_record[field] = self.pseudonymize(anon_record[field])
            
            # Generalize quasi-identifiers
            for field, field_type in config.get("generalize", {}).items():
                if field in anon_record:
                    anon_record[field] = self.generalize(
                        anon_record[field], field_type
                    )
            
            # Suppress sensitive fields
            anon_record = self.suppress(
                anon_record, 
                config.get("suppress", [])
            )
            
            anonymized.append(anon_record)
        
        return anonymized

# Example usage
anonymizer = DataAnonymizer(salt="secret_salt")

data = [
    {"user_id": "12345", "age": 34, "zipcode": "94102", "diagnosis": "flu"},
    {"user_id": "67890", "age": 28, "zipcode": "94103", "diagnosis": "cold"}
]

config = {
    "pseudonymize": ["user_id"],
    "generalize": {"age": "age", "zipcode": "zipcode"},
    "suppress": ["diagnosis"]
}

anonymized = anonymizer.anonymize_dataset(data, config)
```

### Differential Privacy

```python
import numpy as np

class DifferentialPrivacy:
    def __init__(self, epsilon: float = 1.0):
        self.epsilon = epsilon
    
    def add_laplace_noise(self, value: float, sensitivity: float) -> float:
        """Add Laplace noise for differential privacy."""
        scale = sensitivity / self.epsilon
        noise = np.random.laplace(0, scale)
        return value + noise
    
    def private_mean(self, values: list, 
                     min_val: float, max_val: float) -> float:
        """Compute differentially private mean."""
        n = len(values)
        true_mean = np.mean(values)
        
        # Sensitivity of mean is (max - min) / n
        sensitivity = (max_val - min_val) / n
        
        return self.add_laplace_noise(true_mean, sensitivity)
    
    def private_count(self, count: int) -> int:
        """Compute differentially private count."""
        # Sensitivity of count is 1
        noisy_count = self.add_laplace_noise(count, sensitivity=1)
        return max(0, int(round(noisy_count)))
    
    def private_histogram(self, values: list, bins: list) -> dict:
        """Compute differentially private histogram."""
        # Count values in each bin
        counts = {}
        for bin_label in bins:
            counts[bin_label] = sum(1 for v in values if v == bin_label)
        
        # Add noise to each count
        private_counts = {}
        for bin_label, count in counts.items():
            private_counts[bin_label] = self.private_count(count)
        
        return private_counts

# Example
dp = DifferentialPrivacy(epsilon=0.5)

salaries = [50000, 60000, 55000, 70000, 65000]
private_avg = dp.private_mean(salaries, min_val=0, max_val=200000)
print(f"Private average salary: ${private_avg:,.0f}")
```

### Federated Learning Concepts

```python
class FederatedLearningSimulator:
    """Simplified federated learning demonstration."""
    
    def __init__(self, num_clients: int):
        self.num_clients = num_clients
        self.global_model = None
    
    def train_round(self, client_data: List[dict]) -> dict:
        """Simulate one round of federated learning."""
        
        # Each client trains locally
        client_updates = []
        for i, data in enumerate(client_data):
            update = self._local_train(data)
            client_updates.append(update)
        
        # Aggregate updates (federated averaging)
        aggregated = self._aggregate_updates(client_updates)
        
        # Update global model
        self._update_global_model(aggregated)
        
        return {
            "round_complete": True,
            "num_clients": len(client_updates),
            "aggregated_update": aggregated
        }
    
    def _local_train(self, data: dict) -> dict:
        """Simulate local training on client data."""
        # In practice, this would train a model on local data
        # and return model updates (gradients or weights)
        return {"weights": np.random.randn(10)}
    
    def _aggregate_updates(self, updates: list) -> dict:
        """Aggregate client updates using federated averaging."""
        weights = [u["weights"] for u in updates]
        avg_weights = np.mean(weights, axis=0)
        return {"weights": avg_weights}
    
    def _update_global_model(self, aggregated: dict):
        """Update global model with aggregated updates."""
        self.global_model = aggregated["weights"]
```

## Privacy in LLM Applications

### Preventing Data Leakage

```python
class LLMPrivacyGuard:
    def __init__(self):
        self.pii_detector = PIIDetector()
    
    def sanitize_input(self, text: str) -> tuple:
        """Remove PII from input before sending to LLM."""
        pii_found = self.pii_detector.detect(text)
        sanitized = text
        
        replacements = {}
        for pii in pii_found:
            placeholder = f"[{pii['type'].upper()}_{len(replacements)}]"
            sanitized = sanitized.replace(pii['value'], placeholder)
            replacements[placeholder] = pii['value']
        
        return sanitized, replacements
    
    def restore_output(self, text: str, replacements: dict) -> str:
        """Restore PII in output if needed."""
        restored = text
        for placeholder, original in replacements.items():
            restored = restored.replace(placeholder, original)
        return restored
    
    def process_with_privacy(self, llm_client, prompt: str) -> str:
        """Process prompt with privacy protection."""
        # Sanitize input
        sanitized_prompt, replacements = self.sanitize_input(prompt)
        
        # Call LLM with sanitized input
        response = llm_client.generate(sanitized_prompt)
        
        # Optionally restore PII in response
        # (only if the use case requires it)
        # response = self.restore_output(response, replacements)
        
        return response


class PIIDetector:
    def __init__(self):
        self.patterns = {
            "email": r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b',
            "phone": r'\b\d{3}[-.]?\d{3}[-.]?\d{4}\b',
            "ssn": r'\b\d{3}-\d{2}-\d{4}\b',
            "credit_card": r'\b\d{4}[\s-]?\d{4}[\s-]?\d{4}[\s-]?\d{4}\b',
        }
    
    def detect(self, text: str) -> list:
        """Detect PII in text."""
        found = []
        
        for pii_type, pattern in self.patterns.items():
            matches = re.findall(pattern, text)
            for match in matches:
                found.append({
                    "type": pii_type,
                    "value": match
                })
        
        return found
```

### Data Retention Policies

```python
class DataRetentionManager:
    def __init__(self, storage):
        self.storage = storage
        self.policies = {
            "conversation_logs": {"retention_days": 30, "anonymize_after": 7},
            "user_feedback": {"retention_days": 365, "anonymize_after": 30},
            "error_logs": {"retention_days": 90, "anonymize_after": 14},
        }
    
    def apply_retention(self, data_type: str):
        """Apply retention policy to data type."""
        policy = self.policies.get(data_type)
        if not policy:
            return
        
        cutoff_delete = datetime.utcnow() - timedelta(days=policy["retention_days"])
        cutoff_anonymize = datetime.utcnow() - timedelta(days=policy["anonymize_after"])
        
        # Delete old data
        self.storage.delete_before(data_type, cutoff_delete)
        
        # Anonymize data past anonymization threshold
        records = self.storage.get_between(data_type, cutoff_anonymize, cutoff_delete)
        for record in records:
            if not record.get("anonymized"):
                anonymized = self._anonymize_record(record)
                self.storage.update(data_type, record["id"], anonymized)
    
    def _anonymize_record(self, record: dict) -> dict:
        """Anonymize a record."""
        anonymized = record.copy()
        
        # Remove direct identifiers
        for field in ["user_id", "email", "ip_address", "name"]:
            if field in anonymized:
                anonymized[field] = "[ANONYMIZED]"
        
        anonymized["anonymized"] = True
        anonymized["anonymized_at"] = datetime.utcnow().isoformat()
        
        return anonymized
    
    def handle_deletion_request(self, user_id: str):
        """Handle user's right to deletion (GDPR Art. 17)."""
        # Find all user data
        for data_type in self.policies.keys():
            records = self.storage.find_by_user(data_type, user_id)
            
            for record in records:
                # Delete or anonymize based on legal requirements
                if self._can_delete(record):
                    self.storage.delete(data_type, record["id"])
                else:
                    # Some data may need to be retained for legal reasons
                    anonymized = self._anonymize_record(record)
                    self.storage.update(data_type, record["id"], anonymized)
        
        return {"status": "completed", "user_id": user_id}
```

## Privacy Compliance

### GDPR Requirements

```python
class GDPRCompliance:
    def __init__(self, data_manager, consent_manager):
        self.data = data_manager
        self.consent = consent_manager
    
    def handle_access_request(self, user_id: str) -> dict:
        """Handle Subject Access Request (Art. 15)."""
        user_data = self.data.get_all_user_data(user_id)
        
        return {
            "request_type": "access",
            "user_id": user_id,
            "data": user_data,
            "processing_purposes": self.data.get_processing_purposes(user_id),
            "data_categories": self.data.get_data_categories(user_id),
            "recipients": self.data.get_data_recipients(user_id),
            "retention_period": self.data.get_retention_info(user_id),
            "generated_at": datetime.utcnow().isoformat()
        }
    
    def handle_rectification_request(self, user_id: str, 
                                      corrections: dict) -> dict:
        """Handle Rectification Request (Art. 16)."""
        for field, new_value in corrections.items():
            self.data.update_user_field(user_id, field, new_value)
        
        return {
            "request_type": "rectification",
            "user_id": user_id,
            "corrected_fields": list(corrections.keys()),
            "completed_at": datetime.utcnow().isoformat()
        }
    
    def handle_erasure_request(self, user_id: str) -> dict:
        """Handle Erasure Request (Art. 17)."""
        # Check if erasure is allowed
        if self._has_legal_obligation(user_id):
            return {
                "request_type": "erasure",
                "status": "partially_completed",
                "reason": "Some data retained for legal obligations"
            }
        
        self.data.delete_user_data(user_id)
        self.consent.delete_user_consents(user_id)
        
        return {
            "request_type": "erasure",
            "status": "completed",
            "user_id": user_id,
            "completed_at": datetime.utcnow().isoformat()
        }
    
    def handle_portability_request(self, user_id: str) -> dict:
        """Handle Data Portability Request (Art. 20)."""
        user_data = self.data.get_portable_data(user_id)
        
        # Format in machine-readable format
        portable_data = {
            "format": "json",
            "schema_version": "1.0",
            "exported_at": datetime.utcnow().isoformat(),
            "data": user_data
        }
        
        return portable_data
```

## Privacy Checklist

### Before Development
- [ ] Identify what personal data is needed
- [ ] Document lawful basis for processing
- [ ] Design for data minimization
- [ ] Plan consent mechanisms
- [ ] Define retention periods

### During Development
- [ ] Implement PII detection and handling
- [ ] Add anonymization/pseudonymization
- [ ] Build consent management
- [ ] Create data access controls
- [ ] Implement audit logging

### In Production
- [ ] Monitor for privacy violations
- [ ] Handle data subject requests
- [ ] Regular privacy audits
- [ ] Update privacy notices
- [ ] Train team on privacy practices

## Try This

1. **Implement PII detection**: Build a detector for your use case
2. **Add anonymization**: Anonymize a dataset while preserving utility
3. **Build consent management**: Create a consent tracking system
4. **Handle data requests**: Implement GDPR data subject request handling
