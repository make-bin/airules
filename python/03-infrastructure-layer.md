# Infrastructure Layer Standards (Python)

## Purpose

The Infrastructure Layer provides technical implementations for domain protocols. It handles database access, external services, caching, and other infrastructure concerns.

## Location

```
src/infrastructure/
├── persistence/       # Repository implementations
│   ├── models/       # SQLAlchemy models
│   │   ├── __init__.py
│   │   ├── user_model.py
│   │   └── role_model.py
│   ├── mappers/      # Domain ↔ Model mappers
│   │   ├── __init__.py
│   │   ├── user_mapper.py
│   │   └── role_mapper.py
│   └── repositories/ # Repository implementations
│       ├── __init__.py
│       ├── user_repository_impl.py
│       └── role_repository_impl.py
├── database/         # Database connections
│   ├── __init__.py
│   ├── session.py
│   └── base.py
├── migrations/       # Alembic migrations
│   ├── versions/
│   ├── env.py
│   └── script.py.mako
├── cache/            # Cache implementations
│   ├── __init__.py
│   └── redis_cache.py
├── clients/          # External service clients
│   ├── __init__.py
│   └── email_client.py
└── services/         # Infrastructure services
    ├── __init__.py
    └── file_storage.py
```

## Core Principles

### 1. Implementation Details
- Infrastructure layer implements domain protocols
- Contains all technical concerns
- Isolated from business logic

### 2. Dependency Rule
**Infrastructure layer can depend on**:
- ✅ `src/domain/` - Implements domain protocols
- ✅ `src/utils/` - Technical utilities
- ✅ External frameworks (SQLAlchemy, Redis, etc.)
- ❌ NO `src/application/` - Infrastructure doesn't know about use cases
- ❌ NO `src/interface/` - Infrastructure doesn't know about HTTP/gRPC

### 3. Separation of Concerns
- SQLAlchemy models separate from Domain Models
- Mappers handle conversion
- Repository implementations isolated

## SQLAlchemy Models

SQLAlchemy models are database-specific models with ORM configuration.

### Model Structure
```
src/infrastructure/persistence/models/
├── __init__.py
├── base.py
├── user_model.py
├── role_model.py
└── user_role_model.py
```

### Model Rules
- ✅ Use SQLAlchemy 2.0 declarative mapping
- ✅ Include all database-specific fields (ID, timestamps, soft delete)
- ✅ Define relationships with SQLAlchemy
- ✅ Implement `__tablename__`
- ❌ NO business logic
- ❌ NO validation (use domain models)
- ❌ NO exported methods except table configuration

### Example Models

```python
# src/infrastructure/persistence/models/base.py
from datetime import datetime
from sqlalchemy import DateTime, func
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

class Base(DeclarativeBase):
    """Base model for all SQLAlchemy models."""
    pass


class TimestampMixin:
    """Mixin for timestamp fields."""
    
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        server_default=func.now(),
        nullable=False
    )
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        server_default=func.now(),
        onupdate=func.now(),
        nullable=False
    )


# src/infrastructure/persistence/models/user_model.py
from typing import List
from sqlalchemy import String, Boolean, Integer, Table, Column, ForeignKey
from sqlalchemy.orm import Mapped, mapped_column, relationship
from src.infrastructure.persistence.models.base import Base, TimestampMixin

# Association table for many-to-many relationship
user_roles = Table(
    'user_roles',
    Base.metadata,
    Column('user_id', Integer, ForeignKey('users.id'), primary_key=True),
    Column('role_id', Integer, ForeignKey('roles.id'), primary_key=True)
)


class UserModel(Base, TimestampMixin):
    """User SQLAlchemy model."""
    
    __tablename__ = 'users'
    
    id: Mapped[int] = mapped_column(Integer, primary_key=True, autoincrement=True)
    email: Mapped[str] = mapped_column(String(255), unique=True, nullable=False, index=True)
    username: Mapped[str] = mapped_column(String(50), unique=True, nullable=False, index=True)
    hashed_password: Mapped[str] = mapped_column(String(255), nullable=False)
    is_active: Mapped[bool] = mapped_column(Boolean, default=True, nullable=False)
    
    # Relationships
    roles: Mapped[List["RoleModel"]] = relationship(
        "RoleModel",
        secondary=user_roles,
        back_populates="users",
        lazy="selectin"  # Eager loading
    )
    
    def __repr__(self) -> str:
        return f"<UserModel(id={self.id}, email={self.email})>"


# src/infrastructure/persistence/models/role_model.py
class RoleModel(Base, TimestampMixin):
    """Role SQLAlchemy model."""
    
    __tablename__ = 'roles'
    
    id: Mapped[int] = mapped_column(Integer, primary_key=True, autoincrement=True)
    name: Mapped[str] = mapped_column(String(50), unique=True, nullable=False, index=True)
    description: Mapped[str] = mapped_column(String(255), nullable=True)
    
    # Relationships
    users: Mapped[List["UserModel"]] = relationship(
        "UserModel",
        secondary=user_roles,
        back_populates="roles",
        lazy="selectin"
    )
    
    def __repr__(self) -> str:
        return f"<RoleModel(id={self.id}, name={self.name})>"
```

## Mappers

Mappers convert between Domain Models and SQLAlchemy Models.

### Mapper Structure
```
src/infrastructure/persistence/mappers/
├── __init__.py
├── user_mapper.py
└── role_mapper.py
```

### Mapper Rules
- ✅ Pure conversion functions
- ✅ Handle None cases
- ✅ Validate during Model → Domain conversion
- ✅ Handle nested objects (relationships)
- ❌ NO business logic
- ❌ NO repository calls
- ❌ NO database operations

### Example Mapper

```python
# src/infrastructure/persistence/mappers/user_mapper.py
from typing import Optional, List
from src.domain.aggregates.user.user import User
from src.domain.value_objects.user_id import UserId
from src.domain.value_objects.email import Email
from src.domain.entities.role import Role
from src.infrastructure.persistence.models.user_model import UserModel
from src.infrastructure.persistence.mappers.role_mapper import RoleMapper

class UserMapper:
    """Mapper for User domain model ↔ UserModel."""
    
    def __init__(self):
        self._role_mapper = RoleMapper()
    
    def to_domain(self, model: UserModel) -> User:
        """Convert UserModel to User domain model."""
        roles = [self._role_mapper.to_domain(role_model) for role_model in model.roles]
        
        return User(
            id=UserId(model.id),
            email=Email(model.email),
            username=model.username,
            hashed_password=model.hashed_password,
            is_active=model.is_active,
            roles=roles,
            created_at=model.created_at,
            updated_at=model.updated_at
        )
    
    def to_model(self, user: User) -> UserModel:
        """Convert User domain model to UserModel."""
        model = UserModel(
            email=user.email.value,
            username=user.username,
            hashed_password=user.hashed_password,
            is_active=user.is_active
        )
        
        # Set ID if exists (for updates)
        if user.id is not None:
            model.id = user.id.value
        
        # Convert roles
        model.roles = [self._role_mapper.to_model(role) for role in user.roles]
        
        return model
    
    def to_domain_list(self, models: List[UserModel]) -> List[User]:
        """Convert list of UserModels to list of Users."""
        return [self.to_domain(model) for model in models]


# src/infrastructure/persistence/mappers/role_mapper.py
from src.domain.entities.role import Role
from src.domain.value_objects.role_id import RoleId
from src.infrastructure.persistence.models.role_model import RoleModel

class RoleMapper:
    """Mapper for Role entity ↔ RoleModel."""
    
    def to_domain(self, model: RoleModel) -> Role:
        """Convert RoleModel to Role entity."""
        return Role(
            id=RoleId(model.id),
            name=model.name,
            description=model.description,
            created_at=model.created_at
        )
    
    def to_model(self, role: Role) -> RoleModel:
        """Convert Role entity to RoleModel."""
        model = RoleModel(
            name=role.name,
            description=role.description
        )
        
        if role.id is not None:
            model.id = role.id.value
        
        return model
```

## Repository Implementations

Repository implementations provide data access using SQLAlchemy for AGGREGATES ONLY.

### Repository Structure
```
src/infrastructure/persistence/repositories/
├── __init__.py
├── user_repository_impl.py
└── role_repository_impl.py
```

### Repository Implementation Rules - CRITICAL

**MUST FOLLOW**:
- ✅ Implement domain repository protocols (one per aggregate)
- ✅ Use SQLAlchemy for database operations
- ✅ Use mappers for Domain ↔ Model conversion
- ✅ Handle SQLAlchemy errors and convert to domain exceptions
- ✅ Use selectinload/joinedload to load entire aggregate
- ✅ Return complete aggregate with all internal entities loaded
- ✅ Save entire aggregate (root + all internal entities) in one operation

**STRICTLY FORBIDDEN**:
- ❌ NO business logic in repository implementations
- ❌ NO direct domain model exposure to SQLAlchemy (use models + mappers)
- ❌ NO repositories for entities (only for aggregates)
- ❌ NO partial aggregate loading
- ❌ NO transaction management in repository (belongs in application layer)

### Example Repository Implementation

```python
# src/infrastructure/persistence/repositories/user_repository_impl.py
from typing import Optional, List
from sqlalchemy import select, func
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy.orm import selectinload

from src.domain.repositories.user_repository import UserRepository, UserFilter
from src.domain.aggregates.user.user import User
from src.domain.value_objects.user_id import UserId
from src.domain.value_objects.email import Email
from src.domain.exceptions import UserNotFoundException
from src.infrastructure.persistence.models.user_model import UserModel
from src.infrastructure.persistence.mappers.user_mapper import UserMapper

class UserRepositoryImpl(UserRepository):
    """User repository implementation using SQLAlchemy."""
    
    def __init__(self, session_factory):
        self._session_factory = session_factory
        self._mapper = UserMapper()
    
    async def create(self, user: User) -> User:
        """Create new user."""
        async with self._session_factory() as session:
            model = self._mapper.to_model(user)
            session.add(model)
            await session.flush()  # Get ID
            await session.refresh(model, ['roles'])  # Load relationships
            return self._mapper.to_domain(model)
    
    async def find_by_id(self, user_id: UserId) -> Optional[User]:
        """Find user by ID with all relationships loaded."""
        async with self._session_factory() as session:
            stmt = (
                select(UserModel)
                .where(UserModel.id == user_id.value)
                .options(selectinload(UserModel.roles))  # Eager load roles
            )
            result = await session.execute(stmt)
            model = result.scalar_one_or_none()
            
            if model is None:
                return None
            
            return self._mapper.to_domain(model)
    
    async def find_by_email(self, email: Email) -> Optional[User]:
        """Find user by email."""
        async with self._session_factory() as session:
            stmt = (
                select(UserModel)
                .where(UserModel.email == email.value)
                .options(selectinload(UserModel.roles))
            )
            result = await session.execute(stmt)
            model = result.scalar_one_or_none()
            
            if model is None:
                return None
            
            return self._mapper.to_domain(model)
    
    async def find_by_username(self, username: str) -> Optional[User]:
        """Find user by username."""
        async with self._session_factory() as session:
            stmt = (
                select(UserModel)
                .where(UserModel.username == username)
                .options(selectinload(UserModel.roles))
            )
            result = await session.execute(stmt)
            model = result.scalar_one_or_none()
            
            if model is None:
                return None
            
            return self._mapper.to_domain(model)
    
    async def list_users(
        self,
        filter: UserFilter,
        offset: int = 0,
        limit: int = 10
    ) -> List[User]:
        """List users with filtering and pagination."""
        async with self._session_factory() as session:
            stmt = select(UserModel).options(selectinload(UserModel.roles))
            
            # Apply filters
            if filter.is_active is not None:
                stmt = stmt.where(UserModel.is_active == filter.is_active)
            
            if filter.keyword:
                keyword_filter = f"%{filter.keyword}%"
                stmt = stmt.where(
                    (UserModel.username.ilike(keyword_filter)) |
                    (UserModel.email.ilike(keyword_filter))
                )
            
            if filter.created_after:
                stmt = stmt.where(UserModel.created_at >= filter.created_after)
            
            if filter.created_before:
                stmt = stmt.where(UserModel.created_at <= filter.created_before)
            
            # Apply pagination
            stmt = stmt.offset(offset).limit(limit)
            
            result = await session.execute(stmt)
            models = result.scalars().all()
            
            return self._mapper.to_domain_list(models)
    
    async def update(self, user: User) -> User:
        """Update existing user."""
        async with self._session_factory() as session:
            # Load existing model
            stmt = (
                select(UserModel)
                .where(UserModel.id == user.id.value)
                .options(selectinload(UserModel.roles))
            )
            result = await session.execute(stmt)
            model = result.scalar_one_or_none()
            
            if model is None:
                raise UserNotFoundException(user.id.value)
            
            # Update fields
            model.email = user.email.value
            model.username = user.username
            model.hashed_password = user.hashed_password
            model.is_active = user.is_active
            
            # Update roles (clear and re-add)
            model.roles.clear()
            for role in user.roles:
                role_model = self._role_mapper.to_model(role)
                # Load existing role from database
                role_stmt = select(RoleModel).where(RoleModel.id == role.id.value)
                role_result = await session.execute(role_stmt)
                existing_role = role_result.scalar_one_or_none()
                if existing_role:
                    model.roles.append(existing_role)
            
            await session.flush()
            await session.refresh(model, ['roles'])
            
            return self._mapper.to_domain(model)
    
    async def delete(self, user_id: UserId) -> None:
        """Delete user (soft delete recommended)."""
        async with self._session_factory() as session:
            stmt = select(UserModel).where(UserModel.id == user_id.value)
            result = await session.execute(stmt)
            model = result.scalar_one_or_none()
            
            if model is None:
                raise UserNotFoundException(user_id.value)
            
            await session.delete(model)
            await session.flush()
    
    async def exists_by_email(self, email: Email) -> bool:
        """Check if user exists by email."""
        async with self._session_factory() as session:
            stmt = select(func.count()).select_from(UserModel).where(
                UserModel.email == email.value
            )
            result = await session.execute(stmt)
            count = result.scalar()
            return count > 0
    
    async def exists_by_username(self, username: str) -> bool:
        """Check if user exists by username."""
        async with self._session_factory() as session:
            stmt = select(func.count()).select_from(UserModel).where(
                UserModel.username == username
            )
            result = await session.execute(stmt)
            count = result.scalar()
            return count > 0
    
    async def count(self, filter: UserFilter) -> int:
        """Count users matching filter."""
        async with self._session_factory() as session:
            stmt = select(func.count()).select_from(UserModel)
            
            # Apply filters
            if filter.is_active is not None:
                stmt = stmt.where(UserModel.is_active == filter.is_active)
            
            if filter.keyword:
                keyword_filter = f"%{filter.keyword}%"
                stmt = stmt.where(
                    (UserModel.username.ilike(keyword_filter)) |
                    (UserModel.email.ilike(keyword_filter))
                )
            
            result = await session.execute(stmt)
            return result.scalar()
```

## Database Connection

### Session Management

```python
# src/infrastructure/database/session.py
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker
from src.utils.config.settings import Settings

def create_engine(settings: Settings):
    """Create SQLAlchemy async engine."""
    return create_async_engine(
        settings.database_url,
        echo=settings.database_echo,
        pool_size=settings.database_pool_size,
        max_overflow=settings.database_max_overflow,
        pool_pre_ping=True  # Verify connections before using
    )

def create_session_factory(engine) -> async_sessionmaker[AsyncSession]:
    """Create session factory."""
    return async_sessionmaker(
        bind=engine,
        class_=AsyncSession,
        expire_on_commit=False,
        autoflush=False
    )
```

## Database Migrations (Alembic)

### Migration Structure
```
src/infrastructure/migrations/
├── versions/
│   ├── 001_create_users_table.py
│   ├── 002_create_roles_table.py
│   └── 003_create_user_roles_table.py
├── env.py
├── script.py.mako
└── alembic.ini
```

### Migration Configuration

```python
# src/infrastructure/migrations/env.py
from logging.config import fileConfig
from sqlalchemy import engine_from_config, pool
from alembic import context
from src.infrastructure.persistence.models.base import Base
from src.utils.config.settings import Settings

# Import all models to ensure they're registered
from src.infrastructure.persistence.models.user_model import UserModel
from src.infrastructure.persistence.models.role_model import RoleModel

config = context.config
settings = Settings()

# Set database URL from settings
config.set_main_option("sqlalchemy.url", settings.database_url)

target_metadata = Base.metadata

def run_migrations_online():
    """Run migrations in 'online' mode."""
    connectable = engine_from_config(
        config.get_section(config.config_ini_section),
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )

    with connectable.connect() as connection:
        context.configure(
            connection=connection,
            target_metadata=target_metadata
        )

        with context.begin_transaction():
            context.run_migrations()

run_migrations_online()
```

### Example Migration

```python
# src/infrastructure/migrations/versions/001_create_users_table.py
"""create users table

Revision ID: 001
Revises: 
Create Date: 2024-01-01 00:00:00.000000

"""
from alembic import op
import sqlalchemy as sa

# revision identifiers
revision = '001'
down_revision = None
branch_labels = None
depends_on = None

def upgrade():
    """Upgrade database schema."""
    op.create_table(
        'users',
        sa.Column('id', sa.Integer(), autoincrement=True, nullable=False),
        sa.Column('email', sa.String(length=255), nullable=False),
        sa.Column('username', sa.String(length=50), nullable=False),
        sa.Column('hashed_password', sa.String(length=255), nullable=False),
        sa.Column('is_active', sa.Boolean(), nullable=False, server_default='true'),
        sa.Column('created_at', sa.DateTime(timezone=True), server_default=sa.text('now()'), nullable=False),
        sa.Column('updated_at', sa.DateTime(timezone=True), server_default=sa.text('now()'), nullable=False),
        sa.PrimaryKeyConstraint('id')
    )
    op.create_index('ix_users_email', 'users', ['email'], unique=True)
    op.create_index('ix_users_username', 'users', ['username'], unique=True)

def downgrade():
    """Downgrade database schema."""
    op.drop_index('ix_users_username', table_name='users')
    op.drop_index('ix_users_email', table_name='users')
    op.drop_table('users')
```

## Cache Implementation

### Redis Cache

```python
# src/infrastructure/cache/redis_cache.py
from typing import Optional, Any
import json
from redis.asyncio import Redis

class RedisCache:
    """Redis cache implementation."""
    
    def __init__(self, client: Redis):
        self._client = client
    
    async def get(self, key: str) -> Optional[str]:
        """Get value from cache."""
        value = await self._client.get(key)
        return value.decode('utf-8') if value else None
    
    async def set(self, key: str, value: str, ttl: int = 3600) -> None:
        """Set value in cache with TTL."""
        await self._client.setex(key, ttl, value)
    
    async def delete(self, key: str) -> None:
        """Delete value from cache."""
        await self._client.delete(key)
    
    async def exists(self, key: str) -> bool:
        """Check if key exists in cache."""
        return await self._client.exists(key) > 0
    
    async def get_json(self, key: str) -> Optional[dict]:
        """Get JSON value from cache."""
        value = await self.get(key)
        return json.loads(value) if value else None
    
    async def set_json(self, key: str, value: dict, ttl: int = 3600) -> None:
        """Set JSON value in cache."""
        await self.set(key, json.dumps(value), ttl)
```

## Testing Infrastructure Layer

### Integration Tests

```python
import pytest
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker
from src.infrastructure.persistence.models.base import Base
from src.infrastructure.persistence.repositories.user_repository_impl import UserRepositoryImpl
from src.domain.aggregates.user.user import User
from src.domain.value_objects.email import Email

@pytest.fixture
async def db_engine():
    """Create test database engine."""
    engine = create_async_engine("sqlite+aiosqlite:///:memory:")
    
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    
    yield engine
    
    await engine.dispose()

@pytest.fixture
async def db_session_factory(db_engine):
    """Create session factory."""
    return async_sessionmaker(
        bind=db_engine,
        class_=AsyncSession,
        expire_on_commit=False
    )

@pytest.fixture
def user_repository(db_session_factory):
    """Create user repository."""
    return UserRepositoryImpl(db_session_factory)

@pytest.mark.asyncio
async def test_create_user(user_repository):
    """Test user creation."""
    # Arrange
    user = User(
        id=None,
        email=Email("test@example.com"),
        username="testuser",
        hashed_password="hashed",
        is_active=True
    )
    
    # Act
    created_user = await user_repository.create(user)
    
    # Assert
    assert created_user.id is not None
    assert created_user.email.value == "test@example.com"

@pytest.mark.asyncio
async def test_find_by_email(user_repository):
    """Test finding user by email."""
    # Arrange
    user = User(...)
    await user_repository.create(user)
    
    # Act
    found_user = await user_repository.find_by_email(Email("test@example.com"))
    
    # Assert
    assert found_user is not None
    assert found_user.email.value == "test@example.com"
```

## Summary

Infrastructure layer responsibilities:
- ✅ Implement domain repository protocols (one per aggregate ONLY)
- ✅ Handle database operations with SQLAlchemy
- ✅ Manage database migrations with Alembic
- ✅ Load complete aggregates (root + all internal entities)
- ✅ Save entire aggregates in one operation
- ✅ Manage external service integrations
- ✅ Provide caching implementations
- ✅ Convert domain models ↔ SQLAlchemy models using mappers
- ✅ Convert SQLAlchemy errors to domain exceptions
- ❌ NO business logic
- ❌ NO direct domain model exposure to ORM
- ❌ NO repositories for entities (only for aggregates)
- ❌ NO partial aggregate loading
- ❌ NO transaction management in repositories

**Critical Rules**:
- Repository implementations ONLY for aggregate roots
- Always load complete aggregate with all internal entities
- Use selectinload/joinedload to load relationships
- Save entire aggregate (root + entities) together
- Convert all SQLAlchemy errors to domain exceptions
- No transaction management in repository layer
- Use Alembic for database migrations
- Async/await for all database operations
