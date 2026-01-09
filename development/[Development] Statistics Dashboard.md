# Statistics Dashboard Implementation Summary

## Overview

Successfully implemented a comprehensive Statistics Dashboard for the WESMUN NFC system at `/stats` with access
restricted to users with `canViewStats` permission (overseer and admin roles).

## Implementation Details

### 1. Permissions System

**File:** `lib/shared/data/permissions.ts`

Added new permission `canViewStats`:

- `user`: false
- `security`: false
- `overseer`: **true** (read-only stats access)
- `admin`: **true** (full stats access)

### 2. API Endpoint

**File:** `app/api/stats/route.ts`

**Endpoint:** `GET /api/stats`

**Query Parameters:**

- `day` (optional): Select specific day (day1, day2, day3)

**Returns:**

```typescript
{
    success: boolean
    currentDay: DayNumber
    globalCurrentDay: DayNumber
    stats: {
        overall: {
            total_registered: number
            total_attended: number
            total_bags_checked: number
            total_bags_not_checked: number
            total_food_received: number
            veg_count: number
            nonveg_count: number
            total_veg: number
            total_nonveg: number
        }
        scanFrequency: Array<{ hour: string, scan_count: number }>
        attendanceHistory: Array<{ day: string, total_users: number, attended: number }>
        recentActivity: Array<{ action: string, created_at: string, actor_name: string }>
    }
}
```

**Features:**

- Queries only approved users
- Supports day filtering via query parameter
- Uses efficient PostgreSQL aggregations with FILTER clauses
- Tracks scan frequency by hour for current date
- Shows last 5 minutes of activity (limited to 20 items)
- Proper permission checking with `hasPermission(user.role, "canViewStats")`

### 3. Dashboard Page

**File:** `app/stats/page.tsx`

**Route:** `/stats`

**Security:**

- Redirects to `/auth/signin` if not authenticated
- Redirects to `/error-role` if user lacks `canViewStats` permission
- Server-side rendered with Next.js App Router

### 4. Statistics View Component

**File:** `components/stats/statsView.tsx`

**Features:**

#### Interactive Controls

- Day selector (Day 1, Day 2, Day 3) with current day indicator
- Auto-refresh toggle (default: ON, refreshes every 30 seconds)
- Manual refresh button

#### Key Metrics Cards (4)

1. **Total Registered** - Approved users for selected day
2. **Total Attended** - With attendance percentage
3. **Bags Checked** - With unchecked count
4. **Food Distributed** - With veg/non-veg breakdown

#### Charts (6)

1. **Attendance Overview** - Pie chart (Attended vs Not Attended)
2. **Bag Check Status** - Pie chart (Checked vs Not Checked)
3. **Food Distribution** - Bar chart (Veg vs Non-Veg received)
4. **Attendance History** - Bar chart (Multi-day comparison)
5. **Scan Frequency Heat Map** - Line chart (Hourly scan patterns for today)
6. **Recent Activity Feed** - List view (Last 5 minutes of actions)

#### Chart Library

- Uses **Recharts** for responsive, accessible charts
- Color-coded for easy interpretation:
    - Primary: Blue (#3b82f6)
    - Success: Green (#22c55e)
    - Warning: Orange (#f59e0b)
    - Danger: Red (#ef4444)
    - Purple: (#a855f7)
    - Teal: (#14b8a6)

#### State Management

- React hooks for state (stats, loading, error, selectedDay, autoRefresh)
- Client-side data fetching with error handling
- Automatic polling when auto-refresh enabled
- Graceful error display with retry capability

### 5. Home Page Integration

**File:** `components/homePageClient.tsx`

**Changes:**

- Added "Statistics Dashboard" button for overseer and admin roles
- Button appears between "User Management" and "Audit Logs"
- Updated overseer role description to include stats viewing

### 6. Dependencies

**Added packages:**

- `recharts` - React charting library
- `@types/recharts` - TypeScript types for Recharts

### 7. Database Queries

The API uses optimized PostgreSQL queries:

```sql
-- noinspection SqlResolveForFile

-- Overall statistics (uses existing daily_statistics view logic)
SELECT COUNT(DISTINCT dr.user_id)                                       as total_registered,
       COUNT(DISTINCT dr.user_id) FILTER (WHERE dr.attendance = TRUE)   as total_attended,
       COUNT(DISTINCT dr.user_id) FILTER (WHERE dr.bags_checked = TRUE) as total_bags_checked
-- ... more aggregations
FROM day_records dr
         JOIN users u ON dr.user_id = u.id
WHERE dr.day = $1
  AND u.approval_status = 'approved';

-- Scan frequency (hourly grouping)
SELECT DATE_TRUNC('hour', al.created_at) as hour,
       COUNT(*)                          as scan_count
FROM audit_logs al
WHERE al.action IN ('nfc_scan', 'set_attendance')
  AND DATE(al.created_at) = CURRENT_DATE
GROUP BY DATE_TRUNC('hour', al.created_at);

-- Recent activity
SELECT action, created_at, actor_name
FROM audit_logs
WHERE action IN ('nfc_scan', 'set_attendance', 'set_bags_checked', 'set_food_received')
  AND created_at >= NOW() - INTERVAL '5 minutes'
ORDER BY created_at DESC
LIMIT 20
```

## Testing

### API Testing

```bash
# Test with authentication
curl -H "Cookie: your-session-cookie" http://localhost:3000/api/stats

# Test with day parameter
curl -H "Cookie: your-session-cookie" http://localhost:3000/api/stats?day=day2

# Test without authentication (should return 401)
curl http://localhost:3000/api/stats

# Test with insufficient permissions (should return 403)
curl -H "Cookie: security-user-cookie" http://localhost:3000/api/stats
```

### Database Verification

```sql
-- noinspection SqlResolveForFile

-- Verify daily_statistics view exists
SELECT *
FROM daily_statistics;

-- Check audit log actions
SELECT DISTINCT action
FROM audit_logs
WHERE action IN ('nfc_scan', 'set_attendance', 'set_bags_checked', 'set_food_received');

-- Verify day_records data
SELECT day, COUNT(*)
FROM day_records
GROUP BY day;
```

## Key Features Implemented

[x] **Real-time attendance count chart** - Pie chart showing attended vs not attended.
[x] **Bags checked vs not checked chart** - Pie chart for security monitoring.
[x] **Food distribution status** - Bar chart with veg/non-veg breakdown.
[x] **Scan frequency heat map** - Line chart showing hourly scan patterns.
[x] **Multi-day comparison** - Attendance history across all days.
[x] **Recent activity feed** - Live updates from last 5 minutes.
[x] **Day selector** - Switch between Day 1, Day 2, Day 3.
[x] **Auto-refresh** - 30-second polling with toggle control.
[x] **Permission-based access** - Only overseer and admin roles.
[x] **Responsive design** - Mobile and desktop friendly.
[x] **Error handling** - Graceful error messages with retry

## Performance Considerations

1. **Database Optimization**
    - Uses existing indexes on day_records table
    - Efficient FILTER clauses for conditional aggregation
    - Limited result sets (20 for recent activity)

2. **Client-side Optimization**
    - Debounced auto-refresh (30 seconds)
    - Optional auto-refresh disable
    - Lazy chart rendering
    - Responsive container sizing

3. **API Optimization**
    - Single endpoint for all statistics
    - Optional day parameter to reduce payload
    - Proper WHERE clauses to limit data
    - JSON response caching headers (can be added)

## Security Features

1. **Authentication** - Requires valid session
2. **Authorization** - Role-based access with `canViewStats` permission
3. **Input Validation** - Day parameter validation
4. **SQL Injection Protection** - Parameterized queries
5. **Audit Logging** - All access logged via existing audit system

## Known Limitations

1. **Scan Frequency** - Only shows data for current date (today)
2. **Recent Activity** - Limited to last 5 minutes, max 20 items
3. **Auto-refresh** - Fixed 30-second interval (not configurable)
4. **Historical Data** - No custom date range selector

## Support

For issues or questions:

- Check error logs in browser console
- Verify database connection
- Ensure audit_logs table has data
- Check permissions configuration
- Review API responses in Network tab
- Contact development team if issues persist

---
