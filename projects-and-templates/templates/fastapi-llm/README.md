# FastAPI LLM Template

A production-ready FastAPI template for LLM-powered APIs.

## Project Structure

```
your-api/
├── README.md
├── pyproject.toml
├── .env.example
├── src/
│   └── your_api/
│       ├── __init__.py
│       ├── main.py
│       ├── config.py
│       ├── dependencies.py
│       ├── routers/
│       │   ├── __init__.py
│       │   ├── completions.py
│       │   ├── chat.py
│       │   └── health.py
│       ├── services/
│       │   ├── __init__.py
│       │   ├── llm_service.py
│       │   └── cache_service.py
│       ├── models/
│       │   ├── __init__.py
│       │   ├── requests.py
│       │   └── responses.py
│       └── middleware/
│           ├── __init__.py
│           ├── logging.py
│           └── rate_limit.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   └── test_api.py
└── docker/
    ├── Dockerfile
    └── docker-compose.yml
```

## Quick Start

### 1. Setup

```bash
cp .env.example .env
pip install -e .
```

### 2. Run Server

```bash
uvicorn src.your_api.main:app --reload
```

### 3. Test API

```bash
curl -X POST http://localhost:8000/v1/completions \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Hello, world!"}'
```

## Configuration

```python
# src/your_api/config.py
from pydantic_settings import BaseSettings
from functools import lru_cache

class Settings(BaseSettings):
    # API
    api_title: str = "LLM API"
    api_version: str = "1.0.0"
    debug: bool = False
    
    # LLM
    openai_api_key: str
    default_model: str = "gpt-4o-mini"
    max_tokens: int = 4096
    
    # Rate Limiting
    rate_limit_requests: int = 100
    rate_limit_window: int = 60
    
    # Caching
    redis_url: str = "redis://localhost:6379"
    cache_ttl: int = 3600
    
    class Config:
        env_file = ".env"

@lru_cache
def get_settings() -> Settings:
    return Settings()
```

## Main Application

```python
# src/your_api/main.py
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from contextlib import asynccontextmanager

from .config import get_settings
from .routers import completions, chat, health
from .middleware.logging import LoggingMiddleware
from .middleware.rate_limit import RateLimitMiddleware

settings = get_settings()

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    print("Starting up...")
    yield
    # Shutdown
    print("Shutting down...")

app = FastAPI(
    title=settings.api_title,
    version=settings.api_version,
    lifespan=lifespan
)

# Middleware
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"]
)
app.add_middleware(LoggingMiddleware)
app.add_middleware(RateLimitMiddleware)

# Routers
app.include_router(health.router, tags=["Health"])
app.include_router(completions.router, prefix="/v1", tags=["Completions"])
app.include_router(chat.router, prefix="/v1", tags=["Chat"])
```

## Request/Response Models

```python
# src/your_api/models/requests.py
from pydantic import BaseModel, Field

class CompletionRequest(BaseModel):
    prompt: str
    model: str | None = None
    max_tokens: int | None = Field(None, ge=1, le=4096)
    temperature: float | None = Field(None, ge=0, le=2)
    stream: bool = False

class ChatRequest(BaseModel):
    messages: list[dict]
    model: str | None = None
    max_tokens: int | None = None
    temperature: float | None = None
    stream: bool = False

# src/your_api/models/responses.py
from pydantic import BaseModel

class CompletionResponse(BaseModel):
    id: str
    text: str
    model: str
    usage: dict

class ChatResponse(BaseModel):
    id: str
    message: dict
    model: str
    usage: dict

class ErrorResponse(BaseModel):
    error: str
    detail: str | None = None
```

## LLM Service

```python
# src/your_api/services/llm_service.py
from openai import OpenAI
from typing import AsyncGenerator
import uuid

from ..config import get_settings

settings = get_settings()

class LLMService:
    def __init__(self):
        self.client = OpenAI(api_key=settings.openai_api_key)
    
    def complete(self, prompt: str, **kwargs) -> dict:
        model = kwargs.get("model", settings.default_model)
        
        response = self.client.chat.completions.create(
            model=model,
            messages=[{"role": "user", "content": prompt}],
            max_tokens=kwargs.get("max_tokens", settings.max_tokens),
            temperature=kwargs.get("temperature", 0.7)
        )
        
        return {
            "id": f"cmpl-{uuid.uuid4().hex[:8]}",
            "text": response.choices[0].message.content,
            "model": model,
            "usage": {
                "prompt_tokens": response.usage.prompt_tokens,
                "completion_tokens": response.usage.completion_tokens,
                "total_tokens": response.usage.total_tokens
            }
        }
    
    async def complete_stream(self, prompt: str, **kwargs) -> AsyncGenerator[str, None]:
        model = kwargs.get("model", settings.default_model)
        
        stream = self.client.chat.completions.create(
            model=model,
            messages=[{"role": "user", "content": prompt}],
            stream=True,
            **kwargs
        )
        
        for chunk in stream:
            if chunk.choices[0].delta.content:
                yield chunk.choices[0].delta.content
```

## Routers

```python
# src/your_api/routers/completions.py
from fastapi import APIRouter, HTTPException, Depends
from fastapi.responses import StreamingResponse

from ..models.requests import CompletionRequest
from ..models.responses import CompletionResponse
from ..services.llm_service import LLMService
from ..dependencies import get_llm_service

router = APIRouter()

@router.post("/completions", response_model=CompletionResponse)
async def create_completion(
    request: CompletionRequest,
    llm: LLMService = Depends(get_llm_service)
):
    try:
        if request.stream:
            return StreamingResponse(
                llm.complete_stream(request.prompt, **request.model_dump()),
                media_type="text/event-stream"
            )
        
        result = llm.complete(request.prompt, **request.model_dump())
        return CompletionResponse(**result)
    
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

## Middleware

```python
# src/your_api/middleware/rate_limit.py
from fastapi import Request, HTTPException
from starlette.middleware.base import BaseHTTPMiddleware
from collections import defaultdict
import time

class RateLimitMiddleware(BaseHTTPMiddleware):
    def __init__(self, app, requests: int = 100, window: int = 60):
        super().__init__(app)
        self.requests = requests
        self.window = window
        self.clients = defaultdict(list)
    
    async def dispatch(self, request: Request, call_next):
        client_ip = request.client.host
        now = time.time()
        
        # Clean old requests
        self.clients[client_ip] = [
            t for t in self.clients[client_ip]
            if now - t < self.window
        ]
        
        if len(self.clients[client_ip]) >= self.requests:
            raise HTTPException(status_code=429, detail="Rate limit exceeded")
        
        self.clients[client_ip].append(now)
        return await call_next(request)
```

## Docker

```dockerfile
# docker/Dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY pyproject.toml ./
RUN pip install poetry && poetry install --no-dev

COPY src/ ./src/

EXPOSE 8000
CMD ["uvicorn", "src.your_api.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## Customization Checklist

- [ ] Update API title and version
- [ ] Configure rate limiting
- [ ] Set up Redis for caching
- [ ] Add authentication middleware
- [ ] Implement custom endpoints
- [ ] Add OpenAPI documentation
- [ ] Set up monitoring/metrics
