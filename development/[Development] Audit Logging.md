# Audit Logging System

This document provides a comprehensive overview of the audit logging system in WESMUN NFC.

---

## Overview

The WESMUN NFC system implements **comprehensive audit logging** for all changing actions. Every modification, creation,
deletion, and sensitive operation is logged with detailed metadata including:

- **Actor Information** - Who performed the action (name, email, ID)
- **Target Information** - Who was affected (name, email, ID)
- **Old Values** - Data before the change
- **New Values** - Data after the change
- **Metadata** - IP address, user agent, timestamp
- **Context** - Additional relevant information (UUID, count, etc.)

---

## Design Principles

### 1. Comprehensive Coverage

**Every changing action is logged** - no exceptions. This includes:

- User management (create, update, delete)
- Profile modifications
- Role changes
- Authentication events
- NFC operations
- Even audit log deletions (tamper-evident)

### 2. Detailed Metadata

Each log entry captures:

- **Who** - Full actor details (not just ID)
- **What** - Both old and new values for updates
- **When** - Precise timestamp
- **Where** - IP address of request
- **How** - User agent/browser information
- **On Whom** - Full target user details

### 3. Tamper Evidence

Deletion of audit logs is itself logged, creating a tamper-evident system where attempts to hide actions are recorded.

### 4. Human Readable

Logs include names and emails, not just IDs, making them immediately understandable without cross-referencing.

---

## Logged Actions

### Authentication & Session Management

| Action                  | Trigger                 | Details Captured                 |
|-------------------------|-------------------------|----------------------------------|
| `user_login`            | User logs in            | Name, email, role, IP            |
| `emergency_admin_login` | Emergency admin logs in | Name, email, role, IP            |
| `user_logout`           | User logs out           | Name, email, IP, user agent      |
| `user_register`         | New user registers      | Email, name, approval status, IP |

**Example:**

```json
{
  "action": "user_login",
  "actor_id": "user-123",
  "actor_name": "John Doe",
  "actor_email": "john@wesmun.com",
  "details": {
    "email": "john@wesmun.com",
    "name": "John Doe",
    "role": "security"
  },
  "ip_address": "192.168.1.100",
  "created_at": "2026-01-01T10:00:00Z"
}
```

---

### User Management

| Action                        | Trigger                          | Details Captured                                |
|-------------------------------|----------------------------------|-------------------------------------------------|
| `user_approved`               | Admin approves pending user      | Actor/target names, emails, status              |
| `user_rejected`               | Admin rejects pending user       | Actor/target names, emails, status              |
| `user_delete`                 | User deleted                     | Deleted user's name, email, role, actor details |
| `user_bulk_delete`            | Multiple users deleted           | List of all deleted users, count, actor         |
| `create_data_only_user`       | Data-only user created           | User details, diet, allergens, NFC UUID, actor  |
| `bulk_create_data_only_users` | Multiple data-only users created | List of created users, count, actor             |

**Example - User Deletion:**

```json
{
  "action": "user_delete",
  "actor_id": "admin-456",
  "actor_name": "Admin User",
  "actor_email": "admin@wesmun.com",
  "target_user_id": "user-789",
  "target_user_name": "Jane Delegate",
  "target_user_email": "jane@example.com",
  "details": {
    "target_name": "Jane Delegate",
    "target_email": "jane@example.com",
    "target_role": "user",
    "actor_name": "Admin User",
    "actor_email": "admin@wesmun.com"
  },
  "ip_address": "192.168.1.10",
  "created_at": "2026-01-01T11:00:00Z"
}
```

**Example - Bulk Deletion:**

```json
{
  "action": "user_bulk_delete",
  "actor_id": "admin-456",
  "details": {
    "bulk": true,
    "count": 3,
    "deleted_users": [
      {
        "id": "user-1",
        "name": "User One",
        "email": "user1@example.com",
        "role": "user"
      },
      {
        "id": "user-2",
        "name": "User Two",
        "email": "user2@example.com",
        "role": "user"
      },
      {
        "id": "user-3",
        "name": "User Three",
        "email": "user3@example.com",
        "role": "user"
      }
    ],
    "actor_name": "Admin User",
    "actor_email": "admin@wesmun.com"
  },
  "created_at": "2026-01-01T12:00:00Z"
}
```

**Example - User Freeze:**

```json
{
  "action": "user_frozen",
  "actor_id": "admin-456",
  "actor_name": "Admin User",
  "actor_email": "admin@wesmun.com",
  "target_user_id": "user-789",
  "target_user_name": "Security Member",
  "target_user_email": "security@wesmun.com",
  "details": {
    "target_name": "Security Member",
    "target_email": "security@wesmun.com",
    "target_role": "security",
    "actor_name": "Admin User",
    "actor_email": "admin@wesmun.com",
    "previous_status": false,
    "new_status": true
  },
  "ip_address": "192.168.1.10",
  "created_at": "2026-01-23T10:30:00Z"
}
```

---

### Role & Permission Changes

| Action        | Trigger           | Details Captured                                 |
|---------------|-------------------|--------------------------------------------------|
| `role_update` | User role changed | **Old role**, **new role**, actor/target details |

**Example:**

```json
{
  "action": "role_update",
  "actor_id": "admin-456",
  "target_user_id": "user-789",
  "details": {
    "old_role": "user",
    "new_role": "security",
    "actor_name": "Admin User",
    "actor_email": "admin@wesmun.com",
    "target_name": "John Smith",
    "target_email": "john@wesmun.com"
  },
  "ip_address": "192.168.1.10",
  "created_at": "2026-01-01T13:00:00Z"
}
```

---

### Profile Updates

| Action                      | Trigger                      | Details Captured                                           |
|-----------------------------|------------------------------|------------------------------------------------------------|
| `profile_update`            | Profile updated via NFC scan | **Old values**, **new values**, UUID, actor/target details |
| `profile_update_admin`      | Admin updated user profile   | **Old values**, **new values**, actor/target details       |
| `profile_update_admin_bulk` | Bulk profile update          | Changes, actor details                                     |
| `profile_create`            | Profile created              | Initial values                                             |

**Example - Profile Update:**

```json
{
  "action": "profile_update_admin",
  "actor_id": "security-123",
  "target_user_id": "user-789",
  "details": {
    "old_values": {
      "attendance": false,
      "bags_checked": false,
      "received_food": false
    },
    "new_values": {
      "attendance": true,
      "bags_checked": true,
      "received_food": false
    },
    "actor_name": "Security Officer",
    "actor_email": "security@wesmun.com",
    "target_name": "Jane Delegate",
    "target_email": "jane@example.com"
  },
  "ip_address": "192.168.1.50",
  "created_at": "2026-01-01T14:00:00Z"
}
```

---

### NFC Operations

| Action            | Trigger          | Details Captured                 |
|-------------------|------------------|----------------------------------|
| `nfc_scan`        | NFC tag scanned  | Scanner, scanned user, UUID, IP  |
| `nfc_link_create` | NFC link created | UUID, actor, target user details |

**Example - NFC Scan:**

```json
{
  "action": "nfc_scan",
  "actor_id": "security-123",
  "target_user_id": "user-789",
  "details": {
    "uuid": "kptfal4nobb-esj3nkod5g"
  },
  "ip_address": "192.168.1.50",
  "user_agent": "Mozilla/5.0...",
  "created_at": "2026-01-01T15:00:00Z"
}
```

---

### Audit Log Management (Tamper-Evident)

| Action                  | Trigger                     | Details Captured                                          |
|-------------------------|-----------------------------|-----------------------------------------------------------|
| `audit_log_delete`      | Single audit log deleted    | Deleted log details: ID, action, actor, target, timestamp |
| `audit_log_bulk_delete` | Multiple audit logs deleted | List of deleted logs, count                               |

**Example:**

```json
{
  "action": "audit_log_delete",
  "actor_id": "emergency-admin",
  "details": {
    "deleted_log_id": 12345,
    "deleted_log": {
      "id": 12345,
      "action": "user_login",
      "actor_name": "Some User",
      "target_user_name": "Some User",
      "created_at": "2026-01-01T10:00:00Z"
    },
    "actor_name": "Emergency Admin",
    "actor_email": "admin@system"
  },
  "ip_address": "192.168.1.1",
  "created_at": "2026-01-01T16:00:00Z"
}
```

---

## Database Schema

### Audit Logs Table

```sql
CREATE TABLE audit_logs
(
    id                SERIAL PRIMARY KEY,
    actor_id          UUID         REFERENCES users (id) ON DELETE SET NULL,
    target_user_id    UUID         REFERENCES users (id) ON DELETE SET NULL,
    action            VARCHAR(100) NOT NULL,
    details           JSONB,
    ip_address        VARCHAR(50),
    user_agent        TEXT,
    actor_name        VARCHAR(255),
    actor_email       VARCHAR(255),
    target_user_name  VARCHAR(255),
    target_user_email VARCHAR(255),
    created_at        TIMESTAMP DEFAULT NOW()
);
```

### Key Fields

- **id**: Auto-incrementing primary key
- **actor_id**: UUID of user performing action (nullable for system actions)
- **target_user_id**: UUID of affected user (nullable for non-user actions)
- **action**: Action type (see Action Types above)
- **details**: JSON object with additional details (old/new values, etc.)
- **ip_address**: IP address of request
- **user_agent**: Browser/client information
- **actor_name**: Cached actor name (for queries even if user deleted)
- **actor_email**: Cached actor email
- **target_user_name**: Cached target name
- **target_user_email**: Cached target email
- **created_at**: Timestamp of action

---

## Querying Audit Logs

### Common Queries

**1. Find all actions by a specific user:**

```sql
SELECT *
FROM audit_logs
WHERE actor_name = 'John Doe'
ORDER BY created_at DESC;
```

**2. Find all changes to a specific user:**

```sql
SELECT *
FROM audit_logs
WHERE target_user_name = 'Jane Delegate'
ORDER BY created_at DESC;
```

**3. Find all profile updates:**

```sql
SELECT *
FROM audit_logs
WHERE action IN ('profile_update', 'profile_update_admin')
ORDER BY created_at DESC;
```

**4. Find all role changes:**

```sql
SELECT actor_name,
       target_user_name,
       details ->> 'old_role' as old_role,
       details ->> 'new_role' as new_role,
       created_at
FROM audit_logs
WHERE action = 'role_update'
ORDER BY created_at DESC;
```

**5. Find all deletions:**

```sql
SELECT *
FROM audit_logs
WHERE action LIKE '%delete%'
ORDER BY created_at DESC;
```

**6. Audit log tampering attempts:**

```sql
SELECT *
FROM audit_logs
WHERE action IN ('audit_log_delete', 'audit_log_bulk_delete')
ORDER BY created_at DESC;
```

---

## Security Features

### 1. Tamper Evidence

Deletion of audit logs is logged, creating an immutable trail of who tried to hide what.

### 2. Comprehensive Tracking

All changing actions logged - no gaps in the audit trail.

### 3. Old Value Preservation

Before-and-after snapshots allow reconstruction of any change.

### 4. Actor Attribution

Clear record of who performed each action, cannot be denied.

### 5. IP Tracking

Source IP addresses help identify suspicious patterns or compromised accounts.

### 6. Cached Names

Names and emails cached in audit log, remain visible even if user is deleted.

---

## Compliance & Best Practices

### For Compliance

- **Data Retention**: Define retention policies for audit logs
- **Regular Review**: Periodically review logs for suspicious activity
- **Access Control**: Limit who can view/delete audit logs (Emergency Admin only)
- **Backup**: Regularly backup audit logs to separate secure storage
- **Monitoring**: Set up alerts for sensitive actions (role changes, deletions, etc.)

### For Operations

- **Investigation**: Use audit logs to investigate incidents
- **Accountability**: Clear attribution for all actions
- **Forensics**: Reconstruct timeline of events
- **Training**: Review logs to identify process improvements

### For Security

- **Anomaly Detection**: Look for unusual patterns (bulk deletions, off-hours access)
- **Insider Threat**: Monitor privileged user actions
- **Compliance Audits**: Provide evidence of proper controls
- **Incident Response**: Critical data for security investigations

---

## API Access

See **[[API's] Audit](../api/%5BAPI's%5D%20Audit.md)** for API endpoints to query and manage audit logs.

**Quick Reference:**

- `GET /api/audit` - Retrieve audit logs with filtering
- `DELETE /api/audit/[id]` - Delete single log (logged!)
- `DELETE /api/audit/bulk-delete` - Delete multiple logs (logged!)

---

## Limitations & Considerations

### What's NOT Logged

- **Read operations** - Viewing data (except NFC scans)
- **Failed attempts** - Login failures (tracked separately via rate limiting)
- **System operations** - Automated background tasks

### Performance

- Audit logging is non-blocking - failures don't prevent operations
- Async where possible to minimize latency
- Indexed on key fields (actor_id, target_user_id, action, created_at)

### Privacy

- IP addresses are PII - handle according to privacy policy
- User agents may reveal device information

---

## Changelog

**2026-01-01** - Enhanced audit logging implementation

- Added old/new value tracking for all updates
- Added actor/target name and email caching
- Added tamper-evident logging for audit log deletions
- Added comprehensive logging for all previously unlogged actions
- Enhanced all existing logs with detailed metadata

---

## Related Documentation

- [[API's] Audit](../api/%5BAPI's%5D%20Audit.md) - Audit API endpoints
- [[API's] Users](../api/%5BAPI's%5D%20Users.md) - User management APIs
- [[Development] Security](../development/%5BDevelopment%5D%20Security.md) - Security best practices
- [[Development] Permissions & Roles](../development/%5BDevelopment%5D%20Permissions.md) - Permission system
