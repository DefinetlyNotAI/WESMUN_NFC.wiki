# Statistics & Alerts APIs

This document covers statistics and security alert API endpoints.

**Last Updated:** January 10, 2026

---

## Table of Contents

### Statistics

1. [GET /api/get/stats](#get-apigetstats) - Get statistics data

### Alerts

2. [GET /api/get/alerts](#get-apigetalerts) - Get security alerts
3. [PATCH /api/get/alerts/[id]](#patch-apigetalertsid) - Update alert status
4. [DELETE /api/get/alerts/[id]](#delete-apigetalertsid) - Delete alert

### System

5. [GET /api/daySystem/globalState/get](#get-apidaysystemglobalstateget) - Get global day state
6. [PATCH /api/daySystem/globalState/update](#patch-apidaysystemglobalstateupdate) - Update global day state
7. [GET /api/get/syncVersion](#get-apigetsyncversion) - Get data sync version

---

## GET /api/get/stats

Retrieves real-time statistics for the conference.

### Authentication

- **Required:** Yes
- **Required Permission:** `canViewStats`
- **Permission Dependencies:** None

### Request

**Headers:**

```
Cookie: session_token=<token>
```

**Query Parameters:**

- `day` (string, optional): Specific day for stats (`day1`, `day2`, `day3`)
    - Default: Current global day

### Response

**Success (200 OK):**

```json
{
  "currentDay": "day1",
  "overview": {
    "totalUsers": 150,
    "attendanceCount": 120,
    "bagsCheckedCount": 115,
    "foodReceivedCount": 110,
    "attendancePercentage": 80.0,
    "bagsPercentage": 76.7,
    "foodPercentage": 73.3
  },
  "byDay": {
    "day1": {
      "attendance": 120,
      "bagsChecked": 115,
      "foodReceived": 110
    },
    "day2": {
      "attendance": 0,
      "bagsChecked": 0,
      "foodReceived": 0
    },
    "day3": {
      "attendance": 0,
      "bagsChecked": 0,
      "foodReceived": 0
    }
  },
  "dietDistribution": {
    "veg": 60,
    "nonveg": 90
  },
  "scanActivity": {
    "totalScans": 350,
    "uniqueUsersScanned": 120,
    "averageScansPerUser": 2.92,
    "recentScans": [
      {
        "timestamp": "2024-01-20T14:30:00Z",
        "user": "John Doe",
        "scanner": "Admin User"
      }
    ]
  }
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

- **File:** `app/api/get/stats/route.ts`
- **Permission Check:** `hasPermission(user.role, "canViewStats")`
- **Real-time:** No caching, always fresh data
- **Calculations:** Based on day_records and audit_logs tables

### Notes

- Statistics are computed in real-time
- Only counts users with role = 'user' and approval_status = 'approved'
- Percentages calculated as (count / totalUsers) * 100
- Scan activity includes last 10 scans
- Diet distribution from current day records

---

## GET /api/get/alerts

Retrieves security alerts with filtering.

### Authentication

- **Required:** Yes
- **Required Permission:** `canViewAlerts`
- **Permission Dependencies:** None

### Request

**Headers:**

```
Cookie: session_token=<token>
```

**Query Parameters:**

- `limit` (number, optional): Results to return (default: 100)
- `status` (string, optional): Filter by status (`new`, `acknowledged`, `resolved`, `dismissed`)
- `severity` (string, optional): Filter by severity (`critical`, `high`, `medium`, `low`)
- `runDetection` (boolean, optional): Run detection algorithm before fetching (default: false)

### Response

**Success (200 OK):**

```json
{
  "alerts": [
    {
      "id": 42,
      "alertType": "rapid_scanning",
      "title": "Rapid Scanning Detected",
      "description": "User scanned 15 different people in 5 minutes",
      "severity": "high",
      "status": "new",
      "metadata": {
        "userId": "user-id",
        "scanCount": 15,
        "timeWindow": "5 minutes",
        "uniqueTargets": 15
      },
      "createdAt": "2024-01-20T14:30:00Z",
      "acknowledgedAt": null,
      "acknowledgedBy": null,
      "acknowledgedByUser": null,
      "resolvedAt": null,
      "resolvedBy": null,
      "resolvedByUser": null,
      "dismissedAt": null,
      "dismissedBy": null,
      "dismissedByUser": null
    }
  ],
  "total": 1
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

- **File:** `app/api/get/alerts/route.ts`
- **Permission Check:** `hasPermission(user.role, "canViewAlerts")`
- **Detection:** Optional on-demand detection via `runDetection=true`
- **Sorting:** By severity (critical first) then created_at DESC

### Alert Types

- `rapid_scanning` - Many scans in short time
- `unusual_pattern` - Abnormal access patterns
- `unauthorized_access` - Access attempt without permission
- `data_anomaly` - Unexpected data changes
- `security_violation` - Security policy violation

### Severity Levels

- `critical` - Immediate action required
- `high` - Action required soon
- `medium` - Review when possible
- `low` - Informational

### Status Values

- `new` - Not yet reviewed
- `acknowledged` - Reviewed, investigating
- `resolved` - Issue fixed
- `dismissed` - False positive or not important

### Notes

- Detection algorithm runs periodically via background job
- `runDetection=true` triggers immediate detection (expensive operation)
- Alerts auto-created based on predefined rules
- User information denormalized for historical accuracy

---

## PATCH /api/get/alerts/[id]

Updates an alert's status.

### Authentication

- **Required:** Yes
- **Required Permission:** `canViewAlerts`
- **Permission Dependencies:** None
- **CSRF Protection:** Required

### Request

**Headers:**

```
Cookie: session_token=<token>
Content-Type: application/json
X-CSRF-Token: <csrf-token>
```

**URL Parameters:**

- `id` (string, required): Alert ID

**Body:**

```json
{
  "status": "acknowledged"
}
```

**Valid Status Values:**

- `acknowledged` - Mark as reviewed
- `resolved` - Mark as fixed
- `dismissed` - Mark as false positive

### Response

**Success (200 OK):**

```json
{
  "success": true,
  "message": "Alert acknowledged successfully"
}
```

**Error (400 Bad Request):**

```json
{
  "error": "Invalid status"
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
  "error": "Alert not found"
}
```

### Implementation Details

- **File:** `app/api/get/alerts/[id]/route.ts`
- **Permission Check:** `hasPermission(user.role, "canViewAlerts")`
- **CSRF:** Validated via `validateCsrfFromRequest()`
- **Audit Log:** Creates `alert_acknowledged`, `alert_resolved`, or `alert_dismissed` entry
- **Updates:**
    - Sets `status` field
    - Sets `{status}_at` timestamp
    - Sets `{status}_by` to current user ID

### Notes

- Only valid transitions allowed (new → acknowledged/dismissed, acknowledged → resolved)
- Records who performed each status change
- Creates audit trail for compliance
- Cannot change status to 'new' (one-way transitions)

---

## DELETE /api/get/alerts/[id]

Deletes a security alert.

### Authentication

- **Required:** Yes
- **Required Permission:** `canModifyAlerts`
- **Permission Dependencies:** Requires `canViewAlerts`
- **CSRF Protection:** Required

### Request

**Headers:**

```
Cookie: session_token=<token>
X-CSRF-Token: <csrf-token>
```

**URL Parameters:**

- `id` (string, required): Alert ID

### Response

**Success (200 OK):**

```json
{
  "success": true,
  "message": "Alert deleted successfully"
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
  "error": "Alert not found"
}
```

### Implementation Details

- **File:** `app/api/get/alerts/[id]/route.ts`
- **Permission Check:** `hasPermission(user.role, "canModifyAlerts")`
- **Audit Log:** Creates `alert_delete` entry with alert details
- **Action:** Permanent deletion

### Notes

- **WARNING:** No role has `canModifyAlerts` by default
- Use status changes (dismiss) instead of deletion
- Deletion creates audit trail
- Consider soft delete instead of hard delete

---

## GET /api/daySystem/globalState/get

Gets the current global day state.

### Authentication

- **Required:** Yes
- **Permission:** None (any authenticated user)

### Request

**Headers:**

```
Cookie: session_token=<token>
```

### Response

**Success (200 OK):**

```json
{
  "currentDay": "day1"
}
```

**Possible Values:**

- `day1` - Day 1 of conference
- `day2` - Day 2 of conference
- `day3` - Day 3 of conference
- `MUN-End` - Conference ended (read-only mode)

**Error (401 Unauthorized):**

```json
{
  "error": "Unauthorized"
}
```

### Implementation Details

- **File:** `app/api/daySystem/globalState/get/route.ts`
- **Permission Check:** None (authenticated only)
- **Source:** Reads from `global_day_state` table

### Notes

- All authenticated users can read global day state
- Used throughout app to determine which day's data to show
- When `MUN-End`, system shows day1 data as effective day
- Cannot be null - always has a value

---

## PATCH /api/daySystem/globalState/update

Updates the global day state.

### Authentication

- **Required:** Yes
- **Required Permission:** `canUpdateGlobalDayState`
- **Permission Dependencies:** Requires `canViewAdminPanel`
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
  "day": "day2",
  "previousDay": "day1"
}
```

**Fields:**

- `day` (string, required): New day value (`day1`, `day2`, `day3`, `MUN-End`)
- `previousDay` (string, required): Current day value (for validation)

### Response

**Success (200 OK):**

```json
{
  "success": true,
  "currentDay": "day2"
}
```

**Error (400 Bad Request) - Invalid Day:**

```json
{
  "error": "Invalid day value"
}
```

**Error (400 Bad Request) - Day Mismatch:**

```json
{
  "error": "Day mismatch - current day is not what you expected"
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
  "error": "Forbidden - insufficient permissions to update global day state"
}
```

### Implementation Details

- **File:** `app/api/daySystem/globalState/update/route.ts`
- **Permission Check:** `hasPermission(user.role, "canUpdateGlobalDayState")`
- **Validation:** Checks previousDay matches current state (prevents race conditions)
- **Audit Log:** Creates `update_global_day_state` entry with previous and new day

### Notes

- Only one global day state for entire system
- previousDay parameter prevents concurrent updates
- Setting to `MUN-End` makes all days read-only
- Cannot go backwards (day2 → day1)
- UI shows confirmation dialog before updating

---

## GET /api/get/syncVersion

Gets the current data sync version for offline sync.

### Authentication

- **Required:** Yes
- **Permission:** None (any authenticated user)

### Request

**Headers:**

```
Cookie: session_token=<token>
```

### Response

**Success (200 OK):**

```json
{
  "version": 1234567890123
}
```

**Error (401 Unauthorized):**

```json
{
  "error": "Unauthorized"
}
```

### Implementation Details

- **File:** `app/api/get/syncVersion/route.ts`
- **Permission Check:** None (authenticated only)
- **Version:** Millisecond timestamp updated on any data change

### Notes

- Used by client apps for offline sync
- Increments on any data modification
- Client compares with local version to detect changes
- Prevents unnecessary data fetches
- Simple timestamp-based versioning

---

## Permission Requirements Summary

| Endpoint                                  | Permission                | Dependencies        | CSRF |
|-------------------------------------------|---------------------------|---------------------|------|
| `GET /api/get/stats`                      | `canViewStats`            | None                | No   |
| `GET /api/get/alerts`                     | `canViewAlerts`           | None                | No   |
| `PATCH /api/get/alerts/[id]`              | `canViewAlerts`           | None                | Yes  |
| `DELETE /api/get/alerts/[id]`             | `canModifyAlerts`         | `canViewAlerts`     | Yes  |
| `GET /api/daySystem/globalState/get`      | None                      | None                | No   |
| `PATCH /api/daySystem/globalState/update` | `canUpdateGlobalDayState` | `canViewAdminPanel` | Yes  |
| `GET /api/get/syncVersion`                | None                      | None                | No   |

---

## Real-Time Data

All endpoints return **real-time data** with no caching:

- Statistics reflect current database state
- Alerts show latest detections
- Global day state is authoritative source
- Sync version updates immediately on changes

This ensures all users see consistent, up-to-date information across the system.

