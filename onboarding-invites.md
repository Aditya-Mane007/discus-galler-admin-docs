## Onboarding (Admin Invites + Email Acceptance)

This page defines how onboarding works when an admin invites users (invite must be accepted via an email link).

### Goals
- Prevent unauthorized account creation
- Assign roles/tenant membership at acceptance time
- Provide idempotent behavior (re-accepting, re-sending invites)
- Ensure invite acceptance is logged for auditability

### Entities
At minimum, the backend should persist:
- `invites`:
  - `tenant_id`
  - `email` (normalized)
  - `token_hash` (store a hash of the token, not plaintext)
  - `expires_at`
  - `created_by` (`admin_user_id`)
  - `status` (`pending`, `accepted`, `revoked`, `expired`)
  - `intended_role_ids` (optional: what roles the admin wants the user to receive)
  - `metadata` (optional: UI notes, requested modules, etc.)
- `tenant_members`:
  - `tenant_id`
  - `user_id`
  - `status` (`active`, `disabled`)
  - `perm_version` (integer; used to invalidate access tokens when permissions change)
  - timestamps
- `tenant_user_roles`:
  - `tenant_id`
  - `user_id`
  - `role_id`

### Admin Invite Creation Flow
```mermaid
sequenceDiagram
  autonumber
  participant A as Admin
  participant UI as Browser
  participant S as Backend
  participant DB as DB
  participant E as Email Service

  A->>UI: Invite email + (optional) roles
  UI->>S: POST /admin/{tenantId}/invites
  S->>DB: Check admin permissions (invite create)
  S->>DB: Normalize email
  S->>DB: Create invite token (store token_hash) + expires_at
  S-->>E: Send email with accept link containing raw token
  S-->>UI: 201 Created
```

### Invite Acceptance Flow
```mermaid
sequenceDiagram
  autonumber
  participant U as Invited User
  participant UI as Browser
  participant S as Backend
  participant DB as DB

  U->>UI: Open accept link (token)
  UI->>S: POST /invites/accept (token + password)
  S->>DB: Look up invite by token_hash + tenant_id
  S->>DB: Validate status is pending and not expired
  alt Invalid/expired/revoked
    S-->>UI: 400 (or 410 Gone)
  else Valid
    S->>DB: Ensure user exists or create user row
    S->>DB: Set password hash (local auth)
    S->>DB: Upsert tenant_members (activate membership, initialize perm_version)
    S->>DB: Assign intended roles in tenant context (atomic)
    S->>DB: Bump tenant_members.perm_version after role assignment
    S->>DB: Mark invite accepted + write audit logs
    S-->>UI: 200 + redirect to login
  end
```

### Token Storage
Store `token_hash` in the database:
- Generate a cryptographically secure random token
- Hash it using a one-way hash with a per-application secret strategy
- Store only the hash
- Send the raw token only via email

### Role Assignment at Acceptance Time (Atomicity)
Role assignment must happen in one transaction with:
- user creation
- tenant membership activation
- `tenant_user_roles` inserts
- marking invite as accepted

If any step fails, the transaction rolls back so users never end up partially provisioned.

### Idempotency Requirements
Handle repeated acceptance clicks safely:
- If invite is already `accepted`, return a success response (or “already accepted”) without duplicating memberships/roles.
- If invite is `pending`, proceed once.

### Re-invite / Multiple Invites
Decide one policy and document it:
- Either allow multiple active invites per email+tenant (and accept first-valid)
- Or revoke existing `pending` invites before creating a new one

Document the chosen behavior in the implementation details.

### Audit Events (must be logged)
- `invite.created`
- `invite.accepted`
- `invite.revoked` (if you support revocation)
- `tenant_member.activated`
- `tenant_user_roles.assigned`

