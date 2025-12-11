# Incident Postmortem Template

Use this template to document AI/ML system incidents and learnings.

---

# Incident Postmortem: [Incident Title]

## Incident Summary

| Field | Value |
|-------|-------|
| **Incident ID** | [INC-XXXX] |
| **Date** | [YYYY-MM-DD] |
| **Duration** | [X hours Y minutes] |
| **Severity** | [P1/P2/P3/P4] |
| **Status** | [Resolved/Ongoing] |
| **Owner** | [Name] |
| **Affected Systems** | [System names] |
| **Affected Users** | [Number/Percentage] |

### One-Line Summary

[Brief description of what happened]

### Impact

- **User Impact:** [How users were affected]
- **Business Impact:** [Revenue, reputation, etc.]
- **Data Impact:** [Any data loss or corruption]

---

## Timeline

All times in [UTC/Local Timezone]

| Time | Event |
|------|-------|
| HH:MM | [First indication of problem] |
| HH:MM | [Alert triggered / User report] |
| HH:MM | [Investigation started] |
| HH:MM | [Root cause identified] |
| HH:MM | [Mitigation applied] |
| HH:MM | [Service restored] |
| HH:MM | [Incident closed] |

---

## Root Cause Analysis

### What Happened

[Detailed description of the incident]

### Root Cause

[The underlying cause of the incident]

### Contributing Factors

1. [Factor 1]
2. [Factor 2]
3. [Factor 3]

### Why Detection Was Delayed (if applicable)

[Why the issue wasn't caught earlier]

---

## AI/ML Specific Analysis

### Model Behavior

| Aspect | Expected | Actual |
|--------|----------|--------|
| Output Quality | [Expected] | [Actual] |
| Latency | [Expected] | [Actual] |
| Error Rate | [Expected] | [Actual] |

### Data Issues

- **Training Data:** [Any issues with training data]
- **Input Data:** [Any issues with production input data]
- **Data Drift:** [Evidence of distribution shift]

### Model Drift

- **Performance Degradation:** [Metrics showing degradation]
- **Drift Detection:** [Was drift detected? When?]
- **Comparison to Baseline:** [How current performance compares]

### Prompt/Configuration Issues

- **Prompt Changes:** [Any recent prompt changes]
- **Configuration Changes:** [Any recent config changes]
- **Model Version:** [Was the correct model version deployed]

---

## Response

### Detection

- **How Detected:** [Alert/User report/Monitoring]
- **Time to Detection:** [Duration]
- **Detection Gaps:** [What could have detected this sooner]

### Mitigation

- **Immediate Actions:** [What was done to stop the bleeding]
- **Rollback:** [Was rollback performed? To what version?]
- **Workarounds:** [Any temporary fixes]

### Resolution

- **Permanent Fix:** [What was the permanent solution]
- **Verification:** [How was the fix verified]

---

## Lessons Learned

### What Went Well

1. [Positive aspect 1]
2. [Positive aspect 2]
3. [Positive aspect 3]

### What Went Poorly

1. [Issue 1]
2. [Issue 2]
3. [Issue 3]

### Where We Got Lucky

1. [Lucky break 1]
2. [Lucky break 2]

---

## Action Items

### Immediate (This Week)

| Action | Owner | Due Date | Status |
|--------|-------|----------|--------|
| [Action 1] | [Name] | [Date] | [Status] |
| [Action 2] | [Name] | [Date] | [Status] |

### Short-term (This Month)

| Action | Owner | Due Date | Status |
|--------|-------|----------|--------|
| [Action 1] | [Name] | [Date] | [Status] |
| [Action 2] | [Name] | [Date] | [Status] |

### Long-term (This Quarter)

| Action | Owner | Due Date | Status |
|--------|-------|----------|--------|
| [Action 1] | [Name] | [Date] | [Status] |
| [Action 2] | [Name] | [Date] | [Status] |

---

## Prevention

### Monitoring Improvements

- [New alert 1]
- [New dashboard 1]
- [New metric 1]

### Testing Improvements

- [New test 1]
- [New evaluation 1]

### Process Improvements

- [Process change 1]
- [Process change 2]

### Documentation Updates

- [Doc update 1]
- [Runbook update 1]

---

## Appendix

### A. Supporting Data

[Charts, logs, metrics screenshots]

### B. Related Incidents

| Incident ID | Date | Similarity |
|-------------|------|------------|
| [INC-XXXX] | [Date] | [How related] |

### C. References

- [Link to monitoring dashboard]
- [Link to relevant documentation]
- [Link to code changes]

---

## Sign-off

| Role | Name | Date |
|------|------|------|
| Incident Owner | [Name] | [Date] |
| Engineering Lead | [Name] | [Date] |
| Product Owner | [Name] | [Date] |

---

*Postmortem completed on [DATE]*

---

## Postmortem Meeting Notes

**Date:** [YYYY-MM-DD]
**Attendees:** [Names]

### Discussion Points

1. [Point 1]
2. [Point 2]

### Decisions Made

1. [Decision 1]
2. [Decision 2]

### Follow-up Required

1. [Follow-up 1]
2. [Follow-up 2]
