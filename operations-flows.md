## Operational Flows (Roles, Modules, Assignments)

This page defines the operational workflows an admin portal needs beyond authentication:
- role creation and update (RBAC authoring)
- module creation and update (feature gating)
- assigning roles to users
- deactivating or removing access

All operations in this page must:
- resolve `tenant_id` (based on route context)
- enforce RBAC permissions server-side
- write an audit log entry on successful changes (and on authorization failures if you want full traceability)

### Shared Validation Rules (documented requirements)
1. Uniqueness scoped to tenant
   - `roles`: unique `name` (or `slug`) per `tenant_id`
   - `modules`: unique `slug` per `tenant_id`
   - `permissions`: unique `code` (global) or unique per tenant if tenant-scoped
2. Permission codes are treated as immutable identifiers
3. Admins cannot grant access they do not themselves have
4. Changes take effect immediately (or document a cache TTL and invalidation)
5. Permission changes must expire existing access tokens:
   - bump `tenant_members.perm_version` (or equivalent) so old access tokens are rejected

### 1) Create Role
```mermaid
sequenceDiagram
  autonumber
  participant A as Admin
  participant UI as Browser
  participant API as Backend
  participant AuthM as AuthMiddleware
  participant DB as DB

  UI->>API: POST /admin/{tenantId}/roles (role data + permissionCodes)
  API->>AuthM: authorize(admin.roles.manage)
  AuthM-->>API: OK
  API->>DB: Validate requested permissionCodes are subset of actor perms
  API->>DB: Insert role + role_permissions
  API->>DB: Write audit_log (role.created)
  API-->>UI: 201 Created
```

### 2) Update Role (Permissions)
```mermaid
sequenceDiagram
  autonumber
  participant A as Admin
  participant UI as Browser
  participant API as Backend
  participant AuthM as AuthMiddleware
  participant DB as DB

  UI->>API: PATCH /admin/{tenantId}/roles/{roleId} (new permissionCodes)
  API->>AuthM: authorize(admin.roles.manage)
  AuthM-->>API: OK
  API->>DB: Validate requested set is subset of actor perms
  API->>DB: Update role_permissions in transaction
  API->>DB: Bump perm_version for impacted tenant members
  API->>DB: Write audit_log (role.updated)
  API-->>UI: 200 OK
```

### 3) Create Module (Feature Gating)
Two clean strategies exist; you should document and implement one:
- Strategy A (recommended): permission-first, module second
  - module contains permission codes to group UI pages
- Strategy B: module-first, derive permissions (less explicit; avoid unless you truly need it)

Recommended flow (Strategy A):
```mermaid
sequenceDiagram
  autonumber
  participant A as Admin
  participant UI as Browser
  participant API as Backend
  participant AuthM as AuthMiddleware
  participant DB as DB

  UI->>API: POST /admin/{tenantId}/modules (slug + name + permissionCodes)
  API->>AuthM: authorize(admin.modules.manage)
  AuthM-->>API: OK
  API->>DB: Validate actor can manage all requested permissionCodes
  API->>DB: Insert module + module_permissions
  API->>DB: Write audit_log (module.created)
  API-->>UI: 201 Created
```

### 4) Assign Roles to a User
Admin assigns one or more roles for a given tenant member.
```mermaid
sequenceDiagram
  autonumber
  participant A as Admin
  participant UI as Browser
  participant API as Backend
  participant AuthM as AuthMiddleware
  participant DB as DB

  UI->>API: POST /admin/{tenantId}/users/{userId}/roles (roleIds[])
  API->>AuthM: authorize(admin.assignments.manage)
  AuthM-->>API: OK
  API->>DB: Validate target tenant membership exists (or upsert policy)
  API->>DB: Validate assigned roles' permissions are subset of actor perms
  API->>DB: Update tenant_user_roles in transaction (replace or merge policy)
  API->>DB: Bump tenant_members.perm_version for target user
  API->>DB: Write audit_log (assignment.updated)
  API-->>UI: 200 OK
```

### 5) Remove Role from a User
Policy choice to document:
- Replace semantics: assignments become exactly the provided list
- Merge semantics: add roles without removing existing ones

Flow below uses replace semantics:
```mermaid
sequenceDiagram
  autonumber
  participant A as Admin
  participant UI as Browser
  participant API as Backend
  participant AuthM as AuthMiddleware
  participant DB as DB

  UI->>API: POST /admin/{tenantId}/users/{userId}/roles (roleIds[]=newSet)
  API->>AuthM: authorize(admin.assignments.manage)
  AuthM-->>API: OK
  API->>DB: Replace tenant_user_roles with newSet in transaction
  API->>DB: Write audit_log (assignment.updated)
  API-->>UI: 200 OK
```

### 6) Deactivate User (Disable Membership)
Deactivation keeps historical data but blocks future authorization.
```mermaid
sequenceDiagram
  autonumber
  participant A as Admin
  participant UI as Browser
  participant API as Backend
  participant AuthM as AuthMiddleware
  participant DB as DB

  UI->>API: POST /admin/{tenantId}/users/{userId}/deactivate
  API->>AuthM: authorize(admin.users.manage)
  AuthM-->>API: OK
  API->>DB: Update tenant_members.status = disabled
  API->>DB: Bump tenant_members.perm_version for target user
  API->>DB: Write audit_log (tenant_member.deactivated)
  API-->>UI: 200 OK
```

### 7) Cache Invalidation (if permissions are cached)
If you cache computed permissions:
- Invalidate immediately when these change:
  - tenant_user_roles assignments
  - role_permissions updates
  - role creation/deletion
  - module permission mappings (only if modules are used for permission resolution)

Document whether you use:
- cache-aside (load on miss)
- precomputed permission sets

### Edge Cases to Document
- Assigning roles to a user not in tenant (reject or upsert policy; choose one)
- Removing permissions that are required by a route the user previously used (next request should become 403)
- Concurrent role/assignment changes (use transactions and stable ordering)

