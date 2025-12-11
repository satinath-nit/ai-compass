# Code Generation Pattern

Use this pattern for generating, reviewing, and explaining code.

## Code Generation Template

```
Write a {language} function that {description}.

Requirements:
{requirements}

The function should:
- Input: {input_description}
- Output: {output_description}
- Handle edge cases: {edge_cases}

Include:
- Type hints (if applicable)
- Docstring
- Example usage
```

## Code Review Template

```
Review this {language} code for:
1. Correctness: Does it do what it's supposed to?
2. Readability: Is it easy to understand?
3. Performance: Are there efficiency concerns?
4. Security: Are there any vulnerabilities?
5. Best practices: Does it follow {language} conventions?

Code:
```{language}
{code}
```

Provide:
- Summary (1-2 sentences)
- Issues found (with line numbers)
- Suggested improvements
- Improved code (if significant changes needed)
```

## Code Explanation Template

```
Explain this code to someone who {audience_level}.

Code:
```{language}
{code}
```

Explain:
1. What the code does (high-level)
2. How it works (step by step)
3. Key concepts used
4. Any tricky or non-obvious parts
```

## Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `{language}` | Programming language | "Python", "JavaScript", "Go" |
| `{description}` | What the code should do | "calculates the nth Fibonacci number" |
| `{requirements}` | Specific requirements | "Use recursion with memoization" |
| `{audience_level}` | Reader's experience | "knows basic Python but not decorators" |

## Examples

### Function Generation

```
Write a Python function that validates email addresses.

Requirements:
- Use regex for validation
- Check for common invalid patterns
- Return a tuple of (is_valid: bool, error_message: str | None)

Handle these cases:
- Missing @ symbol
- Invalid domain format
- Empty string input
- None input

Include type hints and docstring.
```

### API Endpoint Generation

```
Write a FastAPI endpoint that:
- Accepts POST requests at /users
- Validates user registration data
- Returns appropriate HTTP status codes
- Handles errors gracefully

User data schema:
- email: required, valid email format
- password: required, min 8 chars, must contain number
- name: required, 2-50 chars

Include:
- Pydantic models for request/response
- Input validation
- Error handling
- Example curl command in comments
```

### Bug Fix

```
This code has a bug. Find and fix it.

Expected behavior: {expected}
Actual behavior: {actual}

Code:
```python
def calculate_average(numbers):
    total = 0
    for num in numbers:
        total += num
    return total / len(numbers)
```

Provide:
1. What the bug is
2. Why it occurs
3. Fixed code
4. Test cases that would catch this bug
```

### Code Conversion

```
Convert this Python code to JavaScript (Node.js):

```python
import asyncio
import aiohttp

async def fetch_data(urls):
    async with aiohttp.ClientSession() as session:
        tasks = [session.get(url) for url in urls]
        responses = await asyncio.gather(*tasks)
        return [await r.json() for r in responses]
```

Requirements:
- Use modern JavaScript (ES6+)
- Use async/await
- Use fetch or axios
- Maintain the same functionality
- Add error handling
```

### Test Generation

```
Generate unit tests for this function:

```python
def parse_date(date_string: str) -> datetime:
    """Parse a date string in various formats."""
    formats = ["%Y-%m-%d", "%d/%m/%Y", "%m-%d-%Y", "%B %d, %Y"]
    for fmt in formats:
        try:
            return datetime.strptime(date_string, fmt)
        except ValueError:
            continue
    raise ValueError(f"Unable to parse date: {date_string}")
```

Generate pytest tests covering:
- Happy path for each format
- Edge cases (empty string, None, whitespace)
- Invalid formats
- Boundary dates

Use pytest fixtures where appropriate.
```

### Refactoring

```
Refactor this code to improve readability and maintainability:

```python
def p(d):
    r = []
    for i in d:
        if i['t'] == 'A':
            if i['v'] > 100:
                r.append({'n': i['n'], 's': 'high'})
            else:
                r.append({'n': i['n'], 's': 'low'})
        elif i['t'] == 'B':
            if i['v'] > 50:
                r.append({'n': i['n'], 's': 'high'})
            else:
                r.append({'n': i['n'], 's': 'low'})
    return r
```

Improvements to make:
- Meaningful variable names
- Extract magic numbers to constants
- Add type hints
- Add docstring
- Consider using dataclasses or named tuples
- Simplify logic if possible
```

## Tips

1. **Specify the language and version**: "Python 3.10+" vs just "Python"
2. **Include context**: What's this code for? What system is it part of?
3. **Define constraints**: Performance requirements, dependencies allowed
4. **Request tests**: Ask for test cases alongside the code
5. **Specify style**: PEP 8, Google style guide, etc.

## Variations

### With Architecture Context

```
Write a function for our e-commerce system.

System context:
- Microservices architecture
- PostgreSQL database
- Redis for caching
- RabbitMQ for messaging

Function requirements:
{requirements}

Consider:
- How this fits with existing services
- Caching strategy
- Error handling and retries
- Logging
```

### Incremental Development

```
Let's build this feature step by step.

Step 1: Write the basic function signature and docstring
Step 2: Implement the core logic
Step 3: Add error handling
Step 4: Add logging
Step 5: Write tests

Start with Step 1:
{requirements}
```

### Code with Explanation

```
Write the code and explain your design decisions.

Requirements: {requirements}

Format:
1. Code
2. Design decisions (why you chose this approach)
3. Trade-offs (what alternatives you considered)
4. Potential improvements (for future iterations)
```
