# Audit API

This document describes audit log management API endpoints.

---

## Table of Contents

- [Audit Log Retrieval](#audit-log-retrieval)
  - [GET /api/get/audit](#get-apigetaudit)
- [Audit Log Deletion](#audit-log-deletion)
  - [DELETE /api/delete/audit/[id]](#delete-apideleteauditid)
  - [DELETE /api/delete/audit/bulk](#delete-apideleteauditbulk)

---

## Audit Log Retrieval

### GET /api/get/audit

Retrieves audit logs with optional filtering and pagination.

**Endpoint:** `GET /api/get/audit`

**Authentication Required:** Yes

**CSRF Token Required:** No

**Permissions Required:** `canViewAuditLogs`

**Query Parameters:**

| Parameter | Type   | Required | Description                                                     |
|-----------|--------|----------|-----------------------------------------------------------------|
| limit     | number | No       | Number of logs to return (1-500). Default: 100                  |
| offset    | number | No       | Number of logs to skip. Default: 0                              |
| action    | string | No       | Filter by specific action type                                  |
| search    | string | No       | Search across actor/target names, emails, actions, IP addresses |

**Success Response (200 OK):**
```json
{
  "logs": [
    {
      "id": 12345,
      "action": "user_login",
      "details": {
        "email": "user@example.com",
        "success": true
      },
      "ip_address": "192.168.1.1",
      "user_agent": "Mozilla/5.0...",
      "created_at": "2026-01-02T10:00:00.000Z",
      "actor": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "name": "John Doe",
        "email": "john@example.com"
      },
      "target_user": {
        "id": "550e8400-e29b-41d4-a716-446655440001",
        "name": "Jane Doe",
        "email": "jane@example.com"
      }
    }
  ],
  "total": 1523
}
```

**Response Schema:**

**logs[] fields:**

| Field       | Type           | Description                                                         |
|-------------|----------------|---------------------------------------------------------------------|
| id          | number         | Audit log unique identifier                                         |
| action      | string         | Action type (e.g., `user_login`, `user_approved`, `set_attendance`) |
| details     | object         | Additional details about the action (varies by action type)         |
| ip_address  | string \| null | IP address of actor                                                 |
| user_agent  | string \| null | User agent of actor                                                 |
| created_at  | string         | ISO timestamp when action occurred                                  |
| actor       | object \| null | User who performed the action                                       |
| target_user | object \| null | User who was affected by the action                                 |

**actor/target_user fields:**

| Field | Type           | Description                                            |
|-------|----------------|--------------------------------------------------------|
| id    | string \| null | User ID                                                |
| name  | string \| null | User name (may be denormalized value if user deleted)  |
| email | string \| null | User email (may be denormalized value if user deleted) |

**Error Responses:**

| Status Code | Response                                | Description              |
|-------------|-----------------------------------------|--------------------------|
| 400         | `{"error": "Invalid limit parameter"}`  | Limit not in range 1-500 |
| 400         | `{"error": "Invalid offset parameter"}` | Offset < 0               |
| 401         | `{"error": "Unauthorized"}`             | Not authenticated        |
| 403         | `{"error": "Forbidden"}`                | Insufficient permissions |
| 500         | `{"error": "Internal server error"}`    | Server error             |

**File:** `app/api/get/audit/route.ts`

**Common Action Types:**
- `user_login` - User logged in
- `user_logout` - User logged out
- `user_create` - User created
- `user_delete` - User deleted
- `user_bulk_delete` - Multiple users deleted
- `user_approved` - User approved
- `user_rejected` - User rejected
- `user_frozen` - User frozen
- `user_unfrozen` - User unfrozen
- `role_update` - User role changed
- `set_attendance` - Attendance marked
- `unset_attendance` - Attendance unmarked
- `set_bags_checked` - Bags checked marked
- `unset_bags_checked` - Bags checked unmarked
- `set_food_received` - Food received marked
- `unset_food_received` - Food received unmarked
- `nfc_scan` - NFC scanned
- `nfc_link_create` - NFC link created
- `update_global_day_state` - Global day changed
- `alert_acknowledged` - Alert acknowledged
- `alert_resolved` - Alert resolved
- `alert_dismissed` - Alert dismissed
- `audit_log_delete` - Audit log deleted
- `audit_log_bulk_delete` - Multiple audit logs deleted
- `rate_limited_registration` - Registration rate limited

**Search Functionality:**
The search parameter performs case-insensitive partial matching across:
- Actor name (including denormalized values)
- Actor email (including denormalized values)
- Target username (including denormalized values)
- Target user email (including denormalized values)
- Action type
- IP address

**Pagination:**
- Use `limit` and `offset` for pagination
- `total` field indicates total matching records
- Default limit is 100, maximum is 500

**Notes:**
- Logs are ordered by `created_at DESC` (most recent first)
- Actor/target user info includes denormalized values (preserved even if user deleted)
- Falls back to denormalized values if user lookup fails (user deleted)
- Dates are serialized as ISO strings
- Search is case-insensitive
- Action filter is exact match

---

## Audit Log Deletion

### DELETE /api/delete/audit/[id]

Deletes a single audit log entry. Emergency admin only.

**Endpoint:** `DELETE /api/delete/audit/[id]`

**Authentication Required:** Yes

**CSRF Token Required:** Yes

**Permissions Required:** `canModifyAuditLogs` (emergency admin only)

**Path Parameters:**

| Parameter | Type   | Required | Description            |
|-----------|--------|----------|------------------------|
| id        | string | Yes      | Audit log ID to delete |

**Success Response (200 OK):**
```json
{
  "success": true,
  "deleted": 12345
}
```

**Response Schema:**

| Field   | Type    | Description             |
|---------|---------|-------------------------|
| success | boolean | Always true on success  |
| deleted | number  | ID of deleted audit log |

**Error Responses:**

| Status Code | Response                                                              | Description              |
|-------------|-----------------------------------------------------------------------|--------------------------|
| 400         | `{"error": "Invalid log ID"}`                                         | ID is not a number       |
| 401         | `{"error": "Unauthorized"}`                                           | Not authenticated        |
| 403         | `{"error": "Forbidden - only emergency admin can delete audit logs"}` | Insufficient permissions |
| 403         | `{"error": "Invalid CSRF token"}`                                     | CSRF validation failed   |
| 404         | `{"error": "Log not found"}`                                          | Audit log does not exist |
| 500         | `{"error": "Internal server error"}`                                  | Server error             |

**Side Effects:**
- Deletes audit log from database
- Creates new audit log entry for the deletion (action: `audit_log_delete`)
- New audit log includes details of deleted log

**File:** `app/api/delete/audit/[id]/route.ts`

**Notes:**
- Only emergency admin can delete audit logs (highest privilege level)
- Permission checked via `canModifyAuditLogs` with name and email validation
- Deletion is itself logged (audit trail of audit trail)
- Deleted log details are preserved in the deletion audit entry
- Use with extreme caution - audit logs are critical for security

**Audit Log Details Preserved:**
The deletion creates a new audit log with:
- `deleted_log_id` - ID of deleted log
- `deleted_log` - Full details of deleted log including:
  - `id` - Log ID
  - `action` - Action type
  - `actor_name` - Actor name
  - `target_user_name` - Target username
  - `created_at` - When action occurred
- `actor_name` - Who deleted the log
- `actor_email` - Email of who deleted the log

---

### DELETE /api/delete/audit/bulk

Deletes multiple audit logs at once. Emergency admin only.

**Endpoint:** `DELETE /api/delete/audit/bulk`

**Authentication Required:** Yes

**CSRF Token Required:** Yes

**Permissions Required:** `canModifyAuditLogs` (emergency admin only)

**Request Body:**
```json
{
  "logIds": [12345, 12346, 12347]
}
```

**Request Body Schema:**

| Field  | Type  | Required | Description                      |
|--------|-------|----------|----------------------------------|
| logIds | array | Yes      | Array of audit log IDs to delete |

**Success Response (200 OK):**
```json
{
  "success": true,
  "deleted": 3,
  "logIds": [12345, 12346, 12347]
}
```

**Response Schema:**

| Field   | Type    | Description            |
|---------|---------|------------------------|
| success | boolean | Always true on success |
| deleted | number  | Number of logs deleted |
| logIds  | array   | IDs of deleted logs    |

**Error Responses:**

| Status Code | Response                                                              | Description                       |
|-------------|-----------------------------------------------------------------------|-----------------------------------|
| 400         | `{"error": "Invalid log IDs"}`                                        | logIds not an array or empty      |
| 400         | `{"error": "No valid log IDs provided"}`                              | All IDs are invalid (not numbers) |
| 401         | `{"error": "Unauthorized"}`                                           | Not authenticated                 |
| 403         | `{"error": "Forbidden - only emergency admin can delete audit logs"}` | Insufficient permissions          |
| 403         | `{"error": "Invalid CSRF token"}`                                     | CSRF validation failed            |
| 500         | `{"error": "Internal server error"}`                                  | Server error                      |

**Side Effects:**
- Deletes all specified audit logs from database
- Creates new audit log entry for the bulk deletion (action: `audit_log_bulk_delete`)
- New audit log includes count and details of all deleted logs

**File:** `app/api/delete/audit/bulk/route.ts`

**Validation:**
- Filters out non-numeric IDs before processing
- Only processes valid numeric IDs
- Returns error if no valid IDs after filtering

**Notes:**
- Only emergency admin can delete audit logs
- Permission checked via `canModifyAuditLogs` with name and email validation
- Deletion is itself logged with full details
- Deleted log details are preserved in the deletion audit entry
- Use with extreme caution - audit logs are critical for security
- Processes all valid IDs, ignoring invalid ones

**Audit Log Details Preserved:**
The bulk deletion creates a new audit log with:
- `count` - Number of logs deleted
- `deleted_log_ids` - Array of deleted log IDs
- `deleted_logs` - Array of deleted log details including:
  - `id` - Log ID
  - `action` - Action type
  - `actor_name` - Actor name
  - `target_user_name` - Target username
  - `created_at` - When action occurred
- `actor_name` - Who deleted the logs
- `actor_email` - Email of who deleted the logs

---

## Audit Log Actions Reference

### User Management Actions
- `user_create` - New user created (via registration or admin creation)
- `data_only_user_create` - Data-only user created (no password)
- `user_delete` - User deleted
- `user_bulk_delete` - Multiple users deleted
- `user_approved` - User registration approved
- `user_rejected` - User registration rejected
- `user_frozen` - User account frozen
- `user_unfrozen` - User account unfrozen
- `role_update` - User role changed

### Authentication Actions
- `user_login` - User logged in
- `user_logout` - User logged out
- `rate_limited_registration` - Registration attempt rate limited

### Profile Update Actions
- `profile_update` - User profile updated
- `bulk_profile_update` - Multiple user profiles updated
- `set_attendance` - Attendance marked
- `unset_attendance` - Attendance unmarked
- `set_bags_checked` - Bags checked marked
- `unset_bags_checked` - Bags checked unmarked
- `set_food_received` - Food received marked
- `unset_food_received` - Food received unmarked

### NFC Actions
- `nfc_scan` - NFC tag scanned
- `nfc_link_create` - NFC link created for user

### System Actions
- `update_global_day_state` - Global day state changed

### Alert Actions
- `alert_acknowledged` - Admin alert acknowledged
- `alert_resolved` - Admin alert resolved
- `alert_dismissed` - Admin alert dismissed

### Audit Log Actions
- `audit_log_delete` - Audit log deleted
- `audit_log_bulk_delete` - Multiple audit logs deleted

---

## Permission Requirements

| Endpoint                        | Permission           | Notes                 |
|---------------------------------|----------------------|-----------------------|
| `GET /api/get/audit`            | `canViewAuditLogs`   | Most admins have this |
| `DELETE /api/delete/audit/[id]` | `canModifyAuditLogs` | Emergency admin only  |
| `DELETE /api/delete/audit/bulk` | `canModifyAuditLogs` | Emergency admin only  |

**Emergency Admin Check:**
The `canModifyAuditLogs` permission requires:
- User role with the permission flag
- AND user's name matches `NEXT_PUBLIC_EMERGENCY_ADMIN_NAME`
- AND user's email matches `NEXT_PUBLIC_EMERGENCY_ADMIN_EMAIL`

This ensures only the designated emergency admin can modify audit logs.

---

## Security Considerations

### Audit Log Integrity
- Audit logs are immutable except by emergency admin
- All deletions are themselves logged
- Deleted log details are preserved in deletion audit entries
- Critical for compliance and security investigations

### Denormalized Data
- Actor and target usernames/emails are denormalized at creation
- Ensures audit trail remains even if users are deleted
- Preserves historical data for compliance

### Access Control
- Only users with `canViewAuditLogs` can view logs
- Only emergency admin can delete logs
- Deletion requires both permission and identity verification

### Rate Limiting
- Audit logs record rate-limited attempts
- Helps identify potential abuse or attacks
- Includes IP address and user agent for investigation

---

## Related Documentation

- [User Management API](%5BAPI's%5D%20Users.md)
- [Authentication API](%5BAPI's%5D%20Authentication.md)
- [Admin API](%5BAPI's%5D%20Admin.md)
- [Statistics & Alerts API](%5BAPI's%5D%20Statistics%20&%20Alerts.md)
