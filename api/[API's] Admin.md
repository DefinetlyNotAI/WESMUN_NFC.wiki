# Admin API

This document describes admin-specific API endpoints including day state management and system configuration.

---

## Table of Contents

- [Day State Management](#day-state-management)
  - [GET /api/get/day-state](#get-apigetday-state)
  - [PATCH /api/patch/day-state](#patch-apipatchday-state)
- [Synchronization](#synchronization)
  - [GET /api/get/sync-version](#get-apigetsync-version)

---

## Day State Management

### GET /api/get/day-state

Retrieves the current global day state. Accessible to all authenticated users.

**Endpoint:** `GET /api/get/day-state`

**Authentication Required:** Yes

**CSRF Token Required:** No

**Permissions Required:** Authenticated user

**Request Body:** None

**Success Response (200 OK):**
```json
{
  "currentDay": "day1",
  "updatedAt": "2026-01-02T10:00:00.000Z",
  "updatedBy": "550e8400-e29b-41d4-a716-446655440000"
}
```

**Response Schema:**

| Field      | Type   | Description                                               |
|------------|--------|-----------------------------------------------------------|
| currentDay | string | Current global day (`day1`, `day2`, `day3`, or `MUN-End`) |
| updatedAt  | string | ISO timestamp of last update                              |
| updatedBy  | string | User ID of who last updated the state                     |

**Error Responses:**

| Status Code | Response                                        | Description                                |
|-------------|-------------------------------------------------|--------------------------------------------|
| 401         | No content                                      | Not authenticated (returns 204 No Content) |
| 500         | `{"error": "Failed to fetch global day state"}` | Server error                               |

**File:** `app/api/get/day-state/route.ts`

**Notes:**
- All authenticated users can read the day state
- Day state determines which day records are displayed/edited
- When day is `MUN-End`, system defaults to `day1` for queries

---

### PATCH /api/patch/day-state

Updates the global day state. Admin only.

**Endpoint:** `PATCH /api/patch/day-state`

**Authentication Required:** Yes

**CSRF Token Required:** Yes

**Permissions Required:** `canUpdateGlobalDayState`

**Request Body:**
```json
{
  "day": "day2",
  "previousDay": "day1"
}
```

**Request Body Schema:**

| Field       | Type   | Required | Description                                          |
|-------------|--------|----------|------------------------------------------------------|
| day         | string | Yes      | New day state (`day1`, `day2`, `day3`, or `MUN-End`) |
| previousDay | string | No       | Previous day (for audit logging)                     |

**Success Response (200 OK):**
```json
{
  "success": true,
  "currentDay": "day2",
  "updatedAt": "2026-01-02T10:30:00.000Z",
  "updatedBy": "550e8400-e29b-41d4-a716-446655440000"
}
```

**Response Schema:**

| Field      | Type    | Description                    |
|------------|---------|--------------------------------|
| success    | boolean | Always true on success         |
| currentDay | string  | New current day                |
| updatedAt  | string  | ISO timestamp of update        |
| updatedBy  | string  | User ID of who made the update |

**Error Responses:**

| Status Code | Response                                                                       | Description                                |
|-------------|--------------------------------------------------------------------------------|--------------------------------------------|
| 400         | `{"error": "Missing 'day' parameter"}`                                         | day field not provided                     |
| 400         | `{"error": "Invalid day parameter"}`                                           | day not one of valid values                |
| 401         | No content                                                                     | Not authenticated (returns 204 No Content) |
| 403         | `{"error": "Forbidden - insufficient permissions to update global day state"}` | User doesn't have permission               |
| 403         | `{"error": "Invalid CSRF token"}`                                              | CSRF validation failed                     |
| 500         | `{"error": "Failed to update global day state"}`                               | Server error                               |

**Side Effects:**
- Updates global_day_state table with new day
- Sets updatedAt to current timestamp
- Sets updatedBy to current user's ID
- Creates audit log entry (action: `update_global_day_state`)
- All future queries will use new day by default

**File:** `app/api/patch/day-state/route.ts`

**Valid Day Values:**
- `day1` - First day of MUN
- `day2` - Second day of MUN
- `day3` - Third day of MUN
- `MUN-End` - Event concluded (defaults to day1 for queries)

**Notes:**
- Only admins with `canUpdateGlobalDayState` permission can update
- Validates day parameter before updating
- Audit log includes previous and new day
- Changes affect which day_records are displayed/edited globally
- previousDay is optional but recommended for audit trail

---

## Synchronization

### GET /api/get/sync-version

Returns a version number representing the current state of the database. Used by clients to detect when data has changed.

**Endpoint:** `GET /api/get/sync-version`

**Authentication Required:** No

**CSRF Token Required:** No

**Permissions Required:** None (public endpoint)

**Request Body:** None

**Success Response (200 OK):**
```json
{
  "version": "1704196800.123"
}
```

**Response Schema:**

| Field   | Type   | Description                                                          |
|---------|--------|----------------------------------------------------------------------|
| version | string | Unix timestamp (in seconds with decimals) of most recent data change |

**Error Responses:**

| Status Code | Response           | Description                                                      |
|-------------|--------------------|------------------------------------------------------------------|
| 500         | `{"version": "0"}` | Server error (returns stable version to prevent false positives) |

**Response Headers:**
```
Cache-Control: no-store, max-age=0
```

**File:** `app/api/get/sync-version/route.ts`

**Implementation Details:**
Version is calculated from the most recent timestamp across:
- users.updated_at
- audit_logs.created_at
- admin_alerts.created_at
- day_records.updated_at

**Notes:**
- Public endpoint (no authentication required)
- Returns stable version "0" on error to prevent false sync triggers
- Cache headers prevent caching of version
- Clients should poll this endpoint periodically
- When version changes, clients should refresh data
- Uses database indexes for efficient queries
- Falls back to "0" if no data exists yet

**Usage Example:**
```javascript
// Client-side polling
const checkForUpdates = async () => {
  const response = await fetch('/api/get/sync-version');
  const { version } = await response.json();
  
  if (version !== lastKnownVersion) {
    // Data has changed, refresh
    await refreshData();
    lastKnownVersion = version;
  }
};

// Poll every 30 seconds
setInterval(checkForUpdates, 30000);
```

---

## Related Documentation

- [User Management API](%5BAPI's%5D%20Users.md)
- [Authentication API](%5BAPI's%5D%20Authentication.md)
- [Admin API](%5BAPI's%5D%20Admin.md)
- [Statistics & Alerts API](%5BAPI's%5D%20Statistics%20&%20Alerts.md)
