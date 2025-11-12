# Tech Stack Standards (Python)

## Purpose

This document defines the standard technology stack and frameworks used across Python DDD projects. All code MUST follow these technology choices and usage patterns.

## Core Technologies

### Programming Language
- **Python 3.11+**
- Use type hints (PEP 484, 544)
- Follow PEP 8 style guide
- Use black for code formatting
- Use ruff for linting

### Project Structure
```
project/
├── src/                    # Application code (DDD layers)
│   ├── domain/
│   ├── application/
│   ├── infrastructure/
│   ├── interface/
│   ├── utils/
│   └── main.py            # Application entry point
├── tests/                  # Test files
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── migrations/             # Alembic migrations
├── config/                 # Configuration files
├── scripts/                # Utility scripts
├── docs/                   # Documentation
├── pyproject.toml          # Poetry configuration
├── poetry.lock             # Locked dependencies
├── .env.example            # Environment variables template
├── Makefile                # Common commands
└── README.md
```

## Web Framework

### FastAPI
- **Version**: 0.104+
- **Usage**: HTTP API endpoints
- **Location**: `src/interface/http/`
- **Package**: `fastapi`

#### Key Features
- Automatic OpenAPI documentation
- Pydantic validation
- Async support
- Dependency injection
- Type hints

#### Middleware
- CORS: `fastapi.middleware.cors`
- Authentication: Custom JWT middleware
- Logging: Custom logger middleware
- Exception handling: Custom exception handlers

## ORM Framework

### SQLAlchemy
- **Version**: 2.0+
- **Usage**: Database ORM
- **Location**: `src/infrastructure/persistence/`
- **Package**: `sqlalchemy`

#### SQLAlchemy 2.0 Features
- Declarative mapping with mapped_column
- Async support (asyncio)
- Type hints support
- Relationship loading strategies

#### Migration
- **Tool**: Alembic
- **Location**: `migrations/`
- **Package**: `alembic`

#### Migration Files
```
migrations/
├── versions/
│   ├── 001_create_users_table.py
│   ├── 002_create_roles_table.py
│   └── 003_create_user_roles_table.py
├── env.py
├── script.py.mako
└── alembic.ini
```

**Migration Naming Convention**:
- Format: `{version}_{description}.py`
- Version: Sequential number (001, 002, etc.)
- Description: Snake_case description

## Database

### PostgreSQL
- **Version**: 14+
- **Driver**: `asyncpg` (async) or `psycopg2` (sync)
- **Connection**: SQLAlchemy engine

#### Connection Pool
- Use SQLAlchemy connection pooling
- Configure pool size and timeout
- Handle connection lifecycle

## Cache

### Redis
- **Version**: 7+
- **Client**: redis-py
- **Usage**: Caching, session storage
- **Location**: `src/infrastructure/cache/`
- **Package**: `redis`

#### Async Support
- Use `redis.asyncio` for async operations
- Connection pooling
- Serialization (JSON, pickle)

## Authentication & Authorization

### JWT
- **Library**: PyJWT
- **Usage**: Token generation and validation
- **Location**: `src/application/services/` (authentication service)
- **Package**: `pyjwt`

### Password Hashing
- **Library**: passlib with bcrypt
- **Usage**: Password hashing
- **Location**: `src/domain/value_objects/`
- **Package**: `passlib[bcrypt]`

## Configuration Management

### Pydantic Settings
- **Version**: 2.0+
- **Usage**: Configuration loading
- **Location**: `src/utils/config/`
- **Package**: `pydantic-settings`

#### Configuration File Format
- **Format**: Environment variables + .env file
- **Location**: `.env` (not committed), `.env.example` (template)

#### Configuration Sections
- Server configuration (host, port, workers)
- Database configuration (connection, pool settings)
- Redis configuration (host, port, db)
- JWT configuration (secret, token TTL)
- Log configuration (level, format)

**Example Configuration**:
```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    """Application settings."""
    
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=False
    )
    
    # Server
    server_host: str = "0.0.0.0"
    server_port: int = 8000
    
    # Database
    database_url: str
    database_pool_size: int = 10
    
    # Redis
    redis_url: str
    
    # JWT
    jwt_secret: str
    jwt_algorithm: str = "HS256"
    jwt_access_token_expire_minutes: int = 30
    
    # Logging
    log_level: str = "INFO"
```

## Logging

### Structlog
- **Version**: 23.0+
- **Usage**: Structured logging
- **Location**: `src/utils/logging/`
- **Package**: `structlog`

#### Log Levels
- DEBUG, INFO, WARNING, ERROR, CRITICAL

#### Log Format
- JSON format for production
- Console format for development
- Structured key-value pairs

**Example Configuration**:
```python
import structlog

structlog.configure(
    processors=[
        structlog.stdlib.filter_by_level,
        structlog.stdlib.add_logger_name,
        structlog.stdlib.add_log_level,
        structlog.stdlib.PositionalArgumentsFormatter(),
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.StackInfoRenderer(),
        structlog.processors.format_exc_info,
        structlog.processors.UnicodeDecoder(),
        structlog.processors.JSONRenderer()
    ],
    wrapper_class=structlog.stdlib.BoundLogger,
    logger_factory=structlog.stdlib.LoggerFactory(),
    cache_logger_on_first_use=True,
)
```

## Validation

### Pydantic
- **Version**: 2.0+
- **Usage**: Data validation (DTOs, config)
- **Location**: `src/application/dtos/`, `src/utils/config/`
- **Package**: `pydantic`

#### Validation Features
- Type validation
- Custom validators
- Field constraints
- Nested models

**Example DTO**:
```python
from pydantic import BaseModel, EmailStr, Field, field_validator

class CreateUserRequest(BaseModel):
    """Create user request DTO."""
    
    email: EmailStr
    username: str = Field(min_length=3, max_length=50)
    password: str = Field(min_length=8)
    
    @field_validator('username')
    @classmethod
    def validate_username(cls, v: str) -> str:
        if not v.isalnum():
            raise ValueError('Username must be alphanumeric')
        return v
```

## Testing

### Testing Framework
- **Framework**: pytest
- **Assertions**: Built-in assert
- **Mocking**: pytest-mock, unittest.mock
- **Package**: `pytest`, `pytest-asyncio`, `pytest-cov`

#### Test Structure
```
tests/
├── unit/
│   ├── domain/
│   │   ├── test_user.py
│   │   └── test_email.py
│   └── application/
│       └── test_user_service.py
├── integration/
│   └── infrastructure/
│       └── test_user_repository.py
└── e2e/
    └── interface/
        └── test_user_api.py
```

#### Test Types
- **Unit Tests**: Domain layer (no external dependencies)
- **Integration Tests**: Infrastructure layer (real database)
- **E2E Tests**: Interface layer (HTTP/gRPC)

#### Test Coverage
- **Target**: 80%+ coverage
- **Command**: `pytest --cov=src --cov-report=html`

#### Fixtures
```python
import pytest
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import sessionmaker

@pytest.fixture
async def db_session():
    """Database session fixture."""
    engine = create_async_engine("sqlite+aiosqlite:///:memory:")
    async_session = sessionmaker(
        engine, class_=AsyncSession, expire_on_commit=False
    )
    
    async with async_session() as session:
        yield session
```

## API Documentation

### OpenAPI/Swagger
- **Library**: FastAPI built-in
- **Usage**: Automatic API documentation
- **Endpoints**: `/docs` (Swagger UI), `/redoc` (ReDoc)

#### Documentation Annotations
```python
from fastapi import APIRouter, status
from src.application.dtos.user_dto import CreateUserRequest, UserResponse

router = APIRouter(prefix="/users", tags=["users"])

@router.post(
    "/",
    response_model=UserResponse,
    status_code=status.HTTP_201_CREATED,
    summary="Create new user",
    description="Create a new user account with email and password"
)
async def create_user(request: CreateUserRequest) -> UserResponse:
    """Create new user."""
    ...
```

## Dependency Injection

### Dependency Injector
- **Package**: `dependency-injector`
- **Version**: 4.41+
- **Usage**: Dependency injection container
- **Location**: `src/utils/container/`

**Example Container**:
```python
from dependency_injector import containers, providers
from src.infrastructure.persistence.repositories.user_repository_impl import UserRepositoryImpl
from src.application.services.user_service import UserService

class Container(containers.DeclarativeContainer):
    """Dependency injection container."""
    
    config = providers.Configuration()
    
    # Database
    db_engine = providers.Singleton(
        create_async_engine,
        config.database_url
    )
    
    # Repositories
    user_repository = providers.Factory(
        UserRepositoryImpl,
        session_factory=db_engine
    )
    
    # Services
    user_service = providers.Factory(
        UserService,
        user_repository=user_repository
    )
```

## Async Support

### Asyncio
- Use async/await for I/O operations
- Async database operations (SQLAlchemy async)
- Async HTTP endpoints (FastAPI)
- Async repository methods

**Example Async Repository**:
```python
from typing import Optional
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select
from src.domain.aggregates.user.user import User
from src.domain.value_objects.user_id import UserId

class UserRepositoryImpl:
    """User repository implementation."""
    
    def __init__(self, session: AsyncSession):
        self._session = session
    
    async def find_by_id(self, user_id: UserId) -> Optional[User]:
        """Find user by ID."""
        result = await self._session.execute(
            select(UserModel).where(UserModel.id == user_id.value)
        )
        user_model = result.scalar_one_or_none()
        if user_model is None:
            return None
        return self._mapper.to_domain(user_model)
```

## Build & Deployment

### Poetry
- **Package Manager**: Poetry
- **Configuration**: `pyproject.toml`
- **Lock File**: `poetry.lock`

#### Common Commands
```bash
poetry install          # Install dependencies
poetry add package      # Add dependency
poetry remove package   # Remove dependency
poetry update           # Update dependencies
poetry run pytest       # Run tests
poetry build            # Build package
```

### Makefile
Standard Makefile commands:
```makefile
.PHONY: install test lint format run migrate

install:
	poetry install

test:
	poetry run pytest --cov=src

lint:
	poetry run ruff check src/
	poetry run mypy src/

format:
	poetry run black src/
	poetry run ruff check --fix src/

run:
	poetry run uvicorn src.main:app --reload

migrate:
	poetry run alembic upgrade head

migrate-create:
	poetry run alembic revision --autogenerate -m "$(message)"
```

### Docker
- **Base image**: python:3.11-slim
- **Multi-stage build**: Yes
- **Location**: `Dockerfile`

**Example Dockerfile**:
```dockerfile
FROM python:3.11-slim as builder

WORKDIR /app
COPY pyproject.toml poetry.lock ./
RUN pip install poetry && \
    poetry config virtualenvs.create false && \
    poetry install --no-dev --no-interaction --no-ansi

FROM python:3.11-slim

WORKDIR /app
COPY --from=builder /usr/local/lib/python3.11/site-packages /usr/local/lib/python3.11/site-packages
COPY src/ ./src/
COPY migrations/ ./migrations/

CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## Code Quality Tools

### Linting
- **Tool**: ruff
- **Version**: 0.1+
- **Config**: `pyproject.toml`

#### Ruff Configuration
```toml
[tool.ruff]
line-length = 100
target-version = "py311"
select = ["E", "F", "I", "N", "W", "UP"]
ignore = []

[tool.ruff.per-file-ignores]
"__init__.py" = ["F401"]
```

### Formatting
- **Tool**: black
- **Version**: 23.0+
- **Config**: `pyproject.toml`

#### Black Configuration
```toml
[tool.black]
line-length = 100
target-version = ['py311']
include = '\.pyi?$'
```

### Type Checking
- **Tool**: mypy
- **Version**: 1.5+
- **Config**: `pyproject.toml`

#### Mypy Configuration
```toml
[tool.mypy]
python_version = "3.11"
strict = true
warn_return_any = true
warn_unused_configs = true
disallow_untyped_defs = true
```

## Environment Variables

### Required Variables

#### Server Configuration
- `SERVER_HOST` - Server host address
- `SERVER_PORT` - Server port number
- `SERVER_WORKERS` - Number of workers

#### Database Configuration
- `DATABASE_URL` - Database connection URL
- `DATABASE_POOL_SIZE` - Connection pool size
- `DATABASE_POOL_TIMEOUT` - Pool timeout

#### Cache Configuration
- `REDIS_URL` - Redis connection URL

#### Authentication Configuration
- `JWT_SECRET` - JWT secret key
- `JWT_ALGORITHM` - JWT algorithm
- `JWT_ACCESS_TOKEN_EXPIRE_MINUTES` - Access token TTL

#### Logging Configuration
- `LOG_LEVEL` - Log level (DEBUG, INFO, WARNING, ERROR)

## Performance Guidelines

### Database
- Use connection pooling
- Use async operations
- Add indexes for frequently queried columns
- Use pagination for large result sets
- Use select/joinedload for eager loading

### Caching
- Cache frequently accessed data
- Set appropriate TTL
- Use cache-aside pattern
- Invalidate cache on updates

### API
- Use pagination for list endpoints
- Implement rate limiting
- Use compression (gzip)
- Set appropriate timeouts
- Use async endpoints

## Security Guidelines

### Authentication
- Use JWT for stateless authentication
- Store tokens securely
- Implement token refresh mechanism
- Use HTTPS in production

### Password
- Hash passwords with bcrypt
- Enforce password complexity
- Implement password reset flow
- Never log passwords

### API Security
- Validate all inputs (Pydantic)
- Sanitize outputs
- Implement CORS properly
- Use rate limiting
- Log security events

## Summary

This tech stack provides:
- ✅ Modern Python frameworks and libraries
- ✅ Robust database and caching solutions (SQLAlchemy, Redis)
- ✅ Comprehensive testing tools (pytest)
- ✅ API documentation generation (FastAPI)
- ✅ Dependency injection (dependency-injector)
- ✅ Code quality tools (ruff, black, mypy)
- ✅ Async support (asyncio, FastAPI)
- ✅ Type safety (type hints, Pydantic)
- ✅ Security best practices
- ✅ Performance optimization

**Key Features**:
- Type hints everywhere for better IDE support
- Async/await for I/O operations
- Pydantic for validation and configuration
- FastAPI for modern API development
- SQLAlchemy 2.0 for database operations
- Poetry for dependency management
