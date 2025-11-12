# DDD Architecture Overview (Python)

## Purpose

This document defines the strict Domain-Driven Design (DDD) architecture standards for Python projects. All code MUST follow these architectural principles and layer boundaries.

## Architecture Principles

### 1. Layered Architecture

The project follows a strict 5-layer DDD architecture:

```
┌─────────────────────────────────────────┐
│         Interface Layer                 │  ← User-facing interfaces (FastAPI, gRPC, CLI)
│         src/interface/                  │
└─────────────────────────────────────────┘
              ↓ depends on
┌─────────────────────────────────────────┐
│        Application Layer                │  ← Use cases and orchestration
│        src/application/                 │
└─────────────────────────────────────────┘
              ↓ depends on
┌─────────────────────────────────────────┐
│          Domain Layer                   │  ← Business logic and rules
│          src/domain/                    │  ← CORE - No external dependencies
└─────────────────────────────────────────┘
              ↑ implemented by
┌─────────────────────────────────────────┐
│      Infrastructure Layer               │  ← Technical implementations
│      src/infrastructure/                │
└─────────────────────────────────────────┘
              ↑ uses
┌─────────────────────────────────────────┐
│          Utils Layer                    │  ← Shared utilities
│          src/utils/                     │
└─────────────────────────────────────────┘
```

**Layer Descriptions**:
- **Interface Layer**: Handles external protocols (FastAPI, gRPC, CLI), transforms requests/responses
- **Application Layer**: Orchestrates use cases, manages transactions, coordinates domain objects
- **Domain Layer**: Contains business logic, domain models, business rules (CORE)
- **Infrastructure Layer**: Implements technical concerns (database, cache, external services)
- **Utils Layer**: Provides generic technical utilities (logging, config, validation)

### 2. Dependency Rule

**CRITICAL**: Dependencies MUST only point inward (toward the domain layer).

```
Interface Layer      → Application, Domain, Utils
Application Layer    → Domain, Utils
Domain Layer         → Utils ONLY
Infrastructure Layer → Domain, Utils
Utils Layer          → NOTHING (no dependencies)
```

### 3. Core Principles

#### Separation of Concerns
- Each layer has a single, well-defined responsibility
- Business logic MUST reside in the domain layer
- Technical concerns MUST reside in infrastructure layer

#### Dependency Inversion
- High-level modules do NOT depend on low-level modules
- Both depend on abstractions (protocols/abstract base classes)
- Abstractions are defined in the domain layer

#### Ubiquitous Language
- Use business terminology in code
- Domain models reflect business concepts
- Avoid technical jargon in domain layer

## Layer Responsibilities

### Interface Layer (src/interface/)
**Purpose**: Handle external communication protocols

**Responsibilities**:
- HTTP/REST endpoints (FastAPI routers)
- gRPC service implementations
- CLI commands (Click/Typer)
- Request/response transformation
- Protocol-specific validation (Pydantic models)
- Authentication/authorization middleware

**MUST NOT**:
- Contain business logic
- Access database directly
- Implement domain rules

### Application Layer (src/application/)
**Purpose**: Orchestrate use cases and workflows

**Responsibilities**:
- Use case implementation (application services)
- Transaction management (unit of work pattern)
- DTO (Data Transfer Object) definitions (Pydantic models)
- Assemblers (DTO ↔ Domain conversion)
- Application service coordination

**MUST NOT**:
- Contain business rules
- Access database directly
- Handle HTTP/gRPC protocols

### Domain Layer (src/domain/)
**Purpose**: Encapsulate business logic and rules

**Responsibilities**:
- Aggregates (aggregate roots in separate modules)
- Entities (non-root entities in flat structure)
- Value Objects (immutable validated objects using @dataclass)
- Business rules and invariants
- Domain events
- Repository protocols (one per aggregate)
- Domain services
- Domain exceptions

**MUST NOT**:
- Depend on external frameworks
- Contain infrastructure code
- Have database/HTTP dependencies
- Use ORM or Pydantic models

### Infrastructure Layer (src/infrastructure/)
**Purpose**: Provide technical implementations

**Responsibilities**:
- Repository implementations (SQLAlchemy)
- Database access (SQLAlchemy ORM)
- Database migration management (Alembic)
- External service clients
- Caching implementations (Redis)
- Transaction management (SQLAlchemy sessions)
- Persistence models (SQLAlchemy models)
- Mappers (Domain ↔ ORM model)

**MUST NOT**:
- Contain business logic
- Be imported by domain layer

### Utils Layer (src/utils/)
**Purpose**: Provide shared technical utilities

**Responsibilities**:
- Error handling utilities
- Logging utilities (structlog)
- Configuration management (pydantic-settings)
- Validation helpers
- Common technical functions

**MUST NOT**:
- Contain business logic
- Depend on other layers

## Directory Structure

```
src/
├── interface/              # Interface Layer
│   ├── http/              # HTTP handlers (FastAPI)
│   │   ├── routers/       # API routers
│   │   ├── dependencies/  # FastAPI dependencies
│   │   └── middleware/    # HTTP middleware
│   ├── grpc/              # gRPC service implementations
│   └── cli/               # CLI commands (Click/Typer)
│
├── application/           # Application Layer
│   ├── services/          # Application services (use cases)
│   ├── dtos/              # Data Transfer Objects (Pydantic)
│   └── assemblers/        # DTO ↔ Domain converters
│
├── domain/                # Domain Layer (CORE)
│   ├── aggregates/        # Aggregates (aggregate roots)
│   │   └── {aggregate_name}/
│   │       ├── {aggregate_name}.py
│   │       └── test_{aggregate_name}.py
│   ├── entities/          # Entities (non-root entities)
│   │   ├── {entity_name}.py
│   │   └── test_{entity_name}.py
│   ├── value_objects/     # Value Objects
│   │   ├── {vo_name}.py
│   │   └── test_{vo_name}.py
│   ├── repositories/      # Repository protocols
│   ├── services/          # Domain services
│   ├── events/            # Domain events
│   └── exceptions.py      # Domain exceptions
│
├── infrastructure/        # Infrastructure Layer
│   ├── persistence/       # Repository implementations
│   │   ├── models/        # SQLAlchemy models
│   │   ├── mappers/       # Domain ↔ ORM mappers
│   │   └── repositories/  # Repository implementations
│   ├── database/          # Database connections
│   ├── migrations/        # Alembic migrations
│   ├── cache/             # Cache implementations
│   ├── clients/           # External service clients
│   └── services/          # Infrastructure services
│
├── utils/                 # Utils Layer
│   ├── errors/            # Error handling
│   ├── logging/           # Logging (structlog)
│   ├── config/            # Configuration (pydantic-settings)
│   └── validators/        # Validation utilities
│
└── main.py                # Application entry point
```

## Architectural Patterns

### 1. Repository Pattern
- **Protocols defined in `src/domain/repositories/` - ONE per aggregate ONLY**
- **Implementations in `src/infrastructure/persistence/repositories/`**
- **Abstracts data access from business logic**
- **Repository operates on ENTIRE aggregate (root + all internal entities)**
- **NO repositories for entities - entities managed through aggregate**
- **Repository methods MUST return aggregate models, NEVER entities**

### 2. Aggregates
- Cluster of domain objects treated as a unit
- Each aggregate in its own module: `src/domain/aggregates/{aggregate_name}/`
- Aggregate root controls access to internal entities
- Enforce consistency boundaries

### 3. Entities
- Objects with unique identity (non-root)
- Defined in `src/domain/entities/`
- Part of an aggregate, accessed through aggregate root

### 4. Value Objects
- Immutable objects representing domain concepts (using @dataclass(frozen=True))
- Defined in `src/domain/value_objects/`
- Encapsulate validation logic

### 5. Domain Events
- Represent significant business occurrences
- Defined in `src/domain/events/`
- Enable loose coupling between aggregates

### 6. Domain Services
- Stateless operations that don't belong to entities
- Defined in `src/domain/services/`
- Coordinate multiple domain objects

## Repository Pattern - Strict DDD Rules

### Critical Repository Rules

**MUST FOLLOW - Non-Negotiable**:

1. **One Repository Per Aggregate Root ONLY**
   - ✅ Create repository for User aggregate
   - ✅ Create repository for Role aggregate
   - ❌ NO repository for UserRole entity
   - ❌ NO repository for RolePermission entity

2. **Repository Returns Complete Aggregates**
   - ✅ Repository methods return aggregate models with ALL internal entities loaded
   - ✅ Use SQLAlchemy joinedload/selectinload to load relationships
   - ❌ NO partial aggregate loading
   - ❌ NO returning entities directly

3. **Use Value Objects for Parameters**
   - ✅ `find_by_id(user_id: UserId) -> Optional[User]`
   - ❌ NO `find_by_id(user_id: int) -> Optional[User]`
   - ✅ `find_by_email(email: Email) -> Optional[User]`
   - ❌ NO `find_by_email(email: str) -> Optional[User]`

4. **Use Type-Safe Filter Classes**
   - ✅ `list_users(filter: UserFilter, offset: int, limit: int) -> List[User]`
   - ❌ NO `list_users(filters: Dict[str, Any]) -> List[User]`

5. **No Transaction Management in Repository**
   - ✅ Transaction management in application layer (Unit of Work)
   - ❌ NO transaction methods in repository protocol
   - ❌ NO commit/rollback in repository

6. **Entities Managed Through Aggregate**
   - ✅ `user.assign_role(role_id)` then `user_repo.update(user)`
   - ❌ NO `user_role_repo.create(user_role)`

### Repository Protocol Checklist

Before creating a repository protocol, verify:

- [ ] Is this for an aggregate root? (If NO, don't create repository)
- [ ] Does it use value objects for all ID parameters?
- [ ] Does it use type-safe filter classes?
- [ ] Does it return aggregate models (not entities)?
- [ ] Does it avoid transaction management methods?
- [ ] Does it use Protocol or ABC for interface definition?

## Anti-Patterns to Avoid

### ❌ DON'T: Create src/shared or src/common
- ❌ `src/shared/`
- ❌ `src/common/`
- ❌ `src/base/`

**Why**: Violates DDD principles, creates unclear boundaries

**Instead**: Use `src/domain/aggregates/`, `src/domain/entities/`, `src/domain/value_objects/` for domain concepts, `src/utils/` for technical utilities

### ❌ DON'T: Put business logic in application layer
**Wrong**: Business logic (validation, rules) in application service
**Correct**: Business logic in domain models and value objects

### ❌ DON'T: Access database from application layer
**Wrong**: Direct database access in application service
**Correct**: Use repository protocols defined in domain layer

### ❌ DON'T: Put ORM models in domain models
**Wrong**: SQLAlchemy models in domain layer
**Correct**: Pure domain models + separate SQLAlchemy models in infrastructure layer

### ❌ DON'T: Create repositories for entities
**Wrong**: Separate repository for UserRole, RolePermission entities
**Correct**: Manage entities through their aggregate root, save entire aggregate

### ❌ DON'T: Use primitive types in repository protocols
**Wrong**: `find_by_id(user_id: int) -> Optional[User]`
**Correct**: `find_by_id(user_id: UserId) -> Optional[User]`

### ❌ DON'T: Use generic dict filters
**Wrong**: `list_users(filters: Dict[str, Any]) -> List[User]`
**Correct**: `list_users(filter: UserFilter, offset: int, limit: int) -> List[User]`

## Best Practices

### ✅ DO: Use value objects for validated fields
- Encapsulate validation logic in value object constructors
- Make value objects immutable (@dataclass(frozen=True))
- Provide validation methods

### ✅ DO: Define repository protocols in domain layer
- Repository protocols belong to domain layer
- ONE repository per aggregate root ONLY
- Define contracts using aggregate models (not entities)
- Use value objects for all parameters (no primitive types)
- Use type-safe filter classes (no generic dicts)
- Repository methods return complete aggregates with all internal entities

### ✅ DO: Implement repositories in infrastructure layer
- Repository implementations in infrastructure layer (one per aggregate)
- Use mappers to convert between aggregate models and SQLAlchemy models
- Load complete aggregate with all internal entities (use joinedload/selectinload)
- Save entire aggregate (root + entities) in one operation
- Convert SQLAlchemy errors to domain exceptions
- Handle database-specific errors
- No transaction management in repository (belongs in application layer)

### ✅ DO: Use Pydantic models for API contracts
- Pydantic models for request/response in application layer
- Include validation rules
- Separate request and response models

### ✅ DO: Use assemblers for DTO ↔ Domain conversion
- Assemblers convert between Pydantic models and domain models
- Pure conversion functions without business logic
- Handle None cases properly

## Testing Strategy

### Unit Tests (Domain Layer)
- Test business logic without external dependencies
- No database, no HTTP, no external services
- Fast and isolated (pytest)
- Focus on domain models, value objects, domain services

### Integration Tests (Infrastructure Layer)
- Test repository implementations with real database
- Test external service integrations
- Use test database or test containers
- Verify data persistence and retrieval

### E2E Tests (Interface Layer)
- Test complete workflows through HTTP/gRPC
- Test authentication and authorization
- Use TestClient (FastAPI)
- Verify end-to-end functionality

## Python-Specific Considerations

### Type Hints
- Use type hints everywhere (PEP 484)
- Use Protocol for interfaces (PEP 544)
- Use dataclasses for value objects
- Use Optional, List, Dict from typing

### Dependency Injection
- Use dependency-injector or similar
- Define containers for each layer
- Wire dependencies at startup

### Async Support
- Use async/await for I/O operations
- Async repository methods
- Async application services
- FastAPI async endpoints

### Package Management
- Use Poetry or pip-tools
- Lock dependencies
- Separate dev dependencies

## Summary

This architecture ensures:
- ✅ Clear separation of concerns
- ✅ Business logic isolated in domain layer
- ✅ Testable code without external dependencies
- ✅ Maintainable and scalable codebase
- ✅ Consistent coding standards across the project
- ✅ Python-specific best practices (type hints, async, dataclasses)
