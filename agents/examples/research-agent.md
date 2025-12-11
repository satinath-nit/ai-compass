# Example: Research Agent

This example demonstrates a ReAct-style research agent that can search for information, read documents, and synthesize findings.

## Overview

The research agent helps users find and synthesize information from multiple sources. It can:
- Search the web for information
- Read and extract content from URLs
- Synthesize findings into coherent answers
- Cite sources

## Tool Definitions

```python
tools = [
    {
        "name": "search_web",
        "description": "Search the web for information. Returns titles, URLs, and snippets.",
        "parameters": {
            "type": "object",
            "properties": {
                "query": {
                    "type": "string",
                    "description": "Search query - be specific"
                }
            },
            "required": ["query"]
        }
    },
    {
        "name": "read_url",
        "description": "Read and extract the main content from a URL.",
        "parameters": {
            "type": "object",
            "properties": {
                "url": {
                    "type": "string",
                    "description": "URL to read"
                }
            },
            "required": ["url"]
        }
    },
    {
        "name": "finish",
        "description": "Complete the research with a final answer.",
        "parameters": {
            "type": "object",
            "properties": {
                "answer": {
                    "type": "string",
                    "description": "Final synthesized answer with citations"
                }
            },
            "required": ["answer"]
        }
    }
]
```

## Implementation

```python
import json
from typing import List, Dict, Any

class ResearchAgent:
    def __init__(self, llm_client, tools: List[Dict]):
        self.llm = llm_client
        self.tools = tools
        self.max_iterations = 10
        
    def run(self, query: str) -> str:
        system_prompt = self._build_system_prompt()
        messages = [
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": f"Research the following: {query}"}
        ]
        
        for iteration in range(self.max_iterations):
            # Get next action from LLM
            response = self.llm.chat(
                messages=messages,
                tools=self.tools,
                tool_choice="auto"
            )
            
            # Check if LLM wants to use a tool
            if response.tool_calls:
                tool_call = response.tool_calls[0]
                tool_name = tool_call.function.name
                tool_args = json.loads(tool_call.function.arguments)
                
                # Handle finish tool
                if tool_name == "finish":
                    return tool_args["answer"]
                
                # Execute tool
                tool_result = self._execute_tool(tool_name, tool_args)
                
                # Add to conversation
                messages.append(response)
                messages.append({
                    "role": "tool",
                    "tool_call_id": tool_call.id,
                    "content": json.dumps(tool_result)
                })
            else:
                # LLM responded without tool call - might be done
                return response.content
        
        return "Max iterations reached. Partial findings: " + self._summarize_findings(messages)
    
    def _build_system_prompt(self) -> str:
        return """You are a research assistant that finds and synthesizes information.

Your process:
1. Search for relevant information using search_web
2. Read promising sources using read_url
3. Synthesize findings and cite sources
4. Use finish to provide your final answer

Guidelines:
- Search multiple times if needed to get comprehensive information
- Read at least 2-3 sources before synthesizing
- Always cite your sources in the final answer
- Be objective and note any conflicting information
- If you can't find reliable information, say so

Format your final answer with:
- A clear summary
- Key findings with citations
- Any caveats or limitations
"""
    
    def _execute_tool(self, tool_name: str, args: Dict) -> Dict:
        if tool_name == "search_web":
            return self._search_web(args["query"])
        elif tool_name == "read_url":
            return self._read_url(args["url"])
        else:
            return {"error": f"Unknown tool: {tool_name}"}
    
    def _search_web(self, query: str) -> Dict:
        # In production, integrate with a search API
        # This is a placeholder implementation
        try:
            results = search_api.search(query, num_results=5)
            return {
                "success": True,
                "results": [
                    {
                        "title": r.title,
                        "url": r.url,
                        "snippet": r.snippet[:200]
                    }
                    for r in results
                ]
            }
        except Exception as e:
            return {"success": False, "error": str(e)}
    
    def _read_url(self, url: str) -> Dict:
        # In production, use a proper web scraper
        try:
            content = web_scraper.extract_content(url)
            # Truncate to avoid context overflow
            if len(content) > 3000:
                content = content[:3000] + "... [truncated]"
            return {
                "success": True,
                "url": url,
                "content": content
            }
        except Exception as e:
            return {"success": False, "error": str(e)}
    
    def _summarize_findings(self, messages: List[Dict]) -> str:
        # Extract tool results for summary
        findings = []
        for msg in messages:
            if msg.get("role") == "tool":
                findings.append(msg["content"])
        return "\n".join(findings[:3])  # Last 3 findings


# Usage example
if __name__ == "__main__":
    from openai import OpenAI
    
    client = OpenAI()
    agent = ResearchAgent(client, tools)
    
    result = agent.run("What are the latest developments in quantum computing?")
    print(result)
```

## Example Interaction

```
User: Research the latest developments in quantum computing

Agent Thought: I need to search for recent quantum computing news
Action: search_web("quantum computing latest developments 2024")

Observation: 
{
  "success": true,
  "results": [
    {"title": "IBM Unveils New Quantum Processor", "url": "...", "snippet": "..."},
    {"title": "Google's Quantum Supremacy Update", "url": "...", "snippet": "..."},
    {"title": "Quantum Computing Market Report", "url": "...", "snippet": "..."}
  ]
}

Agent Thought: I found several relevant results. Let me read the IBM article first.
Action: read_url("https://example.com/ibm-quantum")

Observation:
{
  "success": true,
  "content": "IBM announced its latest quantum processor with 1000+ qubits..."
}

Agent Thought: Good information about IBM. Let me also read about Google's progress.
Action: read_url("https://example.com/google-quantum")

Observation:
{
  "success": true,
  "content": "Google researchers demonstrated new error correction techniques..."
}

Agent Thought: I have enough information to synthesize an answer.
Action: finish({
  "answer": "## Latest Quantum Computing Developments\n\n### Key Findings\n\n1. **IBM's Progress**: IBM unveiled a new quantum processor with over 1000 qubits, marking a significant milestone in scaling quantum hardware [1].\n\n2. **Google's Error Correction**: Google researchers demonstrated improved error correction techniques that could make quantum computers more practical [2].\n\n### Sources\n[1] IBM Quantum Announcement\n[2] Google Quantum Research Update"
})
```

## Enhancements

### Adding Memory

```python
class ResearchAgentWithMemory(ResearchAgent):
    def __init__(self, llm_client, tools, memory_store):
        super().__init__(llm_client, tools)
        self.memory = memory_store
    
    def run(self, query: str) -> str:
        # Check if we've researched this before
        cached = self.memory.search(query, threshold=0.9)
        if cached:
            return f"From previous research: {cached.answer}"
        
        # Run research
        result = super().run(query)
        
        # Store for future
        self.memory.store(query, result)
        
        return result
```

### Adding Source Verification

```python
def _verify_source(self, url: str) -> Dict:
    """Check if a source is reliable."""
    domain = extract_domain(url)
    
    # Check against known reliable sources
    if domain in TRUSTED_DOMAINS:
        return {"reliable": True, "reason": "Trusted domain"}
    
    # Check domain age, SSL, etc.
    checks = {
        "has_ssl": url.startswith("https"),
        "domain_age": get_domain_age(domain) > 365,
        "not_blacklisted": domain not in BLACKLIST
    }
    
    reliable = all(checks.values())
    return {"reliable": reliable, "checks": checks}
```

### Rate Limiting

```python
from datetime import datetime, timedelta
from collections import defaultdict

class RateLimitedResearchAgent(ResearchAgent):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.call_times = defaultdict(list)
        self.rate_limits = {
            "search_web": (10, 60),  # 10 calls per 60 seconds
            "read_url": (20, 60)
        }
    
    def _execute_tool(self, tool_name: str, args: Dict) -> Dict:
        if not self._check_rate_limit(tool_name):
            return {
                "success": False,
                "error": "Rate limit exceeded. Please wait."
            }
        
        self._record_call(tool_name)
        return super()._execute_tool(tool_name, args)
    
    def _check_rate_limit(self, tool_name: str) -> bool:
        if tool_name not in self.rate_limits:
            return True
        
        max_calls, window_seconds = self.rate_limits[tool_name]
        cutoff = datetime.now() - timedelta(seconds=window_seconds)
        
        recent_calls = [t for t in self.call_times[tool_name] if t > cutoff]
        return len(recent_calls) < max_calls
    
    def _record_call(self, tool_name: str):
        self.call_times[tool_name].append(datetime.now())
```

## Testing

```python
import pytest
from unittest.mock import Mock, patch

def test_research_agent_basic():
    mock_llm = Mock()
    mock_llm.chat.side_effect = [
        # First call: search
        Mock(tool_calls=[Mock(
            function=Mock(name="search_web", arguments='{"query": "test"}'),
            id="1"
        )]),
        # Second call: finish
        Mock(tool_calls=[Mock(
            function=Mock(name="finish", arguments='{"answer": "Test answer"}'),
            id="2"
        )])
    ]
    
    agent = ResearchAgent(mock_llm, tools)
    
    with patch.object(agent, '_search_web', return_value={"success": True, "results": []}):
        result = agent.run("test query")
    
    assert result == "Test answer"
    assert mock_llm.chat.call_count == 2

def test_research_agent_max_iterations():
    mock_llm = Mock()
    # Always return search action (never finishes)
    mock_llm.chat.return_value = Mock(tool_calls=[Mock(
        function=Mock(name="search_web", arguments='{"query": "test"}'),
        id="1"
    )])
    
    agent = ResearchAgent(mock_llm, tools)
    agent.max_iterations = 3
    
    with patch.object(agent, '_search_web', return_value={"success": True, "results": []}):
        result = agent.run("test query")
    
    assert "Max iterations reached" in result
```

## Best Practices

1. **Set iteration limits**: Prevent infinite loops
2. **Truncate content**: Avoid context overflow from long documents
3. **Verify sources**: Check reliability before citing
4. **Handle errors gracefully**: Return partial results if some sources fail
5. **Cache results**: Avoid redundant searches for similar queries
6. **Rate limit API calls**: Respect external service limits
