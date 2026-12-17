# Technology Stack

## Overview

SkillSwap adopts a three-tier architecture: presentation, application, and data. The stack satisfies CVWO requirements while prioritizing maintainability, simplicity, security, and learning value.

## Frontend

| Technology | Purpose |
| --- | --- |
| React | Component-based user interface development |
| TypeScript | Static type checking and maintainable frontend code |
| Vite | Frontend development and build tooling |
| Material UI (MUI) | Reusable and consistent UI components |
| React Router | Client-side navigation |
| Fetch API | Communication with backend RESTful APIs |
| React Context | Shared application state, including authentication |

React and TypeScript satisfy the assignment requirements. Material UI will help build consistent, accessible and responsive interfaces.

## Backend

| Technology | Purpose |
| --- | --- |
| Go | Backend application development |
| Gin | HTTP routing, middleware and RESTful APIs |
| pgx | PostgreSQL connectivity and connection pooling |
| Raw SQL | Explicit, parameterized queries and transactions |
| Argon2id | Password hashing |
| Session + Cookie | User authentication |

Gin simplifies routing and request handling. Raw SQL is preferred over an ORM to build a stronger understanding of relational databases, SQL and transactions.

## Database

PostgreSQL is selected for the structured relationships between users, topics, posts, comments, skills and learning requests. Primary keys, foreign keys, unique constraints, check constraints and transactions will enforce data integrity.

## Application Architecture

The backend will be a modular monolith with separate responsibilities:

- Handler: HTTP requests and responses.
- Service: business logic and authorization.
- Repository: database operations.
- Model: application data structures.
- Middleware: authentication and common request processing.

## Authentication and Security

- Passwords will be hashed with Argon2id.
- Server-side sessions will be stored in PostgreSQL. Random session tokens will be sent through cookies; only token hashes will be stored in the database.
- Production cookies will use HttpOnly, Secure and an appropriate SameSite setting; HTTPS and CSRF protection will be implemented.
- The backend will validate inputs, enforce authorization and use parameterized SQL queries.

## Skill Matching

A deterministic weighted algorithm in Go will rank eligible partners according to skill compatibility, proficiency levels and learning-mode preferences. It will support both reciprocal exchanges and one-way voluntary learning.

## Development Tools

| Tool | Purpose |
| --- | --- |
| Git and GitHub | Version control and project documentation |
| VS Code | Code editing |
| Node.js and npm | Frontend development environment |
| Postman | REST API testing |
| DBeaver | Database inspection |
| Go testing | Automated backend testing |

## Deployment

Render is a candidate deployment platform, subject to availability and cost. The production Go backend may serve the React build and API under the same origin. Docker will be considered after the core features have been implemented and tested.

## Repository Structure

A monorepo will contain frontend, backend, database migrations and project documentation. The database design will be documented separately in database-design.md.


## System Architecture Diagram

```mermaid
flowchart TD
    U[User browser] --> F[React + TypeScript + Material UI]
    F -->|HTTPS REST / JSON; session cookie| G[Gin router and middleware]
    G --> H[HTTP handlers]
    H --> S[Go services and authorization]
    S --> M[Weighted matching logic]
    S --> R[Repositories]
    M --> R
    R -->|pgx / parameterized SQL| P[(PostgreSQL)]
```

The frontend and backend may share the same production origin; deployment on Render is a candidate, and Docker is deferred until core development is stable.

## Session Authentication Sequence

```mermaid
sequenceDiagram
    actor U as User
    participant F as React frontend
    participant B as Gin backend
    participant DB as PostgreSQL
    U->>F: Submit username and password
    F->>B: Login over HTTPS
    B->>DB: Look up user and password hash
    DB-->>B: Stored password hash
    B->>B: Verify password with Argon2id
    B->>DB: Store hashed session token and expiry
    B-->>F: Set HttpOnly session cookie
    F->>B: Send authenticated request with cookie
    B->>DB: Validate token hash and session expiry
    DB-->>B: Authenticated user identity
    B->>B: Authorize requested operation
    B-->>F: JSON response
    U->>F: Log out
    F->>B: Logout request
    B->>DB: Delete session
    B-->>F: Clear session cookie
```

This sequence shows the successful path; invalid credentials, expired sessions and unauthorized actions return errors without granting access.

| Layer | Responsibility | Main input/output |
| --- | --- | --- |
| Presentation | Rendering, navigation, input feedback | User input and JSON responses |
| HTTP boundary | Routing, authentication, request validation | HTTP requests and status/JSON responses |
| Service | Business rules, authorization, matching | Validated domain data and results |
| Repository | Persistence and transactions | Parameterized SQL and mapped records |
| Data | Durable data and integrity constraints | PostgreSQL rows and constraints |
