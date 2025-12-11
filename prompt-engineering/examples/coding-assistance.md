# Coding Assistance Prompts

Practical prompts for code generation, review, and debugging.

## Code Generation

### Function Generation

```
Write a {language} function that:

Purpose: {description}

Inputs:
{inputs}

Output:
{output}

Requirements:
- Include type hints/annotations
- Add docstring with examples
- Handle edge cases: {edge_cases}
- Follow {style_guide} style guide

Write the function:
```

**Example Input**:
```
language: Python
description: Validates an email address format
inputs: email (string) - the email address to validate
output: boolean - True if valid, False otherwise
edge_cases: empty string, None, missing @ symbol, multiple @ symbols
style_guide: PEP 8
```

**Example Output**:
```python
import re
from typing import Optional

def validate_email(email: Optional[str]) -> bool:
    """
    Validate an email address format.
    
    Args:
        email: The email address to validate.
        
    Returns:
        True if the email format is valid, False otherwise.
        
    Examples:
        >>> validate_email("user@example.com")
        True
        >>> validate_email("invalid-email")
        False
        >>> validate_email(None)
        False
        >>> validate_email("")
        False
    """
    if not email or not isinstance(email, str):
        return False
    
    # RFC 5322 compliant email regex (simplified)
    pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    
    return bool(re.match(pattern, email))
```

### Class Generation

```
Create a {language} class for:

Class name: {class_name}
Purpose: {purpose}

Attributes:
{attributes}

Methods needed:
{methods}

Requirements:
- Include proper initialization
- Add type hints
- Include docstrings
- Implement {patterns} patterns if applicable

Write the complete class:
```

### API Endpoint

```
Write a {framework} API endpoint that:

Endpoint: {method} {path}
Purpose: {purpose}

Request body/parameters:
{request_spec}

Response:
{response_spec}

Requirements:
- Input validation
- Error handling
- Appropriate status codes
- Authentication: {auth_type}

Write the endpoint code:
```

## Code Review

### Comprehensive Review

```
Review this code for quality and best practices:

```{language}
{code}
```

Evaluate:
1. **Correctness**: Does it work as intended?
2. **Readability**: Is it easy to understand?
3. **Maintainability**: Is it easy to modify?
4. **Performance**: Are there efficiency issues?
5. **Security**: Are there vulnerabilities?
6. **Testing**: Is it testable? What tests are needed?

For each issue found:
- Severity: critical / major / minor / suggestion
- Location: line number or section
- Problem: what's wrong
- Solution: how to fix it

Provide an overall assessment and prioritized recommendations.
```

### Security Review

```
Perform a security review of this code:

```{language}
{code}
```

Check for:
1. Injection vulnerabilities (SQL, command, etc.)
2. Authentication/authorization issues
3. Data exposure risks
4. Input validation gaps
5. Cryptographic weaknesses
6. Error handling that leaks information
7. Dependency vulnerabilities

For each finding:
- Severity: critical / high / medium / low
- Vulnerability type
- Location in code
- Exploitation scenario
- Recommended fix

Provide a security summary and remediation priority.
```

### Performance Review

```
Review this code for performance:

```{language}
{code}
```

Context: {context} (e.g., "called 1000x per second", "processes large files")

Analyze:
1. Time complexity of key operations
2. Space complexity
3. Unnecessary operations
4. Caching opportunities
5. I/O bottlenecks
6. Memory leaks or excessive allocation

For each issue:
- Impact: high / medium / low
- Current behavior
- Suggested optimization
- Expected improvement

Provide optimized version if significant improvements are possible.
```

## Debugging

### Debug This Code

```
This code has a bug. Help me find and fix it.

Code:
```{language}
{code}
```

Expected behavior: {expected}
Actual behavior: {actual}
Error message (if any): {error}

Steps to debug:
1. Identify the likely cause
2. Explain why the bug occurs
3. Provide the fix
4. Explain how to prevent similar bugs
```

### Explain This Error

```
Explain this error and how to fix it:

Error message:
"""
{error_message}
"""

Code that caused it:
```{language}
{code}
```

Provide:
1. What the error means in plain language
2. Why it occurred in this specific code
3. How to fix it (with code)
4. How to prevent it in the future
```

## Code Explanation

### Explain Code

```
Explain what this code does:

```{language}
{code}
```

Provide:
1. High-level summary (1-2 sentences)
2. Step-by-step walkthrough
3. Key concepts used
4. Input/output description
5. Any notable patterns or techniques

Explain at a level appropriate for: {audience} (beginner / intermediate / advanced)
```

### Add Comments

```
Add clear, helpful comments to this code:

```{language}
{code}
```

Guidelines:
- Explain WHY, not just WHAT
- Comment complex logic
- Add docstrings to functions/classes
- Note any assumptions or edge cases
- Don't over-comment obvious code

Return the commented code:
```

## Refactoring

### Refactor for Readability

```
Refactor this code to improve readability:

```{language}
{code}
```

Focus on:
- Meaningful variable/function names
- Breaking up long functions
- Reducing nesting
- Extracting repeated code
- Improving structure

Provide:
1. Refactored code
2. List of changes made
3. Explanation of why each change improves readability
```

### Refactor for Patterns

```
Refactor this code to use appropriate design patterns:

```{language}
{code}
```

Current issues: {issues}
Goals: {goals}

Suggest and implement appropriate patterns. Explain:
1. Which pattern(s) to apply
2. Why they fit this situation
3. The refactored code
4. Benefits of the new structure
```

## Test Generation

### Generate Unit Tests

```
Generate unit tests for this code:

```{language}
{code}
```

Testing framework: {framework}

Include tests for:
1. Happy path (normal operation)
2. Edge cases
3. Error conditions
4. Boundary values

For each test:
- Clear test name describing what's tested
- Arrange-Act-Assert structure
- Comments explaining the test purpose

Generate the test file:
```

### Generate Test Cases

```
Generate test cases for this function:

Function signature: {signature}
Purpose: {purpose}
Constraints: {constraints}

Generate a comprehensive list of test cases covering:
1. Valid inputs (various types)
2. Invalid inputs
3. Edge cases
4. Boundary conditions
5. Error scenarios

Format:
| Test Case | Input | Expected Output | Category |
```

## Documentation

### Generate Docstring

```
Generate a comprehensive docstring for this function:

```{language}
{code}
```

Style: {style} (Google / NumPy / Sphinx / JSDoc)

Include:
- Brief description
- Detailed explanation if complex
- Parameters with types and descriptions
- Return value
- Raises/Exceptions
- Examples
- Notes if applicable
```

### Generate README

```
Generate a README for this code/project:

Code/Project description:
{description}

Key files:
{files}

Include:
1. Project title and description
2. Features
3. Installation instructions
4. Usage examples
5. API reference (if applicable)
6. Contributing guidelines
7. License

Format in Markdown:
```
