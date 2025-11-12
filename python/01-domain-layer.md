# Domain Layer Standards (Python)

## Purpose

The Domain Layer is the core of the application. It contains business logic, domain models, and business rules. This layer must be completely independent of external frameworks and infrastructure.

## Location

```
src/domain/
├── aggregates/         # Aggregates (aggregate roots)
│   ├── {aggregate_a}/
│   │   ├── __init__.py
│   │   ├── {aggregate_a}.py
│   │   └── test_{aggregate_a}.py
│   └── {aggregate_b}/
│       ├── __init__.py
│       ├── {aggregate_b}.py
│       └── test_{aggregate_b}.py
├── entities/           # Entities (non-root entities)
│   ├── __init__.py
│   ├── {entity_a}.py
│   ├── {entity_b}.py
│   └── test_{entity_a}.py
├── value_objects/      # Value Objects
│   ├── __init__.py
│   ├── {id_type}.py
│   ├── {validated_field}.py
│   └── test_{id_type}.py
├── repositories/       # Repository protocols
│   ├── __init__.py
│   ├── {aggregate_a}_repository.py
│   └── {aggregate_b}_repository.py
├── services/           # Domain services
│   ├── __init__.py
│   ├── {domain_service_a}.py
│   └── {domain_service_b}.py
├── events/             # Domain events
│   ├── __init__.py
│   ├── {aggregate_a}_events.py
│   └── {aggregate_b}_events.py
└── exceptions.py       # Domain exceptions
```

## Core Principles

### 1. Business Logic Encapsulation
- All business rules MUST be in domain layer
- Domain models enforce invariants
- Value objects ensure validity

### 2. Dependency Rule
**Domain layer can ONLY depend on**:
- ✅ `src/utils/` - Technical utilities (errors, logger interfaces)
- ✅ Standard library (typing, dataclasses, abc, etc.)
- ❌ NO `src/application/`
- ❌ NO `src/infrastructure/`
- ❌ NO `src/interface/`
- ❌ NO external frameworks (SQLAlchemy, FastAPI, etc.)

### 3. Pure Domain Models
- No ORM attributes (no SQLAlchemy columns)
- No Pydantic models
- No HTTP dependencies
- No database dependencies

## Domain Models

### Aggregates

Aggregates are clusters of domain objects treated as a single unit with an aggregate root.

**Location**: `src/domain/aggregates/{aggregate_name}/{aggregate_name}.py`

**Aggregate Rules**:
- ✅ Each aggregate in its own module
- ✅ Aggregate root controls access to internal entities
- ✅ Enforce consistency boundaries
- ✅ Use value objects for validated fields
- ✅ Provide properties for all fields
- ✅ Enforce invariants in methods
- ✅ Update `updated_at` when state changes
- ❌ NO public attributes (use properties)
- ❌ NO setters without validation
- ❌ NO ORM attributes
- ❌ NO cross-aggregate references (use IDs only)

**Example Structure**:
```python
from dataclasses import dataclass, field
from datetime import datetime
from typing import List, Optional
from src.domain.value_objects.user_id import UserId
from src.domain.value_objects.email import Email
from src.domain.entities.role import Role

@dataclass
class User:
    """User aggregate root."""
    
    _id: UserId = field(repr=False)
    _email: Email = field(repr=False)
    _username: str = field(repr=False)
    _hashed_password: str = field(repr=False)
    _is_active: bool = field(default=True, repr=False)
    _roles: List[Role] = field(default_factory=list, repr=False)
    _created_at: datetime = field(default_factory=datetime.utcnow, repr=False)
    _updated_at: datetime = field(default_factory=datetime.utcnow, repr=False)
    
    @property
    def id(self) -> UserId:
        return self._id
    
    @property
    def email(self) -> Email:
        return self._email
    
    @property
    def username(self) -> str:
        return self._username
    
    @property
    def is_active(self) -> bool:
        return self._is_active
    
    @property
    def roles(self) -> List[Role]:
        return self._roles.copy()
    
    def activate(self) -> None:
        """Activate user account."""
        self._is_active = True
        self._updated_at = datetime.utcnow()
    
    def deactivate(self) -> None:
        """Deactivate user account."""
        self._is_active = False
        self._updated_at = datetime.utcnow()
    
    def assign_role(self, role: Role) -> None:
        """Assign role to user."""
        if role not in self._roles:
            self._roles.append(role)
            self._updated_at = datetime.utcnow()
    
    def remove_role(self, role: Role) -> None:
        """Remove role from user."""
        if role in self._roles:
            self._roles.remove(role)
            self._updated_at = datetime.utcnow()
```

### Entities

Entities are objects with unique identity that are NOT aggregate roots.

**Location**: `src/domain/entities/{entity_name}.py`

**Entity Rules**:
- ✅ Objects with unique identity
- ✅ Encapsulate business logic
- ✅ Use value objects for validated fields
- ✅ Provide properties for all fields
- ✅ Enforce invariants in methods
- ❌ NO public attributes (use properties)
- ❌ NO setters without validation
- ❌ NO ORM attributes
- ❌ NO direct persistence (accessed through aggregate)

**Example Structure**:
```python
from dataclasses import dataclass, field
from datetime import datetime
from src.domain.value_objects.role_id import RoleId

@dataclass
class Role:
    """Role entity."""
    
    _id: RoleId = field(repr=False)
    _name: str = field(repr=False)
    _description: str = field(repr=False)
    _created_at: datetime = field(default_factory=datetime.utcnow, repr=False)
    
    @property
    def id(self) -> RoleId:
        return self._id
    
    @property
    def name(self) -> str:
        return self._name
    
    @property
    def description(self) -> str:
        return self._description
    
    def update_description(self, description: str) -> None:
        """Update role description."""
        if not description:
            raise ValueError("Description cannot be empty")
        self._description = description
```

### Value Objects

Value objects are immutable objects defined by their attributes.

**Location**: `src/domain/value_objects/{value_object_name}.py`

**Value Object Rules**:
- ✅ Immutable (use @dataclass(frozen=True))
- ✅ Validate in __post_init__
- ✅ Provide __eq__ and __hash__ methods (automatic with frozen=True)
- ✅ Encapsulate validation logic
- ✅ One file per value object
- ❌ NO public mutable attributes
- ❌ NO mutation methods
- ❌ NO ORM attributes

**Example Structure**:
```python
from dataclasses import dataclass
from typing import Any
import re

@dataclass(frozen=True)
class Email:
    """Email value object."""
    
    value: str
    
    def __post_init__(self) -> None:
        """Validate email format."""
        if not self.value:
            raise ValueError("Email cannot be empty")
        
        email_pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
        if not re.match(email_pattern, self.value):
            raise ValueError(f"Invalid email format: {self.value}")
    
    def __str__(self) -> str:
        return self.value
    
    def __repr__(self) -> str:
        return f"Email('{self.value}')"


@dataclass(frozen=True)
class UserId:
    """User ID value object."""
    
    value: int
    
    def __post_init__(self) -> None:
        """Validate user ID."""
        if not isinstance(self.value, int):
            raise TypeError("User ID must be an integer")
        if self.value <= 0:
            raise ValueError("User ID must be positive")
    
    def __str__(self) -> str:
        return str(self.value)
    
    def __repr__(self) -> str:
        return f"UserId({self.value})"
```

### Aggregate vs Entity vs Value Object

**When to use Aggregate**:
- Root entity that controls a cluster of objects
- Needs to maintain consistency across multiple entities
- Has its own lifecycle and identity
- Represents a business concept with clear boundaries

**When to use Entity**:
- Has unique identity but is not a root
- Part of an aggregate
- Accessed through aggregate root
- Lifecycle managed by aggregate

**When to use Value Object**:
- Defined by its attributes, not identity
- Immutable
- Represents a concept or measurement
- No independent lifecycle

## Repository Protocols

Repository protocols define data access contracts for aggregates ONLY.

### Structure
```
src/domain/repositories/
├── __init__.py
├── {aggregate_a}_repository.py
├── {aggregate_b}_repository.py
└── {aggregate_c}_repository.py
```

### Repository Scope - CRITICAL RULES

**MUST FOLLOW**:
- ✅ **ONE repository per aggregate root ONLY**
- ✅ **Repository operates on ENTIRE aggregate**
- ✅ **Repository MUST return aggregate models, NEVER entities**
- ✅ **Entities are accessed ONLY through their aggregate root**

**STRICTLY FORBIDDEN**:
- ❌ **NO repositories for entities**
- ❌ **NO repositories for value objects**
- ❌ **NO repositories for relationship tables**

### Repository Protocol Definition

**Use Protocol or ABC for interface definition**:

```python
from typing import Protocol, Optional, List
from src.domain.aggregates.user.user import User
from src.domain.value_objects.user_id import UserId
from src.domain.value_objects.email import Email

class UserRepository(Protocol):
    """User repository protocol."""
    
    def create(self, user: User) -> User:
        """Create a new user."""
        ...
    
    def find_by_id(self, user_id: UserId) -> Optional[User]:
        """Find user by ID."""
        ...
    
    def find_by_email(self, email: Email) -> Optional[User]:
        """Find user by email."""
        ...
    
    def find_by_username(self, username: str) -> Optional[User]:
        """Find user by username."""
        ...
    
    def list_users(
        self,
        filter: 'UserFilter',
        offset: int = 0,
        limit: int = 10
    ) -> List[User]:
        """List users with filtering and pagination."""
        ...
    
    def update(self, user: User) -> User:
        """Update existing user."""
        ...
    
    def delete(self, user_id: UserId) -> None:
        """Delete user by ID."""
        ...
    
    def exists_by_email(self, email: Email) -> bool:
        """Check if user exists by email."""
        ...
    
    def exists_by_username(self, username: str) -> bool:
        """Check if user exists by username."""
        ...
    
    def count(self, filter: 'UserFilter') -> int:
        """Count users matching filter."""
        ...
```

### Type-Safe Filter Classes

**MUST use type-safe filter classes, NOT generic dicts**:

```python
from dataclasses import dataclass
from typing import Optional
from datetime import datetime

@dataclass
class UserFilter:
    """Type-safe user filter."""
    
    is_active: Optional[bool] = None
    keyword: Optional[str] = None
    created_after: Optional[datetime] = None
    created_before: Optional[datetime] = None
```

## Domain Services

Domain services contain business logic that doesn't belong to a single entity.

### When to Use Domain Services
- Operations involving multiple entities
- Business logic that doesn't naturally fit in an entity
- Complex calculations or validations
- Cross-aggregate operations

### Domain Service Rules
- ✅ Stateless operations
- ✅ Coordinate multiple domain objects
- ✅ Implement complex business rules
- ✅ Use repository protocols
- ❌ NO infrastructure dependencies
- ❌ NO transaction management (use application layer)

**Example Structure**:
```python
from typing import Protocol
from src.domain.aggregates.user.user import User
from src.domain.repositories.user_repository import UserRepository
from src.domain.value_objects.email import Email

class AuthenticationService(Protocol):
    """Authentication domain service protocol."""
    
    def authenticate(self, email: Email, password: str) -> Optional[User]:
        """Authenticate user by email and password."""
        ...
    
    def verify_password(self, plain_password: str, hashed_password: str) -> bool:
        """Verify password against hash."""
        ...
    
    def hash_password(self, password: str) -> str:
        """Hash password."""
        ...
```

## Domain Events

Domain events represent significant business occurrences.

### Event Rules
- Immutable (@dataclass(frozen=True))
- Past tense naming (UserCreated, OrderPlaced)
- Contain relevant data
- Enable loose coupling between aggregates

**Example Structure**:
```python
from dataclasses import dataclass
from datetime import datetime
from src.domain.value_objects.user_id import UserId

@dataclass(frozen=True)
class UserCreated:
    """User created domain event."""
    
    user_id: UserId
    email: str
    occurred_at: datetime
    
    @property
    def event_type(self) -> str:
        return "user.created"


@dataclass(frozen=True)
class UserActivated:
    """User activated domain event."""
    
    user_id: UserId
    occurred_at: datetime
    
    @property
    def event_type(self) -> str:
        return "user.activated"
```

## Domain Exceptions

Domain-specific exceptions defined in `src/domain/exceptions.py`.

### Exception Categories
- **Not Found**: Entity not found
- **Already Exists**: Duplicate entity
- **Invalid State**: Invalid state transition
- **Validation**: Business rule violation
- **Permission**: Authorization failure

**Example Structure**:
```python
class DomainException(Exception):
    """Base domain exception."""
    pass


class UserNotFoundException(DomainException):
    """User not found exception."""
    
    def __init__(self, user_id: int):
        super().__init__(f"User with ID {user_id} not found")


class UserAlreadyExistsException(DomainException):
    """User already exists exception."""
    
    def __init__(self, email: str):
        super().__init__(f"User with email {email} already exists")


class InvalidPasswordException(DomainException):
    """Invalid password exception."""
    
    def __init__(self):
        super().__init__("Invalid password")
```

## Testing Domain Layer

### Unit Tests

**Test Location**:
- Aggregate tests: `src/domain/aggregates/{aggregate_name}/test_{aggregate_name}.py`
- Entity tests: `src/domain/entities/test_{entity_name}.py`
- Value object tests: `src/domain/value_objects/test_{vo_name}.py`

**Test Rules**:
- ✅ Test business logic
- ✅ Test value object validation
- ✅ Test entity invariants
- ✅ Test aggregate consistency
- ✅ No external dependencies
- ❌ NO database
- ❌ NO HTTP
- ❌ NO mocks (domain layer is pure)

**Example Test**:
```python
import pytest
from src.domain.value_objects.email import Email

def test_email_valid():
    """Test valid email creation."""
    email = Email("user@example.com")
    assert email.value == "user@example.com"

def test_email_invalid_format():
    """Test invalid email format."""
    with pytest.raises(ValueError, match="Invalid email format"):
        Email("invalid-email")

def test_email_empty():
    """Test empty email."""
    with pytest.raises(ValueError, match="Email cannot be empty"):
        Email("")

def test_email_immutable():
    """Test email immutability."""
    email = Email("user@example.com")
    with pytest.raises(AttributeError):
        email.value = "new@example.com"
```

## Best Practices

### ✅ DO: Use dataclasses for domain models
- Use @dataclass for aggregates and entities
- Use @dataclass(frozen=True) for value objects
- Use field() for private attributes

### ❌ DON'T: Use Pydantic models in domain layer
- Pydantic models belong in application/interface layers
- Domain models are pure Python classes
- No external validation frameworks

### ✅ DO: Use properties for encapsulation
- Private attributes with underscore prefix
- Public properties for read access
- Methods for state changes

### ❌ DON'T: Expose internal state
- No public mutable attributes
- No setters without validation
- Control state changes through methods

### ✅ DO: Use type hints everywhere
- Type hints for all parameters
- Type hints for return values
- Use Optional, List, Dict from typing

### ❌ DON'T: Skip type hints
- Type hints improve code clarity
- Enable static type checking (mypy)
- Better IDE support

## Summary

Domain layer responsibilities:
- ✅ Encapsulate business logic
- ✅ Define aggregates (in separate modules)
- ✅ Define entities (in flat structure)
- ✅ Define value objects (immutable with @dataclass(frozen=True))
- ✅ Define repository protocols (one per aggregate ONLY)
- ✅ Implement domain services
- ✅ Define domain exceptions and events
- ❌ NO infrastructure dependencies
- ❌ NO framework dependencies
- ❌ NO ORM attributes
- ❌ NO Pydantic models
- ❌ NO repositories for entities
- ❌ NO repositories for value objects

**Key Principles**:
- **Aggregates control consistency boundaries**
- **Entities accessed ONLY through aggregates**
- **Value objects ensure validity (immutable)**
- **Repositories operate ONLY on aggregates, NEVER on entities**
- **Repository protocols MUST return aggregate models**
- **Domain services coordinate complex logic**
- **One repository per aggregate root - strictly enforced**
