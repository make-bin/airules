# Interface Layer Standards (Python)

## Purpose

The Interface Layer handles external communication protocols (HTTP, gRPC, CLI). It transforms external requests into application service calls and formats responses.

## Location

```
src/interface/
├── http/              # HTTP handlers (FastAPI)
│   ├── routers/       # API routers
│   │   ├── __init__.py
│   │   ├── user_router.py
│   │   ├── auth_router.py
│   │   └── health_router.py
│   ├── dependencies/  # FastAPI dependencies
│   │   ├── __init__.py
│   │   ├── auth.py
│   │   └── pagination.py
│   ├── middleware/    # HTTP middleware
│   │   ├── __init__.py
│   │   ├── logging_middleware.py
│   │   └── cors_middleware.py
│   └── responses/     # Response helpers
│       ├── __init__.py
│       └── api_response.py
├── grpc/              # gRPC service implementations
│   └── services/
└── cli/               # CLI commands
    └── commands/
```

## Core Principles

### 1. Protocol Handling
- Handle HTTP/gRPC/CLI protocols
- Transform requests to DTOs
- Format responses
- NO business logic

### 2. Dependency Rule
**Interface layer can depend on**:
- ✅ `src/application/` - Application services and DTOs
- ✅ `src/domain/` - Domain exceptions (for error handling)
- ✅ `src/utils/` - Technical utilities
- ❌ NO `src/infrastructure/` - Interface doesn't know about database

### 3. Separation of Concerns
- Protocol-specific code only
- Delegate to application services
- Handle authentication/authorization
- Format responses consistently

## HTTP Layer (FastAPI)

### FastAPI Routers

FastAPI routers handle HTTP requests and responses.

#### Router Structure
```
src/interface/http/routers/
├── __init__.py
├── user_router.py
├── auth_router.py
└── health_router.py
```

#### Router Rules
- ✅ Handle HTTP requests and responses
- ✅ Validate requests with Pydantic
- ✅ Call application services
- ✅ Format responses consistently
- ✅ Handle errors and convert to HTTP status codes
- ❌ NO business logic
- ❌ NO direct repository access
- ❌ NO database operations

### Example Router

```python
# src/interface/http/routers/user_router.py
from typing import List, Optional
from fastapi import APIRouter, Depends, HTTPException, status, Query
from dependency_injector.wiring import inject, Provide

from src.utils.container.container import Container
from src.application.services.user_service import UserService
from src.application.dtos.user_dto import (
    CreateUserRequest,
    UpdateUserRequest,
    UserResponse,
    UserListResponse
)
from src.application.exceptions import NotFoundException, ConflictException
from src.interface.http.dependencies.auth import get_current_user
from src.interface.http.responses.api_response import APIResponse

router = APIRouter(prefix="/api/v1/users", tags=["users"])


@router.post(
    "/",
    response_model=UserResponse,
    status_code=status.HTTP_201_CREATED,
    summary="Create new user",
    description="Create a new user account with email, username, and password"
)
@inject
async def create_user(
    request: CreateUserRequest,
    user_service: UserService = Depends(Provide[Container.user_service])
) -> UserResponse:
    """Create new user."""
    try:
        return await user_service.create_user(request)
    except ConflictException as e:
        raise HTTPException(
            status_code=status.HTTP_409_CONFLICT,
            detail=str(e)
        )
    except Exception as e:
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail="Internal server error"
        )


@router.get(
    "/{user_id}",
    response_model=UserResponse,
    summary="Get user by ID",
    description="Retrieve user information by user ID"
)
@inject
async def get_user(
    user_id: int,
    user_service: UserService = Depends(Provide[Container.user_service]),
    current_user: UserResponse = Depends(get_current_user)
) -> UserResponse:
    """Get user by ID."""
    try:
        return await user_service.get_user(user_id)
    except NotFoundException as e:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=str(e)
        )


@router.get(
    "/",
    response_model=List[UserResponse],
    summary="List users",
    description="List users with optional filtering and pagination"
)
@inject
async def list_users(
    is_active: Optional[bool] = Query(None, description="Filter by active status"),
    keyword: Optional[str] = Query(None, description="Search keyword"),
    offset: int = Query(0, ge=0, description="Pagination offset"),
    limit: int = Query(10, ge=1, le=100, description="Pagination limit"),
    user_service: UserService = Depends(Provide[Container.user_service]),
    current_user: UserResponse = Depends(get_current_user)
) -> List[UserResponse]:
    """List users."""
    return await user_service.list_users(
        is_active=is_active,
        keyword=keyword,
        offset=offset,
        limit=limit
    )


@router.put(
    "/{user_id}",
    response_model=UserResponse,
    summary="Update user",
    description="Update user information"
)
@inject
async def update_user(
    user_id: int,
    request: UpdateUserRequest,
    user_service: UserService = Depends(Provide[Container.user_service]),
    current_user: UserResponse = Depends(get_current_user)
) -> UserResponse:
    """Update user."""
    try:
        return await user_service.update_user(user_id, request)
    except NotFoundException as e:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=str(e)
        )


@router.delete(
    "/{user_id}",
    status_code=status.HTTP_204_NO_CONTENT,
    summary="Delete user",
    description="Delete user by ID"
)
@inject
async def delete_user(
    user_id: int,
    user_service: UserService = Depends(Provide[Container.user_service]),
    current_user: UserResponse = Depends(get_current_user)
) -> None:
    """Delete user."""
    try:
        await user_service.delete_user(user_id)
    except NotFoundException as e:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=str(e)
        )
```

### Authentication Router

```python
# src/interface/http/routers/auth_router.py
from fastapi import APIRouter, Depends, HTTPException, status
from dependency_injector.wiring import inject, Provide

from src.utils.container.container import Container
from src.application.services.auth_service import AuthService
from src.application.dtos.auth_dto import LoginRequest, LoginResponse, RefreshTokenRequest
from src.application.exceptions import UnauthorizedException

router = APIRouter(prefix="/api/v1/auth", tags=["authentication"])


@router.post(
    "/login",
    response_model=LoginResponse,
    summary="User login",
    description="Authenticate user and return access token"
)
@inject
async def login(
    request: LoginRequest,
    auth_service: AuthService = Depends(Provide[Container.auth_service])
) -> LoginResponse:
    """User login."""
    try:
        return await auth_service.login(request)
    except UnauthorizedException as e:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail=str(e),
            headers={"WWW-Authenticate": "Bearer"}
        )


@router.post(
    "/refresh",
    response_model=LoginResponse,
    summary="Refresh token",
    description="Refresh access token using refresh token"
)
@inject
async def refresh_token(
    request: RefreshTokenRequest,
    auth_service: AuthService = Depends(Provide[Container.auth_service])
) -> LoginResponse:
    """Refresh access token."""
    try:
        return await auth_service.refresh_token(request)
    except UnauthorizedException as e:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail=str(e),
            headers={"WWW-Authenticate": "Bearer"}
        )
```

### Health Check Router

```python
# src/interface/http/routers/health_router.py
from fastapi import APIRouter, status
from pydantic import BaseModel

router = APIRouter(prefix="/api/v1", tags=["health"])


class HealthResponse(BaseModel):
    """Health check response."""
    status: str
    version: str


@router.get(
    "/health",
    response_model=HealthResponse,
    status_code=status.HTTP_200_OK,
    summary="Health check",
    description="Check if the service is healthy"
)
async def health_check() -> HealthResponse:
    """Health check endpoint."""
    return HealthResponse(status="ok", version="1.0.0")
```

## FastAPI Dependencies

### Authentication Dependency

```python
# src/interface/http/dependencies/auth.py
from typing import Optional
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from dependency_injector.wiring import inject, Provide

from src.utils.container.container import Container
from src.application.services.auth_service import AuthService
from src.application.dtos.user_dto import UserResponse

security = HTTPBearer()


@inject
async def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security),
    auth_service: AuthService = Depends(Provide[Container.auth_service])
) -> UserResponse:
    """Get current authenticated user."""
    token = credentials.credentials
    
    try:
        user = await auth_service.verify_token(token)
        return user
    except Exception:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid authentication credentials",
            headers={"WWW-Authenticate": "Bearer"}
        )


async def get_current_active_user(
    current_user: UserResponse = Depends(get_current_user)
) -> UserResponse:
    """Get current active user."""
    if not current_user.is_active:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Inactive user"
        )
    return current_user
```

### Pagination Dependency

```python
# src/interface/http/dependencies/pagination.py
from fastapi import Query
from pydantic import BaseModel

class PaginationParams(BaseModel):
    """Pagination parameters."""
    offset: int
    limit: int


async def get_pagination_params(
    offset: int = Query(0, ge=0, description="Pagination offset"),
    limit: int = Query(10, ge=1, le=100, description="Pagination limit")
) -> PaginationParams:
    """Get pagination parameters."""
    return PaginationParams(offset=offset, limit=limit)
```

## Middleware

### Logging Middleware

```python
# src/interface/http/middleware/logging_middleware.py
import time
import structlog
from fastapi import Request
from starlette.middleware.base import BaseHTTPMiddleware

logger = structlog.get_logger()


class LoggingMiddleware(BaseHTTPMiddleware):
    """Logging middleware for HTTP requests."""
    
    async def dispatch(self, request: Request, call_next):
        """Log HTTP requests and responses."""
        start_time = time.time()
        
        # Log request
        logger.info(
            "http_request",
            method=request.method,
            path=request.url.path,
            client=request.client.host if request.client else None
        )
        
        # Process request
        response = await call_next(request)
        
        # Log response
        duration = time.time() - start_time
        logger.info(
            "http_response",
            method=request.method,
            path=request.url.path,
            status_code=response.status_code,
            duration=f"{duration:.3f}s"
        )
        
        return response
```

### CORS Middleware

```python
# src/interface/http/middleware/cors_middleware.py
from fastapi.middleware.cors import CORSMiddleware

def setup_cors(app):
    """Setup CORS middleware."""
    app.add_middleware(
        CORSMiddleware,
        allow_origins=["*"],  # Configure based on environment
        allow_credentials=True,
        allow_methods=["*"],
        allow_headers=["*"]
    )
```

## Error Handling

### Exception Handlers

```python
# src/interface/http/responses/exception_handlers.py
from fastapi import Request, status
from fastapi.responses import JSONResponse
from fastapi.exceptions import RequestValidationError
from pydantic import ValidationError

from src.application.exceptions import (
    ApplicationException,
    NotFoundException,
    ConflictException,
    UnauthorizedException,
    ForbiddenException
)


async def application_exception_handler(request: Request, exc: ApplicationException):
    """Handle application exceptions."""
    return JSONResponse(
        status_code=status.HTTP_400_BAD_REQUEST,
        content={"detail": str(exc)}
    )


async def not_found_exception_handler(request: Request, exc: NotFoundException):
    """Handle not found exceptions."""
    return JSONResponse(
        status_code=status.HTTP_404_NOT_FOUND,
        content={"detail": str(exc)}
    )


async def conflict_exception_handler(request: Request, exc: ConflictException):
    """Handle conflict exceptions."""
    return JSONResponse(
        status_code=status.HTTP_409_CONFLICT,
        content={"detail": str(exc)}
    )


async def unauthorized_exception_handler(request: Request, exc: UnauthorizedException):
    """Handle unauthorized exceptions."""
    return JSONResponse(
        status_code=status.HTTP_401_UNAUTHORIZED,
        content={"detail": str(exc)},
        headers={"WWW-Authenticate": "Bearer"}
    )


async def forbidden_exception_handler(request: Request, exc: ForbiddenException):
    """Handle forbidden exceptions."""
    return JSONResponse(
        status_code=status.HTTP_403_FORBIDDEN,
        content={"detail": str(exc)}
    )


async def validation_exception_handler(request: Request, exc: RequestValidationError):
    """Handle validation exceptions."""
    return JSONResponse(
        status_code=status.HTTP_422_UNPROCESSABLE_ENTITY,
        content={"detail": exc.errors()}
    )


def setup_exception_handlers(app):
    """Setup exception handlers."""
    app.add_exception_handler(ApplicationException, application_exception_handler)
    app.add_exception_handler(NotFoundException, not_found_exception_handler)
    app.add_exception_handler(ConflictException, conflict_exception_handler)
    app.add_exception_handler(UnauthorizedException, unauthorized_exception_handler)
    app.add_exception_handler(ForbiddenException, forbidden_exception_handler)
    app.add_exception_handler(RequestValidationError, validation_exception_handler)
```

## Response Helpers

### API Response

```python
# src/interface/http/responses/api_response.py
from typing import Generic, TypeVar, Optional
from pydantic import BaseModel

T = TypeVar('T')


class APIResponse(BaseModel, Generic[T]):
    """Standard API response."""
    
    success: bool
    data: Optional[T] = None
    message: Optional[str] = None
    error: Optional[str] = None


class PaginatedResponse(BaseModel, Generic[T]):
    """Paginated API response."""
    
    items: list[T]
    total: int
    offset: int
    limit: int
    has_more: bool
    
    @classmethod
    def create(cls, items: list[T], total: int, offset: int, limit: int):
        """Create paginated response."""
        return cls(
            items=items,
            total=total,
            offset=offset,
            limit=limit,
            has_more=(offset + limit) < total
        )
```

## CLI Layer

### CLI Commands (Click/Typer)

```python
# src/interface/cli/commands/user_commands.py
import typer
from typing import Optional

app = typer.Typer()


@app.command()
def create_user(
    email: str = typer.Option(..., help="User email"),
    username: str = typer.Option(..., help="Username"),
    password: str = typer.Option(..., prompt=True, hide_input=True, help="Password")
):
    """Create a new user."""
    typer.echo(f"Creating user: {username} ({email})")
    # Call application service
    # user_service.create_user(...)
    typer.echo("User created successfully!")


@app.command()
def list_users(
    active: Optional[bool] = typer.Option(None, help="Filter by active status"),
    limit: int = typer.Option(10, help="Number of users to display")
):
    """List users."""
    typer.echo("Listing users...")
    # Call application service
    # users = user_service.list_users(...)
    # for user in users:
    #     typer.echo(f"- {user.username} ({user.email})")


if __name__ == "__main__":
    app()
```

## Testing Interface Layer

### HTTP Router Tests

```python
import pytest
from httpx import AsyncClient
from fastapi import FastAPI
from unittest.mock import AsyncMock

from src.interface.http.routers.user_router import router
from src.application.dtos.user_dto import UserResponse


@pytest.fixture
def app():
    """Create test FastAPI app."""
    app = FastAPI()
    app.include_router(router)
    return app


@pytest.fixture
async def client(app):
    """Create test client."""
    async with AsyncClient(app=app, base_url="http://test") as client:
        yield client


@pytest.fixture
def mock_user_service():
    """Mock user service."""
    return AsyncMock()


@pytest.mark.asyncio
async def test_get_user_success(client, mock_user_service, app):
    """Test successful user retrieval."""
    # Arrange
    user_response = UserResponse(
        id=1,
        email="test@example.com",
        username="testuser",
        is_active=True
    )
    mock_user_service.get_user.return_value = user_response
    
    # Override dependency
    app.dependency_overrides[Provide[Container.user_service]] = lambda: mock_user_service
    
    # Act
    response = await client.get("/api/v1/users/1")
    
    # Assert
    assert response.status_code == 200
    assert response.json()["email"] == "test@example.com"


@pytest.mark.asyncio
async def test_get_user_not_found(client, mock_user_service, app):
    """Test user not found."""
    # Arrange
    from src.application.exceptions import NotFoundException
    mock_user_service.get_user.side_effect = NotFoundException("User", 999)
    
    app.dependency_overrides[Provide[Container.user_service]] = lambda: mock_user_service
    
    # Act
    response = await client.get("/api/v1/users/999")
    
    # Assert
    assert response.status_code == 404
```

## Best Practices

### ✅ DO: Handle protocol-specific concerns
- HTTP/gRPC/CLI handling only
- Delegate to application services
- Format responses consistently

### ❌ DON'T: Put business logic in routers
- Business logic in domain layer
- Orchestration in application layer
- Protocol handling in interface layer

### ✅ DO: Use FastAPI features
- Dependency injection
- Automatic validation
- OpenAPI documentation
- Type hints

### ❌ DON'T: Skip validation
- Use Pydantic models
- Validate early
- Return clear errors

### ✅ DO: Use consistent error handling
- Convert exceptions to HTTP status codes
- Use exception handlers
- Return structured errors

### ❌ DON'T: Expose internal errors
- Convert to user-friendly messages
- Hide implementation details
- Log detailed errors internally

## Summary

Interface layer responsibilities:
- ✅ Handle HTTP/gRPC/CLI protocols
- ✅ Transform requests to DTOs (Pydantic validation)
- ✅ Call application services
- ✅ Format responses consistently
- ✅ Handle authentication/authorization
- ✅ Use FastAPI dependency injection
- ✅ Implement middleware for cross-cutting concerns
- ✅ Convert exceptions to HTTP status codes
- ❌ NO business logic
- ❌ NO direct repository access
- ❌ NO database operations

**Key Features**:
- FastAPI routers for HTTP endpoints
- Pydantic models for request/response validation
- Dependency injection with dependency-injector
- Middleware for logging, CORS, etc.
- Exception handlers for consistent error responses
- OpenAPI documentation (automatic)
- Async/await for all endpoints
