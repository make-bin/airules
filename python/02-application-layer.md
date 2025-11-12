# Application Layer Standards (Python)

## Purpose

The Application Layer orchestrates use cases and workflows. It coordinates domain objects, manages transactions, and transforms data between external interfaces and the domain layer.

## Location

```
src/application/
├── services/          # Application services (use cases)
│   ├── __init__.py
│   ├── user_service.py
│   ├── auth_service.py
│   └── order_service.py
├── dtos/              # Data Transfer Objects (Pydantic models)
│   ├── __init__.py
│   ├── user_dto.py
│   ├── auth_dto.py
│   └── common_dto.py
└── assemblers/        # DTO ↔ Domain converters
    ├── __init__.py
    ├── user_assembler.py
    └── order_assembler.py
```

## Core Principles

### 1. Use Case Orchestration
- Application services implement use cases
- Coordinate multiple domain objects
- Manage transaction boundaries
- NO business logic (delegate to domain)

### 2. Dependency Rule
**Application layer can depend on**:
- ✅ `src/domain/` - Domain models, repositories, services
- ✅ `src/utils/` - Technical utilities
- ❌ NO `src/infrastructure/` - Use protocols from domain
- ❌ NO `src/interface/` - Application doesn't know about HTTP/gRPC

### 3. Data Transformation
- Use DTOs (Pydantic models) for external communication
- Use Assemblers for DTO ↔ Domain conversion
- Keep domain models pure

## Application Services

Application services implement use cases and orchestrate domain logic.

### Service Structure
```
src/application/services/
├── __init__.py
├── user_service.py
├── auth_service.py
└── order_service.py
```

### Application Service Rules
- ✅ Orchestrate use cases
- ✅ Manage transactions (Unit of Work)
- ✅ Convert DTOs to domain models
- ✅ Call domain services and repositories
- ✅ Handle logging and monitoring
- ❌ NO business logic (delegate to domain)
- ❌ NO direct database access
- ❌ NO HTTP/gRPC handling

### Example Application Service

```python
from typing import Optional, List
from src.domain.repositories.user_repository import UserRepository
from src.domain.aggregates.user.user import User
from src.domain.value_objects.user_id import UserId
from src.domain.value_objects.email import Email
from src.domain.exceptions import UserNotFoundException, UserAlreadyExistsException
from src.application.dtos.user_dto import CreateUserRequest, UpdateUserRequest, UserResponse
from src.application.assemblers.user_assembler import UserAssembler
from src.utils.logging import get_logger

logger = get_logger(__name__)

class UserService:
    """User application service."""
    
    def __init__(self, user_repository: UserRepository):
        self._user_repository = user_repository
        self._assembler = UserAssembler()
    
    async def create_user(self, request: CreateUserRequest) -> UserResponse:
        """Create new user."""
        logger.info("Creating user", email=request.email)
        
        # Check if user already exists
        email = Email(request.email)
        if await self._user_repository.exists_by_email(email):
            raise UserAlreadyExistsException(request.email)
        
        # Create domain model
        user = User(
            id=None,  # Will be assigned by repository
            email=email,
            username=request.username,
            hashed_password=self._hash_password(request.password),
            is_active=True
        )
        
        # Persist
        created_user = await self._user_repository.create(user)
        
        logger.info("User created", user_id=created_user.id.value)
        
        # Convert to DTO
        return self._assembler.to_response(created_user)
    
    async def get_user(self, user_id: int) -> UserResponse:
        """Get user by ID."""
        logger.info("Getting user", user_id=user_id)
        
        user = await self._user_repository.find_by_id(UserId(user_id))
        if user is None:
            raise UserNotFoundException(user_id)
        
        return self._assembler.to_response(user)
    
    async def update_user(self, user_id: int, request: UpdateUserRequest) -> UserResponse:
        """Update user."""
        logger.info("Updating user", user_id=user_id)
        
        # Load user
        user = await self._user_repository.find_by_id(UserId(user_id))
        if user is None:
            raise UserNotFoundException(user_id)
        
        # Update fields (business logic in domain)
        if request.username is not None:
            user.update_username(request.username)
        
        if request.is_active is not None:
            if request.is_active:
                user.activate()
            else:
                user.deactivate()
        
        # Persist
        updated_user = await self._user_repository.update(user)
        
        logger.info("User updated", user_id=user_id)
        
        return self._assembler.to_response(updated_user)
    
    async def list_users(
        self,
        is_active: Optional[bool] = None,
        keyword: Optional[str] = None,
        offset: int = 0,
        limit: int = 10
    ) -> List[UserResponse]:
        """List users with filtering."""
        logger.info("Listing users", offset=offset, limit=limit)
        
        from src.domain.repositories.user_repository import UserFilter
        filter = UserFilter(is_active=is_active, keyword=keyword)
        
        users = await self._user_repository.list_users(filter, offset, limit)
        
        return [self._assembler.to_response(user) for user in users]
    
    async def delete_user(self, user_id: int) -> None:
        """Delete user."""
        logger.info("Deleting user", user_id=user_id)
        
        user = await self._user_repository.find_by_id(UserId(user_id))
        if user is None:
            raise UserNotFoundException(user_id)
        
        await self._user_repository.delete(UserId(user_id))
        
        logger.info("User deleted", user_id=user_id)
    
    def _hash_password(self, password: str) -> str:
        """Hash password (delegate to domain service in real implementation)."""
        from passlib.hash import bcrypt
        return bcrypt.hash(password)
```

### Typical Use Case Flow
1. Receive DTO from interface layer (Pydantic model)
2. Convert DTO to domain models/value objects
3. Validate using domain services
4. Execute business logic (domain methods)
5. Persist changes using repositories
6. Convert domain models to DTOs
7. Return DTOs to interface layer

## Data Transfer Objects (DTOs)

DTOs define the contract between application layer and external interfaces using Pydantic.

### DTO Structure
```
src/application/dtos/
├── __init__.py
├── user_dto.py
├── auth_dto.py
└── common_dto.py
```

### DTO Rules
- ✅ Use Pydantic models for validation
- ✅ Include validation rules
- ✅ Use Optional for nullable fields
- ✅ Separate request and response DTOs
- ❌ NO business logic
- ❌ NO domain model references
- ❌ NO database-specific fields

### Example DTOs

```python
from pydantic import BaseModel, EmailStr, Field, field_validator
from typing import Optional, List
from datetime import datetime

# Request DTOs
class CreateUserRequest(BaseModel):
    """Create user request DTO."""
    
    email: EmailStr
    username: str = Field(min_length=3, max_length=50)
    password: str = Field(min_length=8)
    
    @field_validator('username')
    @classmethod
    def validate_username(cls, v: str) -> str:
        """Validate username format."""
        if not v.isalnum():
            raise ValueError('Username must be alphanumeric')
        return v
    
    @field_validator('password')
    @classmethod
    def validate_password(cls, v: str) -> str:
        """Validate password strength."""
        if not any(c.isupper() for c in v):
            raise ValueError('Password must contain uppercase letter')
        if not any(c.isdigit() for c in v):
            raise ValueError('Password must contain digit')
        return v


class UpdateUserRequest(BaseModel):
    """Update user request DTO."""
    
    username: Optional[str] = Field(None, min_length=3, max_length=50)
    is_active: Optional[bool] = None
    
    @field_validator('username')
    @classmethod
    def validate_username(cls, v: Optional[str]) -> Optional[str]:
        """Validate username format."""
        if v is not None and not v.isalnum():
            raise ValueError('Username must be alphanumeric')
        return v


# Response DTOs
class UserResponse(BaseModel):
    """User response DTO."""
    
    id: int
    email: str
    username: str
    is_active: bool
    created_at: datetime
    updated_at: datetime
    
    class Config:
        from_attributes = True  # Enable ORM mode


class UserListResponse(BaseModel):
    """User list response DTO."""
    
    users: List[UserResponse]
    total: int
    offset: int
    limit: int


# Common DTOs
class PaginationRequest(BaseModel):
    """Pagination request DTO."""
    
    offset: int = Field(default=0, ge=0)
    limit: int = Field(default=10, ge=1, le=100)


class ErrorResponse(BaseModel):
    """Error response DTO."""
    
    code: str
    message: str
    details: Optional[dict] = None
```

### DTO Validation

Pydantic provides automatic validation:

```python
from pydantic import ValidationError

try:
    request = CreateUserRequest(
        email="invalid-email",  # Will fail validation
        username="ab",  # Too short
        password="weak"  # Too weak
    )
except ValidationError as e:
    print(e.json())
```

## Assemblers

Assemblers convert between DTOs and domain models.

### Assembler Structure
```
src/application/assemblers/
├── __init__.py
├── user_assembler.py
└── order_assembler.py
```

### Assembler Rules
- ✅ Pure conversion functions
- ✅ Handle None cases
- ✅ Extract values from value objects
- ✅ Convert domain types to primitive types
- ❌ NO business logic
- ❌ NO validation
- ❌ NO repository calls

### Example Assembler

```python
from typing import List, Optional
from src.domain.aggregates.user.user import User
from src.application.dtos.user_dto import UserResponse, UserListResponse

class UserAssembler:
    """User assembler for DTO ↔ Domain conversion."""
    
    def to_response(self, user: User) -> UserResponse:
        """Convert User domain model to UserResponse DTO."""
        return UserResponse(
            id=user.id.value,
            email=user.email.value,
            username=user.username,
            is_active=user.is_active,
            created_at=user.created_at,
            updated_at=user.updated_at
        )
    
    def to_response_list(
        self,
        users: List[User],
        total: int,
        offset: int,
        limit: int
    ) -> UserListResponse:
        """Convert list of Users to UserListResponse."""
        return UserListResponse(
            users=[self.to_response(user) for user in users],
            total=total,
            offset=offset,
            limit=limit
        )
    
    def to_domain(self, dto: CreateUserRequest) -> User:
        """Convert CreateUserRequest DTO to User domain model.
        
        Note: This is typically done in the service, not assembler,
        because it requires business logic (password hashing, etc.)
        """
        # This is just an example - actual conversion happens in service
        pass
```

## Transaction Management

### Unit of Work Pattern

Use Unit of Work pattern for transaction management:

```python
from typing import AsyncContextManager, Optional
from sqlalchemy.ext.asyncio import AsyncSession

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
class OrderService:
    """Order application service."""
    
    def __init__(
        self,
        order_repository: OrderRepository,
        user_repository: UserRepository,
        uow_factory
    ):
        self._order_repository = order_repository
        self._user_repository = user_repository
        self._uow_factory = uow_factory
    
    async def create_order(self, request: CreateOrderRequest) -> OrderResponse:
        """Create order with transaction."""
        async with self._uow_factory() as uow:
            # All operations in same transaction
            user = await self._user_repository.find_by_id(UserId(request.user_id))
            if user is None:
                raise UserNotFoundException(request.user_id)
            
            order = Order(...)
            created_order = await self._order_repository.create(order)
            
            # Update user statistics
            user.increment_order_count()
            await self._user_repository.update(user)
            
            # Commit happens automatically on exit
            return self._assembler.to_response(created_order)
```

## Error Handling

### Application Exceptions

```python
# src/application/exceptions.py
class ApplicationException(Exception):
    """Base application exception."""
    pass


class ValidationException(ApplicationException):
    """Validation exception."""
    
    def __init__(self, message: str, errors: dict):
        super().__init__(message)
        self.errors = errors


class NotFoundException(ApplicationException):
    """Resource not found exception."""
    
    def __init__(self, resource: str, id: int):
        super().__init__(f"{resource} with ID {id} not found")
        self.resource = resource
        self.id = id


class ConflictException(ApplicationException):
    """Resource conflict exception."""
    
    def __init__(self, message: str):
        super().__init__(message)
```

### Error Handling in Service

```python
from src.domain.exceptions import UserNotFoundException as DomainUserNotFoundException
from src.application.exceptions import NotFoundException

class UserService:
    """User application service."""
    
    async def get_user(self, user_id: int) -> UserResponse:
        """Get user by ID."""
        try:
            user = await self._user_repository.find_by_id(UserId(user_id))
            if user is None:
                raise NotFoundException("User", user_id)
            
            return self._assembler.to_response(user)
        
        except DomainUserNotFoundException as e:
            # Convert domain exception to application exception
            raise NotFoundException("User", user_id) from e
        
        except Exception as e:
            logger.error("Unexpected error getting user", user_id=user_id, error=str(e))
            raise
```

## Testing Application Layer

### Unit Tests with Mocks

```python
import pytest
from unittest.mock import AsyncMock, Mock
from src.application.services.user_service import UserService
from src.application.dtos.user_dto import CreateUserRequest
from src.domain.aggregates.user.user import User
from src.domain.value_objects.email import Email
from src.domain.value_objects.user_id import UserId

@pytest.fixture
def mock_user_repository():
    """Mock user repository."""
    return AsyncMock()

@pytest.fixture
def user_service(mock_user_repository):
    """User service with mocked repository."""
    return UserService(user_repository=mock_user_repository)

@pytest.mark.asyncio
async def test_create_user_success(user_service, mock_user_repository):
    """Test successful user creation."""
    # Arrange
    request = CreateUserRequest(
        email="test@example.com",
        username="testuser",
        password="Password123"
    )
    
    mock_user_repository.exists_by_email.return_value = False
    mock_user_repository.create.return_value = User(
        id=UserId(1),
        email=Email("test@example.com"),
        username="testuser",
        hashed_password="hashed",
        is_active=True
    )
    
    # Act
    response = await user_service.create_user(request)
    
    # Assert
    assert response.email == "test@example.com"
    assert response.username == "testuser"
    mock_user_repository.exists_by_email.assert_called_once()
    mock_user_repository.create.assert_called_once()

@pytest.mark.asyncio
async def test_create_user_already_exists(user_service, mock_user_repository):
    """Test user creation when email already exists."""
    # Arrange
    request = CreateUserRequest(
        email="test@example.com",
        username="testuser",
        password="Password123"
    )
    
    mock_user_repository.exists_by_email.return_value = True
    
    # Act & Assert
    from src.domain.exceptions import UserAlreadyExistsException
    with pytest.raises(UserAlreadyExistsException):
        await user_service.create_user(request)
```

## Best Practices

### ✅ DO: Orchestrate domain logic
- Application service coordinates
- Domain layer implements rules
- Clear separation of concerns

### ❌ DON'T: Put business logic in application service
- Business logic belongs in domain
- Application service only orchestrates
- Validation in value objects

### ✅ DO: Use Pydantic for DTOs
- Automatic validation
- Type safety
- JSON serialization
- OpenAPI documentation

### ❌ DON'T: Skip validation
- Always validate input
- Use Pydantic validators
- Fail fast on invalid input

### ✅ DO: Use assemblers for conversion
- Dedicated conversion functions
- Consistent conversion logic
- Reusable across services

### ❌ DON'T: Manual conversion in service
- Avoid inline conversion
- Use assembler functions
- Maintain consistency

### ✅ DO: Handle transactions properly
- Use Unit of Work pattern
- Commit on success
- Rollback on error
- Use async context managers

### ❌ DON'T: Leak transactions
- Always commit or rollback
- Use context managers for safety
- Handle errors properly

## Summary

Application layer responsibilities:
- ✅ Orchestrate use cases
- ✅ Manage transactions (Unit of Work)
- ✅ Convert DTOs ↔ Domain models
- ✅ Coordinate domain services and repositories
- ✅ Handle application-level errors
- ✅ Use Pydantic for DTOs
- ✅ Use async/await for I/O
- ❌ NO business logic
- ❌ NO direct database access
- ❌ NO HTTP/gRPC handling

**Key Patterns**:
- Application services orchestrate use cases
- Pydantic models for DTOs with validation
- Assemblers for DTO ↔ Domain conversion
- Unit of Work for transaction management
- Async/await for all I/O operations
- Mock repositories for testing
