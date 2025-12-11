# Code Reviewer

An AI-powered code review assistant that analyzes code for bugs, security issues, and best practices.

## Project Structure

```
code-reviewer/
├── README.md
├── requirements.txt
├── .env.example
├── src/
│   ├── __init__.py
│   ├── reviewer.py
│   ├── analyzers/
│   │   ├── __init__.py
│   │   ├── security.py
│   │   ├── performance.py
│   │   ├── style.py
│   │   └── bugs.py
│   └── formatters/
│       ├── __init__.py
│       ├── markdown.py
│       └── json_formatter.py
└── examples/
    ├── review_file.py
    ├── review_diff.py
    └── github_integration.py
```

## Features

- Multi-aspect code analysis (security, performance, style, bugs)
- Support for multiple languages
- Git diff review
- Severity classification
- Actionable suggestions
- GitHub PR integration

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Review Code

```bash
python examples/review_file.py path/to/your/code.py
```

## Code Overview

### Code Reviewer

```python
from openai import OpenAI
from typing import Literal
from pydantic import BaseModel

class ReviewIssue(BaseModel):
    severity: Literal["critical", "warning", "suggestion"]
    category: Literal["security", "performance", "style", "bug", "maintainability"]
    line_start: int | None
    line_end: int | None
    description: str
    suggestion: str
    code_snippet: str | None

class ReviewResult(BaseModel):
    issues: list[ReviewIssue]
    summary: str
    overall_quality: Literal["excellent", "good", "needs_improvement", "poor"]

class CodeReviewer:
    def __init__(self, api_key: str):
        self.client = OpenAI(api_key=api_key)
    
    def review(self, code: str, language: str = "python") -> ReviewResult:
        prompt = f"""Review the following {language} code for:
1. Security vulnerabilities
2. Performance issues
3. Code style and best practices
4. Potential bugs
5. Maintainability concerns

Code:
```{language}
{code}
```

Respond with JSON:
{{
    "issues": [
        {{
            "severity": "critical|warning|suggestion",
            "category": "security|performance|style|bug|maintainability",
            "line_start": <number or null>,
            "line_end": <number or null>,
            "description": "what the issue is",
            "suggestion": "how to fix it",
            "code_snippet": "relevant code or null"
        }}
    ],
    "summary": "overall assessment",
    "overall_quality": "excellent|good|needs_improvement|poor"
}}"""
        
        response = self.client.chat.completions.create(
            model="gpt-4o",
            messages=[{"role": "user", "content": prompt}],
            response_format={"type": "json_object"}
        )
        
        result = json.loads(response.choices[0].message.content)
        return ReviewResult(**result)
    
    def review_diff(self, diff: str, context: str = "") -> ReviewResult:
        prompt = f"""Review this code diff for potential issues.
Focus on the changes being made.

{f"Context about the codebase: {context}" if context else ""}

Diff:
```diff
{diff}
```

Respond with JSON containing issues found in the changed code."""
        
        response = self.client.chat.completions.create(
            model="gpt-4o",
            messages=[{"role": "user", "content": prompt}],
            response_format={"type": "json_object"}
        )
        
        result = json.loads(response.choices[0].message.content)
        return ReviewResult(**result)
```

### Specialized Analyzers

```python
class SecurityAnalyzer:
    SECURITY_PROMPT = """Analyze this code specifically for security vulnerabilities:
- SQL injection
- XSS vulnerabilities
- Hardcoded secrets
- Insecure deserialization
- Path traversal
- Command injection
- Insecure cryptography
- Authentication/authorization issues

Code:
```{language}
{code}
```

Return JSON with security issues only."""

    def analyze(self, code: str, language: str) -> list[ReviewIssue]:
        # Implementation similar to main reviewer
        pass

class PerformanceAnalyzer:
    PERFORMANCE_PROMPT = """Analyze this code for performance issues:
- N+1 queries
- Unnecessary loops
- Memory leaks
- Inefficient algorithms
- Missing caching opportunities
- Blocking operations
- Resource cleanup

Code:
```{language}
{code}
```

Return JSON with performance issues only."""

    def analyze(self, code: str, language: str) -> list[ReviewIssue]:
        pass
```

### Output Formatters

```python
class MarkdownFormatter:
    def format(self, result: ReviewResult) -> str:
        output = f"# Code Review Report\n\n"
        output += f"**Overall Quality:** {result.overall_quality}\n\n"
        output += f"## Summary\n{result.summary}\n\n"
        
        if result.issues:
            output += "## Issues Found\n\n"
            
            # Group by severity
            critical = [i for i in result.issues if i.severity == "critical"]
            warnings = [i for i in result.issues if i.severity == "warning"]
            suggestions = [i for i in result.issues if i.severity == "suggestion"]
            
            if critical:
                output += "### Critical\n"
                for issue in critical:
                    output += self._format_issue(issue)
            
            if warnings:
                output += "### Warnings\n"
                for issue in warnings:
                    output += self._format_issue(issue)
            
            if suggestions:
                output += "### Suggestions\n"
                for issue in suggestions:
                    output += self._format_issue(issue)
        
        return output
    
    def _format_issue(self, issue: ReviewIssue) -> str:
        location = f"Lines {issue.line_start}-{issue.line_end}" if issue.line_start else "General"
        return f"""
**[{issue.category.upper()}]** {issue.description}
- Location: {location}
- Suggestion: {issue.suggestion}
{f"```\n{issue.code_snippet}\n```" if issue.code_snippet else ""}
"""
```

### Example Usage

```python
reviewer = CodeReviewer(api_key=os.getenv("OPENAI_API_KEY"))

# Review a file
with open("my_code.py") as f:
    code = f.read()

result = reviewer.review(code, language="python")

# Print formatted output
formatter = MarkdownFormatter()
print(formatter.format(result))

# Review a git diff
import subprocess
diff = subprocess.check_output(["git", "diff", "HEAD~1"]).decode()
result = reviewer.review_diff(diff)
```

## GitHub Integration

```python
import requests

class GitHubReviewer:
    def __init__(self, github_token: str, reviewer: CodeReviewer):
        self.token = github_token
        self.reviewer = reviewer
        self.headers = {"Authorization": f"token {github_token}"}
    
    def review_pr(self, owner: str, repo: str, pr_number: int):
        # Get PR diff
        url = f"https://api.github.com/repos/{owner}/{repo}/pulls/{pr_number}"
        response = requests.get(url, headers={**self.headers, "Accept": "application/vnd.github.v3.diff"})
        diff = response.text
        
        # Review the diff
        result = self.reviewer.review_diff(diff)
        
        # Post comments
        for issue in result.issues:
            if issue.line_start:
                self._post_line_comment(owner, repo, pr_number, issue)
            else:
                self._post_general_comment(owner, repo, pr_number, issue)
    
    def _post_line_comment(self, owner, repo, pr_number, issue):
        # Post inline comment on specific line
        pass
    
    def _post_general_comment(self, owner, repo, pr_number, issue):
        # Post general PR comment
        pass
```

## Exercises

1. **Add language-specific rules**: Create specialized prompts for different languages
2. **Implement caching**: Cache reviews for unchanged code
3. **Add CI integration**: Create a GitHub Action for automatic reviews
4. **Build comparison mode**: Compare code quality before/after changes

## Next Steps

- [Multi-Agent System](../multi-agent-system/) - Create specialized review agents
- [Production RAG](../production-rag/) - Add codebase context to reviews
