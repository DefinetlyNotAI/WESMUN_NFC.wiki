# Users API

This document describes all user management API endpoints.

---

## Table of Contents

- [User Retrieval](#user-retrieval)
  - [GET /api/get/users](#get-apigetusers)
  - [GET /api/get/users/[uuid]](#get-apigetusersuuid)
  - [GET /api/get/users/pending](#get-apigetuserspending)
  - [GET /api/get/users/exports](#get-apigetusersexports)
  - [POST /api/post/users/exports](#post-apipostusersexports)
- [User Creation](#user-creation)
  - [POST /api/post/users](#post-apipostusers)
  - [POST /api/post/users/bulk](#post-apipostusersbulk)
  - [POST /api/post/staff/bulk](#post-apipoststaffbulk)
- [User Updates](#user-updates)
  - [PATCH /api/patch/users/[userId]](#patch-apipatchusersuserid)
  - [PATCH /api/patch/users/update/[uuid]](#patch-apipatchusersupdateuuid)
  - [PATCH /api/patch/users/bulk](#patch-apipatchusersbulk)
  - [PATCH /api/patch/users/freeze/[userId]](#patch-apipatchusersfreezeuserid)
- [User Deletion](#user-deletion)
  - [DELETE /api/delete/users/[userId]](#delete-apideleteusersuserid)
  - [POST /api/delete/users/bulk](#post-apideleteusersbulk)
- [User Approvals](#user-approvals)
  - [POST /api/post/user-approvals](#post-apipostuser-approvals)

---

## User Retrieval

### GET /api/get/users

Retrieves all approved users with their day records, NFC links, and role information.

**Endpoint:** `GET /api/get/users`

**Authentication Required:** Yes

**CSRF Token Required:** No

**Permissions Required:** `canViewAllUsers`

**Query Parameters:**

| Parameter | Type   | Required | Description                                                                                    |
|-----------|--------|----------|------------------------------------------------------------------------------------------------|
| day       | string | No       | Specific day to retrieve records for (`day1`, `day2`, `day3`). Defaults to current global day. |

**Success Response (200 OK):**
```json
{
  "users": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "email": "user@example.com",
      "name": "User Name",
      "image": null,
      "created_at": "2026-01-01T00:00:00.000Z",
      "updated_at": "2026-01-02T00:00:00.000Z",
      "approval_status": "approved",
      "is_frozen": false,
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
        "uuid": "550e8400-e29b-41d4-a716-446655440001",
        "scan_count": 5,
        "last_scanned_at": "2026-01-02T10:00:00.000Z"
      },
      "role": {
        "id": 1,
        "name": "user",
        "description": "Regular user"
      }
    }
  ],
  "currentDay": "day1"
}
```

**Error Responses:**

| Status Code | Response                             | Description              |
|-------------|--------------------------------------|--------------------------|
| 401         | `{"error": "Unauthorized"}`          | Not authenticated        |
| 403         | `{"error": "Forbidden"}`             | Insufficient permissions |
| 500         | `{"error": "Internal server error"}` | Server error             |

**File:** `app/api/get/users/route.ts`

**Notes:**
- Returns only users with `approval_status = 'approved'`
- Includes day records for the specified day or current global day
- Left joins ensure users without NFC links or profiles are still returned
- Current day is determined from global day state if not specified

---

### GET /api/get/users/[uuid]

Retrieves a user by their NFC UUID or numeric user ID. Returns user information with profile and NFC link data.

**Endpoint:** `GET /api/get/users/[uuid]`

**Authentication Required:** Yes

**CSRF Token Required:** No

**Permissions Required:** `canViewUsers`

**Path Parameters:**

| Parameter | Type   | Required | Description                 |
|-----------|--------|----------|-----------------------------|
| uuid      | string | Yes      | NFC UUID or numeric user ID |

**Query Parameters:**

| Parameter | Type   | Required | Description                                                                                    |
|-----------|--------|----------|------------------------------------------------------------------------------------------------|
| day       | string | No       | Specific day to retrieve records for (`day1`, `day2`, `day3`). Defaults to current global day. |

**Success Response (200 OK):**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "User Name",
  "email": "user@example.com",
  "image": null,
  "is_frozen": false,
  "approval_status": "approved",
  "created_at": "2026-01-01T00:00:00.000Z",
  "updated_at": "2026-01-02T00:00:00.000Z",
  "profile": {
    "id": "profile-id",
    "userId": "550e8400-e29b-41d4-a716-446655440000",
    "day": "day1",
    "bagsChecked": false,
    "attendance": true,
    "receivedFood": false,
    "diet": "nonveg",
    "allergens": null,
    "createdAt": "2026-01-01T00:00:00.000Z",
    "updatedAt": "2026-01-02T00:00:00.000Z"
  },
  "nfcLink": {
    "id": "nfc-id",
    "userId": "550e8400-e29b-41d4-a716-446655440000",
    "uuid": "550e8400-e29b-41d4-a716-446655440001",
    "scanCount": 5,
    "lastScannedAt": "2026-01-02T10:00:00.000Z",
    "createdAt": "2026-01-01T00:00:00.000Z"
  },
  "role": {
    "id": 1,
    "name": "user",
    "description": "Regular user"
  }
}
```

**Redirect Response (307 Temporary Redirect):**
If a numeric user ID is provided instead of UUID:
```json
{
  "redirect": true,
  "correctUuid": "550e8400-e29b-41d4-a716-446655440001",
  "message": "Redirecting to NFC UUID"
}
```

**No Content Response (204 No Content):**
If user is not authenticated (security requirement).

**Error Responses:**

| Status Code | Response                              | Description                              |
|-------------|---------------------------------------|------------------------------------------|
| 204         | No content                            | Not authenticated (security requirement) |
| 400         | `{"error": "Invalid NFC identifier"}` | UUID parameter is empty or invalid       |
| 400         | `{"error": "Invalid UUID format"}`    | UUID format is invalid                   |
| 403         | `{"error": "Forbidden"}`              | Insufficient permissions                 |
| 404         | `{"error": "User not approved"}`      | User exists but not approved             |
| 404         | `{"error": "NFC link not found"}`     | No NFC link found for user               |
| 404         | `{"error": "User not found"}`         | User does not exist                      |
| 500         | `{"error": "Internal server error"}`  | Server error                             |

**File:** `app/api/get/users/[uuid]/route.ts`

**Notes:**
- Accepts both NFC UUID and numeric user IDs
- If numeric ID provided, responds with 307 redirect to correct UUID
- Returns 204 No Content if not authenticated (security requirement)
- Creates audit log entry for NFC scan (action: `nfc_scan`)
- Increments NFC link scan count
- Only returns approved users
- Updates NFC link's `last_scanned_at` timestamp

---

### GET /api/get/users/pending

Retrieves all users with pending approval status.

**Endpoint:** `GET /api/get/users/pending`

**Authentication Required:** Yes

**CSRF Token Required:** No

**Permissions Required:** `canApproveUsers`

**Success Response (200 OK):**
```json
{
  "users": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "email": "pending@example.com",
      "name": "Pending User",
      "created_at": "2026-01-01T00:00:00.000Z",
      "approval_status": "pending"
    }
  ]
}
```

**Error Responses:**

| Status Code | Response                             | Description              |
|-------------|--------------------------------------|--------------------------|
| 401         | `{"error": "Unauthorized"}`          | Not authenticated        |
| 403         | `{"error": "Forbidden"}`             | Insufficient permissions |
| 500         | `{"error": "Internal server error"}` | Server error             |

**File:** `app/api/get/users/pending/route.ts`

**Notes:**
- Returns only users with `approval_status = 'pending'`
- Ordered by creation date (most recent first)
- Dates are serialized as ISO strings

---

### GET /api/get/users/exports

Exports user data in PDF or CSV format.

**Endpoint:** `GET /api/get/users/exports`

**Authentication Required:** Yes

**CSRF Token Required:** No

**Permissions Required:** `canManageUsers`

**Query Parameters:**

| Parameter | Type   | Required | Description                                                             |
|-----------|--------|----------|-------------------------------------------------------------------------|
| format    | string | Yes      | Export format: `pdf` or `csv`                                           |
| day       | string | No       | Day to export (`day1`, `day2`, `day3`). Defaults to current global day. |

**Success Response (200 OK):**
Returns file download with appropriate headers:
- PDF: `Content-Type: application/pdf`, `Content-Disposition: attachment; filename=users-{day}.pdf`
- CSV: `Content-Type: text/csv`, `Content-Disposition: attachment; filename=users-{day}.csv`

**Error Responses:**

| Status Code | Response                                | Description               |
|-------------|-----------------------------------------|---------------------------|
| 400         | `{"error": "Invalid format parameter"}` | Format not `pdf` or `csv` |
| 401         | `{"error": "Unauthorized"}`             | Not authenticated         |
| 403         | `{"error": "Forbidden"}`                | Insufficient permissions  |
| 500         | `{"error": "Internal server error"}`    | Server error              |

**File:** `app/api/get/users/exports/route.ts`

**Implementation:** Uses `handleExport` function from `@/lib/server/utils/exportUserData`

**Notes:**
- Exports data for the specified day or current global day
- PDF includes formatted tables with user information
- CSV includes headers and properly escaped data
- Both formats include day records (bags_checked, attendance, received_food, diet, allergens)

---

### POST /api/post/users/exports

Same as GET /api/get/users/exports but accepts parameters in request body.

**Endpoint:** `POST /api/post/users/exports`

**Authentication Required:** Yes

**CSRF Token Required:** No

**Permissions Required:** `canManageUsers`

**Request Body:**
```json
{
  "format": "pdf",
  "day": "day1"
}
```

**Response:** Same as GET /api/get/users/exports

**File:** `app/api/post/users/exports/route.ts`

---

## User Creation

### POST /api/post/users

Creates a new data-only user (without password, cannot log in). Delegates use this endpoint.

**Endpoint:** `POST /api/post/users`

**Authentication Required:** Yes

**CSRF Token Required:** Yes

**Permissions Required:** `canManageUsers`

**Request Body:**
```json
{
  "email": "delegate@example.com",
  "name": "Delegate Name",
  "diet": "veg",
  "allergens": "Nuts, Dairy"
}
```

**Request Body Schema:**

| Field     | Type   | Required | Description                                                   |
|-----------|--------|----------|---------------------------------------------------------------|
| email     | string | Yes      | User's email address                                          |
| name      | string | Yes      | User's display name                                           |
| diet      | string | No       | Dietary preference (`veg` or `nonveg`). Defaults to `nonveg`. |
| allergens | string | No       | Allergen information (max 500 characters)                     |

**Success Response (200 OK):**
```json
{
  "success": true,
  "message": "User created successfully",
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "delegate@example.com",
    "name": "Delegate Name",
    "role": "user"
  }
}
```

**Error Responses:**

| Status Code | Response                                                                                          | Description                                         |
|-------------|---------------------------------------------------------------------------------------------------|-----------------------------------------------------|
| 400         | `{"error": "Email and name are required"}`                                                        | Missing required fields                             |
| 400         | `{"error": "Cannot create user with reserved emergency admin name or email."}`                    | Reserved name/email                                 |
| 400         | `{"error": "wesmun.com emails not allowed for regular users. Use the Team Members tab instead."}` | Reserved email domain                               |
| 400         | `{"error": "Allergens field too long"}`                                                           | Allergens > 500 characters                          |
| 400         | `{"error": "<error message>"}`                                                                    | Other validation error (e.g., email already exists) |
| 401         | `{"error": "Unauthorized"}`                                                                       | Not authenticated                                   |
| 403         | `{"error": "Forbidden"}`                                                                          | Insufficient permissions                            |
| 403         | `{"error": "Invalid CSRF token"}`                                                                 | CSRF validation failed                              |
| 500         | `{"error": "Internal server error"}`                                                              | Server error                                        |

**Side Effects:**
- Creates user with `approval_status = 'approved'` (auto-approved)
- Assigns role `user`
- Does NOT create password (data-only account, cannot log in)
- Creates profile with diet and allergen information
- Creates day_records for all days (day1, day2, day3) with defaults
- Creates audit log entry (action: `data_only_user_create`)

**File:** `app/api/post/users/route.ts`

**Notes:**
- Reserved email domains (e.g., @wesmun.com) cannot be used
- Emergency admin name/email cannot be used
- Data-only users cannot log in (no password set)
- Auto-approved upon creation
- Creates records for all 3 days

---

### POST /api/post/users/bulk

Creates multiple data-only users in bulk.

**Endpoint:** `POST /api/post/users/bulk`

**Authentication Required:** Yes

**CSRF Token Required:** Yes

**Permissions Required:** `canManageUsers`

**Request Body:**
```json
{
  "users": [
    {
      "email": "delegate1@example.com",
      "name": "Delegate One",
      "diet": "veg",
      "allergens": "Nuts"
    },
    {
      "email": "delegate2@example.com",
      "name": "Delegate Two",
      "diet": "nonveg",
      "allergens": null
    }
  ]
}
```

**Request Body Schema:**

| Field             | Type   | Required | Description                                                   |
|-------------------|--------|----------|---------------------------------------------------------------|
| users             | array  | Yes      | Array of user objects to create                               |
| users[].email     | string | Yes      | User's email address                                          |
| users[].name      | string | Yes      | User's display name                                           |
| users[].diet      | string | No       | Dietary preference (`veg` or `nonveg`). Defaults to `nonveg`. |
| users[].allergens | string | No       | Allergen information                                          |

**Success Response (200 OK):**
```json
{
  "results": [
    {
      "email": "delegate1@example.com",
      "success": true,
      "message": "User created successfully",
      "user": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "email": "delegate1@example.com",
        "name": "Delegate One"
      }
    },
    {
      "email": "delegate2@example.com",
      "success": false,
      "message": "Email already exists",
      "user": null
    }
  ],
  "success": true
}
```

**Error Responses:**

| Status Code | Response                               | Description                  |
|-------------|----------------------------------------|------------------------------|
| 400         | `{"error": "Users array is required"}` | Missing or empty users array |
| 401         | `{"error": "Unauthorized"}`            | Not authenticated            |
| 403         | `{"error": "Forbidden"}`               | Insufficient permissions     |
| 403         | `{"error": "Invalid CSRF token"}`      | CSRF validation failed       |
| 500         | `{"error": "Internal server error"}`   | Server error                 |

**Side Effects:**
- Creates each user as data-only account (same as POST /api/post/users)
- Each user is auto-approved
- Creates audit log entries for each user created
- Partial success is possible (some users created, others failed)

**File:** `app/api/post/users/bulk/route.ts`

**Notes:**
- Processes all users even if some fail
- Returns individual results for each user
- Same validation rules as singular user creation apply
- Reserved emails/names are rejected per user

---

### POST /api/post/staff/bulk

Creates multiple staff users (team members with passwords) in bulk. For @wesmun.com emails.

**Endpoint:** `POST /api/post/staff/bulk`

**Authentication Required:** Yes

**CSRF Token Required:** Yes

**Permissions Required:** `canManageUsers`

**Request Body:**
```json
{
  "users": [
    {
      "email": "staff1@wesmun.com",
      "name": "Staff Member One",
      "password": "securePassword123",
      "diet": "veg",
      "allergens": null
    },
    {
      "email": "staff2@wesmun.com",
      "name": "Staff Member Two",
      "password": "anotherSecurePassword",
      "diet": "nonveg",
      "allergens": "Shellfish"
    }
  ]
}
```

**Request Body Schema:**

| Field             | Type   | Required | Description                                                   |
|-------------------|--------|----------|---------------------------------------------------------------|
| users             | array  | Yes      | Array of staff user objects to create                         |
| users[].email     | string | Yes      | User's email address                                          |
| users[].name      | string | Yes      | User's display name                                           |
| users[].password  | string | Yes      | User's password (minimum 6 characters)                        |
| users[].diet      | string | No       | Dietary preference (`veg` or `nonveg`). Defaults to `nonveg`. |
| users[].allergens | string | No       | Allergen information                                          |

**Success Response (200 OK):**
```json
{
  "results": [
    {
      "email": "staff1@wesmun.com",
      "success": true,
      "message": "User created successfully",
      "user": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "email": "staff1@wesmun.com",
        "name": "Staff Member One"
      }
    },
    {
      "email": "staff2@wesmun.com",
      "success": true,
      "message": "User created successfully",
      "user": {
        "id": "550e8400-e29b-41d4-a716-446655440001",
        "name": "Staff Member Two",
        "email": "staff2@wesmun.com"
      }
    }
  ],
  "success": true
}
```

**Error Responses:**

| Status Code | Response                               | Description                  |
|-------------|----------------------------------------|------------------------------|
| 400         | `{"error": "Users array is required"}` | Missing or empty users array |
| 401         | `{"error": "Unauthorized"}`            | Not authenticated            |
| 403         | `{"error": "Forbidden"}`               | Insufficient permissions     |
| 403         | `{"error": "Invalid CSRF token"}`      | CSRF validation failed       |
| 500         | `{"error": "Internal server error"}`   | Server error                 |

**Individual Result Errors:**
Each user in results array may have:
- `"Password is required and must be at least 6 characters long."`
- `"Cannot create user with reserved emergency admin name or email."`
- `"Email already exists"`

**Side Effects:**
- Creates users with passwords (can log in)
- Assigns default role `user`
- Auto-approved upon creation
- Hashes passwords securely
- Creates profile and day_records for all days
- Creates audit log entries

**File:** `app/api/post/staff/bulk/route.ts`

**Notes:**
- Intended for team members (typically @wesmun.com emails)
- Unlike data-only users, these can log in with password
- Password is required and validated (min 6 characters)
- Emergency admin name/email cannot be used
- Each user is processed individually, partial success possible

---

## User Updates

### PATCH /api/patch/users/[userId]

Updates a user's information by user ID. Can update role and profile fields.

**Endpoint:** `PATCH /api/patch/users/[userId]`

**Authentication Required:** Yes

**CSRF Token Required:** Yes

**Permissions Required:** `canManageUsers`

**Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| userId | string | Yes | User's unique identifier |

**Request Body:**
```json
{
  "role": "security",
  "diet": "veg",
  "allergens": "Nuts",
  "bagsChecked": true,
  "attendance": true,
  "receivedFood": false
}
```

**Request Body Schema:**

| Field        | Type    | Required | Description                                             |
|--------------|---------|----------|---------------------------------------------------------|
| role         | string  | No       | New role name (`user`, `security`, `overseer`, `admin`) |
| diet         | string  | No       | Dietary preference (`veg` or `nonveg`)                  |
| allergens    | string  | No       | Allergen information                                    |
| bagsChecked  | boolean | No       | Bags checked status (for current day)                   |
| attendance   | boolean | No       | Attendance status (for current day)                     |
| receivedFood | boolean | No       | Food received status (for current day)                  |

**Success Response (200 OK):**
```json
{
  "success": true
}
```

**Error Responses:**

| Status Code | Response                                                                                                                          | Description                                  |
|-------------|-----------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------|
| 400         | `{"error": "Invalid role"}`                                                                                                       | Role does not exist                          |
| 401         | `{"error": "Unauthorized"}`                                                                                                       | Not authenticated                            |
| 403         | `{"error": "Forbidden"}`                                                                                                          | Insufficient permissions                     |
| 403         | `{"error": "Invalid CSRF token"}`                                                                                                 | CSRF validation failed                       |
| 403         | `{"error": "Cannot modify a frozen account"}`                                                                                     | User account is frozen                       |
| 403         | `{"error": "Role changes are only allowed for @wesmun.com email accounts"}`                                                       | Trying to change role for non-reserved email |
| 403         | `{"error": "Reserved email accounts cannot be assigned the 'user' role. Please use 'security', 'overseer', or 'admin' instead."}` | Invalid role for reserved email              |
| 404         | `{"error": "User not found"}`                                                                                                     | User does not exist                          |
| 500         | `{"error": "Internal server error"}`                                                                                              | Server error                                 |

**Side Effects:**
- Updates user role (if provided and user has reserved email)
- Updates diet and allergens across all days (if provided)
- Updates daily fields (bagsChecked, attendance, receivedFood) for current global day only
- Creates audit log entries for role changes
- Creates audit log entries for profile updates
- Updates `updated_at` timestamp

**File:** `app/api/patch/users/[userId]/route.ts`

**Notes:**
- Frozen users cannot be updated
- Role changes only allowed for reserved email domains (@wesmun.com)
- Reserved emails cannot be assigned `user` role (must be `security`, `overseer`, or `admin`)
- Diet and allergens are updated for all days
- Daily fields (bags, attendance, food) are updated for current day only
- Creates day_records if they don't exist
- Ensures profiles exist before updating

---

### PATCH /api/patch/users/update/[uuid]

Updates a user's profile information by NFC UUID. Used for NFC scanning workflows.

**Endpoint:** `PATCH /api/patch/users/update/[uuid]`

**Authentication Required:** Yes

**CSRF Token Required:** Yes

**Permissions Required:** Varies by field (see below)

**Path Parameters:**

| Parameter | Type   | Required | Description                    |
|-----------|--------|----------|--------------------------------|
| uuid      | string | Yes      | NFC UUID (not numeric user ID) |

**Request Body:**
```json
{
  "bagsChecked": true,
  "attendance": true,
  "receivedFood": false,
  "diet": "veg",
  "allergens": "Nuts"
}
```

**Request Body Schema:**

| Field        | Type    | Required | Description                               | Permission Required                                             |
|--------------|---------|----------|-------------------------------------------|-----------------------------------------------------------------|
| bagsChecked  | boolean | No       | Bags checked status                       | `canUpdateBagsChecked` (set) or `canUnsetBagsChecked` (unset)   |
| attendance   | boolean | No       | Attendance status                         | `canUpdateAttendance` (set) or `canUnsetAttendance` (unset)     |
| receivedFood | boolean | No       | Food received status                      | `canUpdateFoodReceived` (set) or `canUnsetFoodReceived` (unset) |
| diet         | string  | No       | Dietary preference                        | `canUpdateField` for diet                                       |
| allergens    | string  | No       | Allergen information (max 500 characters) | `canUpdateField` for allergens                                  |

**Success Response (200 OK):**
```json
{
  "success": true
}
```

**Error Responses:**

| Status Code | Response                                          | Description                                      |
|-------------|---------------------------------------------------|--------------------------------------------------|
| 400         | `{"error": "Invalid NFC identifier"}`             | UUID parameter is empty                          |
| 400         | `{"error": "Use NFC UUID instead of user ID"}`    | Numeric user ID provided                         |
| 400         | `{"error": "Invalid UUID format"}`                | Invalid UUID format                              |
| 400         | `{"error": "Allergens field too long"}`           | Allergens > 500 characters                       |
| 401         | `{"error": "Unauthorized"}`                       | Not authenticated                                |
| 403         | `{"error": "Forbidden: Cannot <action> <field>"}` | Insufficient permissions for specific field      |
| 403         | `{"error": "Invalid CSRF token"}`                 | CSRF validation failed                           |
| 403         | `{"error": "Cannot modify a frozen account"}`     | User account is frozen                           |
| 404         | `{"error": "NFC link not found"}`                 | User or NFC link not found, or user not approved |
| 500         | `{"error": "Internal server error"}`              | Server error                                     |

**Side Effects:**
- Updates day_records for current global day
- Creates day_record if it doesn't exist (with defaults from profiles table)
- Creates audit log entries for each field changed (e.g., `set_bags_checked`, `unset_attendance`)
- Updates `updated_at` timestamp on day_records
- Does NOT update diet/allergens globally (only for current day)

**File:** `app/api/patch/users/update/[uuid]/route.ts`

**Notes:**
- Only accepts NFC UUIDs, not numeric user IDs
- Frozen users cannot be updated
- Only updates approved users
- Field-level permission checks (different permissions for set vs unset)
- Creates day_record if it doesn't exist for the current day
- Copies diet/allergens from profiles table when creating day_record
- Audit logs include before/after values
- Each field update creates a separate audit log entry

---

### PATCH /api/patch/users/bulk

Updates multiple users at once.

**Endpoint:** `PATCH /api/patch/users/bulk`

**Authentication Required:** Yes

**CSRF Token Required:** Yes

**Permissions Required:** `canManageUsers` (plus field-specific permissions)

**Request Body:**
```json
{
  "userIds": [
    "550e8400-e29b-41d4-a716-446655440000",
    "550e8400-e29b-41d4-a716-446655440001"
  ],
  "role": "security",
  "diet": "veg",
  "allergens": null,
  "bagsChecked": true,
  "attendance": true,
  "receivedFood": false
}
```

**Request Body Schema:**

| Field        | Type    | Required | Description                                      |
|--------------|---------|----------|--------------------------------------------------|
| userIds      | array   | Yes      | Array of user IDs to update                      |
| role         | string  | No       | New role for all users                           |
| diet         | string  | No       | Dietary preference for all users                 |
| allergens    | string  | No       | Allergen information for all users               |
| bagsChecked  | boolean | No       | Bags checked status for all users (current day)  |
| attendance   | boolean | No       | Attendance status for all users (current day)    |
| receivedFood | boolean | No       | Food received status for all users (current day) |

**Success Response (200 OK):**
```json
{
  "success": true,
  "updated": 2
}
```

**Error Responses:**

| Status Code | Response                                                                                                                            | Description                           |
|-------------|-------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------|
| 400         | `{"error": "userIds must be a non-empty array"}`                                                                                    | Invalid or empty userIds              |
| 400         | `{"error": "Invalid role"}`                                                                                                         | Role does not exist                   |
| 401         | `{"error": "Unauthorized"}`                                                                                                         | Not authenticated                     |
| 403         | `{"error": "Forbidden"}`                                                                                                            | Insufficient permissions              |
| 403         | `{"error": "Invalid CSRF token"}`                                                                                                   | CSRF validation failed                |
| 403         | `{"error": "Cannot modify frozen accounts", "frozenUsers": [...]}`                                                                  | Some users are frozen                 |
| 403         | `{"error": "Role changes only allowed for @wesmun.com accounts", "invalid": [...]}`                                                 | Some users don't have reserved emails |
| 403         | `{"error": "wesmun.com email accounts cannot be assigned the 'user' role. Please use 'security', 'overseer', or 'admin' instead."}` | Invalid role for reserved emails      |
| 403         | `{"error": "Forbidden - insufficient permissions to update <field>"}`                                                               | Missing field-level permission        |
| 500         | `{"error": "Internal server error"}`                                                                                                | Server error                          |

**Side Effects:**
- Updates roles for users with reserved emails only
- Updates diet and allergens globally (all days)
- Updates daily fields for current global day only
- Creates profiles and day_records if they don't exist
- Creates audit log entry for bulk operation
- Creates individual audit log entries for each user
- Updates `updated_at` timestamps

**File:** `app/api/patch/users/bulk/route.ts`

**Notes:**
- Validates all userIds exist before making changes
- Checks for frozen users before proceeding
- Role changes only for reserved email domains
- Reserved emails cannot be assigned `user` role
- Field-level permission checks for defense in depth
- Creates records for all 3 days if they don't exist
- Partial failures prevented (all-or-nothing for validation)

---

### PATCH /api/patch/users/freeze/[userId]

Toggles the freeze status of a user account. Frozen accounts cannot be modified or deleted.

**Endpoint:** `PATCH /api/patch/users/freeze/[userId]`

**Authentication Required:** Yes

**CSRF Token Required:** Yes

**Permissions Required:** `canFreezeUsers` (when freezing) or `canUnfreezeUsers` (when unfreezing)

**Path Parameters:**

| Parameter | Type   | Required | Description              |
|-----------|--------|----------|--------------------------|
| userId    | string | Yes      | User's unique identifier |

**Request Body:**
```json
{
  "isFrozen": true
}
```

**Request Body Schema:**

| Field    | Type    | Required | Description       |
|----------|---------|----------|-------------------|
| isFrozen | boolean | Yes      | New freeze status |

**Success Response (200 OK):**
```json
{
  "success": true,
  "isFrozen": true
}
```

**Error Responses:**

| Status Code | Response                                                            | Description                  |
|-------------|---------------------------------------------------------------------|------------------------------|
| 400         | `{"error": "Invalid freeze status"}`                                | isFrozen not boolean         |
| 401         | `{"error": "Unauthorized"}`                                         | Not authenticated            |
| 403         | `{"error": "Forbidden: You don't have permission to freeze users"}` | Missing canFreezeUsers perm  |
| 403         | `{"error": "Forbidden: You don't have permission to unfreeze users"}` | Missing canUnfreezeUsers perm |
| 403         | `{"error": "Invalid CSRF token"}`                                   | CSRF validation failed       |
| 403         | `{"error": "Cannot freeze admin users"}`                            | Trying to freeze admin       |
| 403         | `{"error": "Cannot freeze yourself"}`                               | Trying to freeze own account |
| 404         | `{"error": "User not found"}`                                       | User does not exist          |
| 500         | `{"error": "Internal server error"}`                                | Server error                 |

**Side Effects:**
- Updates `is_frozen` status
- Creates audit log entry (action: `user_frozen` or `user_unfrozen`)
- Updates `updated_at` timestamp
- Prevents admin users from being frozen
- Prevents users from freezing themselves

**File:** `app/api/patch/users/freeze/[userId]/route.ts`

**Notes:**
- Admin users cannot be frozen (security measure)
- Users cannot freeze their own account
- Frozen users cannot be updated or deleted
- Audit log includes previous and new freeze status
- Used for account protection/preservation
- Separate permissions for freeze and unfreeze operations allow fine-grained control

---

### PATCH /api/patch/users/freeze/bulk

Bulk freeze or unfreeze multiple user accounts at once. Only available for user role accounts.

**Endpoint:** `PATCH /api/patch/users/freeze/bulk`

**Authentication Required:** Yes

**CSRF Token Required:** Yes

**Permissions Required:** `canFreezeUsers` (when freezing) or `canUnfreezeUsers` (when unfreezing)

**Request Body:**
```json
{
  "userIds": ["user-id-1", "user-id-2", "user-id-3"],
  "isFrozen": true
}
```

**Request Body Schema:**

| Field    | Type     | Required | Description                          |
|----------|----------|----------|--------------------------------------|
| userIds  | string[] | Yes      | Array of user IDs to freeze/unfreeze |
| isFrozen | boolean  | Yes      | New freeze status for all users      |

**Success Response (200 OK):**
```json
{
  "success": true,
  "updated": 3,
  "missing": ["user-id-4"],
  "forbidden": [
    {
      "id": "admin-user-id",
      "email": "admin@example.com",
      "reason": "Admin users cannot be frozen"
    }
  ],
  "isFrozen": true
}
```

**Response Schema:**

| Field     | Type     | Description                                    |
|-----------|----------|------------------------------------------------|
| success   | boolean  | Operation status                               |
| updated   | number   | Number of users successfully updated           |
| missing   | string[] | User IDs not found (optional)                  |
| forbidden | array    | Users that couldn't be frozen with reasons     |
| isFrozen  | boolean  | The freeze status that was applied             |

**Error Responses:**

| Status Code | Response                                                              | Description                   |
|-------------|-----------------------------------------------------------------------|-------------------------------|
| 400         | `{"error": "userIds must be a non-empty array"}`                      | Invalid or empty userIds      |
| 400         | `{"error": "Invalid freeze status"}`                                  | isFrozen not boolean          |
| 401         | `{"error": "Unauthorized"}`                                           | Not authenticated             |
| 403         | `{"error": "Forbidden: You don't have permission to freeze users"}`   | Missing canFreezeUsers perm   |
| 403         | `{"error": "Forbidden: You don't have permission to unfreeze users"}` | Missing canUnfreezeUsers perm |
| 403         | `{"error": "Invalid CSRF token"}`                                     | CSRF validation failed        |
| 500         | `{"error": "Internal server error"}`                                  | Server error                  |

**Side Effects:**
- Updates `is_frozen` status for all valid users
- Creates audit log entry for each user (action: `user_frozen` or `user_unfrozen`)
- Updates `updated_at` timestamp for each user
- Skips admin users automatically
- Skips the requesting user automatically
- Skips users already in the desired state

**File:** `app/api/patch/users/freeze/bulk/route.ts`

**Notes:**
- Only applies to **user role** accounts - other roles must be frozen individually
- Admin users are automatically skipped (cannot be frozen)
- Users cannot freeze themselves (automatically skipped)
- Users already in the desired state are skipped
- Each successfully frozen/unfrozen user gets an audit log entry
- Audit logs include `bulkOperation: true` flag
- Missing users are reported but don't fail the operation
- Forbidden users are reported with reasons
- Operation succeeds even if some users are skipped

---

## User Deletion

### DELETE /api/delete/users/[userId]

Deletes a single user by ID.

**Endpoint:** `DELETE /api/delete/users/[userId]`

**Authentication Required:** Yes

**CSRF Token Required:** Yes

**Permissions Required:** `canManageUsers`

**Path Parameters:**

| Parameter | Type   | Required | Description              |
|-----------|--------|----------|--------------------------|
| userId    | string | Yes      | User's unique identifier |

**Success Response (200 OK):**
```json
{
  "success": true
}
```

**Error Responses:**

| Status Code | Response                                             | Description                      |
|-------------|------------------------------------------------------|----------------------------------|
| 400         | `{"error": "Cannot delete your own account"}`        | Trying to delete self            |
| 401         | `{"error": "Unauthorized"}`                          | Not authenticated                |
| 403         | `{"error": "Forbidden"}`                             | Insufficient permissions         |
| 403         | `{"error": "Invalid CSRF token"}`                    | CSRF validation failed           |
| 403         | `{"error": "Cannot delete a frozen account"}`        | User is frozen                   |
| 403         | `{"error": "Cannot delete Emergency Admin account"}` | Trying to delete emergency admin |
| 404         | `{"error": "User not found"}`                        | User does not exist              |
| 500         | `{"error": "Internal server error"}`                 | Server error                     |

**Side Effects:**
- Deletes user from database (CASCADE deletes related records)
- Creates audit log entry (action: `user_delete`)
- Deletes associated profiles, day_records, NFC links, sessions, etc.

**File:** `app/api/delete/users/[userId]/route.ts`

**Notes:**
- Cannot delete own account (security measure)
- Cannot delete frozen accounts
- Cannot delete emergency admin
- Any role can be deleted in singular deletion (unlike bulk)
- Cascade delete removes all related records automatically

---

### POST /api/delete/users/bulk

Deletes multiple users at once.

**Endpoint:** `POST /api/delete/users/bulk`

**Authentication Required:** Yes

**CSRF Token Required:** Yes

**Permissions Required:** `canManageUsers`

**Request Body:**
```json
{
  "userIds": [
    "550e8400-e29b-41d4-a716-446655440000",
    "550e8400-e29b-41d4-a716-446655440001"
  ]
}
```

**Request Body Schema:**

| Field   | Type  | Required | Description                 |
|---------|-------|----------|-----------------------------|
| userIds | array | Yes      | Array of user IDs to delete |

**Success Response (200 OK):**
```json
{
  "success": true,
  "deleted": 2,
  "missing": [],
  "forbidden": []
}
```

**Response Schema:**

| Field     | Type    | Description                                    |
|-----------|---------|------------------------------------------------|
| success   | boolean | Always true on success                         |
| deleted   | number  | Number of users successfully deleted           |
| missing   | array   | User IDs that were not found                   |
| forbidden | array   | User IDs that could not be deleted (protected) |

**Error Responses:**

| Status Code | Response                              | Description                |
|-------------|---------------------------------------|----------------------------|
| 400         | `{"error": "userIds array required"}` | Missing or invalid userIds |
| 401         | `{"error": "Unauthorized"}`           | Not authenticated          |
| 403         | `{"error": "Forbidden"}`              | Insufficient permissions   |
| 403         | `{"error": "Invalid CSRF token"}`     | CSRF validation failed     |
| 500         | `{"error": "Internal server error"}`  | Server error               |

**Forbidden Deletions (added to forbidden array):**
- Current user's own account
- Protected roles (`admin`, `security`, `overseer`) - checked via `isProtectedRole()`
- Reserved email accounts (@wesmun.com)
- Frozen users

**Side Effects:**
- Deletes deletable users from database
- Creates consolidated bulk audit log entry (action: `user_bulk_delete`)
- Creates individual audit log entries for each deleted user (action: `user_delete`)
- Cascade deletes remove all related records

**File:** `app/api/delete/users/bulk/route.ts`

**Notes:**
- Partial success possible (some deleted, some forbidden/missing)
- Protected users moved to `forbidden` array without error
- Cannot delete self, admins, security, overseers, or reserved emails in bulk
- Use singular deletion for protected roles
- Frozen users cannot be bulk deleted
- Returns arrays of forbidden and missing IDs for client handling

---

## User Approvals

### POST /api/post/user-approvals

Approves or rejects a pending user registration.

**Endpoint:** `POST /api/post/user-approvals`

**Authentication Required:** Yes

**CSRF Token Required:** Yes

**Permissions Required:** `canApproveUsers`

**Request Body:**
```json
{
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "approved": true
}
```

**Request Body Schema:**

| Field    | Type    | Required | Description                      |
|----------|---------|----------|----------------------------------|
| userId   | string  | Yes      | User's unique identifier         |
| approved | boolean | Yes      | True to approve, false to reject |

**Success Response (200 OK):**
```json
{
  "success": true,
  "message": "User approved successfully"
}
```

OR

```json
{
  "success": true,
  "message": "User rejected successfully"
}
```

**Error Responses:**

| Status Code | Response                                                         | Description              |
|-------------|------------------------------------------------------------------|--------------------------|
| 400         | `{"error": "Invalid request"}`                                   | Missing userId           |
| 401         | `{"error": "Unauthorized"}`                                      | Not authenticated        |
| 403         | `{"error": "Forbidden"}`                                         | Insufficient permissions |
| 403         | `{"error": "Invalid CSRF token"}`                                | CSRF validation failed   |
| 403         | `{"error": "Cannot change approval status of a frozen account"}` | User is frozen           |
| 404         | `{"error": "User not found"}`                                    | User does not exist      |
| 500         | `{"error": "Internal server error"}`                             | Server error             |

**Side Effects:**
- Updates `approval_status` to `approved` or `rejected`
- Sets `approved_by` to current user's ID
- Sets `approved_at` to current timestamp
- Creates audit log entry (action: `user_approved` or `user_rejected`)
- If approved, user can now log in
- If rejected, user cannot log in

**File:** `app/api/post/user-approvals/route.ts`

**Notes:**
- Cannot change approval status of frozen users
- Approved users can immediately log in (if they have password)
- Rejected users cannot log in
- Approval/rejection is permanent (can be changed later by updating again)
- Audit log includes actor and target user details

---

## NFC Link Management

### POST /api/post/createNFC

Creates an NFC link for a user. This associates a unique UUID with the user for scanning.

**Endpoint:** `POST /api/post/createNFC`

**Authentication Required:** Yes

**CSRF Token Required:** Yes

**Permissions Required:** `canManageUsers`

**Request Body:**
```json
{
  "userId": "550e8400-e29b-41d4-a716-446655440000"
}
```

**Request Body Schema:**

| Field  | Type   | Required | Description              |
|--------|--------|----------|--------------------------|
| userId | string | Yes      | User's unique identifier |

**Success Response (200 OK):**
```json
{
  "uuid": "550e8400-e29b-41d4-a716-446655440001"
}
```

**Response Schema:**

| Field | Type   | Description                     |
|-------|--------|---------------------------------|
| uuid  | string | Generated NFC UUID for the user |

**Error Responses:**

| Status Code | Response                                                   | Description                    |
|-------------|------------------------------------------------------------|--------------------------------|
| 400         | `{"error": "Invalid userId"}`                              | Missing userId                 |
| 400         | `{"error": "User already has an NFC link"}`                | NFC link already exists        |
| 401         | `{"error": "Unauthorized"}`                                | Not authenticated              |
| 403         | `{"error": "Forbidden"}`                                   | Insufficient permissions       |
| 403         | `{"error": "Invalid CSRF token"}`                          | CSRF validation failed         |
| 403         | `{"error": "Cannot create NFC link for a frozen account"}` | User is frozen                 |
| 404         | `{"error": "User not found or not approved"}`              | User not found or not approved |
| 500         | `{"error": "Internal server error"}`                       | Server error                   |

**Side Effects:**
- Creates nfc_links record with generated UUID
- Creates audit log entry (action: `nfc_link_create`)
- UUID is generated using `randomUUID()` from crypto module

**File:** `app/api/post/createNFC/route.ts`

**Notes:**
- Only approved users can have NFC links created
- Cannot create NFC link for frozen users
- Each user can only have one NFC link
- UUID is globally unique
- Audit log includes generated UUID

---

## Common Patterns

### Frozen Accounts
Frozen accounts cannot be:
- Updated (any field)
- Deleted
- Approved/rejected
- Assigned NFC links

Frozen accounts CAN:
- Be viewed
- Have their freeze status toggled (by admins)

### Reserved Emails
Reserved email domains (e.g., @wesmun.com) have special restrictions:
- Can only be created via staff bulk endpoint (with passwords)
- Can have role changes (regular users cannot)
- Cannot be assigned `user` role (must be `security`, `overseer`, or `admin`)
- Cannot be bulk deleted (must use singular deletion)

### Day Records
- Day records store daily state (bags_checked, attendance, received_food)
- Diet and allergens are stored both in profiles (global) and day_records (per-day)
- Day records are created automatically when needed
- Current day is determined from global day state
- Updates to daily fields only affect current day
- Updates to diet/allergens can affect all days or just current day depending on endpoint

### Audit Logging
All user modifications create audit logs with:
- Actor (who made the change)
- Target user (who was affected)
- Action type
- Details (before/after values, field names, etc.)
- IP address and user agent

---

## Related Documentation

- [Authentication API](%5BAPI's%5D%20Authentication.md)
- [Admin API](%5BAPI's%5D%20Admin.md)
- [NFC API](%5BAPI's%5D%20NFC.md)
- [Audit API](%5BAPI's%5D%20Audit.md)
