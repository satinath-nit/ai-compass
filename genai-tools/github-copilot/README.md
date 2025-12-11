# GitHub Copilot

GitHub Copilot is an AI pair programmer that provides code suggestions directly in your IDE. It's trained on public code repositories and can help with code completion, generation, and explanation.

## Setup

### Prerequisites

- GitHub account with Copilot subscription (individual, business, or enterprise)
- Supported IDE (VS Code, JetBrains IDEs, Neovim, Visual Studio)

### Installation (VS Code)

1. Open VS Code
2. Go to Extensions (Ctrl+Shift+X / Cmd+Shift+X)
3. Search for "GitHub Copilot"
4. Install the extension
5. Sign in with your GitHub account
6. Also install "GitHub Copilot Chat" for conversational features

### Installation (JetBrains)

1. Open Settings/Preferences
2. Go to Plugins
3. Search for "GitHub Copilot"
4. Install and restart the IDE
5. Sign in with your GitHub account

## Core Features

### Inline Suggestions

Copilot suggests code as you type. Suggestions appear as gray "ghost text."

**Keyboard shortcuts (VS Code):**
- `Tab`: Accept suggestion
- `Esc`: Dismiss suggestion
- `Alt+]` / `Option+]`: Next suggestion
- `Alt+[` / `Option+[`: Previous suggestion
- `Ctrl+Enter`: Open Copilot completions panel

### Copilot Chat

Conversational interface for asking questions and getting help.

**Open Chat:**
- `Ctrl+Shift+I` / `Cmd+Shift+I`: Open chat panel
- `Ctrl+I` / `Cmd+I`: Inline chat (in editor)

**Chat Commands:**
- `/explain`: Explain selected code
- `/fix`: Suggest fixes for problems
- `/tests`: Generate tests for selected code
- `/doc`: Generate documentation
- `@workspace`: Ask about your entire codebase

## Effective Usage Patterns

### 1. Write Descriptive Comments

Copilot uses comments to understand intent.

```python
# Function to calculate compound interest
# Parameters: principal, rate (annual), time (years), n (compounds per year)
# Returns: final amount after compound interest
def calculate_compound_interest(principal, rate, time, n):
    # Copilot will suggest the implementation
```

### 2. Start with Function Signatures

Define the function signature and let Copilot fill in the body.

```python
def merge_sorted_arrays(arr1: List[int], arr2: List[int]) -> List[int]:
    """Merge two sorted arrays into a single sorted array."""
    # Copilot suggests implementation
```

### 3. Use Meaningful Names

Good variable and function names help Copilot understand context.

```python
# Good - Copilot understands the intent
def validate_email_address(email: str) -> bool:

# Less helpful - vague naming
def check(s: str) -> bool:
```

### 4. Provide Examples in Comments

```python
# Parse a date string in format "YYYY-MM-DD" or "MM/DD/YYYY"
# Examples:
#   parse_date("2024-03-15") -> datetime(2024, 3, 15)
#   parse_date("03/15/2024") -> datetime(2024, 3, 15)
def parse_date(date_string: str) -> datetime:
```

### 5. Use Chat for Complex Tasks

For multi-step or complex tasks, use Copilot Chat instead of inline suggestions.

```
@workspace How do I add authentication to this Express app? 
I want to use JWT tokens with refresh token rotation.
```

## Common Workflows

### Generating Tests

1. Select the function you want to test
2. Open inline chat (`Ctrl+I`)
3. Type `/tests` or "Write unit tests for this function"
4. Review and adjust the generated tests

```python
# Select this function, then use /tests
def fibonacci(n: int) -> int:
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)
```

### Explaining Code

1. Select unfamiliar code
2. Use `/explain` in chat
3. Ask follow-up questions as needed

### Refactoring

1. Select code to refactor
2. Use inline chat: "Refactor this to use list comprehension"
3. Or: "Make this more readable"
4. Review changes before accepting

### Documentation

1. Place cursor above function
2. Type `"""` (Python) or `/**` (JavaScript)
3. Copilot suggests docstring/JSDoc
4. Or use `/doc` command in chat

### Debugging

1. Select problematic code
2. Use `/fix` or describe the issue in chat
3. "This function returns wrong results when input is empty"

## Best Practices

### Do's

1. **Review all suggestions**: Don't blindly accept code
2. **Test generated code**: Copilot can produce bugs
3. **Use as a starting point**: Modify suggestions to fit your needs
4. **Learn from suggestions**: Understand why code works
5. **Provide context**: Comments and good naming help

### Don'ts

1. **Don't share secrets**: Avoid typing API keys or passwords
2. **Don't trust blindly**: Verify logic and security
3. **Don't skip understanding**: Know what the code does
4. **Don't ignore warnings**: If something looks wrong, it probably is

## Customization

### Settings (VS Code)

```json
{
  // Enable/disable Copilot
  "github.copilot.enable": {
    "*": true,
    "markdown": false,
    "plaintext": false
  },
  
  // Inline suggestions
  "github.copilot.inlineSuggest.enable": true,
  
  // Editor settings that help Copilot
  "editor.inlineSuggest.enabled": true
}
```

### Keyboard Shortcuts

Customize shortcuts in VS Code:
1. Open Keyboard Shortcuts (Ctrl+K Ctrl+S)
2. Search for "Copilot"
3. Modify as needed

## Troubleshooting

### Suggestions Not Appearing

1. Check if Copilot is enabled (look for icon in status bar)
2. Verify your subscription is active
3. Check if the file type is supported
4. Try restarting the extension

### Poor Quality Suggestions

1. Add more context (comments, function signatures)
2. Use more descriptive names
3. Try rephrasing your comment
4. Use Chat for complex tasks

### Rate Limiting

If you hit rate limits:
1. Wait a few minutes
2. Reduce frequency of requests
3. Use suggestions more selectively

## Copilot for Specific Languages

### Python

```python
# Copilot works well with type hints
def process_data(
    data: List[Dict[str, Any]],
    filter_key: str,
    filter_value: Any
) -> List[Dict[str, Any]]:
    """Filter data by key-value pair."""
    # Copilot suggests: return [item for item in data if item.get(filter_key) == filter_value]
```

### JavaScript/TypeScript

```typescript
// TypeScript types help Copilot understand intent
interface User {
  id: string;
  name: string;
  email: string;
  createdAt: Date;
}

// Copilot can generate implementations based on types
function createUser(name: string, email: string): User {
  // Copilot suggests implementation
}
```

### SQL

```sql
-- Get all orders from the last 30 days with customer info
-- Include order total and item count
SELECT 
  -- Copilot suggests the columns and joins
```

## Tips for Maximum Productivity

1. **Learn the shortcuts**: Muscle memory speeds up workflow
2. **Use Chat for exploration**: Ask "what's the best way to..."
3. **Combine with other tools**: Use Copilot alongside linters, formatters
4. **Build prompt templates**: Develop standard comment patterns
5. **Stay updated**: New features are added regularly

## Further Reading

- [GitHub Copilot Documentation](https://docs.github.com/en/copilot)
- [VS Code Copilot Extension](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot)
- [Copilot Best Practices](https://github.blog/developer-skills/github/how-to-use-github-copilot-in-your-ide-tips-tricks-and-best-practices/)
