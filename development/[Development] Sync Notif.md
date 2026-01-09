# Sync Status Notification System

## Overview
The sync status notification system provides visual feedback to users when server data has changed, prompting them to refresh their page to get the latest updates.

## How It Works

### 1. Version Endpoint (`/api/sync/version`)
- Lightweight API endpoint that returns a version hash based on the most recent data modification
- Queries the MAX timestamp from critical tables:
  - `users.updated_at`
  - `audit_logs.created_at`
  - `admin_alerts.created_at`
  - `day_records.updated_at`
- Uses indexes for efficient querying
- Returns epoch timestamp as version string

### 2. Client-Side Polling (`SyncStatusNotification` Component)
- Smart polling strategy with exponential backoff:
  - Starts at 30 seconds
  - Increases by 1.5x after each check
  - Max interval: 5 minutes
- Minimizes server load while staying reasonably up-to-date
- Detects version changes and shows notification when data is stale

### 3. User Interface
- **Desktop**: Bottom-right notification (above theme toggle)
- **Mobile**: Top-center notification
- Auto-dismisses after 10 seconds
- Smooth fade-in/fade-out animations
- Two action buttons:
  - **Refresh Now**: Reloads the page
  - **Dismiss**: Hides the notification

## Implementation Details

### Performance Optimizations
1. **Cheap Database Query**: Uses MAX aggregation with indexed columns
2. **Exponential Backoff**: Reduces polling frequency over time
3. **No-Cache Headers**: Ensures fresh data on each check
4. **Silent Failures**: Network errors don't bother users
5. **Smart Initial State**: Only shows notification after initial load

### Location
- API Route: `/app/api/sync/version/route.ts`
- Component: `/components/syncStatusNotification.tsx`
- Integrated in: `/app/layout.tsx` (applies to all pages)

### Styling
- Blue notification design matching app theme
- Responsive layout for desktop and mobile
- Z-index 40 to stay below modals but above content
- Smooth transitions using Tailwind CSS
