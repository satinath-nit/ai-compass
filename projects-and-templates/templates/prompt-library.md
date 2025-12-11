# Prompt Library Template

Use this template to organize and document your prompt library for consistent, high-quality LLM interactions.

---

# Prompt Library: [Project/Team Name]

## Overview

| Field | Value |
|-------|-------|
| **Project** | [Project name] |
| **Owner** | [Team/Person] |
| **Last Updated** | [YYYY-MM-DD] |
| **Default Model** | [e.g., GPT-4o] |

---

## Prompt Categories

- [Category 1](#category-1)
- [Category 2](#category-2)
- [Category 3](#category-3)

---

## Category 1: [Name]

### Prompt 1.1: [Prompt Name]

**Purpose:** [What this prompt does]

**Model:** [Recommended model]

**Temperature:** [e.g., 0.7]

**System Prompt:**
```
[System prompt content]
```

**User Prompt Template:**
```
[User prompt with {{variables}}]
```

**Variables:**

| Variable | Type | Description | Example |
|----------|------|-------------|---------|
| `{{variable1}}` | string | [Description] | [Example] |
| `{{variable2}}` | string | [Description] | [Example] |

**Example Input:**
```
[Complete example with filled variables]
```

**Example Output:**
```
[Expected output]
```

**Notes:**
- [Important consideration 1]
- [Important consideration 2]

---

### Prompt 1.2: [Prompt Name]

**Purpose:** [What this prompt does]

**Model:** [Recommended model]

**Temperature:** [e.g., 0.3]

**System Prompt:**
```
[System prompt content]
```

**User Prompt Template:**
```
[User prompt with {{variables}}]
```

**Variables:**

| Variable | Type | Description | Example |
|----------|------|-------------|---------|
| `{{variable1}}` | string | [Description] | [Example] |

**Example Input:**
```
[Complete example]
```

**Example Output:**
```
[Expected output]
```

---

## Category 2: [Name]

### Prompt 2.1: [Prompt Name]

[Follow same structure as above]

---

## Prompt Versioning

| Prompt ID | Version | Date | Changes | Author |
|-----------|---------|------|---------|--------|
| 1.1 | 1.0 | YYYY-MM-DD | Initial | [Name] |
| 1.1 | 1.1 | YYYY-MM-DD | [Changes] | [Name] |
| 1.2 | 1.0 | YYYY-MM-DD | Initial | [Name] |

---

## Best Practices

### Do's
- [Best practice 1]
- [Best practice 2]
- [Best practice 3]

### Don'ts
- [Anti-pattern 1]
- [Anti-pattern 2]
- [Anti-pattern 3]

---

## Testing Checklist

Before deploying a new prompt:

- [ ] Tested with edge cases
- [ ] Verified output format consistency
- [ ] Checked for prompt injection vulnerabilities
- [ ] Validated with multiple examples
- [ ] Reviewed by team member
- [ ] Added to version control
- [ ] Updated documentation

---

## Prompt Template

Use this template when adding new prompts:

```markdown
### Prompt X.X: [Name]

**Purpose:** [Description]

**Model:** [Model name]

**Temperature:** [Value]

**System Prompt:**
\`\`\`
[Content]
\`\`\`

**User Prompt Template:**
\`\`\`
[Content with {{variables}}]
\`\`\`

**Variables:**

| Variable | Type | Description | Example |
|----------|------|-------------|---------|
| `{{var}}` | type | desc | example |

**Example Input:**
\`\`\`
[Example]
\`\`\`

**Example Output:**
\`\`\`
[Example]
\`\`\`

**Notes:**
- [Notes]
```

---

## Code Integration

### Python Example

```python
from string import Template

PROMPTS = {
    "prompt_1_1": {
        "system": "You are a helpful assistant...",
        "user": Template("Analyze the following: $input"),
        "model": "gpt-4o",
        "temperature": 0.7
    }
}

def get_prompt(prompt_id: str, **kwargs) -> dict:
    prompt = PROMPTS[prompt_id]
    return {
        "system": prompt["system"],
        "user": prompt["user"].substitute(**kwargs),
        "model": prompt["model"],
        "temperature": prompt["temperature"]
    }

# Usage
prompt = get_prompt("prompt_1_1", input="Some text to analyze")
```

### TypeScript Example

```typescript
interface PromptConfig {
  system: string;
  user: string;
  model: string;
  temperature: number;
}

const PROMPTS: Record<string, PromptConfig> = {
  prompt_1_1: {
    system: "You are a helpful assistant...",
    user: "Analyze the following: {{input}}",
    model: "gpt-4o",
    temperature: 0.7
  }
};

function getPrompt(promptId: string, variables: Record<string, string>): PromptConfig {
  const prompt = PROMPTS[promptId];
  let userPrompt = prompt.user;
  
  for (const [key, value] of Object.entries(variables)) {
    userPrompt = userPrompt.replace(`{{${key}}}`, value);
  }
  
  return { ...prompt, user: userPrompt };
}
```

---

*Last updated: [DATE]*
