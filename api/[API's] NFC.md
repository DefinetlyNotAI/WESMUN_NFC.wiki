# NFC APIs

This document covers all NFC-related API endpoints for scanning and managing NFC links.

**Last Updated:** January 10, 2026

---

## Table of Contents

1. [GET /api/nfc/[uuid]](#get-apinfcuuid) - Get user by NFC scan
2. [POST /api/nfc/link](#post-apinfclink) - Create NFC link for user

---

## GET /api/nfc/[uuid]

Retrieves user information by NFC UUID or user ID, increments scan count, and logs the scan.

### Authentication

- **Required:** Yes
- **Required Permission:** `canViewUsers`
- **Permission Dependencies:** None
- **Special Behavior:** Returns 204 No Content if not authenticated (security feature to avoid revealing valid UUIDs)

### Request

**Headers:**

```
Cookie: session_token=<token>
```

**URL Parameters:**

- `uuid` (string, required): NFC UUID or numeric user ID

**Query Parameters:**

- `day` (string, optional): Specific day to fetch (`day1`, `day2`, `day3`)
    - Default: Current global day (or `day1` if global day is `MUN-End`)

### UUID Formats Accepted

1. **NFC UUID (Recommended):** `kptfal4nobb-esj3nkod5g`
    - Base36 alphanumeric separated by hyphen
    - Pattern: `^[a-z0-9]{10,13}-[a-z0-9]{10,13}$`
    - More secure, harder to guess

2. **Numeric User ID:** `123`
    - Returns 307 redirect with correct UUID
    - Less secure but supported for compatibility

### Response

**Success (200 OK) - NFC UUID:**

```json
{
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "John Doe",
    "email": "john@example.com",
    "image": null,
    "role": {
      "id": 1,
      "name": "user",
      "description": "Regular conference attendee"
    }
  },
  "profile": {
    "id": "profile-id",
    "userId": "550e8400-e29b-41d4-a716-446655440000",
    "day": "day1",
    "bagsChecked": false,
    "attendance": true,
    "receivedFood": false,
    "diet": "nonveg",
    "allergens": "peanuts",
    "createdAt": "2024-01-15T10:30:00Z",
    "updatedAt": "2024-01-15T10:30:00Z"
  },
  "nfcLink": {
    "id": "nfc-id",
    "userId": "550e8400-e29b-41d4-a716-446655440000",
    "uuid": "kptfal4nobb-esj3nkod5g",
    "createdAt": "2024-01-15T10:30:00Z",
    "lastScannedAt": "2024-01-20T14:20:00Z",
    "scanCount": 6
  }
}
```

**Success (307 Temporary Redirect) - Numeric User ID:**

```json
{
  "redirect": true,
  "correctUuid": "kptfal4nobb-esj3nkod5g",
  "message": "Redirecting to NFC UUID"
}
```

**Error (204 No Content):**

- No response body if not authenticated
- Security feature to avoid revealing valid UUIDs to unauthenticated users

**Error (400 Bad Request):**

```json
{
  "error": "Invalid NFC identifier"
}
```

**Error (403 Forbidden):**

```json
{
  "error": "Forbidden"
}
```

**Error (404 Not Found):**

```json
{
  "error": "NFC link not found"
}
```

**Error (404 Not Found) - Not Approved:**

```json
{
  "error": "User not approved"
}
```

### Implementation Details

- **File:** `app/api/nfc/[uuid]/route.ts`
- **Method:** GET
- **Permission Check:** `hasPermission(user.role, "canViewUsers")`
- **Side Effects:**
    - Increments `scan_count` on nfc_links table
    - Updates `last_scanned_at` timestamp
    - Creates `nfc_scan` audit log entry
- **Joins:** Fetches from users, day_records, nfc_links, roles tables
- **Filter:** Only returns users with `approval_status = 'approved'`

### Notes

- Profile data is day-specific from `day_records` table
- Scan count increments on every GET request
- Audit log captures scanner's IP and user agent
- Returns 204 instead of 401 to prevent UUID enumeration attacks
- Numeric user ID lookup checks approval_status before returning UUID
- If user has no day_record for requested day, profile will be null

---

## POST /api/nfc/link

Creates a new NFC link for an approved user.

### Authentication

- **Required:** Yes
- **Required Permission:** `canManageUsers`
- **Permission Dependencies:** Requires `canViewAllUsers`
- **CSRF Protection:** Required

### Request

**Headers:**

```
Cookie: session_token=<token>
Content-Type: application/json
X-CSRF-Token: <csrf-token>
```

**Body:**

```json
{
  "userId": "550e8400-e29b-41d4-a716-446655440000"
}
```

**Fields:**

- `userId` (string, required): UUID of the user to create NFC link for

### Response

**Success (201 Created):**

```json
{
  "success": true,
  "nfcLink": {
    "id": "nfc-link-id",
    "userId": "550e8400-e29b-41d4-a716-446655440000",
    "uuid": "kptfal4nobb-esj3nkod5g",
    "createdAt": "2024-01-20T10:00:00Z",
    "lastScannedAt": null,
    "scanCount": 0
  }
}
```

**Error (400 Bad Request) - Invalid User ID:**

```json
{
  "error": "Invalid userId"
}
```

**Error (400 Bad Request) - Already Has Link:**

```json
{
  "error": "User already has an NFC link"
}
```

**Error (401 Unauthorized):**

```json
{
  "error": "Unauthorized"
}
```

**Error (403 Forbidden) - Insufficient Permissions:**

```json
{
  "error": "Forbidden"
}
```

**Error (403 Forbidden) - Invalid CSRF:**

```json
{
  "error": "Invalid CSRF token"
}
```

**Error (404 Not Found) - User Not Found or Not Approved:**

```json
{
  "error": "User not found or not approved"
}
```

### Implementation Details

- **File:** `app/api/nfc/link/route.ts`
- **Method:** POST
- **Permission Check:** `hasPermission(user.role, "canManageUsers")`
- **CSRF:** Required via `validateCsrfFromRequest()`
- **UUID Generation:** Uses `generateNfcUuid()` from crypto utilities
- **Validation:**
    - User must exist
    - User must have `approval_status = 'approved'`
    - User must not already have an NFC link
- **Audit Log:** Creates `nfc_link_create` entry

### Notes

- Each user can only have one NFC link
- UUID format: base36 hyphenated string
- Initial scan_count is 0
- Only works for approved users
- Cannot create NFC link for pending or rejected users
- Audit log includes target user details and generated UUID

---

## NFC UUID Format Specification

### Structure

```
[part1]-[part2]
```

**Example:** `kptfal4nobb-esj3nkod5g`

### Characteristics

- **Character Set:** Lowercase letters (a-z) and digits (0-9) - base36
- **Part 1 Length:** 10-13 characters
- **Part 2 Length:** 10-13 characters
- **Separator:** Single hyphen (-)
- **Total Length:** 21-27 characters (including hyphen)
- **Case:** Always lowercase
- **Pattern:** `^[a-z0-9]{10,13}-[a-z0-9]{10,13}$`

### Validation

The system validates UUIDs using:

```typescript
export function isValidUUID(uuid: string): boolean {
    if (!uuid || typeof uuid !== 'string') return false
    const parts = uuid.split('-')
    if (parts.length !== 2) return false
    const part1 = parts[0]
    const part2 = parts[1]
    if (part1.length < 10 || part1.length > 13) return false
    if (part2.length < 10 || part2.length > 13) return false
    return /^[a-z0-9]{10,13}-[a-z0-9]{10,13}$/.test(uuid)
}
```

### Security

- Cryptographically random generation
- Large keyspace (~10^23 combinations)
- Resistant to brute force attacks
- No sequential patterns
- Unpredictable format

---

## Permission Requirements Summary

| Endpoint              | Permission       | Dependencies      | CSRF |
|-----------------------|------------------|-------------------|------|
| `GET /api/nfc/[uuid]` | `canViewUsers`   | None              | No   |
| `POST /api/nfc/link`  | `canManageUsers` | `canViewAllUsers` | Yes  |

---

## Common Use Cases

### 1. NFC Card Scanning

```
User scans NFC card → 
App reads UUID → 
GET /api/nfc/[uuid] → 
Display user profile
```

### 2. Manual Search by User ID

```
User enters user ID → 
GET /api/nfc/123 → 
Redirect to /api/nfc/kptfal4nobb-esj3nkod5g → 
Display user profile
```

### 3. Creating NFC Link for New User

```
Admin creates user → 
User approved → 
POST /api/nfc/link → 
NFC UUID generated → 
Print NFC card with UUID
```

---

## Error Handling

### 204 No Content (Security Feature)

When an unauthenticated user tries to access an NFC UUID, the system returns 204 No Content instead of 401 Unauthorized.
This prevents attackers from:

- Enumerating valid UUIDs
- Discovering which UUIDs exist in the database
- Mapping NFC cards to users without authentication

**Correct Flow:**

```
Unauthenticated → GET /api/nfc/[uuid] → 204 No Content (no body)
Authenticated but no permission → GET /api/nfc/[uuid] → 403 Forbidden
Authenticated with permission → GET /api/nfc/[uuid] → 200 OK (user data)
```

### Scan Count Behavior

- Scan count increments on **every** successful GET request
- Even if the same user scans multiple times in a row
- Used for analytics and security monitoring
- `last_scanned_at` always updates to current timestamp

### Day-Specific Profiles

- Profile data comes from `day_records` table
- If no record exists for requested day, profile may be null
- Diet and allergens are stored per-day but typically same across days
- Daily fields (bags, attendance, food) are always day-specific

