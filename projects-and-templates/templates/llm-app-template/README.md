# LLM Application Template

A production-ready template for building LLM-powered applications.

## Project Structure

```
your-app/
├── README.md
├── pyproject.toml
├── .env.example
├── .gitignore
├── src/
│   └── your_app/
│       ├── __init__.py
│       ├── main.py
│       ├── config.py
│       ├── llm/
│       │   ├── __init__.py
│       │   ├── client.py
│       │   └── prompts.py
│       ├── api/
│       │   ├── __init__.py
│       │   ├── routes.py
│       │   └── models.py
│       └── utils/
│           ├── __init__.py
│           └── logging.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   └── test_llm.py
└── docker/
    ├── Dockerfile
    └── docker-compose.yml
```

## Quick Start

### 1. Create New Project

```bash
# Clone template
git clone https://github.com/your-org/llm-app-template.git my-app
cd my-app

# Remove template git history
rm -rf .git
git init
```

### 2. Install Dependencies

```bash
# Using Poetry
poetry install

# Or pip
pip install -e .
```

### 3. Configure Environment

```bash
cp .env.example .env
# Edit .env with your API keys
```

### 4. Run Application

```bash
# Development
uvicorn src.your_app.main:app --reload

# Production
docker-compose up
```

## Configuration

### Environment Variables

```bash
# .env.example
OPENAI_API_KEY=sk-...
MODEL_NAME=gpt-4o-mini
MAX_TOKENS=4096
TEMPERATURE=0.7
LOG_LEVEL=INFO
```

### Config Module

```python
# src/your_app/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    openai_api_key: str
    model_name: str = "gpt-4o-mini"
    max_tokens: int = 4096
    temperature: float = 0.7
    log_level: str = "INFO"
    
    class Config:
        env_file = ".env"

settings = Settings()
```

## LLM Client

```python
# src/your_app/llm/client.py
from openai import OpenAI
from ..config import settings

class LLMClient:
    def __init__(self):
        self.client = OpenAI(api_key=settings.openai_api_key)
        self.model = settings.model_name
    
    def complete(self, prompt: str, **kwargs) -> str:
        response = self.client.chat.completions.create(
            model=self.model,
            messages=[{"role": "user", "content": prompt}],
            max_tokens=kwargs.get("max_tokens", settings.max_tokens),
            temperature=kwargs.get("temperature", settings.temperature)
        )
        return response.choices[0].message.content
    
    async def complete_stream(self, prompt: str, **kwargs):
        stream = self.client.chat.completions.create(
            model=self.model,
            messages=[{"role": "user", "content": prompt}],
            stream=True,
            **kwargs
        )
        for chunk in stream:
            if chunk.choices[0].delta.content:
                yield chunk.choices[0].delta.content
```

## API Routes

```python
# src/your_app/api/routes.py
from fastapi import APIRouter, HTTPException
from pydantic import BaseModel
from ..llm.client import LLMClient

router = APIRouter()
llm = LLMClient()

class CompletionRequest(BaseModel):
    prompt: str
    max_tokens: int | None = None
    temperature: float | None = None

class CompletionResponse(BaseModel):
    text: str

@router.post("/complete", response_model=CompletionResponse)
async def complete(request: CompletionRequest):
    try:
        result = llm.complete(
            request.prompt,
            max_tokens=request.max_tokens,
            temperature=request.temperature
        )
        return CompletionResponse(text=result)
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

## Testing

```python
# tests/conftest.py
import pytest
from unittest.mock import Mock

@pytest.fixture
def mock_llm():
    mock = Mock()
    mock.complete.return_value = "Test response"
    return mock

# tests/test_llm.py
def test_completion(mock_llm):
    result = mock_llm.complete("Test prompt")
    assert result == "Test response"
    mock_llm.complete.assert_called_once_with("Test prompt")
```

## Docker

```dockerfile
# docker/Dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY pyproject.toml poetry.lock ./
RUN pip install poetry && poetry install --no-dev

COPY src/ ./src/

EXPOSE 8000
CMD ["uvicorn", "src.your_app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## Customization Checklist

- [ ] Rename `your_app` to your project name
- [ ] Update `pyproject.toml` with project details
- [ ] Add your prompts to `llm/prompts.py`
- [ ] Implement your API routes
- [ ] Add tests for your functionality
- [ ] Update README with project-specific docs
