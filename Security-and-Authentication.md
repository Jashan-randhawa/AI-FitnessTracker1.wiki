# 🔐 Security, Authentication & Cryptographic Integrity

FitTrack AI implements a multi-layered security and cryptographic model designed to protect sensitive biometric health telemetry, guard user accounts against identity attacks, and maintain compliance with privacy best practices.

---

## 🛡️ Session & Token Architecture

```mermaid
sequenceDiagram
    participant User as React Client (Memory Token)
    participant Server as Express 5 API
    participant DB as MongoDB Atlas

    User->>Server: POST /api/auth/local (email + password)
    Server->>DB: Validate credentials & bcrypt hash
    Server->>DB: Generate RefreshToken (Family UUID + SHA-256)
    Server-->>User: Set-Cookie: refreshToken (HttpOnly, Secure, Path=/api/auth)<br/>JSON Body: { token: <15m Access Token> }
    Note over User: Access token kept in module memory<br/>Never saved to localStorage!

    User->>Server: GET /api/users/me (Authorization: Bearer <Access Token>)
    Server-->>User: 200 OK (Profile Data)

    Note over User: 15 minutes pass; Access token expires
    User->>Server: GET /api/foodlogs (Expired token)
    Server-->>User: 401 Unauthorized

    Note over User: Single-Flight Axios Interceptor queues requests
    User->>Server: POST /api/auth/refresh (Cookie: refreshToken)
    Server->>DB: Rotate RefreshToken (Invalidate old, issue new child)
    Server-->>User: Set-Cookie: newRefreshToken<br/>JSON Body: { token: <New Access Token> }
    User->>Server: Replay queued GET /api/foodlogs
    Server-->>User: 200 OK
```

### 1. In-Memory Client JWT Storage
- **XSS Mitigation**: Client access tokens are stored strictly in an in-memory JavaScript module variable (`client/src/configs/authToken.ts`). Tokens are never written to `localStorage` or `sessionStorage`, closing the primary attack vector for browser cross-site scripting token theft.
- **One-Time Startup Migration**: On client initialization, a migration routine immediately checks for and purges any legacy tokens from web storage.

### 2. Single-Flight Axios Refresh Interceptor
- When multiple asynchronous API requests encounter `401 Unauthorized` simultaneously, an Axios response interceptor intercepts the failure.
- A single refresh request is dispatched to `/api/auth/refresh`. Subsequent 401s are enqueued in an internal promise queue and replayed once the rotated access token is received.

### 3. Refresh Token Rotation (RTR) & Replay Detection
- Refresh tokens are hashed using SHA-256 before persistence in the `RefreshToken` collection.
- Each refresh token belongs to a distinct session `family` lineage.
- **Replay Attack Defense**: If a malicious actor replays an already-revoked refresh token, the server detects the reuse anomaly, invalidates the **entire session family** immediately, and revokes all issued tokens for that user.

### 4. HttpOnly Cookie & CSRF Protection
- Refresh tokens are delivered exclusively via `HttpOnly`, `Secure`, `SameSite=lax` cookies.
- Cookie path is restricted strictly to `/api/auth`.
- Sensitive authentication routes (`/api/auth/refresh` and `/api/auth/logout`) are guarded by `verifyCsrfAndOrigin` middleware, enforcing custom headers and validating matching origin whitelists.

---

## 🔗 Unified Dual Sign-In Architecture

FitTrack AI supports Google OAuth 2.0 and Email/Password authentication on a unified user account:

- **Automatic Account Linking**: When a user registers with email/password and later signs in via Google with the same email (or vice versa), the system links the authentication identities into a single account.
- **URL Fragment OAuth Flow**: The Google OAuth callback transmits access tokens inside the URL fragment hash (`#access_token=...`) rather than query parameters (`?access_token=...`), preventing browser history logging, HTTP Referer leakage, and server access log exposure.
- **Step-Up Password Modification**: Setting or updating passwords on Google-linked accounts requires entering the existing password or performing email-authenticated password reset.

---

## ✉️ Brevo HTTPS Transactional Email Resilience (F1–F5)

Password reset and email verification emails are transmitted using Brevo's direct HTTPS REST API (Port 443), fortified with 5 defense layers:

1. **F1: Synchronous Double-Click Interceptor (`useRef`)**: Uses synchronous in-flight React refs to intercept rapid duplicate button clicks before state updates can fire.
2. **F2: 60-Second Active Token Debouncing**: If an active password reset token was already issued within the last 60 seconds, `passwordReset.service.js` skips regenerating tokens and suppresses duplicate email dispatch, keeping the active link valid and preventing inbox spam.
3. **F3: Disconnect & Timeout Safety**: Halts immediately on timeout exceptions (`brevo_timeout`) without blind retries, preventing duplicate emails after remote acceptance.
4. **F4: Distributed Redis Rate Limiting**: Verifies atomic multi-command (INCR + TTL) rate limiting with automatic in-memory fallback during network drops.
5. **F5: Anti-Enumeration Responses**: Always returns uniform success messages regardless of whether an email address exists in the database.

---

## 🔑 Password Security & History Protection

- **bcrypt Hashing**: Passwords are encrypted using `bcryptjs` with salt work factor of 10.
- **Rolling 5-Password History**: The user schema maintains a rolling array of previous bcrypt password hashes. Setting a new password that matches any of the user's last 5 passwords is automatically rejected.
- **Cryptographic Token Generation**: Password reset and email verification tokens are generated using Node.js `crypto.randomBytes(32).toString('hex')`.

---

## 🛡️ Multi-Tier Rate Limiting & Denial-of-Service Defense

FitTrack AI implements a dual-tier rate limiting architecture:
1. **IP-Tier Limiting (`aiLimiter`)**: Clamps incoming requests from a single IP address (30 req / minute) to defend against unauthenticated floods.
2. **User-Tier Limiting (`aiUserLimiter`)**: Clamps authenticated users by `req.user.id` (20 req / minute), preventing NAT starvation in university campuses, offices, or mobile cell towers where thousands of users share a public IP.

---

## 📋 Production Secret Scrubbing & Structured Logging

The production logger (`server/src/utils/logger.js`) scrubs sensitive fields from all log outputs:
- Automated pattern matching redacts JWTs, Bearer tokens, passwords, API keys, MongoDB credentials, and session cookies.
- Every HTTP request receives a unique `X-Request-Id` UUID correlation header to trace operations across middleware, controllers, and external provider calls without logging sensitive payloads.

---

## 🧪 CodeQL Remediation & Static Analysis

FitTrack AI maintains a 0-vulnerability rating across CodeQL security audits:
- **NoSQL Injection Defense**: Strict Mongoose schema binding and sanitization of query operators.
- **DOM XSS Sanitization**: User inputs rendered in chat and markdown are parsed using strict DOM text sanitizers.
- **Scoped CI Permissions**: All GitHub Actions workflows declare minimal read permissions:
  ```yaml
  permissions:
    contents: read
  ```
