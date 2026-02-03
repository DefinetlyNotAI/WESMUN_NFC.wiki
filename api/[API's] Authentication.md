# Authentication API

This document describes all authentication-related API endpoints.

---

## Table of Contents

- [Session Management](#session-management)
  - [POST /api/post/sessions](#post-apipostsessions)
  - [POST /api/delete/sessions](#post-apideletesessions)
  - [GET /api/get/session](#get-apigetsession)
  - [POST /api/get/session](#post-apigetsession-with-token)
- [User Registration](#user-registration)
  - [POST /api/post/registrations](#post-apipostregistrations)
- [CSRF Protection](#csrf-protection)
  - [GET /api/get/csrf](#get-apigetcsrf)

---

## Session Management

### POST /api/post/sessions

Authenticates a user with email and password, creates a session, and sets a secure HTTP-only cookie.

**Endpoint:** `POST /api/post/sessions`

**Authentication Required:** No

**CSRF Token Required:** Yes

**Permissions Required:** None (public endpoint)

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "userPassword123"
}
```

**Request Body Schema:**

| Field    | Type   | Required | Description          |
|----------|--------|----------|----------------------|
| email    | string | Yes      | User's email address |
| password | string | Yes      | User's password      |

**Success Response (200 OK):**
```json
{
  "success": true,
  "message": "Login successful",
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "user@example.com",
    "name": "User Name",
    "role": "user",
    "image": null
  }
}
```

**Error Responses:**

| Status Code | Response                                       | Description                                 |
|-------------|------------------------------------------------|---------------------------------------------|
| 400         | `{"error": "Email and password are required"}` | Missing email or password                   |
| 401         | `{"error": "<error message>"}`                 | Invalid credentials or account not approved |
| 403         | `{"error": "Invalid CSRF token"}`              | CSRF validation failed                      |
| 500         | `{"error": "<error message>"}`                 | Server error                                |

**Side Effects:**
- Sets `session_token` HTTP-only cookie (3 days expiry, SameSite=lax)
- Creates audit log entry for login attempt
- IP address captured for rate limiting

**Rate Limiting:** IP-based rate limiting applied via loginUser function

**File:** `app/api/post/sessions/route.ts`

---

### POST /api/delete/sessions

Logs out the current user by invalidating their session and clearing the session cookie.

**Endpoint:** `POST /api/delete/sessions`

**Authentication Required:** No (but user should be authenticated to log out properly)

**CSRF Token Required:** Yes

**Permissions Required:** None

**Request Body:** Empty `{}`

**Success Response (200 OK):**
```json
{
  "success": true,
  "message": "Logged out successfully"
}
```

**Error Responses:**

| Status Code | Response                             | Description            |
|-------------|--------------------------------------|------------------------|
| 403         | `{"error": "Invalid CSRF token"}`    | CSRF validation failed |
| 500         | `{"error": "Internal server error"}` | Server error           |

**Side Effects:**
- Deletes session from database
- Clears `session_token` cookie
- Creates audit log entry for logout (if user was authenticated)

**File:** `app/api/delete/sessions/route.ts`

---

### GET /api/get/session

Validates the current session from the HTTP-only cookie and returns user information.

**Endpoint:** `GET /api/get/session`

**Authentication Required:** Yes (via cookie)

**CSRF Token Required:** No

**Permissions Required:** Authenticated user

**Request Body:** None

**Success Response (200 OK):**
```json
{
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "user@example.com",
    "name": "User Name",
    "role": "user",
    "image": null
  }
}
```

**Response Schema:**

| Field      | Type           | Description                             |
|------------|----------------|-----------------------------------------|
| user.id    | string         | User's unique identifier                |
| user.email | string         | User's email address                    |
| user.name  | string         | User's display name                     |
| user.role  | string         | User's role name (mapped from roleName) |
| user.image | string \| null | User's profile image URL                |

**Error Responses:**

| Status Code | Response                         | Description                         |
|-------------|----------------------------------|-------------------------------------|
| 401         | `{"error": "Not authenticated"}` | No session cookie found             |
| 401         | `{"error": "Invalid session"}`   | Session token is invalid or expired |
| 500         | `{"error": "Validation failed"}` | Server error                        |

**File:** `app/api/get/session/route.ts`

---

### POST /api/get/session (with Token)

Validates a session token provided in the request body (alternative to cookie-based validation).

**Endpoint:** `POST /api/get/session`

**Authentication Required:** No (token provided in body)

**CSRF Token Required:** No

**Permissions Required:** None

**Request Body:**
```json
{
  "token": "session-token-string"
}
```

**Request Body Schema:**

| Field | Type   | Required | Description               |
|-------|--------|----------|---------------------------|
| token | string | Yes      | Session token to validate |

**Success Response (200 OK):**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "email": "user@example.com",
  "name": "User Name",
  "roleName": "user",
  "image": null,
  "isFrozen": false
}
```

**Response Schema:**

| Field    | Type           | Description                        |
|----------|----------------|------------------------------------|
| id       | string         | User's unique identifier           |
| email    | string         | User's email address               |
| name     | string         | User's display name                |
| roleName | string         | User's role name                   |
| image    | string \| null | User's profile image URL           |
| isFrozen | boolean        | Whether the user account is frozen |

**Error Responses:**

| Status Code | Response                                       | Description                 |
|-------------|------------------------------------------------|-----------------------------|
| 401         | `{"error": "No token provided"}`               | Token not in request body   |
| 401         | `{"error": "Invalid session"}`                 | Token is invalid or expired |
| 500         | `{"error": "Invalid user role configuration"}` | User has no role assigned   |
| 500         | `{"error": "Validation failed"}`               | Server error                |

**File:** `app/api/get/session/route.ts`

---

## User Registration

### POST /api/post/registrations

Registers a new user account. The user will be created with `pending` approval status and requires admin approval before they can log in.

**Endpoint:** `POST /api/post/registrations`

**Authentication Required:** No

**CSRF Token Required:** Yes

**Permissions Required:** None (public endpoint)

**Request Body:**
```json
{
  "email": "newuser@example.com",
  "password": "securePassword123",
  "name": "New User"
}
```

**Request Body Schema:**

| Field    | Type   | Required | Description                            |
|----------|--------|----------|----------------------------------------|
| email    | string | Yes      | User's email address                   |
| password | string | Yes      | User's password (minimum 6 characters) |
| name     | string | Yes      | User's display name                    |

**Success Response (200 OK):**
```json
{
  "success": true,
  "message": "Registration successful. Please wait for admin approval."
}
```

**Error Responses:**

| Status Code | Response                                                                       | Description                                    |
|-------------|--------------------------------------------------------------------------------|------------------------------------------------|
| 400         | `{"error": "Email, password, and name are required"}`                          | Missing required fields                        |
| 400         | `{"error": "Password must be at least 6 characters long"}`                     | Password too short                             |
| 400         | `{"error": "<error message>"}`                                                 | Email already exists or other validation error |
| 403         | `{"error": "Invalid CSRF token"}`                                              | CSRF validation failed                         |
| 429         | `{"error": "Too many registration attempts. Please try again in 15 minutes."}` | Rate limit exceeded                            |
| 500         | `{"error": "Internal server error"}`                                           | Server error                                   |

**Side Effects:**
- Creates new user account with `pending` approval status
- Hashes and stores password securely
- Assigns default `user` role
- Creates audit log entry for registration
- Increments registration rate limit counter for IP address

**Rate Limiting:** 5 attempts per 15 minutes per IP address

**File:** `app/api/post/registrations/route.ts`

**Notes:**
- Registration attempts are logged for security monitoring
- Rate-limited registration attempts create audit log entries
- Users cannot log in until their account is approved by an admin with `canApproveUsers` permission
- IP address and user agent are captured for security purposes

---

## CSRF Protection

### GET /api/get/csrf

Generates and returns a CSRF token for use in subsequent requests that modify data.

**Endpoint:** `GET /api/get/csrf`

**Authentication Required:** No

**CSRF Token Required:** No

**Permissions Required:** None (public endpoint)

**Request Body:** None

**Success Response (200 OK):**
```json
{
  "token": "csrf-token-string",
  "success": true
}
```

**Response Schema:**

| Field   | Type    | Description                              |
|---------|---------|------------------------------------------|
| token   | string  | CSRF token to use in subsequent requests |
| success | boolean | Always `true` on success                 |

**Error Responses:**

| Status Code | Response                                     | Description  |
|-------------|----------------------------------------------|--------------|
| 500         | `{"error": "Failed to generate CSRF token"}` | Server error |

**File:** `app/api/get/csrf/route.ts`

**Usage:**
Include the returned token in the `X-CSRF-Token` header for all POST, PATCH, PUT, and DELETE requests.

**Example:**
```bash
curl -X POST https://your-domain.com/api/post/sessions \
  -H "Content-Type: application/json" \
  -H "X-CSRF-Token: <token-from-this-endpoint>" \
  -d '{"email":"user@example.com","password":"password123"}'
```

**Notes:**
- CSRF tokens are validated server-side on protected endpoints via `validateCsrfFromRequest()`
- All endpoints that modify data require a valid CSRF token
- Fetch a fresh token before making state-changing requests

---

## Security Considerations

### Session Management
- Sessions use HTTP-only cookies to prevent XSS attacks
- Secure flag is enabled in production (HTTPS only)
- SameSite=Lax prevents certain CSRF attacks via cookies
- Sessions expire after 3 days of inactivity

### Rate Limiting
- Login attempts are rate-limited per IP address (implemented in `loginUser` function)
- Registration is rate-limited (5 attempts per 15 minutes per IP)
- Failed attempts are logged for security monitoring
- Rate-limited attempts create audit log entries

### CSRF Protection
- All state-changing endpoints require valid CSRF tokens
- Tokens are validated server-side before processing requests
- CSRF token validation failures are logged

### Audit Logging
- All authentication events are logged (login, logout, registration)
- Logs include IP address, user agent, and timestamps
- Failed authentication attempts are tracked
- Rate-limited attempts are logged

### Password Security
- Passwords are hashed using secure algorithms before storage
- Minimum password length: 6 characters
- Passwords are never logged or returned in responses

---

## Common Error Codes

| Status Code | Meaning                                                       |
|-------------|---------------------------------------------------------------|
| 200         | OK - Request successful                                       |
| 400         | Bad Request - Invalid input or missing required fields        |
| 401         | Unauthorized - Authentication required or invalid credentials |
| 403         | Forbidden - CSRF validation failed or account not approved    |
| 429         | Too Many Requests - Rate limit exceeded                       |
| 500         | Internal Server Error - Unexpected server error               |

---

## Related Documentation

- [User Management API](%5BAPI's%5D%20Users.md)
- [Admin API](%5BAPI's%5D%20Admin.md)
- [Audit API](%5BAPI's%5D%20Audit.md)
- [Statistics & Alerts API](%5BAPI's%5D%20Statistics%20&%20Alerts.md)
