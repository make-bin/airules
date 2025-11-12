# Python DDD Architecture Standards

This directory contains Python-specific adaptations of the Domain-Driven Design (DDD) architecture standards.

## Overview

These standards have been converted from Go to Python, adapting the patterns and practices to Python's ecosystem, syntax, and best practices.

## Key Differences from Go Standards

### Language & Syntax
- **Go**: Structs with methods, interfaces
- **Python**: Classes with methods, Protocols/ABC

### Type System
- **Go**: Static typing with explicit types
- **Python**: Dynamic typing with type hints (PEP 484, 544)

### Immutability
- **Go**: No built-in immutability
- **Python**: `@dataclass(frozen=True)` for immutable objects

### Dependency Injection
- **Go**: `github.com/barnettZQG/inject` (struct tags)
- **Python**: `dependency-injector` (constructor injection)

### Web Framework
- **Go**: Gin
- **Python**: FastAPI

### ORM
- **Go**: GORM
- **Python**: SQLAlchemy 2.0

### Database Migrations
- **Go**: golang-migrate
- **Python**: Alembic

### Configuration
- **Go**: Viper (YAML)
- **Python**: pydantic-settings (environment variables)

### Logging
- **Go**: Zap
- **Python**: structlog

### Testing
- **Go**: testing package + testify
- **Python**: pytest + pytest-asyncio

### Async Support
- **Go**: Goroutines and channels
- **Python**: async/await with asyncio

## Project Structure Comparison

### Go Structure
```
pkg/
├── domain/
├── application/
├── infrastructure/
├── interface/
└── utils/
```

### Python Structure
```
src/
├── domain/
├── application/
├── infrastructure/
├── interface/
└── utils/
```

## Available Documents

### Complete Architecture Standards
- **00-architecture-overview.md** - Overall DDD architecture principles
- **01-domain-layer.md** - Domain layer standards (aggregates, entities, value objects)
- **02-application-layer.md** - Application services, DTOs, and assemblers
- **03-infrastructure-layer.md** - Repository implementations, SQLAlchemy, and persistence
- **04-interface-layer.md** - FastAPI routers, HTTP handlers, and middleware
- **05-utils-layer.md** - Shared utilities and helpers
- **06-tech-stack.md** - Python technology stack (FastAPI, SQLAlchemy, etc.)
- **07-dependency-injection.md** - Dependency injection with dependency-injector

## Quick Start

### 1. Project Setup

```bash
# Create project structure
mkdir -p src/{domain,application,infrastructure,interface,utils}
mkdir -p tests/{unit,integration,e2e}

# Initialize Poetry
poetry init
poetry add fastapi uvicorn sqlalchemy alembic redis pydantic-settings structlog dependency-injector
poetry add --group dev pytest pytest-asyncio pytest-cov black ruff mypy
```

### 2. Domain Layer Example

```python
# src/domain/value_objects/email.py
from dataclasses import dataclass
import re

@dataclass(frozen=True)
class Email:
    """Email value object."""
    
    value: str
    
    def __post_init__(self) -> None:
        if not re.match(r'^[^@]+@[^@]+\.[^@]+$', self.value):
            raise ValueError(f"Invalid email: {self.value}")

# src/domain/aggregates/user/user.py
from dataclasses import dataclass, field
from datetime import datetime
from src.domain.value_objects.email import Email

@dataclass
class User:
    """User aggregate root."""
    
    _id: int = field(repr=False)
    _email: Email = field(repr=False)
    _is_active: bool = field(default=True, repr=False)
    
    @property
    def id(self) -> int:
        return self._id
    
    @property
    def email(self) -> Email:
        return self._email
    
    def activate(self) -> None:
        self._is_active = True
```

### 3. Repository Protocol

```python
# src/domain/repositories/user_repository.py
from typing import Protocol, Optional
from src.domain.aggregates.user.user import User

class UserRepository(Protocol):
    """User repository protocol."""
    
    async def find_by_id(self, user_id: int) -> Optional[User]:
        """Find user by ID."""
        ...
    
    async def create(self, user: User) -> User:
        """Create new user."""
        ...
```

### 4. Application Service

```python
# src/application/services/user_service.py
from src.domain.repositories.user_repository import UserRepository
from src.domain.aggregates.user.user import User

class UserService:
    """User application service."""
    
    def __init__(self, user_repository: UserRepository):
        self._user_repository = user_repository
    
    async def get_user(self, user_id: int) -> User:
        """Get user by ID."""
        user = await self._user_repository.find_by_id(user_id)
        if user is None:
            raise UserNotFoundException(user_id)
        return user
```

### 5. FastAPI Router

```python
# src/interface/http/routers/user_router.py
from fastapi import APIRouter, Depends
from dependency_injector.wiring import inject, Provide
from src.utils.container.container import Container
from src.application.services.user_service import UserService

router = APIRouter(prefix="/users", tags=["users"])

@router.get("/{user_id}")
@inject
async def get_user(
    user_id: int,
    user_service: UserService = Depends(Provide[Container.user_service])
):
    """Get user by ID."""
    return await user_service.get_user(user_id)
```

## Key Python Patterns

### 1. Immutable Value Objects
```python
@dataclass(frozen=True)
class Email:
    value: str
    
    def __post_init__(self) -> None:
        # Validation logic
        pass
```

### 2. Protocol-Based Interfaces
```python
from typing import Protocol

class Repository(Protocol):
    async def find_by_id(self, id: int) -> Optional[Entity]:
        ...
```

### 3. Async/Await
```python
async def get_user(self, user_id: int) -> User:
    return await self._repository.find_by_id(user_id)
```

### 4. Type Hints
```python
from typing import Optional, List

def find_users(self, limit: int = 10) -> List[User]:
    ...
```

### 5. Pydantic for DTOs
```python
from pydantic import BaseModel, EmailStr

class CreateUserRequest(BaseModel):
    email: EmailStr
    username: str
```

## Testing Examples

### Unit Test (Domain)
```python
import pytest
from src.domain.value_objects.email import Email

def test_email_valid():
    email = Email("user@example.com")
    assert email.value == "user@example.com"

def test_email_invalid():
    with pytest.raises(ValueError):
        Email("invalid-email")
```

### Integration Test (Repository)
```python
import pytest
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession

@pytest.mark.asyncio
async def test_user_repository_create(db_session: AsyncSession):
    repository = UserRepositoryImpl(db_session)
    user = User(...)
    
    created_user = await repository.create(user)
    
    assert created_user.id is not None
```

## Best Practices

### ✅ DO
- Use type hints everywhere
- Use `@dataclass(frozen=True)` for value objects
- Use Protocol for interfaces
- Use async/await for I/O operations
- Use Pydantic for validation
- Use dependency injection
- Follow PEP 8 style guide

### ❌ DON'T
- Don't use mutable default arguments
- Don't put business logic in DTOs
- Don't access database from application layer
- Don't use global state
- Don't skip type hints
- Don't use `Any` type unnecessarily

## Tools & Commands

### Code Quality
```bash
# Format code
poetry run black src/

# Lint code
poetry run ruff check src/

# Type check
poetry run mypy src/

# Run tests
poetry run pytest

# Coverage
poetry run pytest --cov=src --cov-report=html
```

### Database
```bash
# Create migration
poetry run alembic revision --autogenerate -m "description"

# Run migrations
poetry run alembic upgrade head

# Rollback migration
poetry run alembic downgrade -1
```

### Development
```bash
# Run server
poetry run uvicorn src.main:app --reload

# Run with hot reload
poetry run uvicorn src.main:app --reload --port 8000
```

## Resources

### Python DDD
- [Python Type Hints](https://docs.python.org/3/library/typing.html)
- [Dataclasses](https://docs.python.org/3/library/dataclasses.html)
- [Protocols (PEP 544)](https://peps.python.org/pep-0544/)

### Frameworks
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [SQLAlchemy 2.0](https://docs.sqlalchemy.org/en/20/)
- [Pydantic](https://docs.pydantic.dev/)
- [dependency-injector](https://python-dependency-injector.ets-labs.org/)

### Testing
- [pytest](https://docs.pytest.org/)
- [pytest-asyncio](https://pytest-asyncio.readthedocs.io/)

### Code Quality
- [black](https://black.readthedocs.io/)
- [ruff](https://docs.astral.sh/ruff/)
- [mypy](https://mypy.readthedocs.io/)

## Contributing

When adding new Python standards:
1. Follow the existing document structure
2. Include Python-specific examples
3. Use type hints in all examples
4. Include async/await patterns where appropriate
5. Provide pytest test examples
6. Reference Python PEPs where relevant

## Migration from Go

If you're migrating from the Go standards:
1. Replace struct tags with constructor injection
2. Replace interfaces with Protocols
3. Replace GORM with SQLAlchemy
4. Replace Gin with FastAPI
5. Replace golang-migrate with Alembic
6. Add type hints everywhere
7. Use async/await for I/O operations
8. Use Pydantic for validation

## Summary

These Python standards maintain the same DDD principles as the Go standards while adapting to Python's:
- Dynamic typing with type hints
- Async/await concurrency model
- Rich ecosystem (FastAPI, SQLAlchemy, Pydantic)
- Testing culture (pytest)
- Code quality tools (black, ruff, mypy)

The goal is to write clean, maintainable, testable Python code that follows DDD principles.
