## Audit + Security Requirements

This page documents what must be true for a secure admin portal:
- correct authorization (RBAC + tenant isolation)
- security hardening for local auth + sessions
- audit logging for all meaningful admin actions

### Audit Logging (mandatory)
Use an append-only `audit_logs` store.

Recommended event fields:
- `id` (uuid/serial)
- `tenant_id`
- `actor_user_id` (admin who performed the action; null for system events)
- `event_type` (string)
- `target_type` (e.g., `user`, `role`, `module`, `invite`)
- `target_id`
- `details_json` (structured context: changed permission codes, previous/new values, etc.)
- `created_at`

Minimum required event types (based on earlier docs):
- `invite.created`
- `invite.accepted`
- `invite.revoked` (if implemented)
- `tenant_member.activated`
- `tenant_member.deactivated`
- `role.created`
- `role.updated`
- `module.created`
- `module.updated`
- `assignment.updated`

Audit policy requirements:
- Audit writes must occur inside the same transaction as the permission/role state changes (or use an outbox pattern).
- On authorization failure, you may log a subset of events (use care to avoid noisy logs and leaking sensitive info).

### Security Controls
#### 1) Least Privilege
- Admin role creation must validate “requested permissions subset of actor permissions”.
- Module creation must validate the actor can manage the associated permission codes.
- Assignments must validate role permissions are a subset of actor permissions.

#### 2) Privilege Escalation Prevention (documented checks)
For any admin action that mutates ACL (roles/modules/assignments):
- compute `actor_perms` for `actor_user_id` within `tenant_id`
- compute `requested_perms` for the requested change
- reject unless `requested_perms` is a subset of `actor_perms`

If rejected:
- return `403 Forbidden`
- write an audit log event (optional but recommended) with “attempt_denied”

#### 3) Local Auth Security
Password hashing:
- use `argon2id` or `bcrypt` with strong parameters

Access/refresh token cookies:
- store access + refresh tokens in `HttpOnly` cookies
- set `HttpOnly`, `Secure`, `SameSite` correctly
- keep access tokens short-lived (e.g., 15 minutes)
- rotate refresh tokens on every refresh (new refresh token whenever new access token is generated)

CSRF:
- enforce CSRF on state-changing endpoints

Rate limiting:
- rate-limit login attempts
- rate-limit OTP verification attempts (per challenge + per IP)
- rate-limit refresh attempts
- consider temporary lockouts or exponential backoff after repeated failures

Uniform error messages:
- avoid user enumeration on login and invite acceptance flows

Refresh token replay protection (recommended):
- if a refresh token is used after being revoked/rotated, treat as replay
- revoke all active refresh tokens for that user/device session family
- require full login + OTP again

#### 4) Input Validation
- Validate all IDs are in the correct tenant scope before mutating data.
- Validate permission code strings exist and are recognized (do not allow arbitrary codes unless intentionally supported).

### Tamper Resistance
- Protect `audit_logs` from deletion/update by app roles.
- Use DB permissions:
  - only allow insert, not update/delete (or only allow with admin DB credentials)

### Testing Requirements (security-focused)
- Authorization tests:
  - actor cannot create a role that includes permissions they don’t have
  - actor cannot assign a role that includes permissions they don’t have
  - tenant boundary is enforced (no cross-tenant reads/writes)
- Session tests:
  - invalid session => 401
  - authenticated but unauthorized => 403
  - CSRF missing => 403 (or 419 depending on convention)

