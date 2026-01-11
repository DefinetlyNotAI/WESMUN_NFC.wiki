# User Management APIs

This document covers all user management API endpoints.

**Last Updated:** January 10, 2026

---

## Table of Contents

1. [GET /api/users/get](#get-apiusersget) - Get all users
2. [GET /api/users/export](#get-apiusersexport--post-apiusersexport) - Export users (CSV/PDF)
3. [PATCH /api/users/create/[userId]](#patch-apiuserscreateuserid) - Update single user
4. [DELETE /api/users/create/[userId]](#delete-apiuserscreateuserid) - Delete single user
5. [PATCH /api/users/bulk/update](#patch-apiusersbulkupdate) - Bulk update users
6. [POST /api/users/bulk/delete](#post-apiusersbulkdelete) - Bulk delete users
7. [POST /api/users/create/users/bulk](#post-apiuserscreateusersbulk) - Bulk create authenticated users
8. [POST /api/users/create/dataOnly](#post-apiuserscreatedataonly) - Create data-only user
9. [POST /api/users/create/dataOnly/bulk](#post-apiuserscreatedataonlybulk) - Bulk create data-only users

---

## GET /api/users/get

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
    - Default: Current global day (or `day1` if global day is `MUN-End`)

### Response

**Success (200 OK):**

```json
{
  "users": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "email": "user@example.com",
      "name": "John Doe",
      "image": null,
      "created_at": "2024-01-15T10:30:00Z",
      "updated_at": "2024-01-15T10:30:00Z",
      "approval_status": "approved",
      "profile": {
        "id": "profile-id",
        "bags_checked": false,
        "attendance": true,
        "received_food": false,
        "diet": "nonveg",
        "allergens": null,
        "day": "day1"
      },
      "nfc_link": {
        "id": "nfc-id",
        "uuid": "kptfal4nobb-esj3nkod5g",
        "scan_count": 5,
        "last_scanned_at": "2024-01-20T14:20:00Z"
      },
      "role": {
        "id": 1,
        "name": "user",
        "description": "Regular conference attendee"
      }
    }
  ]
}
```

### Implementation Details

- **File:** `app/api/users/get/route.ts`
- **Permission Check:** `hasPermission(user.role, "canViewAllUsers")`
- **Returns:** Only users with `approval_status = 'approved'`
- **Joins:** Fetches from users, day_records, nfc_links, and roles tables

### Notes

- Profile data is day-specific from `day_records` table
- Diet and allergen data applies across all days
- Daily fields (bags_checked, attendance, received_food) are day-specific

---

## GET /api/users/export · POST /api/users/export

Exports user data as CSV or PDF.

### Authentication

- **Required:** Yes
- **Required Permission:** `canViewAllUsers`
- **Permission Dependencies:** None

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

**Success (200 OK) - CSV:**

```
Content-Type: text/csv
Content-Disposition: attachment; filename="users-export-2026-01-10.csv"

ID,Name,Email,Role,Bags Checked,Attendance,Food Received,Diet,Allergens
550e8400...,John Doe,user@example.com,user,Yes,Yes,No,Non-Veg,None
```

**Success (200 OK) - PDF:**

```
Content-Type: application/pdf
Content-Disposition: attachment; filename="users-export-2026-01-10.pdf"

[PDF binary data]
```

**Success (200 OK) - Count Mode:**

```json
{
  "total": 150,
  "filtered": 45
}
```

### Implementation Details

- **File:** `lib/server/utils/exportUserData.ts`
- **Permission Check:** `hasPermission(user.role, "canViewAllUsers")`
- **Supported Formats:** CSV, PDF
- **Filtering:** By bags, attendance, diet status

### Notes

- Only exports users with `role = 'user'` and `approval_status = 'approved'`
- CSV includes all user fields with readable Yes/No values
- PDF includes formatted tables with day information
- Count mode useful for checking export size before downloading

---

## PATCH /api/users/create/[userId]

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
  "bags_checked": true,
  "attendance": true,
  "received_food": false
}
```

**All Fields Optional:**

- `role` (string): New role (requires @wesmun.com email)
- `diet` (string): `veg` or `nonveg`
- `allergens` (string): Allergen information
- `bags_checked` (boolean): Bag check status (current day only)
- `attendance` (boolean): Attendance status (current day only)
- `received_food` (boolean): Food received status (current day only)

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
- `403` - Forbidden (e.g., trying to change non-wesmun email to non-user role)
- `404` - User not found
- `500` - Internal server error

### Implementation Details

- **File:** `app/api/users/create/[userId]/route.ts`
- **Permission Check:** `hasPermission(user.role, "canManageUsers")`
- **CSRF:** Required via `validateCsrfFromRequest()`
- **Audit Log:** Creates `profile_update_admin` entry

### Notes

- Role changes only for @wesmun.com emails
- Wesmun emails cannot be assigned 'user' role
- Diet/allergen updates apply to all days
- Daily fields (bags, attendance, food) apply to current day only
- Creates profile/day_records if they don't exist

---

## DELETE /api/users/create/[userId]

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

- **File:** `app/api/users/create/[userId]/route.ts`
- **Permission Check:** `hasPermission(user.role, "canManageUsers")`
- **Protection:** Cannot delete self or emergency admin
- **Cascading:** Deletes all associated data (profiles, day_records, nfc_links, sessions)

### Notes

- **Can** delete @wesmun.com members (unlike bulk delete)
- Action is irreversible
- All roles can be deleted except emergency admin
- Creates `user_delete` audit log before deletion

---

## PATCH /api/users/bulk/update

Updates multiple users simultaneously.

### Authentication

- **Required:** Yes
- **Required Permission:** `canManageUsers` + field-specific permissions
- **Permission Dependencies:** Requires `canViewAllUsers`
- **Field-Level Validation:**
    - `diet`: Requires `canUpdateDiet`
    - `allergens`: Requires `canUpdateAllergens`
    - `bags_checked`: Requires `canSetBagsChecked` or `canUnsetBagsChecked` (depending on value)
    - `attendance`: Requires `canSetAttendance` or `canUnsetAttendance`
    - `received_food`: Requires `canSetFoodReceived` or `canUnsetFoodReceived`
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
  "bags_checked": true,
  "attendance": true,
  "received_food": false
}
```

**Fields:**

- `userIds` (string[], required): Array of user UUIDs
- `role` (string, optional): New role (requires all users have @wesmun.com emails)
- `diet`, `allergens`, `bags_checked`, `attendance`, `received_food` (optional)

### Response

**Success (200 OK):**

```json
{
  "success": true,
  "updated": 2,
  "missing": []
}
```

**Error Responses:**

- `400` - Invalid userIds or parameters
- `401` - Unauthorized
- `403` - Insufficient permissions or invalid role for email domain
- `500` - Internal server error

### Implementation Details

- **File:** `app/api/users/bulk/update/route.ts`
- **Base Permission:** `hasPermission(user.role, "canManageUsers")`
- **Field Validation:** Checks specific permission for each field being updated
- **Audit Log:** Single `profile_update_admin_bulk` entry for entire operation

### Notes

- Diet/allergens update all days
- Daily fields update current day only
- Wesmun emails cannot be assigned 'user' role
- Creates profiles/day_records if missing
- Missing user IDs reported but don't fail the operation
- Protected roles (admin, security, overseer) handled normally

---

## POST /api/users/bulk/delete

Deletes multiple users simultaneously.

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
  "userIds": ["user-id-1", "user-id-2", "user-id-3"]
}
```

### Response

**Success (200 OK):**

```json
{
  "success": true,
  "deleted": 2,
  "forbidden": ["admin-user-id"],
  "missing": ["invalid-id"]
}
```

**Fields:**

- `deleted` (number): Count of successfully deleted users
- `forbidden` (string[]): User IDs that couldn't be deleted (protected roles, self, wesmun emails)
- `missing` (string[]): User IDs not found

### Implementation Details

- **File:** `app/api/users/bulk/delete/route.ts`
- **Permission Check:** `hasPermission(user.role, "canManageUsers")`
- **Protection:** Uses `isProtectedRole()` to prevent deleting admin, security, overseer
- **Restrictions:**
    - Cannot delete self
    - Cannot delete protected roles (admin, security, overseer)
    - **Cannot delete @wesmun.com emails**

### Notes

- Protected users reported in `forbidden` array
- Wesmun email accounts must be deleted individually
- Action is irreversible
- Creates audit log entries for each deletion

---

## POST /api/users/create/users/bulk

Creates multiple authenticated users with login credentials.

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
  "users": [
    {
      "email": "newuser@wesmun.com",
      "name": "John Doe",
      "password": "securepass123",
      "role": "security"
    }
  ]
}
```

**User Object Fields:**

- `email` (string, required): Must be @wesmun.com
- `name` (string, required): User's full name
- `password` (string, required): Min 6 characters
- `role` (string, optional): security, overseer, or admin (default: security)

### Response

**Success (200 OK):**

```json
{
  "success": true,
  "created": [
    {
      "email": "newuser@wesmun.com",
      "name": "John Doe",
      "id": "550e8400-e29b-41d4-a716-446655440000"
    }
  ],
  "failed": []
}
```

### Implementation Details

- **File:** `app/api/users/create/users/bulk/route.ts`
- **Permission Check:** `hasPermission(user.role, "canManageUsers")`
- **Validation:** Email must end with @wesmun.com
- **Status:** Created as pre-approved

### Notes

- Only for @wesmun.com team members
- Users can log in immediately
- Cannot create 'user' role accounts (use data-only endpoints)
- Creates profile and day_records automatically

---

## POST /api/users/create/dataOnly

Creates a single data-only user (no login credentials).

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
  "email": "attendee@example.com",
  "name": "Jane Attendee",
  "diet": "veg",
  "allergens": "none"
}
```

**Fields:**

- `email` (string, required): Cannot be @wesmun.com
- `name` (string, required): User's full name
- `diet` (string, optional): `veg` or `nonveg` (default: nonveg)
- `allergens` (string, optional): Allergen information

### Response

**Success (201 Created):**

```json
{
  "success": true,
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "attendee@example.com",
    "name": "Jane Attendee"
  }
}
```

### Implementation Details

- **File:** `app/api/users/create/dataOnly/route.ts`
- **Permission Check:** `hasPermission(user.role, "canManageUsers")`
- **Role:** Always assigned 'user' role
- **Status:** Pre-approved

### Notes

- For regular conference attendees
- No password - cannot log in
- Email must NOT be @wesmun.com
- Creates profile and day_records for all 3 days
- Can be assigned NFC cards

---

## POST /api/users/create/dataOnly/bulk

Creates multiple data-only users simultaneously.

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
  "users": [
    {
      "email": "user1@example.com",
      "name": "User One",
      "diet": "veg",
      "allergens": "peanuts"
    },
    {
      "email": "user2@example.com",
      "name": "User Two",
      "diet": "nonveg"
    }
  ]
}
```

### Response

**Success (200 OK):**

```json
{
  "success": true,
  "created": [
    {
      "email": "user1@example.com",
      "name": "User One",
      "id": "user-id-1"
    },
    {
      "email": "user2@example.com",
      "name": "User Two",
      "id": "user-id-2"
    }
  ],
  "failed": []
}
```

### Implementation Details

- **File:** `app/api/users/create/dataOnly/bulk/route.ts`
- **Permission Check:** `hasPermission(user.role, "canManageUsers")`
- **Batch Processing:** Creates all users in single operation

### Notes

- Same restrictions as single data-only creation
- Efficient for importing large attendee lists
- All users assigned 'user' role
- Creates profiles and day_records for all

---

## Permission Requirements Summary

| Endpoint                               | Base Permission   | Additional Permissions | Dependencies      |
|----------------------------------------|-------------------|------------------------|-------------------|
| `GET /api/users/get`                   | `canViewAllUsers` | None                   | None              |
| `GET/POST /api/users/export`           | `canViewAllUsers` | None                   | None              |
| `PATCH /api/users/create/[userId]`     | `canManageUsers`  | Field-specific         | `canViewAllUsers` |
| `DELETE /api/users/create/[userId]`    | `canManageUsers`  | None                   | `canViewAllUsers` |
| `PATCH /api/users/bulk/update`         | `canManageUsers`  | Field-specific         | `canViewAllUsers` |
| `POST /api/users/bulk/delete`          | `canManageUsers`  | None                   | `canViewAllUsers` |
| `POST /api/users/create/users/bulk`    | `canManageUsers`  | None                   | `canViewAllUsers` |
| `POST /api/users/create/dataOnly`      | `canManageUsers`  | None                   | `canViewAllUsers` |
| `POST /api/users/create/dataOnly/bulk` | `canManageUsers`  | None                   | `canViewAllUsers` |

### Field-Specific Permissions

When updating user fields, additional permissions are checked:

- **diet:** `canUpdateDiet`
- **allergens:** `canUpdateAllergens`
- **bags_checked (true):** `canSetBagsChecked`
- **bags_checked (false):** `canUnsetBagsChecked`
- **attendance (true):** `canSetAttendance`
- **attendance (false):** `canUnsetAttendance`
- **received_food (true):** `canSetFoodReceived`
- **received_food (false):** `canUnsetFoodReceived`

These field permissions are validated in `PATCH /api/users/bulk/update` endpoint.

---

## Common Patterns

### Email Domain Rules

- **@wesmun.com emails:**
    - Can have security, overseer, or admin roles
    - Cannot be assigned 'user' role
    - Cannot be bulk deleted (must delete individually)
    - Can have passwords (can log in)

- **Non-wesmun emails:**
    - Always assigned 'user' role
    - Cannot have other roles
    - Data-only (no passwords)
    - Can be bulk deleted

### Day-Specific vs Global Fields

- **Global (applies to all days):**
    - diet
    - allergens

- **Day-Specific (current day only):**
    - bags_checked
    - attendance
    - received_food

### Protected Accounts

Cannot be bulk deleted:

- Self (current user)
- Protected roles: admin, security, overseer
- @wesmun.com email accounts
- Emergency admin

Can be individually deleted:

- Any role except emergency admin
- @wesmun.com members (via singular endpoint)

---

## Error Handling

All endpoints follow consistent error response format:

```json
{
  "error": "Error message description"
}
```

Common HTTP status codes:

- `200` - Success
- `201` - Created
- `400` - Bad Request (invalid parameters)
- `401` - Unauthorized (not logged in)
- `403` - Forbidden (insufficient permissions)
- `404` - Not Found (user doesn't exist)
- `500` - Internal Server Error

