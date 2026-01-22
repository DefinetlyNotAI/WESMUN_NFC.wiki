# Audit APIs

This document covers all audit log API endpoints.

---

## Table of Contents

1. [GET /api/get/audit](#get-apigetaudit) - Get audit logs
2. [DELETE /api/delete/audit/[id]](#delete-apideleteauditid) - Delete single audit log
3. [DELETE /api/delete/audit/bulk](#delete-apideleteauditbulk) - Bulk delete audit logs

---

## GET /api/get/audit

Retrieves audit logs with filtering and pagination.

### Authentication

- **Required:** Yes
- **Required Permission:** `canViewAuditLogs`
- **Permission Dependencies:** None

### Request

**Headers:**

```
Cookie: session_token=<token>
```

**Query Parameters:**

- `limit` (number, optional): Results per page (1-500, default: 100)
- `offset` (number, optional): Skip N results (default: 0)
- `action` (string, optional): Filter by action type
- `search` (string, optional): Search in actor/target names, emails, action, or IP address

### Response

**Success (200 OK):**

```json
{
  "logs": [ "/* audit log objects */" ],
  "total": 1523
}
```

**Error (400 Bad Request):**

```json
{
  "error": "Invalid limit parameter"
}
```

**Error (401 Unauthorized):**

```json
{
  "error": "Unauthorized"
}
```

**Error (403 Forbidden):**

```json
{
  "error": "Forbidden"
}
```

### Implementation Details

- **File:** `app/api/get/audit/route.ts`
- **Permission Check:** `hasPermission(user.role, "canViewAuditLogs")`
- **Sorting:** By `created_at DESC` (newest first)
- **Search:** ILIKE search across actor name/email, target name/email, action, and IP
- **Joins:** Left joins with users table for actor and target user details

### Audit Log Actions

Common action types:

- `nfc_scan` - NFC card scanned
- `profile_update` - User updated own profile
- `profile_update_admin` - Admin updated user profile
- `profile_update_admin_bulk` - Bulk profile update
- `role_update` - User role changed
- `user_approved` - User approved
- `user_rejected` - User rejected
- `user_delete` - User deleted
- `user_frozen` - User account frozen
- `user_unfrozen` - User account unfrozen
- `nfc_link_create` - NFC link created
- `update_global_day_state` - Global day changed
- `emergency_admin_login` - Emergency admin logged in

### Notes

- Actor and target user info includes name and email at time of action
- If user was deleted, denormalized name/email preserved in audit log
- IP address and user agent logged for security tracking
- Details field contains action-specific metadata (JSON)
- Maximum limit is 500 to prevent performance issues

---

## DELETE /api/delete/audit/[id]

Deletes a single audit log entry.

### Authentication

- **Required:** Yes
- **Required Permission:** `canModifyAuditLogs`
- **Permission Dependencies:** Requires `canViewAuditLogs`
- **CSRF Protection:** Required (implied via DELETE method)

### Request

**Headers:**

```
Cookie: session_token=<token>
X-CSRF-Token: <csrf-token>
```

**URL Parameters:**

- `id` (string, required): Audit log ID

### Response

**Success (200 OK):**

```json
{
  "success": true
}
```

**Error (401 Unauthorized):**

```json
{
  "error": "Unauthorized"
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
  "error": "Audit log not found"
}
```

### Implementation Details

- **File:** `app/api/delete/audit/[id]/route.ts`
- **Permission Check:** `hasPermission(user.role, "canModifyAuditLogs")`
- **Audit Log:** Creates new audit entry for the deletion itself
- **Action:** Permanent deletion from database

### Notes

- **WARNING:** No role currently has `canModifyAuditLogs` by default
- This permission is reserved for future use or emergency scenarios
- Audit log immutability is recommended for security compliance
- Deleting an audit log creates a new audit log documenting the deletion

---

## DELETE /api/delete/audit/bulk

Deletes multiple audit log entries.

### Authentication

- **Required:** Yes
- **Required Permission:** `canModifyAuditLogs`
- **Permission Dependencies:** Requires `canViewAuditLogs`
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
  "logIds": [123, 456, 789]
}
```

**Fields:**

- `logIds` (number[], required): Array of audit log IDs to delete

### Response

**Success (200 OK):**

```json
{
  "success": true,
  "deleted": 3
}
```

**Error (400 Bad Request) - Invalid IDs:**

```json
{
  "error": "Invalid log IDs"
}
```

**Error (400 Bad Request) - No Valid IDs:**

```json
{
  "error": "No valid log IDs provided"
}
```

**Error (401 Unauthorized):**

```json
{
  "error": "Unauthorized"
}
```

**Error (403 Forbidden):**

```json
{
  "error": "Forbidden"
}
```

### Implementation Details

- **File:** `app/api/delete/audit/bulk/route.ts`
- **Permission Check:** `hasPermission(user.role, "canModifyAuditLogs")`
- **CSRF:** Required via `validateCsrfFromRequest()`
- **Validation:** Filters out non-numeric IDs
- **Audit Log:** Creates single entry documenting bulk deletion
- **Details:** Includes count and list of deleted log IDs

### Notes

- Validates all IDs are numbers
- Ignores invalid IDs (non-numeric)
- Returns count of actually deleted logs
- Creates audit trail of the deletion
- Transaction-safe operation

---

## Permission Requirements Summary

| Endpoint                        | Permission           | Dependencies       | CSRF |
|---------------------------------|----------------------|--------------------|------|
| `GET /api/get/audit`            | `canViewAuditLogs`   | None               | No   |
| `DELETE /api/delete/audit/[id]` | `canModifyAuditLogs` | `canViewAuditLogs` | Yes  |
| `DELETE /api/delete/audit/bulk` | `canModifyAuditLogs` | `canViewAuditLogs` | Yes  |

**IMPORTANT:** By default, **no role** has `canModifyAuditLogs` permission. This is intentional to maintain audit log
immutability for security and compliance.

---

## Audit Log Schema

### Fields

- **id** (integer): Auto-incrementing primary key
- **action** (string): Type of action performed
- **actor_id** (uuid, nullable): User who performed the action
- **actor_name** (string, nullable): Actor's name at time of action (denormalized)
- **actor_email** (string, nullable): Actor's email at time of action (denormalized)
- **target_user_id** (uuid, nullable): User who was affected by the action
- **target_user_name** (string, nullable): Target's name at time of action (denormalized)
- **target_user_email** (string, nullable): Target's email at time of action (denormalized)
- **details** (jsonb, nullable): Action-specific metadata
- **ip_address** (inet, nullable): IP address of the actor
- **user_agent** (text, nullable): User agent string
- **created_at** (timestamp): When the action occurred

### Denormalization

Actor and target usernames/emails are **denormalized** (stored directly in audit_logs):

- Preserves historical data even if users are deleted
- Allows searching without joining users table
- Provides accurate audit trail at time of action
- Prevents data loss from user modifications

### Details Field Examples

**NFC Scan:**

```json
{
  "uuid": "kptfal4nobb-esj3nkod5g"
}
```

**Role Update:**

```json
{
  "oldRole": "user",
  "newRole": "security",
  "targetEmail": "user@wesmun.com"
}
```

**Global Day State Update:**

```json
{
  "previousDay": "day1",
  "newDay": "day2"
}
```

**Bulk Delete Audit Logs:**

```json
{
  "logIds": [123, 456, 789],
  "count": 3
}
```

---

## Security and Compliance

### Immutability

Audit logs are designed to be **immutable** by default:

- No role has `canModifyAuditLogs` by default
- UI shows delete buttons only to users with permission
- Even with permission, deletions create new audit entries
- Recommended to never grant modification permissions in production

### Retention

- No automatic deletion or archiving
- All logs preserved indefinitely by default
- Manual cleanup requires `canModifyAuditLogs` permission
- Consider implementing automated archiving for long-term storage

### Privacy Considerations

- IP addresses logged for security monitoring
- User agents logged for device tracking
- Personal data (names, emails) denormalized
- Consider GDPR implications for EU users
- Implement data retention policies as needed

### Audit Trail of Audit Modifications

When audit logs are deleted:

1. Original logs are removed from database
2. New audit log created with action `audit_log_delete`
3. Details include list of deleted log IDs
4. Actor information preserved
5. Cannot be avoided or bypassed

This ensures a complete audit trail even when logs are modified.

---

## Best Practices

### For Viewing Audit Logs

1. **Use pagination:** Don't fetch all logs at once
2. **Filter by action:** Narrow down to specific event types
3. **Search wisely:** Use specific search terms to reduce results
4. **Monitor regularly:** Check for suspicious activity patterns
5. **Export periodically:** Keep offline backups for compliance

### For Audit Log Integrity

1. **Never grant `canModifyAuditLogs`** except in emergencies
2. **Review any modifications:** Investigate why logs were deleted
3. **Keep backups:** Database-level backups for disaster recovery
4. **Monitor deletions:** Alert when audit_log_delete actions occur
5. **Implement retention:** Archive old logs instead of deleting

### For Security Monitoring

Look for patterns indicating security issues:

- Repeated failed login attempts (not in audit logs, check auth logs)
- Unusual NFC scan patterns (many scans by non-security users)
- Unauthorized role changes
- Bulk operations at unusual times
- Access from unusual IP addresses

