# Chatbot Starter Project

A simple conversational chatbot using OpenAI's API. Perfect for learning the basics of LLM integration.

## Project Structure

```
chatbot-starter/
├── README.md
├── requirements.txt
├── .env.example
├── src/
│   ├── __init__.py
│   ├── chatbot.py
│   ├── config.py
│   └── utils.py
└── examples/
    └── basic_chat.py
```

## Features

- Simple chat interface
- Conversation history management
- System prompt customization
- Streaming responses
- Error handling

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Set Up Environment

```bash
cp .env.example .env
# Edit .env with your OpenAI API key
```

### 3. Run the Chatbot

```bash
python examples/basic_chat.py
```

## Code Overview

### Main Chatbot Class

```python
from openai import OpenAI
from typing import Generator

class Chatbot:
    def __init__(self, api_key: str, model: str = "gpt-4o-mini"):
        self.client = OpenAI(api_key=api_key)
        self.model = model
        self.conversation_history = []
        self.system_prompt = "You are a helpful assistant."
    
    def set_system_prompt(self, prompt: str):
        self.system_prompt = prompt
    
    def chat(self, user_message: str) -> str:
        self.conversation_history.append({
            "role": "user",
            "content": user_message
        })
        
        messages = [
            {"role": "system", "content": self.system_prompt},
            *self.conversation_history
        ]
        
        response = self.client.chat.completions.create(
            model=self.model,
            messages=messages
        )
        
        assistant_message = response.choices[0].message.content
        self.conversation_history.append({
            "role": "assistant",
            "content": assistant_message
        })
        
        return assistant_message
    
    def chat_stream(self, user_message: str) -> Generator[str, None, None]:
        self.conversation_history.append({
            "role": "user",
            "content": user_message
        })
        
        messages = [
            {"role": "system", "content": self.system_prompt},
            *self.conversation_history
        ]
        
        stream = self.client.chat.completions.create(
            model=self.model,
            messages=messages,
            stream=True
        )
        
        full_response = ""
        for chunk in stream:
            if chunk.choices[0].delta.content:
                content = chunk.choices[0].delta.content
                full_response += content
                yield content
        
        self.conversation_history.append({
            "role": "assistant",
            "content": full_response
        })
    
    def clear_history(self):
        self.conversation_history = []
```

### Example Usage

```python
import os
from dotenv import load_dotenv

load_dotenv()

chatbot = Chatbot(api_key=os.getenv("OPENAI_API_KEY"))
chatbot.set_system_prompt("You are a friendly coding tutor.")

# Simple chat
response = chatbot.chat("What is a Python list?")
print(response)

# Streaming chat
print("Streaming response: ", end="")
for chunk in chatbot.chat_stream("Give me an example"):
    print(chunk, end="", flush=True)
print()
```

## Configuration Options

| Option | Description | Default |
|--------|-------------|---------|
| `model` | OpenAI model to use | gpt-4o-mini |
| `temperature` | Response randomness (0-2) | 1.0 |
| `max_tokens` | Maximum response length | None |

## Exercises

1. **Add temperature control**: Modify the chatbot to accept a temperature parameter
2. **Implement token counting**: Track token usage across conversations
3. **Add conversation saving**: Save and load conversations to/from JSON files
4. **Create a CLI interface**: Build a command-line chat interface with rich formatting

## Next Steps

After completing this project, try:
- [RAG Q&A System](../rag-qa-system/) - Add document retrieval
- [Sentiment Analyzer](../sentiment-analyzer/) - Build a classification system
