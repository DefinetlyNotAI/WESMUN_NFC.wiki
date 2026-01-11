# Authentication APIs

This document covers all authentication-related API endpoints.

**Last Updated:** January 10, 2026

---

## Table of Contents

1. [POST /api/auth/register](#post-apiauthregister) - Register new user
2. [POST /api/auth/login](#post-apiauthlogin) - Login user
3. [POST /api/auth/logout](#post-apiauthlogout) - Logout user
4. [POST /api/auth/validateUser](#post-apiauthvalidateuser) - Validate session
5. [GET /api/auth/csrf](#get-apiauthcsrf) - Get CSRF token

---

## POST /api/auth/register

Registers a new user account (pending approval).

### Authentication

- **Required:** No (public endpoint)
- **Rate Limiting:** 5 attempts per IP per hour

### Request

**Headers:**

```
Content-Type: application/json
```

**Body:**

```json
{
  "email": "user@example.com",
  "name": "John Doe",
  "password": "securepassword123"
}
```

**Fields:**

- `email` (string, required): User's email address (must not be @wesmun.com)
- `name` (string, required): User's full name
- `password` (string, required): Password (minimum 6 characters)

### Response

**Success (201 Created):**

```json
{
  "success": true,
  "message": "Registration successful. Please wait for admin approval.",
  "userId": "550e8400-e29b-41d4-a716-446655440000"
}
```

**Error (400 Bad Request) - Invalid Email:**

```json
{
  "error": "Invalid email address"
}
```

**Error (400 Bad Request) - Wesmun Email:**

```json
{
  "error": "Wesmun email addresses cannot register through this endpoint"
}
```

**Error (400 Bad Request) - Password Too Short:**

```json
{
  "error": "Password must be at least 6 characters"
}
```

**Error (409 Conflict) - Email Exists:**

```json
{
  "error": "Email already registered"
}
```

**Error (429 Too Many Requests):**

```json
{
  "error": "Too many registration attempts. Please try again later."
}
```

### Implementation Details

- **File:** `app/api/auth/register/route.ts`
- **Permission:** Public endpoint
- **Rate Limit:** 5 attempts per IP per hour (tracked in memory)
- **Status:** Created with `approval_status = 'pending'`
- **Role:** Always assigned role 'user'
- **Password:** Hashed with bcrypt before storage

### Notes

- User cannot log in until approved by admin
- @wesmun.com emails must use admin creation endpoint
- Registration does not create profile or NFC link (created after approval)
- Email uniqueness enforced at database level
- Password strength requirements: minimum 6 characters
- Rate limiting prevents abuse

---

## POST /api/auth/login

Authenticates a user and creates a session.

### Authentication

- **Required:** No (public endpoint)
- **Rate Limiting:** 10 attempts per IP per 15 minutes

### Request

**Headers:**

```
Content-Type: application/json
```

**Body:**

```json
{
  "email": "user@wesmun.com",
  "password": "password123"
}
```

**Fields:**

- `email` (string, required): User's email address
- `password` (string, required): User's password

### Response

**Success (200 OK):**

```json
{
  "success": true,
  "token": "session-token-here",
  "message": "Login successful",
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "user@wesmun.com",
    "name": "John Doe",
    "role": "security"
  }
}
```

**Success (200 OK) - Emergency Admin:**

```json
{
  "success": true,
  "token": "session-token-here",
  "message": "Emergency admin login successful",
  "user": {
    "id": "admin-id",
    "email": "admin@wesmun.com",
    "name": "Emergency Admin",
    "role": "admin"
  }
}
```

**Error (400 Bad Request) - Data-Only Account:**

```json
{
  "error": "Data-only accounts cannot sign in. Please contact your administrator."
}
```

**Error (401 Unauthorized) - Invalid Credentials:**

```json
{
  "error": "Invalid email or password"
}
```

**Error (403 Forbidden) - Not Approved:**

```json
{
  "error": "Account pending approval"
}
```

**Error (403 Forbidden) - Rejected:**

```json
{
  "error": "Account has been rejected"
}
```

**Error (429 Too Many Requests):**

```json
{
  "error": "Too many login attempts. Please try again later."
}
```

### Implementation Details

- **File:** `lib/server/utils/auth.ts` (loginUser function)
- **Called From:** `app/api/auth/login/route.ts`
- **Permission:** Public endpoint
- **Rate Limit:** 10 attempts per IP per 15 minutes
- **Emergency Admin:** Checked first before normal authentication
- **Session:** 30-day expiration (configurable)
- **Audit Log:** Creates login entry (normal or emergency_admin_login)

### Emergency Admin Flow

1. Check if credentials match `EMERGENCY_ADMIN_USERNAME` and `EMERGENCY_ADMIN_PASSWORD`
2. If yes, create/retrieve admin account with role_id 4
3. Create session and return success
4. Log as `emergency_admin_login` action

### Normal Login Flow

1. Validate email is @wesmun.com domain
2. Check user exists and retrieve password hash
3. Verify password with bcrypt
4. Check approval_status is 'approved'
5. Create session token
6. Return user data and token

### Notes

- Emergency admin credentials bypass normal approval flow
- Data-only accounts (no password) cannot log in
- Non-wesmun emails cannot log in (they are data-only)
- Session token set as httpOnly cookie
- Approval status checked after password verification
- Rate limiting per IP address

---

## POST /api/auth/logout

Invalidates the current session.

### Authentication

- **Required:** Yes

### Request

**Headers:**

```
Cookie: session_token=<token>
```

### Response

**Success (200 OK):**

```json
{
  "success": true,
  "message": "Logged out successfully"
}
```

**Error (401 Unauthorized):**

```json
{
  "error": "Not authenticated"
}
```

### Implementation Details

- **File:** `app/api/auth/logout/route.ts`
- **Permission:** Authenticated users only
- **Action:** Deletes session from database
- **Cookie:** Cleared via Set-Cookie with max-age=0

### Notes

- Session token immediately invalidated
- Cookie cleared on client side
- User must log in again to access protected resources
- No audit log created for logout

---

## POST /api/auth/validateUser

Validates current session and returns user information.

### Authentication

- **Required:** Yes

### Request

**Headers:**

```
Cookie: session_token=<token>
```

### Response

**Success (200 OK):**

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "email": "user@wesmun.com",
  "name": "John Doe",
  "role": "security",
  "image": null,
  "createdAt": "2024-01-15T10:30:00Z",
  "approvalStatus": "approved"
}
```

**Error (401 Unauthorized):**

```json
{
  "error": "Unauthorized"
}
```

### Implementation Details

- **File:** `app/api/auth/validateUser/route.ts`
- **Permission:** Authenticated users only
- **Source:** Uses `getCurrentUser()` helper
- **Session Check:** Validates session token from cookie

### Notes

- Used by client to check if session is still valid
- Returns current user data
- Called on app initialization
- No session refresh/extension
- Useful for role-based UI rendering

---

## GET /api/auth/csrf

Gets a CSRF token for protected operations.

### Authentication

- **Required:** No (public endpoint)

### Request

**Headers:** None required

### Response

**Success (200 OK):**

```json
{
  "token": "csrf-token-here"
}
```

### Implementation Details

- **File:** `app/api/auth/csrf/route.ts`
- **Permission:** Public endpoint
- **Token:** Cryptographically random
- **Storage:** Stored in httpOnly cookie
- **Validation:** Server-side on protected endpoints

### Notes

- CSRF token required for all mutation operations (POST, PATCH, DELETE)
- Token must be sent in `X-CSRF-Token` header
- Token stored in cookie `csrf_token`
- New token generated on each request
- Prevents cross-site request forgery attacks

---

## Session Management

### Session Token

- **Storage:** httpOnly, secure cookie
- **Name:** `session_token`
- **Expiration:** 30 days from creation
- **Security:** httpOnly, sameSite=strict, secure (in production)

### Session Table

Sessions stored in database with:

- `token` - Unique session identifier
- `user_id` - Associated user
- `created_at` - When session was created
- `expires_at` - When session expires

### Session Validation

On each request to protected endpoint:

1. Extract session_token from cookie
2. Look up session in database
3. Check if session exists and not expired
4. Retrieve associated user
5. Return user data or 401 if invalid

### Session Expiration

- Sessions automatically expire after 30 days
- Expired sessions cleaned up periodically (background job)
- No session refresh/sliding expiration currently
- User must log in again after expiration

---

## CSRF Protection

### How It Works

1. Client fetches CSRF token via `GET /api/auth/csrf`
2. Server generates random token and stores in cookie
3. Client includes token in `X-CSRF-Token` header for mutations
4. Server validates token matches cookie value
5. Request proceeds if valid, 403 if invalid

### Protected Endpoints

All endpoints that modify data require CSRF:

- POST, PATCH, DELETE methods
- Excludes GET requests
- Validated via `validateCsrfFromRequest()`

### Token Lifecycle

- New token generated on each GET request
- Token stored in httpOnly `csrf_token` cookie
- Token valid for session duration
- Must match cookie value exactly

---

## Rate Limiting

### Registration

- **Limit:** 5 attempts per IP per hour
- **Window:** Rolling 1-hour window
- **Storage:** In-memory (resets on server restart)
- **Response:** 429 Too Many Requests

### Login

- **Limit:** 10 attempts per IP per 15 minutes
- **Window:** Rolling 15-minute window
- **Storage:** In-memory (resets on server restart)
- **Response:** 429 Too Many Requests

### Implementation

```typescript
// Simple in-memory rate limiting
const attempts = new Map<string, { count: number; resetAt: number }>()

function isRateLimited(ip: string, maxAttempts: number, windowMs: number): boolean {
    const now = Date.now()
    const record = attempts.get(ip)

    if (!record || now > record.resetAt) {
        attempts.set(ip, {count: 1, resetAt: now + windowMs})
        return false
    }

    if (record.count >= maxAttempts) {
        return true
    }

    record.count++
    return false
}
```

### Notes

- IP extracted from `x-forwarded-for` header or request.ip
- In-memory storage means limits reset on server restart
- Consider Redis for production distributed rate limiting
- Limits apply per IP, not per user

---

## Security Best Practices

### Password Security

- Minimum 6 characters (configurable)
- Hashed with bcrypt (salt rounds: 10)
- Never stored in plain text
- Never returned in API responses

### Session Security

- httpOnly cookies prevent XSS access
- sameSite=strict prevents CSRF
- secure flag in production (HTTPS only)
- 30-day expiration limits exposure

### CSRF Protection

- Required for all mutations
- Random token per request
- Double-submit cookie pattern
- Validates on server side

### Rate Limiting

- Prevents brute force attacks
- Limits registration spam
- Per-IP tracking
- Configurable windows and limits

### Emergency Admin

- Separate credentials from normal users
- Environment variable configuration
- Special audit logging
- Auto-creates admin account if missing

---

## Error Handling

### Authentication Errors

All auth endpoints return consistent error format:

```json
{
  "error": "Error message"
}
```

### HTTP Status Codes

- `200` - Success
- `201` - Created (registration)
- `400` - Bad Request (validation errors)
- `401` - Unauthorized (invalid credentials, no session)
- `403` - Forbidden (not approved, rejected)
- `409` - Conflict (email exists)
- `429` - Too Many Requests (rate limited)
- `500` - Internal Server Error

### Client Handling

Recommended client error handling:

- `401` → Redirect to login page
- `403` → Show "not approved" or "access denied" message
- `429` → Show "try again later" message
- `500` → Show generic error, log for debugging

---

## Permission Requirements Summary

| Endpoint                      | Permission    | Rate Limited   | CSRF |
|-------------------------------|---------------|----------------|------|
| `POST /api/auth/register`     | None          | Yes (5/hour)   | No   |
| `POST /api/auth/login`        | None          | Yes (10/15min) | No   |
| `POST /api/auth/logout`       | Authenticated | No             | No   |
| `POST /api/auth/validateUser` | Authenticated | No             | No   |
| `GET /api/auth/csrf`          | None          | No             | No   |

**Note:** Login and registration endpoints are public but rate-limited to prevent abuse.

