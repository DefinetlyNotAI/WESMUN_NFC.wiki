# Sync Status Notification System

## Overview

The sync notification system alerts users when data has been updated on the server **by someone else**. It uses a smart
polling approach that prevents false positives when the current user makes changes, and only monitors pages with live
data.

---

## Architecture

### Components

1. **`useSyncNotification` Hook** (`lib/client/hooks/useSyncNotification.ts`)
    - Core polling logic with exponential backoff
    - Manages version checking and notification state
    - Provides `updateLocalVersion()` to prevent false positives

2. **`SyncProvider` Context** (`components/syncProvider.tsx`)
    - Wraps pages that need sync monitoring
    - Provides `useSync()` hook to child components
    - Renders notification UI automatically
    - **Page-specific**: Only enabled where needed

3. **`SyncNotification` Component** (`components/syncNotification.tsx`)
    - Visual notification UI
    - Responsive (desktop: bottom-right, mobile: top-center)
    - Auto-dismisses after 10 seconds
    - Two action buttons: Refresh Now, Dismiss

4. **Version API** (`app/api/sync/version/route.ts`)
    - Lightweight endpoint that returns timestamp-based version
    - Queries MAX timestamp from critical tables
    - Returns stable `"0"` on errors to prevent false positives

---

## How It Works

### 1. Version Tracking (API Endpoint)

The `/api/sync/version` endpoint queries the most recent modification time across critical tables:

```sql
-- noinspection SqlResolve
SELECT COALESCE(
               EXTRACT(EPOCH FROM MAX(last_modified))::text,
               '0'
       ) as version
FROM (SELECT MAX(updated_at) as last_modified
      FROM users
      UNION ALL
      SELECT MAX(created_at) as last_modified
      FROM audit_logs
      UNION ALL
      SELECT MAX(created_at) as last_modified
      FROM admin_alerts
      UNION ALL
      SELECT MAX(updated_at) as last_modified
      FROM day_records) as timestamps
```

**Features:**

- Uses indexes for efficient querying
- Returns epoch timestamp as version string
- Returns `"0"` on errors (stable fallback, ignored by client)
- No-cache headers ensure fresh data

### 2. Client-Side Polling Strategy

Smart polling with exponential backoff:

```
Initial:  30 seconds
After 1:  45 seconds (30 * 1.5)
After 2:  67 seconds (45 * 1.5)
After 3: 100 seconds (67 * 1.5)
After 4: 150 seconds (100 * 1.5)
Max:     300 seconds (5 minutes)
```

**Flow:**

- **Initial Check**: Fetch and store version (no notification)
- **Subsequent Checks**: Compare with stored version
- **Version Mismatch**: Show notification (data changed by someone else)
- **After User Action**: Update stored version (prevent false positive)

### 3. Preventing False Positives

```typescript
// ❌ WITHOUT updateLocalVersion:
// 1. User updates data
// 2. Server version changes
// 3. Next poll detects change → FALSE POSITIVE NOTIFICATION

// ✅ WITH updateLocalVersion:
const handleUpdate = async () => {
    await updateUser(data);
    await updateLocalVersion(); // Sync local version with server
    // Next poll won't show notification!
};
```

This ensures notifications **only appear when OTHER users change data**, not when the current user makes changes.

### 4. User Interface

**Desktop**: Bottom-right notification (above theme toggle)

```
┌─────────────────────────────┐
│ 🔄 New Data Available       │
│                             │
│ Refresh to see the latest   │
│ updates from the server.    │
│                             │
│ [Refresh Now]  [Dismiss]    │
└─────────────────────────────┘
```

**Mobile**: Top-center notification

```
     ┌──────────────────┐
     │ 🔄 New Data      │
     │ Available        │
     │                  │
     │ Refresh to see   │
     │ latest updates.  │
     │                  │
     │ [Refresh] [✕]    │
     └──────────────────┘
```

**Features:**

- Auto-dismisses after 10 seconds
- Smooth fade-in/fade-out animations
- Blue design matching app theme
- Z-index 40 (below modals, above content)

---

## Implementation & Usage

### Enable Sync on a Page

```typescript
// app/admin/page.tsx
import {SyncProvider} from "@/components/syncProvider";

export default async function AdminPage() {
    return (
        <SyncProvider enabled = {true} >
            <AdminPanel / >
            </SyncProvider>
    );
}
```

### Use in Components

```typescript
// components/admin/adminPanel.tsx
import {useSync} from "@/components/syncProvider";

export function AdminPanel() {
    const {updateLocalVersion} = useSync();

    const handleUpdate = async () => {
        await fetch('/api/users/123', {
            method: 'PATCH',
            body: JSON.stringify({name: 'New Name'}),
        });

        await fetchUsers(); // Refresh UI
        await updateLocalVersion(); // ✅ Prevent false positive
    };

    return <div>"..." < /div>;
}
```

---

## Pages With Sync Enabled

| Page        | Path          | Enabled | Reason                       |
|-------------|---------------|---------|------------------------------|
| Admin Panel | `/admin`      | ✅       | Live user management         |
| Users View  | `/users`      | ✅       | User CRUD operations         |
| NFC Scan    | `/nfc/[uuid]` | ✅       | Real-time attendance updates |
| Scan Page   | `/scan`       | ❌       | Static page, no live data    |
| Audit Logs  | `/audit`      | ❌       | Read-only, no sync needed    |
| Alerts      | `/alerts`     | ❌       | Has its own page wrapper     |

---

## Components with `updateLocalVersion`

All components that perform mutations call `updateLocalVersion()` to prevent false positives:

### Admin Components

- ✅ `adminPanel.tsx` - Role updates, NFC links, user deletion
- ✅ `pendingApprovals.tsx` - User approvals/rejections
- ✅ `userManagement.tsx` - Bulk updates, bulk deletion
- ✅ `securityCreateUsers.tsx` - User creation (single & bulk)
- ✅ `alertsView.tsx` - Alert status updates

### User Components

- ✅ `userEditDialog.tsx` - User profile edits

### NFC Components

- ✅ `nfcScanView.tsx` - Attendance/bags/food updates

---

## Performance Benefits

1. **Cheap Database Query**: Uses MAX aggregation with indexed columns
2. **Exponential Backoff**: Reduces polling frequency over time (30s → 5min)
3. **No-Cache Headers**: Ensures fresh data on each check
4. **Silent Failures**: Network errors don't bother users
5. **Smart Initial State**: Only shows notification after initial load
6. **Page-Specific**: Only polls on pages with live data
7. **Stable Error Version**: Returns `"0"` on errors to prevent false positives

---

## API Reference

### Request

```http
GET /api/sync/version
Cache-Control: no-store
```

### Response (Success)

```json
{
  "version": "1736400123.456"
}
```

### Response (Error/Empty DB)

```json
{
  "version": "0"
}
```

The client ignores version `"0"` to prevent false positives during errors or when database is empty.

---

## Troubleshooting

### Issue: Notification shows even when no one else updated

**Cause**: Missing `updateLocalVersion()` after mutation

**Fix**:

```typescript
const handleUpdate = async () => {
    await fetch('/api/endpoint', {method: 'PATCH', ...});
    await refreshData();
    await updateLocalVersion(); // ← Add this!
};
```

### Issue: Notification doesn't show when data actually changed

**Cause**:

1. Polling not enabled on page
2. API returning "0" (error state)
3. Database tables have no data yet

**Fix**:

1. Wrap page with `<SyncProvider enabled={true}>`
2. Check `/api/sync/version` endpoint logs
3. Check database for actual timestamp updates

### Issue: Too many API calls

**Cause**: Multiple components calling the hook separately

**Fix**: Use the provider pattern (already implemented)

- Only ONE poll per page via `SyncProvider`
- Components share the context via `useSync()`
- Never call `useSyncNotification()` directly in multiple components

---

## File Locations

### Core Implementation

- API Route: `app/api/sync/version/route.ts`
- Hook: `lib/client/hooks/useSyncNotification.ts`
- Provider: `components/syncProvider.tsx`
- UI Component: `components/syncNotification.tsx`

### Integration Points

- Admin Page: `app/admin/page.tsx`
- Users Page: `app/users/page.tsx`
- NFC Page: `app/nfc/[uuid]/page.tsx`
- Layout: `app/layout.tsx` (old global component removed)

### Components Updated

- 8+ admin/user/NFC components
- All mutation points call `updateLocalVersion()`
