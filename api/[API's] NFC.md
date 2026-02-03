# NFC API

This document describes NFC-related API endpoints.

---

## Table of Contents

- [NFC Scanning](#nfc-scanning)
  - [GET /api/get/users/[uuid]](#get-apigetusersuuid)
  - [PATCH /api/patch/users/update/[uuid]](#patch-apipatchusersupdateuuid)
- [NFC Link Management](#nfc-link-management)
  - [POST /api/post/createNFC](#post-apipostcreatenfc)

---

## NFC Scanning

### GET /api/get/users/[uuid]

Retrieves a user by their NFC UUID for scanning workflows. Returns user information with profile and NFC link data.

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

**Side Effects:**
- Creates audit log entry (action: `nfc_scan`)
- Increments NFC link's `scan_count`
- Updates NFC link's `last_scanned_at` timestamp

**File:** `app/api/get/users/[uuid]/route.ts`

**UUID Format:**
- Valid UUID format: `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`
- Numeric user ID also accepted but redirects to UUID

**Notes:**
- Accepts both NFC UUID and numeric user IDs
- If numeric ID provided, responds with 307 redirect to correct UUID
- Returns 204 No Content if not authenticated (security requirement)
- Creates audit log entry for NFC scan
- Increments scan count on each access
- Only returns approved users
- Updates last scanned timestamp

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
| diet         | string  | No       | Dietary preference (`veg` or `nonveg`)    | `canUpdateField` for diet                                       |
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
- Creates audit log entries for each field changed
  - `set_bags_checked` - When bags checked set to true
  - `unset_bags_checked` - When bags checked set to false
  - `set_attendance` - When attendance set to true
  - `unset_attendance` - When attendance set to false
  - `set_food_received` - When food received set to true
  - `unset_food_received` - When food received set to false
  - `profile_update` - When diet or allergens updated
- Updates `updated_at` timestamp on day_records

**File:** `app/api/patch/users/update/[uuid]/route.ts`

**Permission Requirements:**

**For bagsChecked:**
- Setting (true): Requires `canUpdateBagsChecked` permission
- Unsetting (false): Requires `canUnsetBagsChecked` permission
- Different permissions allow granular control over set vs unset operations

**For attendance:**
- Setting (true): Requires `canUpdateAttendance` permission
- Unsetting (false): Requires `canUnsetAttendance` permission

**For receivedFood:**
- Setting (true): Requires `canUpdateFoodReceived` permission
- Unsetting (false): Requires `canUnsetFoodReceived` permission

**For diet and allergens:**
- Updating: Requires `canUpdateField` permission with field name

**Notes:**
- Only accepts NFC UUIDs, not numeric user IDs
- Frozen users cannot be updated
- Only updates approved users
- Field-level permission checks (different permissions for set vs unset)
- Creates day_record if it doesn't exist for the current day
- Copies diet/allergens from profiles table when creating day_record
- Audit logs include before/after values
- Each field update creates a separate audit log entry
- Updates only affect current global day
- Denormalizes actor/target user info in audit logs for preservation

**UUID Validation:**
- Must be valid UUID format
- Validates using `isValidUUID()` function
- Rejects numeric user IDs (use actual UUID endpoint instead)

**Day Record Creation:**
When a day record doesn't exist for the current day:
1. Fetches diet and allergens from profiles table
2. Creates day_record with those defaults
3. Sets daily fields to values from request or false
4. Proceeds with update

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
- Initializes `scan_count` to 0
- Sets `last_scanned_at` to NULL
- Creates audit log entry (action: `nfc_link_create`)

**File:** `app/api/post/createNFC/route.ts`

**UUID Generation:**
- Uses `randomUUID()` from Node.js crypto module
- Generates v4 UUID (random)
- Format: `xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx`
- Globally unique

**Notes:**
- Only approved users can have NFC links created
- Cannot create NFC link for frozen users
- Each user can only have one NFC link
- UUID is globally unique
- Audit log includes generated UUID for reference
- NFC link enables scanning workflows

**NFC Link Table Structure:**
```sql
CREATE TABLE nfc_links (
  id SERIAL PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  uuid UUID NOT NULL UNIQUE,
  scan_count INTEGER DEFAULT 0,
  last_scanned_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW()
);
```

**Typical Workflow:**
1. Admin creates user (or user registers)
2. Admin approves user
3. Admin creates NFC link for user
4. UUID is generated and can be programmed to NFC tag
5. User scans NFC tag at event
6. System looks up user by UUID
7. Security marks attendance/bags/food as needed

---

## NFC Scanning Workflow

### Typical Scanning Flow

1. **Scan NFC Tag**
   - User taps NFC tag to scanning device
   - UUID is read from tag

2. **Lookup User**
   ```
   GET /api/get/users/[uuid]
   ```
   - Returns user information and current status
   - Increments scan count
   - Updates last scanned timestamp

3. **Display Status**
   - Show username, photo, role
   - Show current day's status (bags, attendance, food)
   - Show diet and allergen information

4. **Update Status**
   ```
   PATCH /api/patch/users/update/[uuid]
   {
     "attendance": true,
     "bagsChecked": true
   }
   ```
   - Mark attendance
   - Check bags if needed
   - Mark food received if at meal time

5. **Audit Trail**
   - Each scan creates audit log entry
   - Each status update creates audit log entries
   - Full audit trail for compliance

### Security Considerations

**UUID Exposure:**
- UUIDs are considered public (printed on badges)
- No sensitive information in UUID itself
- Scanning requires authentication
- Permissions control what can be updated

**Frozen Accounts:**
- Cannot update frozen users via NFC
- Scan still works (read-only)
- Alerts scanner that account is frozen

**Permission Levels:**
Different roles have different permissions:
- **Security:** Can mark attendance, check bags
- **Food Staff:** Can mark food received
- **Overseer:** Can do all of the above
- **Admin:** Full control

**Audit Logging:**
Every NFC interaction is logged:
- Who scanned
- When scanned
- What was updated
- IP address and user agent

---

## Common NFC Operations

### Check-In (Attendance)
```
PATCH /api/patch/users/update/[uuid]
{
  "attendance": true
}
```
Permission: `canUpdateAttendance`

### Check-Out
```
PATCH /api/patch/users/update/[uuid]
{
  "attendance": false
}
```
Permission: `canUnsetAttendance`

### Bag Check
```
PATCH /api/patch/users/update/[uuid]
{
  "bagsChecked": true
}
```
Permission: `canUpdateBagsChecked`

### Food Distribution
```
PATCH /api/patch/users/update/[uuid]
{
  "receivedFood": true
}
```
Permission: `canUpdateFoodReceived`

### Update Dietary Info
```
PATCH /api/patch/users/update/[uuid]
{
  "diet": "veg",
  "allergens": "Nuts, Dairy"
}
```
Permission: `canUpdateField`

---

## NFC Tag Requirements

**UUID Format:**
- Standard UUID v4 format
- 128-bit identifier
- Represented as hexadecimal string with hyphens

**Tag Specifications:**
- NFC Type 2 tags recommended (NTAG213/215/216)
- Minimum 144 bytes user memory
- Read/write capability
- ISO 14443A compatible

**Data Storage:**
- Store UUID only (not user data)
- Optionally lock tag after writing (read-only)
- Add NDEF record for easy reading

**Example NDEF Record:**
```
Type: URI
Payload: https://yourapp.com/scan/550e8400-e29b-41d4-a716-446655440001
```

---

## Error Handling

### Invalid UUID
```json
{
  "error": "Invalid UUID format"
}
```
**Cause:** UUID doesn't match expected format

**Solution:** Validate UUID format before sending request

### User Not Found
```json
{
  "error": "NFC link not found"
}
```
**Cause:** UUID not associated with any user or user not approved

**Solutions:**
- Check if user is approved
- Verify NFC link was created
- Check if UUID is correct

### Frozen Account
```json
{
  "error": "Cannot modify a frozen account"
}
```
**Cause:** Trying to update frozen user via NFC

**Solution:** Unfreeze account or use read-only mode

### Permission Denied
```json
{
  "error": "Forbidden: Cannot set attendance"
}
```
**Cause:** Current user doesn't have permission for action

**Solution:** Login with account that has required permissions

---

## Related Documentation

- [User Management API](%5BAPI's%5D%20Users.md)
- [Authentication API](%5BAPI's%5D%20Authentication.md)
- [Audit API](%5BAPI's%5D%20Audit.md)
