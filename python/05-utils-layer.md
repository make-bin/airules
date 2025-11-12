# Utils Layer Standards (Python)

## Purpose

The Utils Layer provides shared technical utilities that can be used across all layers. This layer has NO dependencies on other layers.

## Location

```
src/utils/
├── errors/           # Error handling utilities
│   ├── __init__.py
│   └── exceptions.py
├── logging/          # Logging utilities
│   ├── __init__.py
│   └── logger.py
├── config/           # Configuration management
│   ├── __init__.py
│   └── settings.py
├── validators/       # Validation utilities
│   ├── __init__.py
│   └── validators.py
├── crypto/           # Cryptography utilities
│   ├── __init__.py
│   └── password.py
├── time/             # Time utilities
│   ├── __init__.py
│   └── datetime_utils.py
└── container/        # Dependency injection container
    ├── __init__.py
    └── container.py
```

## Core Principles

### 1. No Dependencies
**Utils layer MUST NOT depend on**:
- ❌ NO `src/domain/`
- ❌ NO `src/application/`
- ❌ NO `src/infrastructure/`
- ❌ NO `src/interface/`
- ✅ ONLY standard library and external utility packages

### 2. Reusability
- Generic, reusable functions
- No business logic
- No domain-specific code

### 3. Stateless
- Pure functions when possible
- Minimal state management
- Thread-safe implementations

## Error Utilities

### Base Exceptions

```python
# src/utils/errors/exceptions.py
class BaseError(Exception):
    """Base error for all custom exceptions."""
    
    def __init__(self, message: str, code: str = "UNKNOWN_ERROR"):
        self.message = message
        self.code = code
        super().__init__(self.message)


class ValidationError(BaseError):
    """Validation error."""
    
    def __init__(self, message: str, field: str = None):
        super().__init__(message, "VALIDATION_ERROR")
        self.field = field


class NotFoundError(BaseError):
    """Resource not found error."""
    
    def __init__(self, resource: str, identifier: str):
        message = f"{resource} with identifier '{identifier}' not found"
        super().__init__(message, "NOT_FOUND")
        self.resource = resource
        self.identifier = identifier


class ConflictError(BaseError):
    """Resource conflict error."""
    
    def __init__(self, message: str):
        super().__init__(message, "CONFLICT")


class UnauthorizedError(BaseError):
    """Unauthorized error."""
    
    def __init__(self, message: str = "Unauthorized"):
        super().__init__(message, "UNAUTHORIZED")


class ForbiddenError(BaseError):
    """Forbidden error."""
    
    def __init__(self, message: str = "Forbidden"):
        super().__init__(message, "FORBIDDEN")


class InternalError(BaseError):
    """Internal server error."""
    
    def __init__(self, message: str = "Internal server error"):
        super().__init__(message, "INTERNAL_ERROR")
```

## Logger Utilities

### Structured Logging with structlog

```python
# src/utils/logging/logger.py
import sys
import structlog
from typing import Any

def configure_logging(log_level: str = "INFO", json_logs: bool = True):
    """Configure structured logging."""
    
    processors = [
        structlog.stdlib.filter_by_level,
        structlog.stdlib.add_logger_name,
        structlog.stdlib.add_log_level,
        structlog.stdlib.PositionalArgumentsFormatter(),
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.StackInfoRenderer(),
        structlog.processors.format_exc_info,
        structlog.processors.UnicodeDecoder(),
    ]
    
    if json_logs:
        processors.append(structlog.processors.JSONRenderer())
    else:
        processors.append(structlog.dev.ConsoleRenderer())
    
    structlog.configure(
        processors=processors,
        wrapper_class=structlog.stdlib.BoundLogger,
        logger_factory=structlog.stdlib.LoggerFactory(),
        cache_logger_on_first_use=True,
    )


def get_logger(name: str = None) -> structlog.BoundLogger:
    """Get logger instance."""
    return structlog.get_logger(name)


# Usage example
logger = get_logger(__name__)
logger.info("User created", user_id=123, email="user@example.com")
logger.error("Failed to create user", error="Email already exists", email="user@example.com")
```

## Config Utilities

### Pydantic Settings

```python
# src/utils/config/settings.py
from typing import Optional
from pydantic import Field, field_validator
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    """Application settings."""
    
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=False,
        extra="ignore"
    )
    
    # Application
    app_name: str = "DDD API"
    app_version: str = "1.0.0"
    debug: bool = False
    
    # Server
    server_host: str = "0.0.0.0"
    server_port: int = 8000
    server_workers: int = 1
    
    # Database
    database_url: str = Field(..., description="Database connection URL")
    database_echo: bool = False
    database_pool_size: int = 10
    database_max_overflow: int = 20
    
    # Redis
    redis_url: str = Field(..., description="Redis connection URL")
    redis_max_connections: int = 10
    
    # JWT
    jwt_secret: str = Field(..., description="JWT secret key")
    jwt_algorithm: str = "HS256"
    jwt_access_token_expire_minutes: int = 30
    jwt_refresh_token_expire_days: int = 7
    
    # Logging
    log_level: str = "INFO"
    log_json: bool = True
    
    # CORS
    cors_origins: list[str] = ["*"]
    cors_allow_credentials: bool = True
    
    @field_validator("log_level")
    @classmethod
    def validate_log_level(cls, v: str) -> str:
        """Validate log level."""
        valid_levels = ["DEBUG", "INFO", "WARNING", "ERROR", "CRITICAL"]
        v = v.upper()
        if v not in valid_levels:
            raise ValueError(f"Log level must be one of {valid_levels}")
        return v
    
    @field_validator("database_url")
    @classmethod
    def validate_database_url(cls, v: str) -> str:
        """Validate database URL."""
        if not v.startswith(("postgresql://", "postgresql+asyncpg://", "sqlite://", "sqlite+aiosqlite://")):
            raise ValueError("Invalid database URL scheme")
        return v


# Usage
settings = Settings()
print(f"Database URL: {settings.database_url}")
print(f"JWT Secret: {settings.jwt_secret}")
```

## Validator Utilities

### Custom Validators

```python
# src/utils/validators/validators.py
import re
from typing import Any


def validate_email(email: str) -> bool:
    """Validate email format."""
    pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    return bool(re.match(pattern, email))


def validate_username(username: str) -> bool:
    """Validate username format."""
    if not username:
        return False
    if len(username) < 3 or len(username) > 50:
        return False
    if not username.isalnum():
        return False
    return True


def validate_password_strength(password: str) -> tuple[bool, str]:
    """Validate password strength.
    
    Returns:
        Tuple of (is_valid, error_message)
    """
    if len(password) < 8:
        return False, "Password must be at least 8 characters long"
    
    if not any(c.isupper() for c in password):
        return False, "Password must contain at least one uppercase letter"
    
    if not any(c.islower() for c in password):
        return False, "Password must contain at least one lowercase letter"
    
    if not any(c.isdigit() for c in password):
        return False, "Password must contain at least one digit"
    
    special_chars = "!@#$%^&*()_+-=[]{}|;:,.<>?"
    if not any(c in special_chars for c in password):
        return False, "Password must contain at least one special character"
    
    return True, ""


def validate_phone_number(phone: str) -> bool:
    """Validate phone number format."""
    pattern = r'^\+?1?\d{9,15}$'
    return bool(re.match(pattern, phone))


def validate_url(url: str) -> bool:
    """Validate URL format."""
    pattern = r'^https?://[^\s/$.?#].[^\s]*$'
    return bool(re.match(pattern, url))
```

## Crypto Utilities

### Password Hashing

```python
# src/utils/crypto/password.py
from passlib.context import CryptContext

# Create password context
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")


def hash_password(password: str) -> str:
    """Hash password using bcrypt."""
    return pwd_context.hash(password)


def verify_password(plain_password: str, hashed_password: str) -> bool:
    """Verify password against hash."""
    return pwd_context.verify(plain_password, hashed_password)


# Usage
hashed = hash_password("MyPassword123!")
is_valid = verify_password("MyPassword123!", hashed)  # True
```

### Token Generation

```python
# src/utils/crypto/tokens.py
import secrets
import hashlib
from datetime import datetime, timedelta
from typing import Optional
import jwt


def generate_random_token(length: int = 32) -> str:
    """Generate random token."""
    return secrets.token_urlsafe(length)


def generate_jwt_token(
    payload: dict,
    secret: str,
    algorithm: str = "HS256",
    expires_delta: Optional[timedelta] = None
) -> str:
    """Generate JWT token."""
    to_encode = payload.copy()
    
    if expires_delta:
        expire = datetime.utcnow() + expires_delta
        to_encode.update({"exp": expire})
    
    return jwt.encode(to_encode, secret, algorithm=algorithm)


def decode_jwt_token(token: str, secret: str, algorithm: str = "HS256") -> dict:
    """Decode JWT token."""
    return jwt.decode(token, secret, algorithms=[algorithm])


def hash_sha256(data: str) -> str:
    """Hash data using SHA256."""
    return hashlib.sha256(data.encode()).hexdigest()
```

## Time Utilities

### DateTime Helpers

```python
# src/utils/time/datetime_utils.py
from datetime import datetime, timedelta, timezone
from typing import Optional


def utc_now() -> datetime:
    """Get current UTC datetime."""
    return datetime.now(timezone.utc)


def to_utc(dt: datetime) -> datetime:
    """Convert datetime to UTC."""
    if dt.tzinfo is None:
        return dt.replace(tzinfo=timezone.utc)
    return dt.astimezone(timezone.utc)


def format_iso8601(dt: datetime) -> str:
    """Format datetime as ISO8601 string."""
    return dt.isoformat()


def parse_iso8601(date_string: str) -> datetime:
    """Parse ISO8601 string to datetime."""
    return datetime.fromisoformat(date_string)


def start_of_day(dt: datetime) -> datetime:
    """Get start of day (00:00:00)."""
    return dt.replace(hour=0, minute=0, second=0, microsecond=0)


def end_of_day(dt: datetime) -> datetime:
    """Get end of day (23:59:59)."""
    return dt.replace(hour=23, minute=59, second=59, microsecond=999999)


def add_days(dt: datetime, days: int) -> datetime:
    """Add days to datetime."""
    return dt + timedelta(days=days)


def add_hours(dt: datetime, hours: int) -> datetime:
    """Add hours to datetime."""
    return dt + timedelta(hours=hours)


def add_minutes(dt: datetime, minutes: int) -> datetime:
    """Add minutes to datetime."""
    return dt + timedelta(minutes=minutes)


def days_between(start: datetime, end: datetime) -> int:
    """Calculate days between two datetimes."""
    return (end - start).days


def is_expired(dt: datetime, now: Optional[datetime] = None) -> bool:
    """Check if datetime is expired."""
    if now is None:
        now = utc_now()
    return dt < now
```

## Container Utilities

### Dependency Injection Container

```python
# src/utils/container/container.py
from dependency_injector import containers, providers
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker, AsyncSession
from redis.asyncio import Redis

from src.utils.config.settings import Settings
from src.infrastructure.database.session import create_engine, create_session_factory
from src.infrastructure.persistence.repositories.user_repository_impl import UserRepositoryImpl
from src.infrastructure.cache.redis_cache import RedisCache
from src.application.services.user_service import UserService
from src.application.services.auth_service import AuthService


class Container(containers.DeclarativeContainer):
    """Dependency injection container."""
    
    # Configuration
    config = providers.Configuration()
    
    # Settings
    settings = providers.Singleton(Settings)
    
    # Database
    db_engine = providers.Singleton(
        create_engine,
        settings=settings
    )
    
    db_session_factory = providers.Singleton(
        create_session_factory,
        engine=db_engine
    )
    
    # Redis
    redis_client = providers.Singleton(
        Redis.from_url,
        settings.provided.redis_url,
        encoding="utf-8",
        decode_responses=True,
        max_connections=settings.provided.redis_max_connections
    )
    
    # Cache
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
        user_repository=user_repository
    )
    
    auth_service = providers.Factory(
        AuthService,
        user_repository=user_repository,
        settings=settings
    )
```

## Pagination Utilities

### Pagination Helpers

```python
# src/utils/pagination/pagination.py
from typing import Generic, TypeVar, List
from pydantic import BaseModel

T = TypeVar('T')


class Page(BaseModel, Generic[T]):
    """Pagination result."""
    
    items: List[T]
    total: int
    offset: int
    limit: int
    
    @property
    def has_next(self) -> bool:
        """Check if there are more items."""
        return (self.offset + self.limit) < self.total
    
    @property
    def has_previous(self) -> bool:
        """Check if there are previous items."""
        return self.offset > 0
    
    @property
    def page_number(self) -> int:
        """Get current page number (1-indexed)."""
        return (self.offset // self.limit) + 1
    
    @property
    def total_pages(self) -> int:
        """Get total number of pages."""
        return (self.total + self.limit - 1) // self.limit


def paginate(items: List[T], total: int, offset: int, limit: int) -> Page[T]:
    """Create pagination result."""
    return Page(
        items=items,
        total=total,
        offset=offset,
        limit=limit
    )
```

## String Utilities

### String Helpers

```python
# src/utils/strings/string_utils.py
import re
from typing import Optional


def to_snake_case(text: str) -> str:
    """Convert string to snake_case."""
    text = re.sub('(.)([A-Z][a-z]+)', r'\1_\2', text)
    text = re.sub('([a-z0-9])([A-Z])', r'\1_\2', text)
    return text.lower()


def to_camel_case(text: str) -> str:
    """Convert string to camelCase."""
    components = text.split('_')
    return components[0] + ''.join(x.title() for x in components[1:])


def to_pascal_case(text: str) -> str:
    """Convert string to PascalCase."""
    return ''.join(x.title() for x in text.split('_'))


def truncate(text: str, length: int, suffix: str = "...") -> str:
    """Truncate string to specified length."""
    if len(text) <= length:
        return text
    return text[:length - len(suffix)] + suffix


def slugify(text: str) -> str:
    """Convert string to URL-friendly slug."""
    text = text.lower()
    text = re.sub(r'[^\w\s-]', '', text)
    text = re.sub(r'[-\s]+', '-', text)
    return text.strip('-')


def mask_email(email: str) -> str:
    """Mask email address for privacy."""
    if '@' not in email:
        return email
    
    local, domain = email.split('@')
    if len(local) <= 2:
        masked_local = '*' * len(local)
    else:
        masked_local = local[0] + '*' * (len(local) - 2) + local[-1]
    
    return f"{masked_local}@{domain}"


def mask_phone(phone: str) -> str:
    """Mask phone number for privacy."""
    if len(phone) <= 4:
        return '*' * len(phone)
    return '*' * (len(phone) - 4) + phone[-4:]
```

## Testing Utils Layer

### Unit Tests

```python
import pytest
from src.utils.validators.validators import validate_email, validate_password_strength
from src.utils.crypto.password import hash_password, verify_password
from src.utils.time.datetime_utils import utc_now, add_days, is_expired


def test_validate_email():
    """Test email validation."""
    assert validate_email("user@example.com") is True
    assert validate_email("invalid-email") is False
    assert validate_email("@example.com") is False


def test_validate_password_strength():
    """Test password strength validation."""
    is_valid, message = validate_password_strength("Weak123!")
    assert is_valid is True
    
    is_valid, message = validate_password_strength("weak")
    assert is_valid is False
    assert "at least 8 characters" in message


def test_password_hashing():
    """Test password hashing and verification."""
    password = "MyPassword123!"
    hashed = hash_password(password)
    
    assert hashed != password
    assert verify_password(password, hashed) is True
    assert verify_password("WrongPassword", hashed) is False


def test_datetime_utils():
    """Test datetime utilities."""
    now = utc_now()
    future = add_days(now, 7)
    
    assert future > now
    assert is_expired(now, future) is True
    assert is_expired(future, now) is False
```

## Best Practices

### ✅ DO: Keep utilities generic and reusable
- Generic functions
- No business logic
- No domain concepts

### ❌ DON'T: Put business logic in utils
- Business logic in domain layer
- Utils for technical concerns only
- No domain-specific code

### ✅ DO: Use type hints
- Type hints for all parameters
- Type hints for return values
- Use Optional, List, Dict from typing

### ❌ DON'T: Skip type hints
- Type hints improve code clarity
- Enable static type checking
- Better IDE support

### ✅ DO: Make utilities stateless when possible
- Pure functions
- No global state
- Thread-safe

### ❌ DON'T: Use global state
- Avoid global variables
- Pass dependencies explicitly
- Use dependency injection

## Summary

Utils layer responsibilities:
- ✅ Provide generic technical utilities
- ✅ Error handling utilities
- ✅ Logging interfaces and implementations (structlog)
- ✅ Configuration management (pydantic-settings)
- ✅ Validation utilities
- ✅ Cryptography utilities (password hashing, JWT)
- ✅ Time utilities
- ✅ Dependency injection container
- ✅ String and pagination helpers
- ❌ NO business logic
- ❌ NO dependencies on other layers
- ❌ NO domain-specific code

**Key Components**:
- **Logging**: Structured logging with structlog
- **Config**: Type-safe configuration with pydantic-settings
- **Crypto**: Password hashing with passlib, JWT tokens
- **Validators**: Email, password, phone validation
- **Time**: UTC datetime utilities
- **Container**: Dependency injection with dependency-injector
- **Errors**: Base exception classes
