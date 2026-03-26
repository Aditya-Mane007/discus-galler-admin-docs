## API Contract Outline (Admin Portal)

This page outlines the REST API endpoints the admin UI should call, plus the expected authorization behavior.

### Shared Conventions
- All protected endpoints require a valid access token.
- All authorization checks are tenant-scoped using `tenant_id` from the route context (e.g., `/admin/{tenantId}/...`).
- Status codes:
  - `401 Unauthorized`: not authenticated (missing/invalid/expired tokens)
  - `403 Forbidden`: authenticated but lacks required RBAC permission(s)
  - `400 Bad Request`: invalid payload or invalid/expired invite token submitted
  - `404 Not Found`: optionally hide resource existence if you prefer (implementation choice)

### Auth Endpoints
- `POST /auth/login`
  - Request: `{ email, password }`
- Response: `200 { loginChallengeId }` (OTP required)
- Errors: `401` on invalid credentials
- `POST /auth/verify-otp`
  - Request: `{ loginChallengeId, otp }`
  - Response: `200` + sets access + refresh cookies
  - Errors: `400` on invalid/expired OTP
- `POST /auth/refresh`
  - Request: empty (uses refresh cookie)
  - Response: `200` + rotates refresh cookie + sets new access cookie
  - Errors: `401` on invalid/expired/revoked refresh token
- `POST /auth/logout`
  - Response: `200`
- `GET /auth/me` (optional)
  - Response: `{ userId, email, tenants: [...] }`

### Onboarding (Invites)
- `POST /admin/{tenantId}/invites`
  - Requires permission: `admin.users.invite`
  - Request: `{ email, intendedRoleIds?: [], expiresInSeconds?: number }`
  - Response: `201 Created` (invite details may be omitted from response for security)
- `POST /invites/accept`
  - Request: `{ token, password }` (token from email link)
  - Response: `200` + redirect instruction or JSON success
  - Errors: `400` for invalid/expired token

### Roles
- `POST /admin/{tenantId}/roles`
  - Requires permission: `admin.roles.manage`
  - Request: `{ name, description?, permissionCodes: string[] }`
  - Response: `201 Created`
- `PATCH /admin/{tenantId}/roles/{roleId}`
  - Requires permission: `admin.roles.manage`
  - Request: `{ permissionCodes: string[] }`
  - Response: `200`

### Modules (Feature Gating)
- `POST /admin/{tenantId}/modules`
  - Requires permission: `admin.modules.manage`
  - Request: `{ slug, name, description?, permissionCodes: string[] }`
  - Response: `201 Created`
- `PATCH /admin/{tenantId}/modules/{moduleId}`
  - Requires permission: `admin.modules.manage`
  - Request: `{ name?, description?, permissionCodes: string[] }`
  - Response: `200`

### Assign Roles to Users
- `POST /admin/{tenantId}/users/{userId}/roles`
  - Requires permission: `admin.assignments.manage`
  - Request: `{ roleIds: string[] }`
  - Semantics (choose one; this doc assumes replace semantics):
    - replace current tenant roles with the provided list
  - Response: `200`

### Deactivate User
- `POST /admin/{tenantId}/users/{userId}/deactivate`
  - Requires permission: `admin.users.manage`
  - Response: `200`

### Optional: Permission Introspection for UI
- `GET /admin/{tenantId}/permissions`
  - Requires authentication (and optionally a dedicated UI permission)
  - Response: `{ permissionCodes: string[] }`
  - Used by the UI to render modules/navigation.

### Audit Expectations
For every successful ACL-changing request:
- write an `audit_logs` event inside the same transaction as the state change (or via outbox).

