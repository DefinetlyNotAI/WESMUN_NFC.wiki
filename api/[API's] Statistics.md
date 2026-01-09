# Statistics Dashboard API

## Overview

The Statistics Dashboard provides real-time analytics and insights for the WESMUN NFC system. It displays attendance
counts, bag check status, food distribution data, and scan frequency metrics.

## Access Control

**Permission Required:** `canViewStats`

**Roles with Access:**

- `overseer`: Read-only access to view statistics
- `admin`: Full access to view statistics

## API Endpoint

### GET /api/stats

Retrieves comprehensive statistics for a specific day.

**Query Parameters:**

- `day` (optional): `day1`, `day2`, or `day3`. Defaults to current global day.

**Response:**

```json
{
  "success": true,
  "currentDay": "day1",
  "globalCurrentDay": "day1",
  "stats": {
    "overall": {
      "total_registered": 150,
      "total_attended": 120,
      "total_bags_checked": 115,
      "total_bags_not_checked": 5,
      "total_food_received": 110,
      "veg_count": 70,
      "nonveg_count": 40,
      "total_veg": 90,
      "total_nonveg": 60
    },
    "scanFrequency": [
      {
        "hour": "2026-01-09T09:00:00Z",
        "scan_count": 15
      }
    ],
    "attendanceHistory": [
      {
        "day": "day1",
        "total_users": 150,
        "attended": 120
      }
    ],
    "recentActivity": [
      {
        "action": "nfc_scan",
        "created_at": "2026-01-09T10:30:00Z",
        "actor_id": "uuid",
        "actor_name": "John Doe"
      }
    ]
  }
}
```

**Error Responses:**

- `401 Unauthorized`: User not authenticated
- `403 Forbidden`: User lacks `canViewStats` permission
- `500 Internal Server Error`: Server error

## Features

### 1. Real-time Attendance Count Chart

- **Type:** Pie Chart
- **Data:** Total attended vs not attended
- **Updates:** Every 30 seconds (when auto-refresh is enabled)
- **Colors:**
    - Attended: Green (`#22c55e`)
    - Not Attended: Red (`#ef4444`)

### 2. Bags Checked vs Not Checked Chart

- **Type:** Pie Chart
- **Data:** Bags checked vs bags not checked
- **Updates:** Every 30 seconds
- **Colors:**
    - Bags Checked: Blue (`#3b82f6`)
    - Bags Not Checked: Orange (`#f59e0b`)

### 3. Food Distribution Status

- **Type:** Bar Chart
- **Data:** Veg vs Non-veg breakdown for food received
- **Additional Info:** Total registered for each diet type
- **Colors:**
    - Vegetarian: Green (`#22c55e`)
    - Non-Vegetarian: Red (`#ef4444`)

### 4. Scan Frequency Heat Map

- **Type:** Line Chart
- **Data:** Hourly scan activity for the current day
- **X-axis:** Time (hourly intervals)
- **Y-axis:** Number of scans
- **Color:** Purple (`#a855f7`)
- **Note:** Only displays data for scans occurring today

### 5. Attendance History

- **Type:** Bar Chart
- **Data:** Attendance trends across all days
- **Metrics:** Total registered vs attended for each day
- **Colors:**
    - Attended: Green (`#22c55e`)
    - Total Registered: Blue (`#3b82f6`)

### 6. Recent Activity Feed

- **Type:** List view
- **Data:** Last 5 minutes of system activity
- **Actions tracked:**
    - NFC scans
    - Attendance updates
    - Bag check updates
    - Food distribution updates
- **Details shown:**
    - Actor name
    - Action type
    - Timestamp

## Key Metrics Cards

The dashboard displays 4 key metric cards at the top:

1. **Total Registered**: Number of approved users for selected day
2. **Total Attended**: Number of users who attended (with percentage)
3. **Bags Checked**: Number of bags checked (with unchecked count)
4. **Food Distributed**: Total food distributed (with veg/non-veg breakdown)

## Controls

### Day Selector

Switch between Day 1, Day 2, and Day 3 to view statistics for different days. The current global day is highlighted.

### Auto-refresh Toggle

- **ON (default)**: Automatically refreshes data every 30 seconds
- **OFF**: Manual refresh only
- Useful for analyzing static data or reducing server load

### Refresh Now Button

Manually trigger a data refresh at any time.

## Usage

### Accessing the Dashboard

1. Log in as a user with `overseer` or `admin` role
2. From the home page, click "Statistics Dashboard"
3. Or navigate directly to `/stats`

### Viewing Different Days

1. Click the day buttons (Day 1, Day 2, Day 3) at the top
2. Charts and metrics update automatically for the selected day
3. The current global day is indicated in the button label

### Monitoring Real-time Activity

1. Ensure auto-refresh is enabled (toggle button shows "Auto-refresh ON")
2. Watch the Recent Activity feed for latest scans and updates
3. Scan Frequency chart shows hourly patterns

### Analyzing Trends

1. Use the Attendance History chart to compare across days
2. Check food distribution to ensure dietary preferences are met
3. Monitor bag check status to ensure security compliance

## Technical Implementation

### Database Queries

The statistics are calculated using efficient PostgreSQL queries with:

- `COUNT(DISTINCT user_id)` for user counts
- `FILTER (WHERE condition)` for conditional aggregation
- `DATE_TRUNC('hour', created_at)` for hourly grouping
- `NOW() - INTERVAL '5 minutes'` for recent activity

### Performance

- Queries are optimized with appropriate indexes
- Only approved users are included in statistics
- Recent activity is limited to 20 items
- Auto-refresh can be disabled to reduce load

### Real-time Updates

- Client-side polling every 30 seconds
- No WebSocket connection required
- Graceful error handling with retry capability

## Chart Library

The dashboard uses [Recharts](https://recharts.org/) for data visualization:

- Responsive charts that adapt to screen size
- Interactive tooltips and legends
- Customizable colors and labels
- Accessible chart components

## Permissions

To add stats viewing permission to other roles, update `lib/shared/data/permissions.ts`:

```typescript
export const PERMISSIONS = {
    // ... other roles
    yourRole: {
        // ... other permissions
        canViewStats: true,
    }
}
```
