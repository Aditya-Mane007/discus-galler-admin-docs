## Admin Portal (Discus Gallery) — Documentation Overview

This documentation defines the admin-portal flows for:
- Authentication (local login, session management)
- User onboarding (admin invites with email acceptance)
- Authorization (multi-tenant RBAC ACL)
- Roles, modules (feature gating), and role assignments

### Assumptions (current choices)
- Frontend + backend: React/Next-style UI with an Express backend (REST API)
- Database: Postgres
- Auth: local auth (email + password stored as a secure password hash)
- Onboarding: admin invites users; invite must be accepted via an email link
- Authorization model: RBAC
- Tenancy: multi-tenant (each user belongs to one or more tenants; access is isolated per tenant)

### Key Concepts (glossary)
- `tenant_id`: The organization/workspace boundary. Every authorization decision is evaluated within a specific `tenant_id`.
- `permission`: Atomic capability (example: `admin.users.invite`, `admin.roles.manage`, `gallery.posts.moderate`).
- `role`: A named bundle of permissions within a tenant.
- `module`: A UI/navigation grouping for related admin pages/features; modules map to one or more permission codes.
- `tenant_member`: A user’s membership record within a tenant.

### Authorization Principle
The backend is the source of truth. The frontend can hide/disable UI, but authorization must be enforced on the server for every request.

### High-Level System Flow
```mermaid
flowchart TB
  Browser[Admin UI] -->|login| Auth[Auth Service]
  Auth -->|session cookie| Browser
  Browser -->|API requests| API[Backend API]
  API --> Authz[Authorization Middleware]
  Authz --> PermSvc[Permission/Role Service]
  PermSvc --> DB[(Postgres)]
  API --> AdminPages[Admin Operations]
```

### Documentation Map
- [Auth + Session Flow](auth-session-flow.md)
- [Onboarding (Invites)](onboarding-invites.md)
- [RBAC + ACL Model](rbac-acl.md)
- [Operational Flows (Role/Module/Assignment)](operations-flows.md)
- [Audit + Security Requirements](audit-and-security.md)
- [API Contract Outline](api-contracts.md)

