# Tools and Function Calling

Function calling (also called tool use) enables LLMs to interact with external systems by generating structured calls to predefined functions. This extends LLM capabilities beyond text generation to taking actions in the real world.

## Why Function Calling?

### Capabilities Unlocked

1. **Real-time data**: Access current information (weather, stock prices)
2. **Actions**: Send emails, create records, trigger workflows
3. **Computation**: Perform precise calculations
4. **Integration**: Connect to APIs and databases
5. **Structured output**: Get reliable, parseable responses

### How It Works

```
User: "What's the weather in Tokyo?"

LLM: [Decides to call get_weather function]
     {"name": "get_weather", "arguments": {"location": "Tokyo"}}

System: [Executes function, returns result]
        {"temperature": 22, "condition": "sunny"}

LLM: "The weather in Tokyo is sunny with a temperature of 22°C."
```

## Implementation

### OpenAI Function Calling

```python
from openai import OpenAI

client = OpenAI()

# Define tools
tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "Get the current weather for a location",
            "parameters": {
                "type": "object",
                "properties": {
                    "location": {
                        "type": "string",
                        "description": "City name, e.g., 'Tokyo' or 'New York'"
                    },
                    "unit": {
                        "type": "string",
                        "enum": ["celsius", "fahrenheit"],
                        "description": "Temperature unit"
                    }
                },
                "required": ["location"]
            }
        }
    }
]

# Make request
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "What's the weather in Tokyo?"}],
    tools=tools,
    tool_choice="auto"  # Let model decide
)

# Check if model wants to call a function
message = response.choices[0].message

if message.tool_calls:
    for tool_call in message.tool_calls:
        function_name = tool_call.function.name
        arguments = json.loads(tool_call.function.arguments)
        
        # Execute the function
        if function_name == "get_weather":
            result = get_weather(**arguments)
        
        # Send result back to model
        messages = [
            {"role": "user", "content": "What's the weather in Tokyo?"},
            message,
            {
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": json.dumps(result)
            }
        ]
        
        final_response = client.chat.completions.create(
            model="gpt-4o",
            messages=messages
        )
        
        print(final_response.choices[0].message.content)
```

### Anthropic Tool Use

```python
from anthropic import Anthropic

client = Anthropic()

tools = [
    {
        "name": "get_weather",
        "description": "Get the current weather for a location",
        "input_schema": {
            "type": "object",
            "properties": {
                "location": {
                    "type": "string",
                    "description": "City name"
                }
            },
            "required": ["location"]
        }
    }
]

response = client.messages.create(
    model="claude-3-5-sonnet-20241022",
    max_tokens=1024,
    tools=tools,
    messages=[{"role": "user", "content": "What's the weather in Tokyo?"}]
)

# Handle tool use
for block in response.content:
    if block.type == "tool_use":
        tool_name = block.name
        tool_input = block.input
        
        # Execute tool
        result = execute_tool(tool_name, tool_input)
        
        # Continue conversation with result
        messages = [
            {"role": "user", "content": "What's the weather in Tokyo?"},
            {"role": "assistant", "content": response.content},
            {
                "role": "user",
                "content": [
                    {
                        "type": "tool_result",
                        "tool_use_id": block.id,
                        "content": json.dumps(result)
                    }
                ]
            }
        ]
        
        final_response = client.messages.create(
            model="claude-3-5-sonnet-20241022",
            max_tokens=1024,
            tools=tools,
            messages=messages
        )
```

## Designing Good Tools

### Tool Definition Best Practices

```python
# Good tool definition
{
    "name": "search_products",
    "description": """Search the product catalog. Use this when the user wants to find products.
    Returns a list of matching products with name, price, and availability.
    Use specific keywords for better results.""",
    "parameters": {
        "type": "object",
        "properties": {
            "query": {
                "type": "string",
                "description": "Search keywords, e.g., 'wireless headphones'"
            },
            "category": {
                "type": "string",
                "enum": ["electronics", "clothing", "home", "sports"],
                "description": "Product category to filter by"
            },
            "max_price": {
                "type": "number",
                "description": "Maximum price in USD"
            },
            "in_stock_only": {
                "type": "boolean",
                "description": "Only return products currently in stock",
                "default": True
            }
        },
        "required": ["query"]
    }
}
```

### Naming Conventions

```python
# Good names - action-oriented, specific
"search_products"
"create_order"
"get_user_profile"
"send_notification"
"calculate_shipping"

# Bad names - vague, confusing
"products"        # Not action-oriented
"do_thing"        # Too vague
"helper"          # Meaningless
"process_data"    # What kind of processing?
```

### Description Guidelines

1. **What it does**: Primary function
2. **When to use**: Situations where this tool applies
3. **What it returns**: Expected output format
4. **Limitations**: What it can't do

```python
"description": """Calculate shipping costs for an order.

Use when: User asks about shipping costs or delivery options.

Returns: Shipping options with prices and estimated delivery dates.

Note: Only works for US addresses. International shipping requires 
the calculate_international_shipping tool."""
```

## Common Tool Patterns

### Information Retrieval

```python
tools = [
    {
        "name": "search_knowledge_base",
        "description": "Search internal documentation and FAQs",
        "parameters": {
            "type": "object",
            "properties": {
                "query": {"type": "string"},
                "category": {"type": "string", "enum": ["technical", "billing", "general"]}
            },
            "required": ["query"]
        }
    },
    {
        "name": "get_order_status",
        "description": "Get the current status of a customer order",
        "parameters": {
            "type": "object",
            "properties": {
                "order_id": {"type": "string"}
            },
            "required": ["order_id"]
        }
    }
]
```

### CRUD Operations

```python
tools = [
    {
        "name": "create_task",
        "description": "Create a new task in the project management system",
        "parameters": {
            "type": "object",
            "properties": {
                "title": {"type": "string"},
                "description": {"type": "string"},
                "assignee": {"type": "string"},
                "due_date": {"type": "string", "format": "date"},
                "priority": {"type": "string", "enum": ["low", "medium", "high"]}
            },
            "required": ["title"]
        }
    },
    {
        "name": "update_task",
        "description": "Update an existing task",
        "parameters": {
            "type": "object",
            "properties": {
                "task_id": {"type": "string"},
                "status": {"type": "string", "enum": ["todo", "in_progress", "done"]},
                "assignee": {"type": "string"}
            },
            "required": ["task_id"]
        }
    }
]
```

### Computation

```python
tools = [
    {
        "name": "calculate",
        "description": "Perform mathematical calculations. Use for any math operations.",
        "parameters": {
            "type": "object",
            "properties": {
                "expression": {
                    "type": "string",
                    "description": "Mathematical expression, e.g., '(100 * 1.15) + 50'"
                }
            },
            "required": ["expression"]
        }
    },
    {
        "name": "convert_currency",
        "description": "Convert between currencies using current exchange rates",
        "parameters": {
            "type": "object",
            "properties": {
                "amount": {"type": "number"},
                "from_currency": {"type": "string"},
                "to_currency": {"type": "string"}
            },
            "required": ["amount", "from_currency", "to_currency"]
        }
    }
]
```

## Multi-Tool Workflows

### Sequential Tool Use

```python
def handle_conversation(user_message):
    messages = [{"role": "user", "content": user_message}]
    
    while True:
        response = client.chat.completions.create(
            model="gpt-4o",
            messages=messages,
            tools=tools
        )
        
        message = response.choices[0].message
        messages.append(message)
        
        if not message.tool_calls:
            # No more tool calls, return final response
            return message.content
        
        # Execute all tool calls
        for tool_call in message.tool_calls:
            result = execute_tool(
                tool_call.function.name,
                json.loads(tool_call.function.arguments)
            )
            
            messages.append({
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": json.dumps(result)
            })
```

### Parallel Tool Calls

Some models support calling multiple tools in parallel:

```python
# Model might return multiple tool calls at once
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{
        "role": "user",
        "content": "What's the weather in Tokyo and New York?"
    }],
    tools=tools
)

# response.choices[0].message.tool_calls might contain:
# [
#     {"name": "get_weather", "arguments": {"location": "Tokyo"}},
#     {"name": "get_weather", "arguments": {"location": "New York"}}
# ]

# Execute in parallel
import asyncio

async def execute_tools_parallel(tool_calls):
    tasks = [
        execute_tool_async(tc.function.name, json.loads(tc.function.arguments))
        for tc in tool_calls
    ]
    return await asyncio.gather(*tasks)
```

## Error Handling

### Graceful Degradation

```python
def execute_tool(name, arguments):
    try:
        if name == "get_weather":
            return get_weather(**arguments)
        elif name == "search_products":
            return search_products(**arguments)
        else:
            return {"error": f"Unknown tool: {name}"}
    
    except ValidationError as e:
        return {"error": f"Invalid arguments: {str(e)}"}
    
    except ExternalAPIError as e:
        return {"error": f"Service unavailable: {str(e)}", "retry": True}
    
    except Exception as e:
        logger.error(f"Tool execution failed: {e}")
        return {"error": "An unexpected error occurred"}
```

### Retry Logic

```python
def execute_with_retry(tool_call, max_retries=3):
    for attempt in range(max_retries):
        result = execute_tool(
            tool_call.function.name,
            json.loads(tool_call.function.arguments)
        )
        
        if not result.get("retry"):
            return result
        
        time.sleep(2 ** attempt)  # Exponential backoff
    
    return {"error": "Max retries exceeded"}
```

## Security Considerations

### Input Validation

```python
from pydantic import BaseModel, validator

class WeatherRequest(BaseModel):
    location: str
    unit: str = "celsius"
    
    @validator('location')
    def validate_location(cls, v):
        if len(v) > 100:
            raise ValueError("Location too long")
        if not v.replace(" ", "").isalnum():
            raise ValueError("Invalid characters in location")
        return v
    
    @validator('unit')
    def validate_unit(cls, v):
        if v not in ["celsius", "fahrenheit"]:
            raise ValueError("Invalid unit")
        return v

def get_weather(location: str, unit: str = "celsius"):
    # Validate input
    request = WeatherRequest(location=location, unit=unit)
    
    # Safe to proceed
    return weather_api.get(request.location, request.unit)
```

### Dangerous Operations

```python
# Require confirmation for destructive actions
def execute_tool(name, arguments, confirmed=False):
    dangerous_tools = ["delete_record", "send_email", "make_payment"]
    
    if name in dangerous_tools and not confirmed:
        return {
            "requires_confirmation": True,
            "action": name,
            "arguments": arguments,
            "message": f"Please confirm you want to {name} with these parameters"
        }
    
    return _execute_tool_internal(name, arguments)
```

### Rate Limiting

```python
from functools import wraps
import time

class RateLimiter:
    def __init__(self, calls_per_minute):
        self.calls_per_minute = calls_per_minute
        self.calls = []
    
    def __call__(self, func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            now = time.time()
            self.calls = [t for t in self.calls if now - t < 60]
            
            if len(self.calls) >= self.calls_per_minute:
                raise RateLimitError("Rate limit exceeded")
            
            self.calls.append(now)
            return func(*args, **kwargs)
        return wrapper

@RateLimiter(calls_per_minute=10)
def send_email(to, subject, body):
    # Implementation
    pass
```

## Testing Tools

```python
import pytest

def test_tool_definition():
    """Ensure tool definitions are valid."""
    for tool in tools:
        assert "name" in tool["function"]
        assert "description" in tool["function"]
        assert "parameters" in tool["function"]
        
        # Check required fields are in properties
        params = tool["function"]["parameters"]
        required = params.get("required", [])
        properties = params.get("properties", {})
        
        for field in required:
            assert field in properties, f"Required field {field} not in properties"

def test_tool_execution():
    """Test that tools execute correctly."""
    result = execute_tool("get_weather", {"location": "Tokyo"})
    
    assert "error" not in result
    assert "temperature" in result
    assert "condition" in result

def test_model_uses_correct_tool():
    """Test that model selects appropriate tool."""
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=[{"role": "user", "content": "What's the weather in Paris?"}],
        tools=tools
    )
    
    assert response.choices[0].message.tool_calls
    assert response.choices[0].message.tool_calls[0].function.name == "get_weather"
```

## Try This

1. **Build a calculator**: Create a tool that performs math operations
2. **Add a search tool**: Integrate with a search API
3. **Multi-tool workflow**: Build a system that uses multiple tools to complete a task
4. **Error handling**: Implement robust error handling and retries

## Further Reading

- OpenAI Function Calling documentation
- Anthropic Tool Use documentation
- LangChain Tools documentation
