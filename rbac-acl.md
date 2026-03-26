## RBAC + ACL Model (Multi-Tenant)

This document specifies how roles, permissions, and admin “modules” work together to enforce access control in a multi-tenant admin portal.

### Definitions
- `tenant`: An organization/workspace boundary. Access is always evaluated inside a tenant.
- `permission`: An atomic capability (server-side check).
- `role`: A tenant-scoped named bundle of permissions.
- `module`: A UI/navigation grouping for one or more permissions (feature gating). The backend enforces permissions; the frontend uses modules to structure the admin UI.
- `tenant_member`: A user’s membership record in a tenant.

### Core Rules
1. Authorization decisions must always include `tenant_id` (no “global” authorization).
2. Permission checks are the source of truth. Frontend hiding is only a UX feature.
3. Roles grant permissions; roles do not bypass permissions.
4. Privilege escalation is prevented:
   - A role-admin can grant only permissions they themselves have (within the same tenant).
5. Permission changes must take effect immediately:
   - Existing access tokens must be rejected after a permission/role change.

### Recommended permission code strategy
Use stable permission codes (strings) and version them only if you must.

Example naming:
- Admin/Backoffice:
  - `admin.users.invite`
  - `admin.users.manage`
  - `admin.roles.manage`
  - `admin.modules.manage`
  - `admin.assignments.manage`
- Gallery:
  - `gallery.posts.view`
  - `gallery.posts.moderate`
  - `gallery.categories.manage`

### Modules vs Permissions (recommended mapping)
Recommended approach (for clarity and auditability):
- Define permissions first (atomic checks)
- Define modules as collections of permission codes
- Admin UI:
  - Shows modules
  - Gates module pages by whether user has at least one permission in that module (or by a dedicated “module access” permission)
- Backend:
  - Gates each API route by required permission code(s)

### Data Model (conceptual)
This is the minimum set of tables/collections the implementation should map to:

1. Tenancy
- `tenants` (id, name, created_at)
- `tenant_members` (tenant_id, user_id, status, created_at, updated_at)

2. Identity
- `users` (id, email, password_hash, created_at, updated_at)

3. RBAC
- `roles` (id, tenant_id, name, description, created_at)
- `permissions` (id, code, description, created_at)
- `role_permissions` (role_id, permission_id)
- `tenant_user_roles` (tenant_id, user_id, role_id)

4. Module gating
- `modules` (id, tenant_id, slug, name, description)
- `module_permissions` (module_id, permission_id)

5. Onboarding + audit
- `invites` (tenant_id, email, token_hash, expires_at, status, intended_role_ids, created_by, accepted_at)
- `audit_logs` (tenant_id, actor_user_id, event_type, target_type, target_id, details_json, created_at)

### Authorization Enforcement (central decision point)
Every protected request must go through:
1. Access-token middleware: resolve `user_id`
2. Tenant resolution: resolve the `tenant_id` for the route context
3. Permission resolution: compute permissions for `(user_id, tenant_id)` (via DB or cache)
4. Check required permission code(s)
5. If denied: return `403 Forbidden`

Mermaid sketch:
```mermaid
sequenceDiagram
  autonumber
  participant UI as Browser
  participant API as API
  participant AuthM as AuthMiddleware
  participant PermSvc as PermissionService
  participant DB as DB

  UI->>API: Request /admin/...
  API->>AuthM: Validate access token + user_id
  AuthM->>PermSvc: authorize(user_id, tenant_id, permissionCode)
  PermSvc->>DB: Load role permissions (if not cached)
  DB-->>PermSvc: permissions
  alt Allowed
    PermSvc-->>AuthM: OK
    AuthM-->>API: Continue to handler
    API-->>UI: 200
  else Denied
    PermSvc-->>AuthM: Forbidden
    API-->>UI: 403
  end
```

### Access Token Invalidated on Permission Change (perm_version/epoch)
To ensure that changing a user’s roles/permissions immediately invalidates existing access tokens, use a tenant-scoped authorization version.

Recommended approach:
- Store `perm_version` on `tenant_members` (or similar membership table).
- Include `perm_version` as a claim in the access token (and optionally in refresh token metadata).

Per request:
1. Verify access token signature + expiry.
2. Load `tenant_members.perm_version` for `(tenant_id, user_id)`.
3. If `token.perm_version != db.perm_version`, treat the access token as invalid and return `401`.
4. Client should call `POST /auth/refresh` to get a new token pair.

When permissions change, bump `perm_version`:
- role assignment changed for a user (`tenant_user_roles`)
- role permissions changed for a role that affects users in that tenant (`role_permissions`)
- tenant membership disabled/enabled (`tenant_members.status`)

Notes:
- If you cache permission sets, `perm_version` still provides a strong invalidation hook.
- Keep refresh tokens server-side tracked and rotated; refresh issues a new access token with the current `perm_version`.

### Privilege escalation prevention (documented policy)
When an admin creates/updates:
- roles
- module definitions (and their associated permission sets)
- user role assignments

…the system must verify the actor is authorized to manage the requested permissions.

Implementation hint (documented requirement):
- Determine the actor’s permission set: `actor_perms`
- Determine the requested set: `requested_perms`
- Require `requested_perms` is a subset of `actor_perms`
- If not: reject with `403 Forbidden` and audit the attempt

### Performance notes (how docs will guide implementation)
If you cache permissions:
- Cache per `(tenant_id, user_id)`
- Invalidate cache on:
  - role assignment changes (`tenant_user_roles`)
  - role permission changes (`role_permissions`)
  - role/module updates
- Keep cache TTL short if you can’t confidently invalidate

