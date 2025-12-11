# Multi-Agent System

Build a system where multiple specialized AI agents collaborate to solve complex tasks.

## Project Structure

```
multi-agent-system/
├── README.md
├── requirements.txt
├── .env.example
├── src/
│   ├── __init__.py
│   ├── orchestrator.py
│   ├── agents/
│   │   ├── __init__.py
│   │   ├── base_agent.py
│   │   ├── researcher.py
│   │   ├── writer.py
│   │   ├── critic.py
│   │   └── coordinator.py
│   ├── communication/
│   │   ├── __init__.py
│   │   ├── message.py
│   │   └── channel.py
│   └── memory/
│       ├── __init__.py
│       └── shared_memory.py
└── examples/
    ├── research_team.py
    ├── content_pipeline.py
    └── debate_system.py
```

## Features

- Multiple specialized agents
- Inter-agent communication
- Shared memory/context
- Task delegation and coordination
- Conflict resolution
- Parallel execution

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Run Example

```bash
python examples/research_team.py
```

## Code Overview

### Base Agent

```python
from abc import ABC, abstractmethod
from openai import OpenAI
from pydantic import BaseModel
from typing import Any

class Message(BaseModel):
    sender: str
    recipient: str
    content: str
    message_type: str = "text"
    metadata: dict = {}

class BaseAgent(ABC):
    def __init__(self, name: str, role: str, client: OpenAI):
        self.name = name
        self.role = role
        self.client = client
        self.inbox: list[Message] = []
        self.memory: list[dict] = []
    
    @abstractmethod
    def process(self, task: str) -> str:
        """Process a task and return result."""
        pass
    
    def receive_message(self, message: Message):
        self.inbox.append(message)
    
    def send_message(self, recipient: str, content: str, channel: "Channel"):
        message = Message(
            sender=self.name,
            recipient=recipient,
            content=content
        )
        channel.send(message)
    
    def _call_llm(self, messages: list[dict]) -> str:
        response = self.client.chat.completions.create(
            model="gpt-4o",
            messages=messages
        )
        return response.choices[0].message.content
```

### Specialized Agents

```python
class ResearcherAgent(BaseAgent):
    """Agent specialized in gathering and synthesizing information."""
    
    def __init__(self, name: str, client: OpenAI):
        super().__init__(name, "researcher", client)
        self.system_prompt = """You are a research specialist. Your job is to:
1. Gather relevant information on topics
2. Synthesize findings into clear summaries
3. Identify key facts and sources
4. Flag areas needing more investigation

Be thorough and cite your reasoning."""
    
    def process(self, task: str) -> str:
        messages = [
            {"role": "system", "content": self.system_prompt},
            {"role": "user", "content": f"Research task: {task}"}
        ]
        return self._call_llm(messages)
    
    def fact_check(self, claim: str) -> dict:
        messages = [
            {"role": "system", "content": self.system_prompt},
            {"role": "user", "content": f"""Fact check this claim:
"{claim}"

Respond with JSON:
{{"verdict": "true|false|partially_true|unverifiable", "reasoning": "...", "confidence": 0.0-1.0}}"""}
        ]
        response = self._call_llm(messages)
        return json.loads(response)


class WriterAgent(BaseAgent):
    """Agent specialized in content creation."""
    
    def __init__(self, name: str, client: OpenAI):
        super().__init__(name, "writer", client)
        self.system_prompt = """You are a professional writer. Your job is to:
1. Create clear, engaging content
2. Adapt tone and style to the audience
3. Structure information logically
4. Incorporate feedback constructively

Write with clarity and purpose."""
    
    def process(self, task: str) -> str:
        messages = [
            {"role": "system", "content": self.system_prompt},
            {"role": "user", "content": f"Writing task: {task}"}
        ]
        return self._call_llm(messages)
    
    def revise(self, content: str, feedback: str) -> str:
        messages = [
            {"role": "system", "content": self.system_prompt},
            {"role": "user", "content": f"""Revise this content based on feedback:

Content:
{content}

Feedback:
{feedback}

Revised version:"""}
        ]
        return self._call_llm(messages)


class CriticAgent(BaseAgent):
    """Agent specialized in reviewing and providing feedback."""
    
    def __init__(self, name: str, client: OpenAI):
        super().__init__(name, "critic", client)
        self.system_prompt = """You are a constructive critic. Your job is to:
1. Identify strengths and weaknesses
2. Provide specific, actionable feedback
3. Suggest improvements
4. Maintain objectivity

Be thorough but constructive."""
    
    def process(self, task: str) -> str:
        messages = [
            {"role": "system", "content": self.system_prompt},
            {"role": "user", "content": f"Review task: {task}"}
        ]
        return self._call_llm(messages)
    
    def review(self, content: str, criteria: list[str]) -> dict:
        criteria_str = "\n".join(f"- {c}" for c in criteria)
        messages = [
            {"role": "system", "content": self.system_prompt},
            {"role": "user", "content": f"""Review this content against the criteria:

Content:
{content}

Criteria:
{criteria_str}

Respond with JSON:
{{"scores": {{"criterion": score}}, "feedback": "...", "suggestions": ["..."]}}"""}
        ]
        response = self._call_llm(messages)
        return json.loads(response)
```

### Orchestrator

```python
class Orchestrator:
    """Coordinates multiple agents to complete complex tasks."""
    
    def __init__(self, client: OpenAI):
        self.client = client
        self.agents: dict[str, BaseAgent] = {}
        self.shared_memory: dict[str, Any] = {}
        self.task_history: list[dict] = []
    
    def register_agent(self, agent: BaseAgent):
        self.agents[agent.name] = agent
    
    def delegate(self, task: str, agent_name: str) -> str:
        if agent_name not in self.agents:
            raise ValueError(f"Agent {agent_name} not found")
        
        agent = self.agents[agent_name]
        result = agent.process(task)
        
        self.task_history.append({
            "task": task,
            "agent": agent_name,
            "result": result
        })
        
        return result
    
    def run_pipeline(self, task: str, pipeline: list[dict]) -> str:
        """Run a sequence of agent tasks."""
        context = {"original_task": task}
        
        for step in pipeline:
            agent_name = step["agent"]
            task_template = step["task"]
            
            # Format task with context
            formatted_task = task_template.format(**context)
            
            # Execute
            result = self.delegate(formatted_task, agent_name)
            
            # Update context
            context[step.get("output_key", f"{agent_name}_output")] = result
        
        return context
    
    def run_collaborative(self, task: str, max_rounds: int = 5) -> str:
        """Run agents collaboratively with feedback loops."""
        
        # Initial research
        research = self.delegate(f"Research: {task}", "researcher")
        
        # Initial draft
        draft = self.delegate(
            f"Write based on this research:\n{research}\n\nTask: {task}",
            "writer"
        )
        
        for round in range(max_rounds):
            # Get critique
            critique = self.delegate(
                f"Review this draft:\n{draft}",
                "critic"
            )
            
            # Check if good enough
            if "no major issues" in critique.lower():
                break
            
            # Revise
            draft = self.agents["writer"].revise(draft, critique)
        
        return draft
```

### Communication Channel

```python
from queue import Queue
from threading import Lock

class Channel:
    """Communication channel between agents."""
    
    def __init__(self):
        self.messages: Queue[Message] = Queue()
        self.subscribers: dict[str, list[BaseAgent]] = {}
        self.lock = Lock()
    
    def subscribe(self, topic: str, agent: BaseAgent):
        with self.lock:
            if topic not in self.subscribers:
                self.subscribers[topic] = []
            self.subscribers[topic].append(agent)
    
    def send(self, message: Message):
        self.messages.put(message)
        
        # Direct message
        if message.recipient in [a.name for agents in self.subscribers.values() for a in agents]:
            for agents in self.subscribers.values():
                for agent in agents:
                    if agent.name == message.recipient:
                        agent.receive_message(message)
    
    def broadcast(self, topic: str, message: Message):
        if topic in self.subscribers:
            for agent in self.subscribers[topic]:
                agent.receive_message(message)
```

### Example: Research Team

```python
from openai import OpenAI

client = OpenAI()

# Create agents
researcher = ResearcherAgent("researcher", client)
writer = WriterAgent("writer", client)
critic = CriticAgent("critic", client)

# Create orchestrator
orchestrator = Orchestrator(client)
orchestrator.register_agent(researcher)
orchestrator.register_agent(writer)
orchestrator.register_agent(critic)

# Run collaborative task
result = orchestrator.run_collaborative(
    "Write a comprehensive guide on prompt engineering best practices"
)
print(result)

# Or run a pipeline
pipeline = [
    {"agent": "researcher", "task": "Research {original_task}", "output_key": "research"},
    {"agent": "writer", "task": "Write article based on:\n{research}", "output_key": "draft"},
    {"agent": "critic", "task": "Review:\n{draft}", "output_key": "feedback"},
    {"agent": "writer", "task": "Revise based on feedback:\n{feedback}\n\nOriginal:\n{draft}", "output_key": "final"}
]

result = orchestrator.run_pipeline("AI trends in 2024", pipeline)
print(result["final"])
```

## Architecture

```mermaid
flowchart TD
    subgraph Orchestrator
        O[Coordinator]
        SM[Shared Memory]
    end
    
    subgraph Agents
        R[Researcher]
        W[Writer]
        C[Critic]
    end
    
    subgraph Communication
        CH[Channel]
        Q[Message Queue]
    end
    
    O --> |Delegate| R
    O --> |Delegate| W
    O --> |Delegate| C
    
    R <--> CH
    W <--> CH
    C <--> CH
    
    CH --> Q
    
    R --> SM
    W --> SM
    C --> SM
    
    style O fill:#e3f2fd
    style SM fill:#fff9c4
```

## Exercises

1. **Add more agent types**: Create planner, executor, and validator agents
2. **Implement voting**: Have multiple agents vote on decisions
3. **Add persistence**: Save agent states and conversation history
4. **Build a debate system**: Have agents argue different perspectives

## Next Steps

- [Production RAG](../production-rag/) - Add knowledge retrieval to agents
- [Agent with Tools](../agent-with-tools/) - Give agents external tools
