# Statistics & Alerts API

This document describes statistics and alert management API endpoints.

---

## Table of Contents

- [Statistics](#statistics)
  - [GET /api/get/stats](#get-apigetstats)
- [Alerts](#alerts)
  - [GET /api/get/alerts](#get-apigetalerts)
  - [GET /api/get/alerts/[id]](#get-apigetalertsid)
  - [PATCH /api/get/alerts/[id]](#patch-apigetalertsid)
  - [DELETE /api/get/alerts/[id]](#delete-apigetalertsid)
- [Wiki](#wiki)
  - [GET /api/get/wiki/config](#get-apigetwikiconfig)
  - [GET /api/get/wiki/content](#get-apigetwikicontent)

---

## Statistics

### GET /api/get/stats

Retrieves comprehensive statistics about user attendance, food distribution, and system activity.

**Endpoint:** `GET /api/get/stats`

**Authentication Required:** Yes

**CSRF Token Required:** No

**Permissions Required:** `canViewStats`

**Query Parameters:**

| Parameter | Type   | Required | Description                                                                                  |
|-----------|--------|----------|----------------------------------------------------------------------------------------------|
| day       | string | No       | Specific day to retrieve stats for (`day1`, `day2`, `day3`). Defaults to current global day. |

**Success Response (200 OK):**
```json
{
  "overallStats": {
    "total_registered": 150,
    "total_attended": 120,
    "total_bags_checked": 115,
    "total_bags_not_checked": 5,
    "total_food_received": 118,
    "veg_count": 45,
    "nonveg_count": 73,
    "total_veg": 48,
    "total_nonveg": 102
  },
  "scanFrequency": [
    {
      "hour": "2026-01-02T09:00:00.000Z",
      "scan_count": 25
    },
    {
      "hour": "2026-01-02T10:00:00.000Z",
      "scan_count": 42
    }
  ],
  "attendanceHistory": [
    {
      "day": "day1",
      "total_users": 150,
      "attended": 120
    },
    {
      "day": "day2",
      "total_users": 150,
      "attended": 135
    },
    {
      "day": "day3",
      "total_users": 150,
      "attended": 140
    }
  ],
  "recentActivity": [
    {
      "action": "nfc_scan",
      "created_at": "2026-01-02T10:25:00.000Z",
      "actor_id": "550e8400-e29b-41d4-a716-446655440000",
      "actor_name": "Security Guard"
    }
  ],
  "currentDay": "day1"
}
```

**Response Schema:**

**overallStats fields:**

| Field                  | Type   | Description                                            |
|------------------------|--------|--------------------------------------------------------|
| total_registered       | number | Total number of registered users (approved, role=user) |
| total_attended         | number | Number of users who attended (attendance=true)         |
| total_bags_checked     | number | Number of users whose bags were checked                |
| total_bags_not_checked | number | Number of users whose bags were not checked            |
| total_food_received    | number | Number of users who received food                      |
| veg_count              | number | Number of vegetarian meals distributed                 |
| nonveg_count           | number | Number of non-vegetarian meals distributed             |
| total_veg              | number | Total users with vegetarian preference                 |
| total_nonveg           | number | Total users with non-vegetarian preference             |

**scanFrequency[] fields:**

| Field      | Type   | Description                     |
|------------|--------|---------------------------------|
| hour       | string | ISO timestamp truncated to hour |
| scan_count | number | Number of scans in that hour    |

**attendanceHistory[] fields:**

| Field       | Type   | Description                             |
|-------------|--------|-----------------------------------------|
| day         | string | Day identifier (`day1`, `day2`, `day3`) |
| total_users | number | Total users for that day                |
| attended    | number | Number who attended that day            |

**recentActivity[] fields:**

| Field      | Type   | Description                                  |
|------------|--------|----------------------------------------------|
| action     | string | Action type (nfc_scan, set_attendance, etc.) |
| created_at | string | ISO timestamp of action                      |
| actor_id   | string | ID of user who performed action              |
| actor_name | string | Name of user who performed action            |

**Error Responses:**

| Status Code | Response                                                   | Description              |
|-------------|------------------------------------------------------------|--------------------------|
| 401         | `{"error": "Unauthorized"}`                                | Not authenticated        |
| 403         | `{"error": "Forbidden - Requires STAT_VIEWER permission"}` | Insufficient permissions |
| 500         | `{"error": "Internal server error"}`                       | Server error             |

**File:** `app/api/get/stats/route.ts`

**Notes:**
- Stats are calculated for the specified day or current global day
- Only includes approved users with role=user
- Scan frequency shows scans for current calendar date only (today)
- Attendance history shows data across all 3 days
- Recent activity shows last 20 actions from past 5 minutes
- Recent activity actions: `nfc_scan`, `set_attendance`, `set_bags_checked`, `set_food_received`
- All queries are optimized with indexes

**Use Cases:**
- Dashboard overview
- Real-time monitoring
- Food planning (veg vs nonveg counts)
- Attendance tracking
- Security monitoring (bags checked)

---

## Alerts

### GET /api/get/alerts

Retrieves admin alerts with optional filtering and pagination.

**Endpoint:** `GET /api/get/alerts`

**Authentication Required:** Yes

**CSRF Token Required:** No

**Permissions Required:** `canViewAlerts`

**Query Parameters:**

| Parameter    | Type    | Required | Description                                                          |
|--------------|---------|----------|----------------------------------------------------------------------|
| limit        | number  | No       | Number of alerts to return (1-500). Default: 50                      |
| offset       | number  | No       | Number of alerts to skip. Default: 0                                 |
| status       | string  | No       | Filter by status (`active`, `acknowledged`, `resolved`, `dismissed`) |
| severity     | string  | No       | Filter by severity (`low`, `medium`, `high`, `critical`)             |
| alertType    | string  | No       | Filter by alert type                                                 |
| runDetection | boolean | No       | Run alert detection before returning results. Default: false         |

**Success Response (200 OK):**
```json
{
  "alerts": [
    {
      "id": 123,
      "alert_type": "security_breach",
      "severity": "high",
      "title": "Multiple Failed Login Attempts",
      "description": "5 failed login attempts from IP 192.168.1.100",
      "metadata": {
        "ip": "192.168.1.100",
        "attempts": 5,
        "timeframe": "15 minutes"
      },
      "status": "active",
      "created_at": "2026-01-02T10:00:00.000Z",
      "acknowledged_at": null,
      "resolved_at": null,
      "dismissed_at": null,
      "acknowledged_by_user": null,
      "resolved_by_user": null,
      "dismissed_by_user": null
    }
  ],
  "total": 42
}
```

**Response Schema:**

**alerts[] fields:**

| Field                | Type           | Description                                                        |
|----------------------|----------------|--------------------------------------------------------------------|
| id                   | number         | Alert unique identifier                                            |
| alert_type           | string         | Type of alert                                                      |
| severity             | string         | Severity level (`low`, `medium`, `high`, `critical`)               |
| title                | string         | Alert title                                                        |
| description          | string         | Alert description                                                  |
| metadata             | object         | Additional alert-specific data                                     |
| status               | string         | Current status (`active`, `acknowledged`, `resolved`, `dismissed`) |
| created_at           | string         | ISO timestamp when alert was created                               |
| acknowledged_at      | string \| null | ISO timestamp when acknowledged                                    |
| resolved_at          | string \| null | ISO timestamp when resolved                                        |
| dismissed_at         | string \| null | ISO timestamp when dismissed                                       |
| acknowledged_by_user | object \| null | User who acknowledged                                              |
| resolved_by_user     | object \| null | User who resolved                                                  |
| dismissed_by_user    | object \| null | User who dismissed                                                 |

**User object fields:**

| Field | Type   | Description |
|-------|--------|-------------|
| id    | string | User ID     |
| name  | string | Username    |
| email | string | User email  |

**Error Responses:**

| Status Code | Response                                | Description              |
|-------------|-----------------------------------------|--------------------------|
| 400         | `{"error": "Invalid limit parameter"}`  | Limit not in range 1-500 |
| 400         | `{"error": "Invalid offset parameter"}` | Offset < 0               |
| 401         | `{"error": "Unauthorized"}`             | Not authenticated        |
| 403         | `{"error": "Forbidden"}`                | Insufficient permissions |
| 500         | `{"error": "Internal server error"}`    | Server error             |

**File:** `app/api/get/alerts/route.ts`

**Alert Types:**
- `security_breach` - Security-related incidents
- `rate_limit_exceeded` - Rate limiting triggered
- `suspicious_activity` - Unusual patterns detected
- `system_error` - System errors or failures
- `data_integrity` - Data inconsistencies
- `user_reported` - User-reported issues

**Severity Levels:**
- `low` - Informational, no immediate action required
- `medium` - Should be reviewed soon
- `high` - Requires prompt attention
- `critical` - Immediate action required

**Status Values:**
- `active` - New, unhandled alert
- `acknowledged` - Admin has seen it
- `resolved` - Issue has been fixed
- `dismissed` - False positive or intentional

**runDetection Parameter:**
When `runDetection=true`:
- Runs all alert detection algorithms before returning results
- May create new alerts if issues detected
- Useful for manual refresh/check
- Slightly slower response time

**Notes:**
- Alerts are ordered by `created_at DESC` (most recent first)
- Filtering is additive (AND logic)
- Total count reflects filtered results
- Detection runs automatically in background (runDetection is manual override)

---

### GET /api/get/alerts/[id]

Retrieves a single alert by ID. (Not implemented - use PATCH instead for operations)

**Note:** This endpoint primarily uses PATCH and DELETE methods. GET is not explicitly implemented.

---

### PATCH /api/get/alerts/[id]

Updates an alert's status (acknowledge, resolve, or dismiss).

**Endpoint:** `PATCH /api/get/alerts/[id]`

**Authentication Required:** Yes

**CSRF Token Required:** No (Note: CSRF validation not shown in implementation but may be present)

**Permissions Required:** `canViewAlerts`

**Path Parameters:**

| Parameter | Type   | Required | Description |
|-----------|--------|----------|-------------|
| id        | string | Yes      | Alert ID    |

**Request Body:**
```json
{
  "status": "acknowledged"
}
```

**Request Body Schema:**

| Field  | Type   | Required | Description                                          |
|--------|--------|----------|------------------------------------------------------|
| status | string | Yes      | New status (`acknowledged`, `resolved`, `dismissed`) |

**Success Response (200 OK):**
```json
{
  "success": true,
  "message": "Alert acknowledged successfully"
}
```

**Error Responses:**

| Status Code | Response                             | Description                    |
|-------------|--------------------------------------|--------------------------------|
| 400         | `{"error": "Invalid status"}`        | Status not one of valid values |
| 401         | `{"error": "Unauthorized"}`          | Not authenticated              |
| 403         | `{"error": "Forbidden"}`             | Insufficient permissions       |
| 404         | `{"error": "Alert not found"}`       | Alert does not exist           |
| 500         | `{"error": "Internal server error"}` | Server error                   |

**Side Effects:**
- Updates alert status
- Sets timestamp field:
  - `acknowledged_at` if status is `acknowledged`
  - `resolved_at` if status is `resolved`
  - `dismissed_at` if status is `dismissed`
- Sets user field:
  - `acknowledged_by` if status is `acknowledged`
  - `resolved_by` if status is `resolved`
  - `dismissed_by` if status is `dismissed`
- Creates audit log entry (action: `alert_acknowledged`, `alert_resolved`, or `alert_dismissed`)

**File:** `app/api/get/alerts/[id]/route.ts`

**Status Transitions:**
- `active` → `acknowledged`: Admin has seen the alert
- `active` → `resolved`: Admin has fixed the issue
- `active` → `dismissed`: Alert is not valid or actionable
- `acknowledged` → `resolved`: Issue has been fixed
- `acknowledged` → `dismissed`: Alert was false positive
- Any status can be changed to any other status

**Audit Log Details:**
The audit log entry includes:
- `alertId` - ID of the alert
- `alertType` - Type of alert
- `alertTitle` - Alert title
- `severity` - Alert severity
- `newStatus` - New status value

**Notes:**
- Only users with `canViewAlerts` permission can update alerts
- All status changes are logged for audit trail
- Includes IP address and user agent in audit log

---

### DELETE /api/get/alerts/[id]

Deletes an alert. (Implementation details not shown in provided code, but endpoint exists)

**Endpoint:** `DELETE /api/get/alerts/[id]`

**Authentication Required:** Yes

**CSRF Token Required:** Yes (expected)

**Permissions Required:** `canViewAlerts` (or higher)

**Path Parameters:**

| Parameter | Type   | Required | Description |
|-----------|--------|----------|-------------|
| id        | string | Yes      | Alert ID    |

**Note:** Full implementation details not provided in analyzed code. Endpoint structure follows DELETE pattern.

---

## Wiki

### GET /api/get/wiki/config

Retrieves the wiki configuration file.

**Endpoint:** `GET /api/get/wiki/config`

**Authentication Required:** No

**CSRF Token Required:** No

**Permissions Required:** None (public endpoint)

**Request Body:** None

**Success Response (200 OK):**
```json
{
  "title": "WESMUN Documentation",
  "description": "Documentation for WESMUN system",
  "navigation": [
    {
      "label": "Home",
      "path": "Home.md"
    },
    {
      "label": "API",
      "path": "api/",
      "children": [
        {
          "label": "Authentication",
          "path": "api/[API's] Authentication.md"
        }
      ]
    }
  ]
}
```

**Response:** Content of `wiki/wiki.config.json` file

**Error Responses:**

| Status Code | Response                                    | Description                |
|-------------|---------------------------------------------|----------------------------|
| 404         | `{"error": "Configuration file not found"}` | wiki.config.json not found |
| 500         | `{"error": "Failed to read configuration"}` | Server error               |

**File:** `app/api/get/wiki/config/route.ts`

**Notes:**
- Returns raw JSON configuration file
- Used by wiki UI to build navigation
- Public endpoint (no authentication)
- Configuration file location: `wiki/wiki.config.json`

---

### GET /api/get/wiki/content

Retrieves wiki content by file path.

**Endpoint:** `GET /api/get/wiki/content`

**Authentication Required:** No

**CSRF Token Required:** No

**Permissions Required:** None (public endpoint)

**Query Parameters:**

| Parameter | Type   | Required | Description                                 |
|-----------|--------|----------|---------------------------------------------|
| path      | string | Yes      | Path to Markdown file within wiki directory |

**Success Response (200 OK):**
```json
{
  "content": "# Welcome\n\nThis is the content...",
  "frontmatter": {
    "title": "Welcome Page",
    "author": "Admin",
    "date": "2026-01-01"
  },
  "path": "Home.md"
}
```

**Response Schema:**

| Field       | Type   | Description                            |
|-------------|--------|----------------------------------------|
| content     | string | Markdown content (without frontmatter) |
| frontmatter | object | Parsed YAML frontmatter metadata       |
| path        | string | Normalized path to file                |

**Error Responses:**

| Status Code | Response                                  | Description                                      |
|-------------|-------------------------------------------|--------------------------------------------------|
| 400         | `{"error": "Path parameter is required"}` | Missing path parameter                           |
| 400         | `{"error": "Invalid path"}`               | Path traversal attempt or outside wiki directory |
| 404         | `{"error": "File not found"}`             | File does not exist                              |
| 500         | `{"error": "Failed to read file"}`        | Server error                                     |

**File:** `app/api/get/wiki/content/route.ts`

**Security:**
- Path traversal prevention: `..` sequences are removed
- Path normalization ensures file is within wiki directory
- Rejects paths outside `wiki/` directory
- Uses `path.normalize()` and `path.join()` for safety

**Frontmatter Format:**
Wiki files can include YAML frontmatter:
```markdown
---
title: Page Title
author: Author Name
date: 2026-01-01
---

# Content starts here
```

**Notes:**
- Public endpoint (no authentication)
- Supports YAML frontmatter
- Returns parsed Markdown and metadata separately
- Prevents directory traversal attacks
- All paths relative to `wiki/` directory

**Example Usage:**
```javascript
// Fetch home page
const response = await fetch('/api/get/wiki/content?path=Home.md');
const { content, frontmatter } = await response.json();

// Fetch API documentation
const response = await fetch('/api/get/wiki/content?path=api/[API\'s] Authentication.md');
```

---

## Alert Detection System

### Automatic Detection
The system automatically detects and creates alerts for:

**Security Issues:**
- Multiple failed login attempts
- Rate limiting triggered
- Suspicious NFC scan patterns
- Unauthorized access attempts

**Data Integrity Issues:**
- Missing or orphaned records
- Inconsistent day_records
- Duplicate NFC links

**System Health:**
- Database connection issues
- High error rates
- Performance degradation

**User-Reported Issues:**
- Submitted via user interface
- Categorized by type and severity

### Detection Triggers
- Background job runs periodically
- Manual trigger via `runDetection=true` parameter
- Event-based triggers (e.g., after bulk operations)

### Alert Lifecycle
1. **Created** - Detection algorithm creates alert with `status=active`
2. **Acknowledged** - Admin sees alert, marks as acknowledged
3. **Investigated** - Admin investigates root cause
4. **Resolved** - Issue is fixed, alert marked as resolved
5. **OR Dismissed** - Alert is false positive or not actionable

---

## Permission Requirements

| Endpoint                      | Permission                | Notes                           |
|-------------------------------|---------------------------|---------------------------------|
| `GET /api/get/stats`          | `canViewStats`            | Most admin roles have this      |
| `GET /api/get/alerts`         | `canViewAlerts`           | Admin and overseer roles        |
| `PATCH /api/get/alerts/[id]`  | `canViewAlerts`           | Same as viewing                 |
| `DELETE /api/get/alerts/[id]` | `canViewAlerts` or higher | May require elevated permission |
| `GET /api/get/wiki/config`    | None                      | Public endpoint                 |
| `GET /api/get/wiki/content`   | None                      | Public endpoint                 |

---

## Related Documentation

- [User Management API](%5BAPI's%5D%20Users.md)
- [Authentication API](%5BAPI's%5D%20Authentication.md)
- [Audit API](%5BAPI's%5D%20Audit.md)
- [Admin API](%5BAPI's%5D%20Admin.md)
- [NFC API](%5BAPI's%5D%20NFC.md)
