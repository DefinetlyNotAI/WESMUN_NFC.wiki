# Audit APIs

This document covers all audit logging API endpoints for tracking system actions and changes.

---

## GET /api/audit

Retrieves audit logs with optional filtering and pagination.

### Authentication

Required: Yes  
Required Permission: `canViewAuditLogs` OR Emergency Admin  
Allowed Roles: Emergency Admin only (other roles do not have `canViewAuditLogs` by default)

### Request

**Query Parameters:**

- `limit` (number, optional): Number of logs to return (1-500, default: 100)
- `offset` (number, optional): Number of logs to skip (default: 0)
- `action` (string, optional): Filter by specific action type
- `search` (string, optional): Search across multiple fields

### Response

**Success (200 OK):**

```json
{
  "logs": [
    {
      "id": 12345,
      "action": "profile_update_admin",
      "details": {
        "old_values": {
          "attendance": false,
          "bags_checked": false
        },
        "new_values": {
          "attendance": true,
          "bags_checked": true
        },
        "actor_name": "Admin User",
        "actor_email": "admin@wesmun.com",
        "target_name": "John Doe",
        "target_email": "john@example.com"
      },
      "ip_address": "192.168.1.100",
      "user_agent": "Mozilla/5.0...",
      "created_at": "2024-01-20T14:30:00Z",
      "actor": {
        "id": "actor-uuid",
        "name": "Admin User",
        "email": "admin@wesmun.com"
      },
      "target_user": {
        "id": "target-uuid",
        "name": "John Doe",
        "email": "john@example.com"
      }
    }
  ],
  "total": 1523
}
```

### Notes

- Only Emergency Admin can access audit logs
- Logs are sorted by `created_at` DESC (newest first)
- Search functionality covers actor, target user, action, and IP address fields

---

## DELETE /api/audit/[id]

Deletes a specific audit log entry.

### Authentication

Required: Yes  
Required: Emergency Admin only

### Request

**URL Parameters:**

- `id` (number, required): Audit log ID to delete

### Response

**Success (200 OK):**

```json
{
  "success": true,
  "deleted": 12345
}
```

### Notes

- Extremely restricted operation - Emergency Admin only
- Deletion is logged
    - Creates an `audit_log_delete` entry with details of the deleted log (tamper-evident)
    - The deletion log includes: deleted log ID, action type, actor name, target name, and timestamp
    - Use with caution - removes audit trail but action is recorded

---

## DELETE /api/audit/bulk-delete

Deletes multiple audit log entries at once.

### Authentication

Required: Yes  
Required: Emergency Admin only

### Request

**Body:**

```json
{
  "logIds": [
    12345,
    12346,
    12347
  ]
}
```

### Response

**Success (200 OK):**

```json
{
  "success": true,
  "deleted": 3,
  "logIds": [
    12345,
    12346,
    12347
  ]
}
```

### Notes

- Only numeric IDs are processed
- Non-existent IDs are silently skipped
- All deletions are logged
    - Creates an `audit_log_bulk_delete` entry with full details of all deleted logs (tamper-evident)
    - The deletion log includes: count, list of deleted log IDs, and details of each deleted log
    - Use with extreme caution

---

## Action Types

The system tracks these action types with **comprehensive details** including actor/target information and old/new
values:

### Authentication & Session Management

- `user_login` - User logged in (includes name, email, role, IP)
- `emergency_admin_login` - Emergency admin logged in (includes name, email, role, IP)
- `user_logout` - User logged out (includes name, email, IP, user agent)
- `user_register` - New user registered (includes email, name, approval status, IP)

### User Management

- `user_approved` - Admin approved pending user (includes actor/target names, emails)
- `user_rejected` - Admin rejected pending user (includes actor/target names, emails)
- `user_delete` - User account deleted (includes deleted user's name, email, role, actor details)
- `user_bulk_delete` - Bulk user deletion (includes list of all deleted users with details, count, actor)
- `create_data_only_user` - Data-only user created (includes user details, diet, allergens, NFC UUID, actor)
- `bulk_create_data_only_users` - Bulk data-only users created (includes list of created users, count, actor)

### Role & Permission Changes

- `role_update` - User role changed (includes **old role**, **new role**, actor/target names, emails)

### Profile Updates

- `profile_update` - Profile updated via NFC scan (includes **old values**, **new values**, UUID, actor/target details)
- `profile_update_admin` - Admin updated user profile (includes **old values**, **new values**, actor/target details)
- `profile_update_admin_bulk` - Bulk profile update (includes changes, actor details)
- `profile_create` - Profile created (includes initial values)

### NFC Operations

- `nfc_scan` - NFC link scanned (includes scanner, scanned user, UUID, IP)
- `nfc_link_create` - NFC link created (includes UUID, actor, target user details)

### Audit Log Management (Tamper-Evident)

- `audit_log_delete` - Single audit log deleted (includes deleted log details: ID, action, actor, target, timestamp)
- `audit_log_bulk_delete` - Multiple audit logs deleted (includes list of deleted logs with details, count)

---

## Enhanced Logging Details

**All changing actions now include:**

- **Actor Information**: Full name, email, and ID of person performing the action
- **Target Information**: Full name, email, and ID of affected user (where applicable)
- **Old Values**: Data before the change (for update operations)
- **New Values**: Data after the change (for update operations)
- **Metadata**: IP address, user agent, timestamp
- **Context**: Additional relevant information (e.g., UUID for NFC operations, count for bulk operations)

**Example of detailed log entry:**

```json
{
  "action": "role_update",
  "details": {
    "old_role": "user",
    "new_role": "security",
    "actor_name": "Admin User",
    "actor_email": "admin@wesmun.com",
    "target_name": "John Smith",
    "target_email": "john@wesmun.com"
  },
  "ip_address": "192.168.1.100",
  "created_at": "2026-01-01T10:00:00Z"
}
```

---

## Code Examples

### Get Audit Logs

```javascript
const response = await fetch('/api/audit?limit=50&offset=0', {
    credentials: 'include',
});
const data = await response.json();
console.log('Logs:', data.logs);
console.log('Total:', data.total);
```

### Search Audit Logs

```javascript
const response = await fetch(
    '/api/audit?search=john@example.com&limit=50',
    {credentials: 'include'}
);
const data = await response.json();
```

### Delete Audit Log

```javascript
await fetch(`/api/audit/${logId}`, {
    method: 'DELETE',
    credentials: 'include',
});
```

