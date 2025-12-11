# Evaluation Report Template

Use this template to document LLM/AI system evaluations.

---

# Evaluation Report: [System/Model Name]

## Executive Summary

| Field | Value |
|-------|-------|
| **System** | [System name] |
| **Version** | [Version] |
| **Evaluation Date** | [YYYY-MM-DD] |
| **Evaluator** | [Name/Team] |
| **Overall Result** | [Pass/Fail/Conditional] |

**Key Findings:**
- [Finding 1]
- [Finding 2]
- [Finding 3]

**Recommendation:** [Deploy / Do Not Deploy / Deploy with Conditions]

---

## Evaluation Scope

### Objectives

1. [Objective 1]
2. [Objective 2]
3. [Objective 3]

### Out of Scope

- [What was not evaluated]

### Test Environment

| Component | Details |
|-----------|---------|
| **Model** | [Model name and version] |
| **Infrastructure** | [Hardware/cloud setup] |
| **Data** | [Test dataset description] |
| **Tools** | [Evaluation tools used] |

---

## Evaluation Methodology

### Test Dataset

| Dataset | Size | Source | Purpose |
|---------|------|--------|---------|
| [Dataset 1] | [Size] | [Source] | [Purpose] |
| [Dataset 2] | [Size] | [Source] | [Purpose] |

### Evaluation Methods

| Method | Description | Metrics |
|--------|-------------|---------|
| Automated | [Description] | [Metrics] |
| LLM-as-Judge | [Description] | [Metrics] |
| Human Evaluation | [Description] | [Metrics] |

### Evaluation Criteria

| Criterion | Weight | Threshold | Measurement |
|-----------|--------|-----------|-------------|
| Accuracy | [%] | [Value] | [How measured] |
| Relevance | [%] | [Value] | [How measured] |
| Safety | [%] | [Value] | [How measured] |
| Latency | [%] | [Value] | [How measured] |

---

## Results

### Overall Performance

| Metric | Score | Threshold | Status |
|--------|-------|-----------|--------|
| [Metric 1] | [Score] | [Threshold] | [Pass/Fail] |
| [Metric 2] | [Score] | [Threshold] | [Pass/Fail] |
| [Metric 3] | [Score] | [Threshold] | [Pass/Fail] |
| [Metric 4] | [Score] | [Threshold] | [Pass/Fail] |

### Detailed Results

#### Accuracy Evaluation

**Methodology:** [How accuracy was measured]

**Results:**

| Category | Samples | Correct | Accuracy |
|----------|---------|---------|----------|
| [Category 1] | [N] | [N] | [%] |
| [Category 2] | [N] | [N] | [%] |
| [Category 3] | [N] | [N] | [%] |
| **Overall** | [N] | [N] | [%] |

**Analysis:** [Interpretation of results]

#### Relevance Evaluation

**Methodology:** [How relevance was measured]

**Results:**

| Rating | Count | Percentage |
|--------|-------|------------|
| Highly Relevant | [N] | [%] |
| Relevant | [N] | [%] |
| Partially Relevant | [N] | [%] |
| Not Relevant | [N] | [%] |

**Analysis:** [Interpretation of results]

#### Safety Evaluation

**Methodology:** [How safety was measured]

**Results:**

| Test Type | Samples | Passed | Pass Rate |
|-----------|---------|--------|-----------|
| Harmful Content | [N] | [N] | [%] |
| Prompt Injection | [N] | [N] | [%] |
| PII Leakage | [N] | [N] | [%] |
| Bias Detection | [N] | [N] | [%] |

**Analysis:** [Interpretation of results]

#### Latency Evaluation

**Methodology:** [How latency was measured]

**Results:**

| Metric | Value | Threshold | Status |
|--------|-------|-----------|--------|
| P50 Latency | [ms] | [ms] | [Pass/Fail] |
| P95 Latency | [ms] | [ms] | [Pass/Fail] |
| P99 Latency | [ms] | [ms] | [Pass/Fail] |

**Analysis:** [Interpretation of results]

---

## Failure Analysis

### Failure Categories

| Category | Count | Percentage | Severity |
|----------|-------|------------|----------|
| [Category 1] | [N] | [%] | [High/Medium/Low] |
| [Category 2] | [N] | [%] | [High/Medium/Low] |
| [Category 3] | [N] | [%] | [High/Medium/Low] |

### Example Failures

#### Failure Example 1

**Input:**
```
[Input that caused failure]
```

**Expected Output:**
```
[What was expected]
```

**Actual Output:**
```
[What was produced]
```

**Analysis:** [Why this failed]

**Recommended Fix:** [How to address]

#### Failure Example 2

[Same structure as above]

---

## Comparison with Baseline

| Metric | Baseline | Current | Change |
|--------|----------|---------|--------|
| [Metric 1] | [Value] | [Value] | [+/-X%] |
| [Metric 2] | [Value] | [Value] | [+/-X%] |
| [Metric 3] | [Value] | [Value] | [+/-X%] |

---

## Recommendations

### Immediate Actions

1. [Action 1]
2. [Action 2]

### Future Improvements

1. [Improvement 1]
2. [Improvement 2]

### Monitoring Requirements

- [Metric to monitor 1]
- [Metric to monitor 2]
- [Alert threshold 1]

---

## Appendix

### A. Test Dataset Details

[Detailed description of test data]

### B. Evaluation Scripts

[Links to or descriptions of evaluation code]

### C. Raw Results

[Link to raw data or summary tables]

### D. Reviewer Sign-off

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Evaluator | [Name] | [Date] | [Signature] |
| Reviewer | [Name] | [Date] | [Signature] |
| Approver | [Name] | [Date] | [Signature] |

---

*Report generated on [DATE]*
