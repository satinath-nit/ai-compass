# Agent with Tools

Build an AI agent that can use external tools to accomplish tasks.

## Project Structure

```
agent-with-tools/
├── README.md
├── requirements.txt
├── .env.example
├── src/
│   ├── __init__.py
│   ├── agent.py
│   ├── tools/
│   │   ├── __init__.py
│   │   ├── calculator.py
│   │   ├── web_search.py
│   │   ├── weather.py
│   │   └── file_operations.py
│   └── executor.py
└── examples/
    ├── basic_agent.py
    └── multi_tool_agent.py
```

## Features

- ReAct-style reasoning
- Multiple tool support
- Tool result parsing
- Conversation memory
- Error handling and retries
- Streaming thought process

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Set Up Environment

```bash
cp .env.example .env
# Add your API keys
```

### 3. Run the Agent

```bash
python examples/basic_agent.py
```

## Code Overview

### Tool Definition

```python
from typing import Callable
from pydantic import BaseModel

class Tool(BaseModel):
    name: str
    description: str
    parameters: dict
    function: Callable
    
    class Config:
        arbitrary_types_allowed = True

def calculator(expression: str) -> str:
    """Evaluate a mathematical expression."""
    try:
        result = eval(expression, {"__builtins__": {}}, {})
        return str(result)
    except Exception as e:
        return f"Error: {e}"

calculator_tool = Tool(
    name="calculator",
    description="Evaluate mathematical expressions. Input should be a valid Python math expression.",
    parameters={
        "type": "object",
        "properties": {
            "expression": {
                "type": "string",
                "description": "Mathematical expression to evaluate"
            }
        },
        "required": ["expression"]
    },
    function=calculator
)
```

### Agent Implementation

```python
from openai import OpenAI
import json

class Agent:
    def __init__(self, api_key: str, tools: list[Tool]):
        self.client = OpenAI(api_key=api_key)
        self.tools = {tool.name: tool for tool in tools}
        self.conversation_history = []
        
    def _get_tool_schemas(self) -> list:
        return [
            {
                "type": "function",
                "function": {
                    "name": tool.name,
                    "description": tool.description,
                    "parameters": tool.parameters
                }
            }
            for tool in self.tools.values()
        ]
    
    def _execute_tool(self, name: str, arguments: dict) -> str:
        if name not in self.tools:
            return f"Error: Tool '{name}' not found"
        
        tool = self.tools[name]
        try:
            result = tool.function(**arguments)
            return result
        except Exception as e:
            return f"Error executing {name}: {e}"
    
    def run(self, user_input: str, max_iterations: int = 10) -> str:
        self.conversation_history.append({
            "role": "user",
            "content": user_input
        })
        
        for _ in range(max_iterations):
            response = self.client.chat.completions.create(
                model="gpt-4o",
                messages=[
                    {"role": "system", "content": "You are a helpful assistant with access to tools. Use them when needed to answer questions accurately."},
                    *self.conversation_history
                ],
                tools=self._get_tool_schemas(),
                tool_choice="auto"
            )
            
            message = response.choices[0].message
            
            # No tool calls - return the response
            if not message.tool_calls:
                self.conversation_history.append({
                    "role": "assistant",
                    "content": message.content
                })
                return message.content
            
            # Process tool calls
            self.conversation_history.append({
                "role": "assistant",
                "content": message.content,
                "tool_calls": [
                    {
                        "id": tc.id,
                        "type": "function",
                        "function": {
                            "name": tc.function.name,
                            "arguments": tc.function.arguments
                        }
                    }
                    for tc in message.tool_calls
                ]
            })
            
            for tool_call in message.tool_calls:
                args = json.loads(tool_call.function.arguments)
                result = self._execute_tool(tool_call.function.name, args)
                
                self.conversation_history.append({
                    "role": "tool",
                    "tool_call_id": tool_call.id,
                    "content": result
                })
        
        return "Max iterations reached without final answer"
```

### Example Tools

```python
# Web Search Tool
import requests

def web_search(query: str) -> str:
    """Search the web for information."""
    # Using a search API (e.g., SerpAPI, Tavily)
    api_key = os.getenv("SEARCH_API_KEY")
    response = requests.get(
        "https://api.tavily.com/search",
        params={"query": query, "api_key": api_key}
    )
    results = response.json()
    return json.dumps(results["results"][:3])

# Weather Tool
def get_weather(location: str) -> str:
    """Get current weather for a location."""
    api_key = os.getenv("WEATHER_API_KEY")
    response = requests.get(
        f"https://api.openweathermap.org/data/2.5/weather",
        params={"q": location, "appid": api_key, "units": "metric"}
    )
    data = response.json()
    return f"Weather in {location}: {data['weather'][0]['description']}, {data['main']['temp']}°C"
```

### Example Usage

```python
from src.agent import Agent
from src.tools import calculator_tool, web_search_tool, weather_tool

agent = Agent(
    api_key=os.getenv("OPENAI_API_KEY"),
    tools=[calculator_tool, web_search_tool, weather_tool]
)

# Simple calculation
response = agent.run("What is 15% of 847?")
print(response)

# Multi-step reasoning
response = agent.run(
    "What's the weather in Tokyo and convert the temperature to Fahrenheit?"
)
print(response)
```

## Architecture

```mermaid
flowchart TD
    U[User Input] --> A[Agent]
    A --> LLM[LLM Reasoning]
    LLM --> D{Tool Needed?}
    D --> |Yes| T[Tool Selection]
    T --> E[Execute Tool]
    E --> R[Tool Result]
    R --> LLM
    D --> |No| O[Final Response]
    O --> U
```

## Exercises

1. **Add tool validation**: Validate tool inputs before execution
2. **Implement tool chaining**: Allow tools to call other tools
3. **Add async execution**: Run multiple tools in parallel
4. **Create custom tools**: Build tools for your specific use case

## Next Steps

- [Multi-Agent System](../multi-agent-system/) - Coordinate multiple agents
- [Code Reviewer](../code-reviewer/) - Build a specialized agent
