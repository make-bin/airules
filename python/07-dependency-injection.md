# Dependency Injection Standards (Python)

## Purpose

This document defines dependency injection standards for Python DDD projects using the dependency-injector library.

## Container-Based Dependency Injection

**Library**: `dependency-injector` (runtime DI container)  
**Container Location**: `src/utils/container/container.py`  
**Application Initialization**: `src/main.py`

### Registration Order (STRICT)

Dependencies MUST be registered in this exact order:

1. **Configuration** - Load config from environment
2. **Infrastructure Components** - Database, cache, external clients
3. **Domain Services** - Authentication, authorization services
4. **Application Services** - Use case implementations
5. **Interface Handlers** - HTTP/gRPC handlers
6. **Wire** - Call `container.wire()` to inject dependencies

### Dependency Injection Patterns

#### Constructor Injection (Recommended)

```python
from typing import Protocol
from src.domain.repositories.user_repository import UserRepository
from src.domain.aggregates.user.user import User

class UserService:
    """User application service."""
    
    def __init__(self, user_repository: UserRepository):
        self._user_repository = user_repository
    
    async def get_user(self, user_id: int) -> User:
        """Get user by ID."""
        return await self._user_repository.find_by_id(user_id)
```

#### FastAPI Dependency Injection

```python
from fastapi import Depends, APIRouter
from dependency_injector.wiring import inject, Provide
from src.utils.container.container import Container
from src.application.services.user_service import UserService

router = APIRouter()

@router.get("/users/{user_id}")
@inject
async def get_user(
    user_id: int,
    user_service: UserService = Depends(Provide[Container.user_service])
):
    """Get user by ID."""
    return await user_service.get_user(user_id)
```

## Container Structure

### Container Definition

```python
from dependency_injector import containers, providers
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import sessionmaker
from redis.asyncio import Redis

from src.utils.config.settings import Settings
from src.infrastructure.persistence.repositories.user_repository_impl import UserRepositoryImpl
from src.infrastructure.cache.redis_cache import RedisCache
from src.application.services.user_service import UserService
from src.application.services.auth_service import AuthService

class Container(containers.DeclarativeContainer):
    """Dependency injection container."""
    
    # Configuration
    config = providers.Configuration()
    
    # Database
    db_engine = providers.Singleton(
        create_async_engine,
        config.database_url,
        pool_size=config.database_pool_size,
        echo=config.database_echo
    )
    
    db_session_factory = providers.Singleton(
        sessionmaker,
        bind=db_engine,
        class_=AsyncSession,
        expire_on_commit=False
    )
    
    # Cache
    redis_client = providers.Singleton(
        Redis.from_url,
        config.redis_url,
        encoding="utf-8",
        decode_responses=True
    )
    
    cache = providers.Factory(
        RedisCache,
        client=redis_client
    )
    
    # Repositories
    user_repository = providers.Factory(
        UserRepositoryImpl,
        session_factory=db_session_factory
    )
    
    # Application Services
    user_service = providers.Factory(
        UserService,
        user_repository=user_repository,
        cache=cache
    )
    
    auth_service = providers.Factory(
        AuthService,
        user_repository=user_repository
    )
```

## Provider Types

### Singleton Provider
- Single instance shared across application
- Use for: Database connections, cache clients, configuration

```python
db_engine = providers.Singleton(
    create_async_engine,
    config.database_url
)
```

### Factory Provider
- New instance on each injection
- Use for: Services, repositories

```python
user_service = providers.Factory(
    UserService,
    user_repository=user_repository
)
```

### Configuration Provider
- Configuration values from environment
- Use for: Application settings

```python
config = providers.Configuration()
config.from_pydantic(Settings())
```

## Application Initialization

### Main Application Setup

```python
from fastapi import FastAPI
from contextlib import asynccontextmanager
from src.utils.container.container import Container
from src.utils.config.settings import Settings
from src.interface.http.routers import user_router, auth_router

@asynccontextmanager
async def lifespan(app: FastAPI):
    """Application lifespan manager."""
    # Startup
    container = Container()
    settings = Settings()
    container.config.from_pydantic(settings)
    
    # Wire dependencies
    container.wire(modules=[
        "src.interface.http.routers.user_router",
        "src.interface.http.routers.auth_router"
    ])
    
    app.state.container = container
    
    yield
    
    # Shutdown
    await container.db_engine().dispose()
    await container.redis_client().close()

def create_app() -> FastAPI:
    """Create FastAPI application."""
    app = FastAPI(
        title="DDD API",
        version="1.0.0",
        lifespan=lifespan
    )
    
    # Include routers
    app.include_router(user_router.router)
    app.include_router(auth_router.router)
    
    return app

app = create_app()
```

## Adding New Components

### New Application Service

1. Define service class with constructor injection
2. Register in container with `providers.Factory`
3. Wire in main application
4. Use in FastAPI endpoints with `Depends(Provide[Container.service])`

**Example**:
```python
# 1. Define service
class OrderService:
    def __init__(self, order_repository: OrderRepository):
        self._order_repository = order_repository

# 2. Register in container
class Container(containers.DeclarativeContainer):
    order_repository = providers.Factory(OrderRepositoryImpl, ...)
    order_service = providers.Factory(
        OrderService,
        order_repository=order_repository
    )

# 3. Wire in main.py
container.wire(modules=["src.interface.http.routers.order_router"])

# 4. Use in endpoint
@router.get("/orders/{order_id}")
@inject
async def get_order(
    order_id: int,
    order_service: OrderService = Depends(Provide[Container.order_service])
):
    return await order_service.get_order(order_id)
```

### New Domain Service

1. Define service protocol in domain layer
2. Implement service in infrastructure layer
3. Register in container with `providers.Factory`
4. Inject into application services

**Example**:
```python
# 1. Define protocol (domain layer)
class EmailService(Protocol):
    async def send_email(self, to: str, subject: str, body: str) -> None:
        ...

# 2. Implement (infrastructure layer)
class SMTPEmailService:
    async def send_email(self, to: str, subject: str, body: str) -> None:
        # Implementation
        pass

# 3. Register in container
class Container(containers.DeclarativeContainer):
    email_service = providers.Factory(SMTPEmailService)

# 4. Inject into application service
class UserService:
    def __init__(
        self,
        user_repository: UserRepository,
        email_service: EmailService
    ):
        self._user_repository = user_repository
        self._email_service = email_service
```

### New Infrastructure Component

1. Define interface in domain layer (if needed)
2. Implement in infrastructure layer
3. Register with `providers.Singleton` or `providers.Factory`
4. Inject into dependent services

**Example**:
```python
# 1. Define interface (domain layer)
class Cache(Protocol):
    async def get(self, key: str) -> Optional[str]:
        ...
    async def set(self, key: str, value: str, ttl: int) -> None:
        ...

# 2. Implement (infrastructure layer)
class RedisCache:
    def __init__(self, client: Redis):
        self._client = client
    
    async def get(self, key: str) -> Optional[str]:
        return await self._client.get(key)
    
    async def set(self, key: str, value: str, ttl: int) -> None:
        await self._client.setex(key, ttl, value)

# 3. Register in container
class Container(containers.DeclarativeContainer):
    redis_client = providers.Singleton(Redis.from_url, config.redis_url)
    cache = providers.Factory(RedisCache, client=redis_client)

# 4. Inject into service
class UserService:
    def __init__(self, user_repository: UserRepository, cache: Cache):
        self._user_repository = user_repository
        self._cache = cache
```

## Common Patterns

### Database Session Management

**Use context manager for session lifecycle**:

```python
from sqlalchemy.ext.asyncio import AsyncSession
from typing import AsyncGenerator

class UserRepositoryImpl:
    """User repository implementation."""
    
    def __init__(self, session_factory):
        self._session_factory = session_factory
    
    async def _get_session(self) -> AsyncGenerator[AsyncSession, None]:
        """Get database session."""
        async with self._session_factory() as session:
            yield session
    
    async def find_by_id(self, user_id: UserId) -> Optional[User]:
        """Find user by ID."""
        async with self._session_factory() as session:
            result = await session.execute(
                select(UserModel).where(UserModel.id == user_id.value)
            )
            user_model = result.scalar_one_or_none()
            if user_model is None:
                return None
            return self._mapper.to_domain(user_model)
```

### Unit of Work Pattern

**Manage transactions in application layer**:

```python
from sqlalchemy.ext.asyncio import AsyncSession
from typing import AsyncContextManager

class UnitOfWork:
    """Unit of work for transaction management."""
    
    def __init__(self, session_factory):
        self._session_factory = session_factory
        self._session: Optional[AsyncSession] = None
    
    async def __aenter__(self) -> 'UnitOfWork':
        """Enter context manager."""
        self._session = self._session_factory()
        await self._session.__aenter__()
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        """Exit context manager."""
        if exc_type is None:
            await self._session.commit()
        else:
            await self._session.rollback()
        await self._session.__aexit__(exc_type, exc_val, exc_tb)
    
    @property
    def session(self) -> AsyncSession:
        """Get current session."""
        return self._session

# Usage in application service
class UserService:
    def __init__(self, uow_factory):
        self._uow_factory = uow_factory
    
    async def create_user(self, request: CreateUserRequest) -> User:
        """Create new user."""
        async with self._uow_factory() as uow:
            # All operations in same transaction
            user = User(...)
            await user_repository.create(user)
            await event_repository.create(UserCreatedEvent(...))
            # Commit happens automatically on exit
```

## Testing with Dependency Injection

### Override Dependencies in Tests

```python
import pytest
from unittest.mock import AsyncMock
from src.utils.container.container import Container
from src.application.services.user_service import UserService

@pytest.fixture
def container():
    """Test container."""
    container = Container()
    
    # Override with mocks
    mock_repository = AsyncMock()
    container.user_repository.override(mock_repository)
    
    return container

@pytest.mark.asyncio
async def test_get_user(container):
    """Test get user."""
    # Arrange
    mock_repository = container.user_repository()
    mock_repository.find_by_id.return_value = User(...)
    
    user_service = container.user_service()
    
    # Act
    user = await user_service.get_user(1)
    
    # Assert
    assert user is not None
    mock_repository.find_by_id.assert_called_once()
```

## Common Mistakes

### ❌ Circular Dependencies

```python
# WRONG - Circular dependency
class UserService:
    def __init__(self, order_service: OrderService):
        self._order_service = order_service

class OrderService:
    def __init__(self, user_service: UserService):
        self._user_service = user_service

# CORRECT - Use domain events or separate service
class UserService:
    def __init__(self, user_repository: UserRepository):
        self._user_repository = user_repository

class OrderService:
    def __init__(self, order_repository: OrderRepository):
        self._order_repository = order_repository
```

### ❌ Service Locator Pattern

```python
# WRONG - Service locator anti-pattern
class UserService:
    def get_user(self, user_id: int):
        repository = container.user_repository()  # ❌ NO
        return repository.find_by_id(user_id)

# CORRECT - Constructor injection
class UserService:
    def __init__(self, user_repository: UserRepository):
        self._user_repository = user_repository
    
    def get_user(self, user_id: int):
        return self._user_repository.find_by_id(user_id)
```

### ❌ Global Container Access

```python
# WRONG - Global container
from src.utils.container.container import container

class UserService:
    def get_user(self, user_id: int):
        repository = container.user_repository()  # ❌ NO
        return repository.find_by_id(user_id)

# CORRECT - Inject dependencies
class UserService:
    def __init__(self, user_repository: UserRepository):
        self._user_repository = user_repository
```

## Initialization Flow

1. **Load Configuration** - `Settings()` from environment
2. **Create Container** - `Container()`
3. **Configure Container** - `container.config.from_pydantic(settings)`
4. **Wire Modules** - `container.wire(modules=[...])`
5. **Create Application** - `FastAPI(lifespan=lifespan)`
6. **Start Server** - `uvicorn.run(app)`
7. **Graceful Shutdown** - Dispose resources in lifespan

## Key Principles

- **Constructor Injection** - Inject dependencies via constructor
- **Protocol-Based** - Use Protocol for interfaces
- **Factory Pattern** - Use Factory provider for services
- **Singleton Pattern** - Use Singleton for shared resources
- **Explicit Wiring** - Wire modules explicitly
- **No Service Locator** - Never access container directly in services
- **Testability** - Override dependencies in tests

## Summary

This dependency injection approach provides:
- ✅ Clear dependency graph
- ✅ Easy testing with mocks
- ✅ Flexible configuration
- ✅ Type-safe injection
- ✅ Explicit dependencies
- ✅ No global state
- ✅ Lifecycle management
- ✅ FastAPI integration

**Key Features**:
- Container-based dependency injection
- Constructor injection pattern
- FastAPI Depends integration
- Protocol-based interfaces
- Easy testing with overrides
- Explicit wiring
