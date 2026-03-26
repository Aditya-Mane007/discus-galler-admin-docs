## Implementation Checklist (Express + Postgres)

This is a practical build checklist for the admin portal backend, based on the documented flows:
- email/password + email OTP every login
- access + refresh JWT in HttpOnly cookies (refresh rotation)
- invite-only onboarding
- multi-tenant RBAC with modules
- immediate access token invalidation on permission changes via `perm_version`

### 1) Database schema (minimum tables)
Identity:
- `users`
  - `id` (uuid)
  - `email` (unique, normalized)
  - `password_hash`
  - `is_active` (optional)
  - timestamps

Tenancy:
- `tenants`
  - `id` (uuid)
  - `name`
  - timestamps
- `tenant_members`
  - `tenant_id`
  - `user_id`
  - `status` (`active|disabled`)
  - `perm_version` (int default 1)
  - timestamps
  - unique(`tenant_id`,`user_id`)

Invites:
- `invites`
  - `id` (uuid)
  - `tenant_id`
  - `email`
  - `token_hash`
  - `expires_at`
  - `status` (`pending|accepted|revoked|expired`)
  - `created_by`
  - `accepted_at`
  - timestamps
- `invite_intended_roles` (recommended instead of array column)
  - `invite_id`
  - `role_id`

Auth (OTP + tokens):
- `login_challenges`
  - `id` (uuid)
  - `user_id` (or email if user lookup is deferred)
  - `otp_hash`
  - `expires_at`
  - `used_at` (null until verified)
  - `attempt_count` (optional)
  - timestamps
- `refresh_tokens`
  - `id` (uuid)
  - `user_id`
  - `token_hash`
  - `expires_at`
  - `revoked_at`
  - `replaced_by_token_id` (for rotation chain)
  - `family_id` (optional; revoke family on replay)
  - `created_ip`, `user_agent` (optional)
  - timestamps

RBAC:
- `permissions` (`id`, `code` unique, `description`)
- `roles` (`id`, `tenant_id`, `name`, `description`, timestamps)
- `role_permissions` (`role_id`, `permission_id`, unique pair)
- `tenant_user_roles` (`tenant_id`, `user_id`, `role_id`, unique triple)

Modules:
- `modules` (`id`, `tenant_id`, `slug`, `name`, timestamps)
- `module_permissions` (`module_id`, `permission_id`, unique pair)

Audit:
- `audit_logs` (append-only)

Indexes (minimum):
- `users(email)`
- `tenant_members(tenant_id,user_id)`
- `tenant_user_roles(tenant_id,user_id)`
- `role_permissions(role_id)`
- `permissions(code)`
- `refresh_tokens(user_id, expires_at)` and `refresh_tokens(token_hash)`

### 2) JWT + cookie configuration
Access JWT:
- TTL: 15 minutes
- Claims:
  - `sub` = `user_id`
  - `tenant_id` (if you issue tenant-scoped tokens) OR omit and pass tenant via routes
  - `perm_version`

Refresh token:
- TTL: 30 days
- Stored server-side as `token_hash` (never store raw token)
- Rotation: every refresh returns **new refresh token** and revokes the previous

Cookies:
- `access_token` (HttpOnly, Secure, SameSite=Lax, Path=/)
- `refresh_token` (HttpOnly, Secure, SameSite=Lax, Path=/auth/refresh or /)

### 3) Express middleware (suggested order)
- `requestId` (logging correlation)
- `cookieParser`
- `csrfProtection` (for state-changing routes)
- `requireAuth`:
  - verify access JWT
  - attach `req.userId`
- `requireTenantContext`:
  - resolve `req.tenantId` from route
  - verify membership exists and active
  - fetch membership `perm_version`
  - if `token.perm_version != db.perm_version` → return 401
- `requirePermission(permissionCode)`:
  - compute permissions from roles
  - enforce 403

### 4) Endpoints to implement (in build order)
Auth:
- `POST /auth/login` → verify password, create `login_challenges`, send OTP email
- `POST /auth/verify-otp` → verify OTP, create refresh token record, set cookies, return success
- `POST /auth/refresh` → validate refresh, rotate refresh, mint new access with current `perm_version`
- `POST /auth/logout` → revoke refresh, clear cookies

Onboarding:
- `POST /admin/{tenantId}/invites` → create invite, send email
- `POST /invites/accept` → set password (or confirm), create membership, assign intended roles, bump `perm_version`

RBAC + modules:
- `POST /admin/{tenantId}/roles` / `PATCH /admin/{tenantId}/roles/{roleId}`
  - subset validation: requested perms ⊆ actor perms
  - bump `perm_version` for impacted users
- `POST /admin/{tenantId}/modules` / `PATCH /admin/{tenantId}/modules/{moduleId}`
- `POST /admin/{tenantId}/users/{userId}/roles`
  - bump `perm_version` for target user
- `POST /admin/{tenantId}/users/{userId}/deactivate`
  - bump `perm_version` for target user

### 5) Security hardening checklist
- Password hashing with `argon2id` or strong `bcrypt`
- Rate limits:
  - `/auth/login` (password attempts)
  - `/auth/verify-otp` (OTP brute force)
  - `/auth/refresh` (token abuse)
- OTP:
  - short TTL (e.g., 5 minutes)
  - attempt limit per challenge
  - invalidate challenge on success
- Refresh token replay protection:
  - if revoked token is used again, revoke token family + force re-login + OTP
- Audit logs for all ACL changes and onboarding events

### 6) Root bootstrap (seed)
On deployment:
- Create root user from env vars:
  - `ROOT_EMAIL`, `ROOT_PASSWORD`
- Create default tenant (optional) and membership
- Create default roles + permissions (super admin/admin/seller)
- Assign super admin role to root

