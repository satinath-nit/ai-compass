# Designing Tools for AI Agents

Tools are the interface between AI agents and the world. Well-designed tools make agents more capable and reliable. This guide covers best practices for designing, implementing, and testing agent tools.

## Tool Anatomy

A tool consists of:

1. **Name**: Clear, action-oriented identifier
2. **Description**: What the tool does and when to use it
3. **Parameters**: Inputs the tool accepts
4. **Return Value**: What the tool outputs
5. **Implementation**: The actual functionality

```python
# Example tool definition
{
    "name": "search_documents",
    "description": "Search internal documents for information. Use when you need to find specific information from company documentation.",
    "parameters": {
        "type": "object",
        "properties": {
            "query": {
                "type": "string",
                "description": "Search query - be specific and use relevant keywords"
            },
            "max_results": {
                "type": "integer",
                "description": "Maximum number of results to return",
                "default": 5
            }
        },
        "required": ["query"]
    }
}
```

## Naming Conventions

Good tool names are:
- **Action-oriented**: Start with a verb (search, create, get, update, delete)
- **Specific**: Indicate what the tool operates on
- **Consistent**: Follow a pattern across all tools

```python
# Good names
"search_web"
"get_weather"
"create_calendar_event"
"send_email"
"calculate_expression"

# Bad names
"web"           # Not action-oriented
"doStuff"       # Too vague
"searchAndFilter"  # Multiple actions
"tool1"         # Not descriptive
```

## Writing Effective Descriptions

The description is crucial - it's how the LLM decides when to use the tool.

### Description Components

1. **What it does**: Primary function
2. **When to use it**: Situations where this tool is appropriate
3. **When NOT to use it**: Clarify boundaries (optional but helpful)
4. **Important notes**: Limitations or special behaviors

```python
# Good description
{
    "name": "search_web",
    "description": """
    Search the web for current information using a search engine.
    
    Use this tool when you need:
    - Recent news or events
    - Information that may have changed since your training
    - Facts you're not confident about
    
    Do NOT use for:
    - Internal company information (use search_documents instead)
    - Calculations (use calculate instead)
    
    Note: Returns top 5 results with titles and snippets.
    """
}

# Bad description
{
    "name": "search_web",
    "description": "Searches the web"  # Too brief, no guidance
}
```

### Avoiding Ambiguity

When you have similar tools, make distinctions clear:

```python
tools = [
    {
        "name": "search_web",
        "description": "Search the public internet for general information, news, and external resources."
    },
    {
        "name": "search_documents",
        "description": "Search internal company documents, policies, and knowledge base articles."
    },
    {
        "name": "search_code",
        "description": "Search the codebase for functions, classes, and code patterns."
    }
]
```

## Parameter Design

### Required vs Optional

- **Required**: Parameters essential for the tool to function
- **Optional**: Parameters with sensible defaults

```python
{
    "name": "send_email",
    "parameters": {
        "type": "object",
        "properties": {
            "to": {
                "type": "string",
                "description": "Recipient email address"
            },
            "subject": {
                "type": "string",
                "description": "Email subject line"
            },
            "body": {
                "type": "string",
                "description": "Email body content"
            },
            "cc": {
                "type": "array",
                "items": {"type": "string"},
                "description": "CC recipients (optional)"
            },
            "priority": {
                "type": "string",
                "enum": ["low", "normal", "high"],
                "description": "Email priority",
                "default": "normal"
            }
        },
        "required": ["to", "subject", "body"]
    }
}
```

### Parameter Descriptions

Write descriptions that help the LLM provide correct values:

```python
# Good parameter descriptions
{
    "date": {
        "type": "string",
        "description": "Date in YYYY-MM-DD format, e.g., '2024-03-15'"
    },
    "amount": {
        "type": "number",
        "description": "Amount in USD, e.g., 99.99"
    },
    "status": {
        "type": "string",
        "enum": ["pending", "approved", "rejected"],
        "description": "Current status - must be one of: pending, approved, rejected"
    }
}

# Bad parameter descriptions
{
    "date": {
        "type": "string",
        "description": "The date"  # What format?
    },
    "amount": {
        "type": "number",
        "description": "Amount"  # In what currency? What precision?
    }
}
```

### Using Enums

When parameters have fixed options, use enums:

```python
{
    "sort_order": {
        "type": "string",
        "enum": ["asc", "desc"],
        "description": "Sort order: 'asc' for ascending, 'desc' for descending"
    },
    "file_type": {
        "type": "string",
        "enum": ["pdf", "docx", "txt", "csv"],
        "description": "Output file format"
    }
}
```

## Implementation Best Practices

### Return Structured Results

Return results that are easy for the LLM to parse:

```python
def search_documents(query: str, max_results: int = 5) -> dict:
    results = perform_search(query, max_results)
    
    return {
        "success": True,
        "query": query,
        "num_results": len(results),
        "results": [
            {
                "title": r.title,
                "snippet": r.snippet[:200],
                "source": r.source,
                "relevance_score": r.score
            }
            for r in results
        ]
    }
```

### Handle Errors Gracefully

Return informative error messages:

```python
def get_user_info(user_id: str) -> dict:
    try:
        user = database.get_user(user_id)
        if not user:
            return {
                "success": False,
                "error": f"User with ID '{user_id}' not found",
                "suggestion": "Verify the user ID or search for the user by name"
            }
        return {
            "success": True,
            "user": user.to_dict()
        }
    except DatabaseError as e:
        return {
            "success": False,
            "error": f"Database error: {str(e)}",
            "suggestion": "Try again in a moment"
        }
```

### Limit Output Size

Prevent overwhelming the context window:

```python
def search_web(query: str) -> dict:
    results = web_search(query)
    
    # Limit results
    results = results[:5]
    
    # Truncate long content
    for r in results:
        if len(r['snippet']) > 300:
            r['snippet'] = r['snippet'][:300] + "..."
    
    return {"results": results}
```

### Add Timeouts

Prevent tools from hanging:

```python
import asyncio
from functools import wraps

def with_timeout(seconds: int):
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            try:
                return await asyncio.wait_for(
                    func(*args, **kwargs),
                    timeout=seconds
                )
            except asyncio.TimeoutError:
                return {
                    "success": False,
                    "error": f"Operation timed out after {seconds} seconds"
                }
        return wrapper
    return decorator

@with_timeout(30)
async def fetch_webpage(url: str) -> dict:
    # Implementation
    pass
```

## Tool Categories

### Information Retrieval

```python
# Search tools
"search_web" - Search the internet
"search_documents" - Search internal docs
"search_database" - Query databases

# Fetch tools
"get_webpage" - Fetch and parse a URL
"get_file_contents" - Read a file
"get_api_data" - Call an external API
```

### Computation

```python
# Calculation tools
"calculate" - Evaluate math expressions
"run_code" - Execute code snippets
"analyze_data" - Statistical analysis
```

### Actions

```python
# Communication tools
"send_email" - Send an email
"send_message" - Send a chat message
"create_ticket" - Create a support ticket

# CRUD tools
"create_document" - Create a new document
"update_record" - Update a database record
"delete_file" - Delete a file
```

### Meta Tools

```python
# Agent control tools
"ask_user" - Request clarification from user
"finish" - Complete the task with final answer
"delegate" - Hand off to another agent
```

## Safety Considerations

### Dangerous Actions

Some tools can cause real-world effects. Implement safeguards:

```python
def send_email(to: str, subject: str, body: str) -> dict:
    # Validate recipient
    if not is_valid_email(to):
        return {"success": False, "error": "Invalid email address"}
    
    # Check for sensitive content
    if contains_sensitive_data(body):
        return {
            "success": False,
            "error": "Email contains potentially sensitive data",
            "suggestion": "Review and remove sensitive information"
        }
    
    # Rate limiting
    if rate_limit_exceeded(to):
        return {"success": False, "error": "Rate limit exceeded"}
    
    # Actually send
    result = email_service.send(to, subject, body)
    return {"success": True, "message_id": result.id}
```

### Confirmation for Destructive Actions

```python
def delete_file(path: str, confirmed: bool = False) -> dict:
    if not confirmed:
        return {
            "success": False,
            "requires_confirmation": True,
            "message": f"Are you sure you want to delete '{path}'? Call again with confirmed=True to proceed."
        }
    
    # Proceed with deletion
    os.remove(path)
    return {"success": True, "deleted": path}
```

### Input Validation

```python
def query_database(sql: str) -> dict:
    # Prevent SQL injection and dangerous queries
    if contains_dangerous_sql(sql):
        return {
            "success": False,
            "error": "Query contains potentially dangerous operations",
            "blocked_patterns": ["DROP", "DELETE", "TRUNCATE", "UPDATE"]
        }
    
    # Only allow SELECT
    if not sql.strip().upper().startswith("SELECT"):
        return {
            "success": False,
            "error": "Only SELECT queries are allowed"
        }
    
    results = database.execute(sql)
    return {"success": True, "results": results}
```

## Testing Tools

### Unit Tests

```python
def test_search_documents():
    # Test successful search
    result = search_documents("quarterly report")
    assert result["success"] == True
    assert len(result["results"]) <= 5
    
    # Test empty results
    result = search_documents("xyznonexistent123")
    assert result["success"] == True
    assert result["num_results"] == 0
    
    # Test error handling
    result = search_documents("")
    assert result["success"] == False
    assert "error" in result
```

### Integration Tests with Agent

```python
def test_agent_uses_tool_correctly():
    agent = create_agent(tools=[search_documents])
    
    # Test that agent calls tool with correct parameters
    response = agent.run("Find information about Q3 earnings")
    
    assert agent.tool_calls[0]["name"] == "search_documents"
    assert "Q3" in agent.tool_calls[0]["args"]["query"] or \
           "earnings" in agent.tool_calls[0]["args"]["query"]
```

### Testing Tool Selection

```python
def test_agent_selects_correct_tool():
    agent = create_agent(tools=[search_web, search_documents, calculate])
    
    # Should use search_web for external info
    agent.run("What's the weather in Tokyo?")
    assert agent.last_tool == "search_web"
    
    # Should use search_documents for internal info
    agent.run("Find our vacation policy")
    assert agent.last_tool == "search_documents"
    
    # Should use calculate for math
    agent.run("What's 15% of 230?")
    assert agent.last_tool == "calculate"
```

## Common Mistakes

### 1. Overlapping Tools

**Problem**: Multiple tools that could handle the same request.

**Solution**: Make distinctions clear in descriptions, or combine into one tool with parameters.

### 2. Missing Error Information

**Problem**: Tools return generic errors that don't help the agent recover.

**Solution**: Return specific error messages with suggestions for next steps.

### 3. Unbounded Output

**Problem**: Tools return huge amounts of data that overflow context.

**Solution**: Implement pagination, truncation, or summarization.

### 4. No Validation

**Problem**: Tools accept any input and fail unpredictably.

**Solution**: Validate inputs and return clear error messages for invalid inputs.

### 5. Inconsistent Return Format

**Problem**: Different tools return data in different formats.

**Solution**: Standardize on a consistent return format across all tools.

```python
# Consistent format
{
    "success": bool,
    "data": {...} or None,
    "error": str or None,
    "suggestion": str or None
}
```

## Try This

1. **Design a Tool Set**: Create 3-5 tools for a specific domain (e.g., project management, customer support)

2. **Test Tool Selection**: Build an agent and verify it selects the right tool for different queries

3. **Error Handling**: Intentionally cause errors and verify your tools return helpful messages

4. **Safety Review**: Audit your tools for potential security or safety issues
