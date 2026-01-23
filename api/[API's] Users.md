# User Management APIs

This document covers all user management API endpoints.

**Last Updated:** January 20, 2026

---

## Table of Contents

1. [GET /api/get/users](#get-apigetusers) - Get all users
2. [GET /api/get/users/exports · POST /api/post/users/exports](#get-apigetusersexports--post-apipostusersexports) - Export users (CSV/PDF)
3. [PATCH /api/patch/users/[userId]](#patch-apipatchusersuserid) - Update single user
4. [DELETE /api/delete/users/[userId]](#delete-apideleteusersuserid) - Delete single user
5. [PATCH /api/patch/users/freeze/[userId]](#patch-apipatchusersfreezeuserid) - Freeze/unfreeze user account
6. [PATCH /api/patch/users/bulk](#patch-apipatchusersbulk) - Bulk update users
7. [POST /api/post/users/bulk](#post-apipostusersbulk) - Bulk create data-only users
8. [POST /api/post/users](#post-apipostusers) - Create single data-only user

---

## GET /api/get/users

Retrieves all approved users with their day-specific profiles.

### Authentication

- **Required:** Yes
- **Required Permission:** `canViewAllUsers`
- **Permission Dependencies:** None

### Request

**Headers:**

```
Cookie: session_token=<token>
```

**Query Parameters:**

- `day` (string, optional): Day to fetch (`day1`, `day2`, `day3`)
    - Default: Current global day

### Response

**Success (200 OK):**

```json
{
  "users": [ "/* array of user objects with profile, nfc_link, role */" ],
  "currentDay": "day1"
}
```

### Implementation Details

- **File:** `app/api/get/users/route.ts`
- **Permission Check:** `hasPermission(user.role, "canViewAllUsers")`
- **Returns:** Only users with `approval_status = 'approved'`
- **Joins:** Fetches from users, day_records, nfc_links, and roles tables

### Notes

- Profile data is day-specific from `day_records` table
- Diet and allergen data applies across all days
- Daily fields (bags_checked, attendance, received_food) are day-specific

---

## GET /api/get/users/exports · POST /api/post/users/exports

Exports user data as CSV or PDF. Both GET and POST handlers forward to the same export utility.

### Authentication

- **Required:** Yes
- **Required Permission:** `canViewAllUsers`

### Request

**GET Method - Headers:**

```
Cookie: session_token=<token>
```

**GET Method - Query Parameters:**

- `format` (string): `csv` or `pdf` (default: `csv`)
- `day` (string, optional): Day to export (`day1`, `day2`, `day3`)
- `bags` (string, optional): Filter by bags checked (`true` or `false`)
- `attendance` (string, optional): Filter by attendance (`true` or `false`)
- `diet` (string, optional): Filter by diet (`veg` or `nonveg`)
- `mode` (string, optional): `count` to get count only

**POST Method - Body:**

```json
{
  "format": "csv",
  "day": "day1",
  "bags": "true",
  "attendance": "true",
  "diet": "veg",
  "mode": "export"
}
```

### Response

**Success (200 OK) - CSV / PDF / Count**

- CSV and PDF responses return appropriate Content-Type and Content-Disposition headers
- Count mode returns JSON with `total` and `filtered`

### Implementation Details

- **File:** `app/api/get/users/exports/route.ts` and `app/api/post/users/exports/route.ts` (both delegate to `lib/server/utils/exportUserData.ts`)
- **Permission Check:** `hasPermission(user.role, "canViewAllUsers")`
- **Supported Formats:** CSV, PDF
- **Filtering:** By bags, attendance, diet status

---

## PATCH /api/patch/users/[userId]

Updates a single user's profile, role, or data.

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

**URL Parameters:**

- `userId` (string, required): User UUID

**Body:**

```json
{
  "role": "security",
  "diet": "veg",
  "allergens": "peanuts",
  "bagsChecked": true,
  "attendance": true,
  "receivedFood": false
}
```

**All Fields Optional:**

- `role` (string): New role (requires @wesmun.com)
- `diet` (string): `veg` or `nonveg`
- `allergens` (string): Allergen information
- `bagsChecked` (boolean): Bag check status (current day only)
- `attendance` (boolean): Attendance status (current day only)
- `receivedFood` (boolean): Food received status (current day only)

### Response

**Success (200 OK):**

```json
{
  "success": true
}
```

**Error Responses:**

- `400` - Invalid request or role
- `401` - Unauthorized
- `403` - Forbidden
- `404` - User not found
- `500` - Internal server error

### Implementation Details

- **File:** `app/api/patch/users/[userId]/route.ts`
- **Permission Check:** `hasPermission(user.role, "canManageUsers")`
- **CSRF:** Required via `validateCsrfFromRequest()`
- **Audit Log:** Creates `profile_update_admin` entry

### Notes

- Role changes only for reserved domain emails
- Wesmun emails cannot be assigned 'user' role
- Diet/allergen updates apply to all days
- Daily fields (bags, attendance, food) apply to current day only
- Creates profile/day_records if they don't exist

---

## DELETE /api/delete/users/[userId]

Deletes a single user account.

### Authentication

- **Required:** Yes
- **Required Permission:** `canManageUsers`
- **Permission Dependencies:** Requires `canViewAllUsers`
- **CSRF Protection:** Required

### Request

**Headers:**

```
Cookie: session_token=<token>
X-CSRF-Token: <csrf-token>
```

**URL Parameters:**

- `userId` (string, required): User UUID

### Response

**Success (200 OK):**

```json
{
  "success": true
}
```

**Error Responses:**

- `400` - Cannot delete self
- `401` - Unauthorized
- `403` - Cannot delete Emergency Admin
- `404` - User not found
- `500` - Internal server error

### Implementation Details

- **File:** `app/api/delete/users/[userId]/route.ts`
- **Permission Check:** `hasPermission(user.role, "canManageUsers")`
- **Protection:** Cannot delete self or emergency admin
- **Cascading:** Deletes all associated data (profiles, day_records, nfc_links, sessions)
- **Audit:** Creates `user_delete` audit log

---

## PATCH /api/patch/users/freeze/[userId]

Freeze or unfreeze a user account. Frozen users can log in but cannot perform any actions or be modified by staff.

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

**URL Parameters:**

- `userId` (string, required): User UUID

**Body:**

```json
{
  "isFrozen": true
}
```

### Response

**Success (200 OK):**

```json
{
  "success": true,
  "message": "User frozen successfully",
  "user": {
    "id": "user-123",
    "name": "John Doe",
    "email": "john@example.com",
    "isFrozen": true
  }
}
```

**Error Responses:**

- `400` - Invalid request body
- `401` - Unauthorized
- `403` - Cannot freeze admin users
- `403` - Cannot freeze yourself
- `404` - User not found
- `500` - Internal server error

### Implementation Details

- **File:** `app/api/patch/users/freeze/[userId]/route.ts`
- **Permission Check:** `hasPermission(user.role, "canManageUsers")`
- **Protections:**
  - Cannot freeze admin role users
  - Cannot freeze yourself
  - Cannot freeze emergency admin
- **Audit Logging:** Creates `user_frozen` or `user_unfrozen` audit log entry
- **Database:** Updates `is_frozen` column in users table

### Frozen User Behavior

**UI/UX Changes:**

1. **User List:**
   - Shows blue `[🔵 Frozen]` badge next to username
   - Snowflake freeze button turns blue when frozen

2. **Edit Dialog:**
   - Shows blue frozen badge in dialog title
   - Displays prominent blue alert box explaining frozen status
   - All form fields disabled (inputs, selects, checkboxes)
   - Save button hidden, only Close button available

3. **Day Views (NFC Scan):**
   - Day status badge shows `[🔵 Frozen]` instead of `[✏️ Edit]` or `[🔒 Read-Only]`
   - Blue frozen alert appears at top of view
   - All fields remain disabled across all days
   - Frozen status overrides day-based permissions

**Permission Impact:**

- Frozen users fail ALL permission checks
- Frozen status checked before role permissions
- Even emergency admin loses permissions when frozen
- Frozen users blocked at middleware, permission, and UI layers

**For Frozen Users (when logged in):**

- Can log in to see frozen message
- Cannot access any protected pages
- Cannot make any API calls
- Cannot perform any actions
- Home page shows frozen account message

**For Staff Viewing Frozen Users:**

- Can view all frozen user data
- Cannot edit any frozen user fields
- Cannot perform day-based updates on frozen users
- Must unfreeze account before any modifications

### Notes

- Freezing is reversible - simply set `isFrozen: false`
- All freeze/unfreeze actions are audit logged
- Frozen users retain all data (not deleted)
- Use freeze for temporary suspension
- Use delete for permanent removal

---

## PATCH /api/patch/users/bulk

Updates multiple users simultaneously.

### Authentication

- **Required:** Yes
- **Required Permission:** `canManageUsers`
- **Permission Dependencies:** Requires `canViewAllUsers`
- **Field-Level Validation:** See notes below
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
  "userIds": ["user-id-1", "user-id-2"],
  "role": "security",
  "diet": "veg",
  "allergens": "none",
  "bagsChecked": true,
  "attendance": true,
  "receivedFood": false
}
```

### Response

**Success (200 OK):**

```json
{
  "success": true,
  "updated": 2,
  "missing": []
}
```

### Implementation Details

- **File:** `app/api/patch/users/bulk/route.ts`
- **Base Permission:** `hasPermission(user.role, "canManageUsers")`
- **Field Validation:** Checks specific permission helpers (e.g., `canUpdateBagsChecked`, `canUpdateAttendance`)
- **Audit Log:** `profile_update_admin_bulk`

### Notes

- Diet/allergens update all days
- Daily fields update current day only
- Reserved email/domain rules enforced for role changes
- Missing user IDs reported but do not fail operation

---

## POST /api/post/users/bulk

Creates multiple data-only users simultaneously.

### Authentication

- **Required:** Yes
- **Required Permission:** `canManageUsers`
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
  "users": [
    {
      "email": "user1@example.com",
      "name": "User One",
      "diet": "veg",
      "allergens": "peanuts"
    }
  ]
}
```

### Response

**Success (200 OK):**

```json
{
  "success": true,
  "results": [ "/* per-user results */" ]
}
```

### Implementation Details

- **File:** `app/api/post/users/bulk/route.ts`
- **Permission Check:** `hasPermission(user.role, "canManageUsers")`
- **Validation:** Reserved emails blocked; emergency admin protected

---

## POST /api/post/users

Creates a single data-only user.

### Authentication

- **Required:** Yes
- **Required Permission:** `canManageUsers`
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
  "email": "attendee@example.com",
  "name": "Jane Attendee",
  "diet": "veg",
  "allergens": "none"
}
```

### Response

**Success (200 OK):**

```json
{
  "success": true,
  "message": "User created",
  "user": { "item": "created user object" }
}
```

### Implementation Details

- **File:** `app/api/post/users/route.ts`
- **Permission Check:** `hasPermission(user.role, "canManageUsers")`
- **Notes:** Email must not be reserved domain; creates profile/day_records

---

## Permission Requirements Summary

| Endpoint                                  | Base Permission   | Additional Permissions | Dependencies      |
|-------------------------------------------|-------------------|------------------------|-------------------|
| `GET /api/get/users`                      | `canViewAllUsers` | None                   | None              |
| `GET/POST /api/get/users/exports`         | `canViewAllUsers` | None                   | None              |
| `PATCH /api/patch/users/[userId]`         | `canManageUsers`  | Field-specific         | `canViewAllUsers` |
| `DELETE /api/delete/users/[userId]`       | `canManageUsers`  | None                   | `canViewAllUsers` |
| `PATCH /api/patch/users/freeze/[userId]`  | `canManageUsers`  | None                   | `canViewAllUsers` |
| `PATCH /api/patch/users/bulk`             | `canManageUsers`  | Field-specific         | `canViewAllUsers` |
| `POST /api/post/users/bulk`               | `canManageUsers`  | None                   | `canViewAllUsers` |
| `POST /api/post/users`                    | `canManageUsers`  | None                   | `canViewAllUsers` |
