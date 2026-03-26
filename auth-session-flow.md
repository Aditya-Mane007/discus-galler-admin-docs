## Auth + OTP + Token Flow (Local Auth)

This page documents how local auth should work for the admin portal, and how it ties into authorization (RBAC) enforcement.

### Endpoints (conceptual)
- `POST /auth/login` (starts OTP challenge)
- `POST /auth/verify-otp` (verifies OTP, issues tokens)
- `POST /auth/refresh` (rotates refresh token, issues new access token)
- `POST /auth/logout` (revokes refresh token)
- `GET /auth/me` (optional, for UI state)

### Password Storage
Store passwords using a strong, purpose-built password hashing function (server-side only).

Recommendations (pick one):
- `argon2id` (preferred)
- `bcrypt` with a strong cost factor (and per-user salts)

Never store plaintext passwords or reversible encryption.

### Token Strategy (Access + Refresh) + OTP
Use short-lived access tokens and long-lived refresh tokens stored in `HttpOnly` cookies. OTP is required **on every login** (password step), but not required for refresh.

Cookie requirements:
- `HttpOnly`: prevents JavaScript access to the cookie
- `Secure`: send only over HTTPS (in production)
- `SameSite`: use `Lax` or `Strict` (usually `Lax` is practical)
- Set an explicit `Path` (e.g. `/`)

CSRF:
- Protect every state-changing request (POST/PUT/PATCH/DELETE) with CSRF tokens validated server-side.
- Typical pattern: server issues a CSRF token tied to the session; the client sends it in a header like `X-CSRF-Token`.

Token TTL targets (example):
- Access token: 15 minutes
- Refresh token: 30 days

Refresh token rotation (your requirement):
- Whenever a new access token is generated via refresh, **generate a new refresh token too**
- Revoke (invalidate) the previous refresh token immediately
- If a revoked/used refresh token is seen again, treat it as a suspicious replay attempt and revoke the whole refresh-token family for that user/device (recommended)

### Login Flow (Sequence)
```mermaid
sequenceDiagram
  autonumber
  participant U as User
  participant UI as Browser
  participant S as Server/Auth
  participant DB as DB

  U->>UI: Enter email + password
  UI->>S: POST /auth/login
  S->>DB: Verify password hash
  alt Valid password
    S->>DB: Create login challenge + otp_hash + expiry
    S-->>UI: 200 { loginChallengeId }
  else Invalid credentials
    S-->>UI: 401 (uniform error message)
  end
```

### OTP Verification (Issues Tokens)
```mermaid
sequenceDiagram
  autonumber
  participant U as User
  participant UI as Browser
  participant S as Server/Auth
  participant DB as DB

  U->>UI: Enter OTP
  UI->>S: POST /auth/verify-otp
  S->>DB: Validate challenge + otp_hash + expiry
  alt Valid OTP
    S->>DB: Create refresh token record (server-side) + set cookies
    S-->>UI: Set access cookie (HttpOnly)
    S-->>UI: Set refresh cookie (HttpOnly)
    S-->>UI: 200 + optional permissions snapshot
  else Invalid/expired
    S-->>UI: 400 + generic message
  end
```

### Refresh Flow (Rotates Refresh Token)
```mermaid
sequenceDiagram
  autonumber
  participant UI as Browser
  participant S as Server/Auth
  participant DB as DB

  UI->>S: POST /auth/refresh
  S->>DB: Validate refresh token (not expired, not revoked)
  alt Valid refresh token
    S->>DB: Revoke old refresh token
    S->>DB: Create new refresh token
    S-->>UI: Set new access cookie
    S-->>UI: Set new refresh cookie
    S-->>UI: 200 + optional permissions snapshot
  else Invalid/expired/revoked
    S-->>UI: 401 (force full login + OTP)
  end
```

### Logout Flow
`POST /auth/logout` should revoke the refresh token (server-side) and clear both cookies.

### Request Authentication (Per Request)
For any protected endpoint:
- Extract the access token cookie
- Verify signature + expiry
- Resolve `user_id`
- Resolve tenant context (from route + membership, see RBAC docs)
- Perform permission/version checks (see RBAC docs)

Expected status codes:
- `401 Unauthorized`: not authenticated (missing/invalid/expired tokens)
- `403 Forbidden`: authenticated but lacks RBAC permission
- `400 Bad Request`: malformed input payload

### Error Semantics (Consistency)
For `POST /auth/login`:
- Return a uniform error message for "email not found" vs "password incorrect" to prevent user enumeration.

For invite acceptance / password set:
- If the token is invalid/expired: return `400` (or `410 Gone` if you prefer strict semantics) with a non-revealing message.

