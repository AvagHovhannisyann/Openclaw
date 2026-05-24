---
name: backend-data-auth-architecture
description: Use when designing backend architecture for web apps: auth, roles, data models, API boundaries, and secure-by-default implementation plans.
---

# Backend, Data & Auth Architecture

## Objective
Create robust app foundations that support scale and security.

## Framework
1. Define entities and ownership boundaries.
2. Model auth flows: signup/login/session/refresh/logout.
3. Design authorization with explicit roles and permissions.
4. Specify API contracts and validation rules.
5. Add observability, rate limits, and abuse protections.

## Security baseline
- Principle of least privilege.
- Input validation at every boundary.
- Secrets never in client code.
- Audit critical actions.

## Output
- ERD summary
- Auth + permission matrix
- API surface and risk notes
