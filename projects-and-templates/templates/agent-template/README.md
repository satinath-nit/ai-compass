# Agent Application Template

A template for building AI agents with tool use capabilities.

## Project Structure

```
your-agent/
├── README.md
├── pyproject.toml
├── .env.example
├── src/
│   └── your_agent/
│       ├── __init__.py
│       ├── main.py
│       ├── config.py
│       ├── agent/
│       │   ├── __init__.py
│       │   ├── core.py
│       │   ├── memory.py
│       │   └── executor.py
│       ├── tools/
│       │   ├── __init__.py
│       │   ├── base.py
│       │   ├── calculator.py
│       │   ├── search.py
│       │   └── custom.py
│       └── api/
│           ├── __init__.py
│           └── routes.py
├── tests/
│   └── __init__.py
└── examples/
    └── basic_agent.py
```

## Quick Start

### 1. Setup

```bash
cp .env.example .env
pip install -e .
```

### 2. Run Agent

```bash
python examples/basic_agent.py
```

## Configuration

```python
# src/your_agent/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    openai_api_key: str
    model_name: str = "gpt-4o"
    max_iterations: int = 10
    
    class Config:
        env_file = ".env"

settings = Settings()
```

## Core Components

### Tool Definition

```python
# src/your_agent/tools/base.py
from abc import ABC, abstractmethod
from pydantic import BaseModel
from typing import Any

class ToolSchema(BaseModel):
    name: str
    description: str
    parameters: dict

class BaseTool(ABC):
    name: str
    description: str
    
    @abstractmethod
    def get_schema(self) -> dict:
        pass
    
    @abstractmethod
    def execute(self, **kwargs) -> Any:
        pass

# Example tool
class CalculatorTool(BaseTool):
    name = "calculator"
    description = "Evaluate mathematical expressions"
    
    def get_schema(self) -> dict:
        return {
            "type": "function",
            "function": {
                "name": self.name,
                "description": self.description,
                "parameters": {
                    "type": "object",
                    "properties": {
                        "expression": {
                            "type": "string",
                            "description": "Math expression to evaluate"
                        }
                    },
                    "required": ["expression"]
                }
            }
        }
    
    def execute(self, expression: str) -> str:
        try:
            result = eval(expression, {"__builtins__": {}})
            return str(result)
        except Exception as e:
            return f"Error: {e}"
```

### Agent Core

```python
# src/your_agent/agent/core.py
from openai import OpenAI
import json
from ..config import settings
from ..tools.base import BaseTool

class Agent:
    def __init__(self, tools: list[BaseTool]):
        self.client = OpenAI(api_key=settings.openai_api_key)
        self.tools = {tool.name: tool for tool in tools}
        self.messages = []
    
    def _get_tool_schemas(self) -> list[dict]:
        return [tool.get_schema() for tool in self.tools.values()]
    
    def run(self, user_input: str) -> str:
        self.messages.append({"role": "user", "content": user_input})
        
        for _ in range(settings.max_iterations):
            response = self.client.chat.completions.create(
                model=settings.model_name,
                messages=self.messages,
                tools=self._get_tool_schemas(),
                tool_choice="auto"
            )
            
            message = response.choices[0].message
            
            if not message.tool_calls:
                self.messages.append({
                    "role": "assistant",
                    "content": message.content
                })
                return message.content
            
            # Handle tool calls
            self.messages.append({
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
                tool = self.tools.get(tool_call.function.name)
                if tool:
                    args = json.loads(tool_call.function.arguments)
                    result = tool.execute(**args)
                else:
                    result = f"Tool {tool_call.function.name} not found"
                
                self.messages.append({
                    "role": "tool",
                    "tool_call_id": tool_call.id,
                    "content": result
                })
        
        return "Max iterations reached"
```

### Memory

```python
# src/your_agent/agent/memory.py
from dataclasses import dataclass
from typing import Any

@dataclass
class MemoryItem:
    content: str
    metadata: dict

class ConversationMemory:
    def __init__(self, max_items: int = 100):
        self.items: list[MemoryItem] = []
        self.max_items = max_items
    
    def add(self, content: str, metadata: dict = None):
        self.items.append(MemoryItem(content, metadata or {}))
        if len(self.items) > self.max_items:
            self.items.pop(0)
    
    def get_recent(self, n: int = 10) -> list[MemoryItem]:
        return self.items[-n:]
    
    def search(self, query: str) -> list[MemoryItem]:
        # Simple keyword search; replace with semantic search
        return [item for item in self.items if query.lower() in item.content.lower()]
```

## Adding Custom Tools

```python
# src/your_agent/tools/custom.py
from .base import BaseTool

class MyCustomTool(BaseTool):
    name = "my_tool"
    description = "Description of what this tool does"
    
    def get_schema(self) -> dict:
        return {
            "type": "function",
            "function": {
                "name": self.name,
                "description": self.description,
                "parameters": {
                    "type": "object",
                    "properties": {
                        "param1": {
                            "type": "string",
                            "description": "First parameter"
                        }
                    },
                    "required": ["param1"]
                }
            }
        }
    
    def execute(self, param1: str) -> str:
        # Your tool logic here
        return f"Result for {param1}"
```

## Example Usage

```python
# examples/basic_agent.py
from your_agent.agent.core import Agent
from your_agent.tools.calculator import CalculatorTool
from your_agent.tools.custom import MyCustomTool

agent = Agent(tools=[
    CalculatorTool(),
    MyCustomTool()
])

response = agent.run("What is 15% of 847?")
print(response)
```

## Customization Checklist

- [ ] Add your custom tools
- [ ] Configure max iterations
- [ ] Implement memory persistence
- [ ] Add error handling for tools
- [ ] Set up logging and monitoring
- [ ] Add rate limiting for API calls
