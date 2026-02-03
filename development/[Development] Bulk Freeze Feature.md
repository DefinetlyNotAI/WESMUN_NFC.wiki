# Bulk Freeze/Unfreeze Feature

## Overview

Added bulk freeze/unfreeze functionality for administrators to efficiently manage multiple user accounts at once. This feature is specifically designed for **user role accounts only** - other roles (admin, security, overseer) must be frozen individually through the existing single-user freeze button.

## Features Added

### 1. New API Endpoint

**File:** `app/api/patch/users/freeze/bulk/route.ts`

- **Endpoint:** `PATCH /api/patch/users/freeze/bulk`
- **Authentication:** Required (admin with `canFreezeUsers` or `canUnfreezeUsers` permission)
- **CSRF Protection:** Required
- **Request Body:**
  ```json
  {
    "userIds": ["user-id-1", "user-id-2"],
    "isFrozen": true
  }
  ```
- **Response:**
  ```json
  {
    "success": true,
    "updated": 2,
    "missing": [],
    "forbidden": [],
    "isFrozen": true
  }
  ```

### 2. UI Components

**File:** `components/admin/internal/userManagement.tsx`

Added to the bulk actions section:
- **Bulk Freeze** button (blue styling to match freeze theme)
- **Bulk Unfreeze** button
- Confirmation dialog with operation summary
- Result summary showing:
  - Number of users updated
  - Number of forbidden users (with reasons)
  - Number of missing users

### 3. API Routes Update

**File:** `lib/shared/data/apiRoutes.ts`

Added new route constant:
```typescript
USERS_FREEZE_BULK: '/api/patch/users/freeze/bulk'
```

### 4. Documentation

**File:** `wiki/api/[API's] Users.md`

Added comprehensive API documentation including:
- Endpoint details
- Request/response schemas
- Error responses
- Side effects
- Usage notes

## Security Features

1. **Role Restrictions:**
   - Only affects **user role** accounts
   - Admin users are automatically skipped
   - Cannot freeze yourself

2. **CSRF Protection:**
   - All requests require valid CSRF token

3. **Permission Checks:**
   - Requires `canFreezeUsers` permission (when freezing)
   - Requires `canUnfreezeUsers` permission (when unfreezing)
   - Validates on every request

4. **Audit Logging:**
   - Creates individual audit log for each user
   - Includes `bulkOperation: true` flag
   - Records actor, target, previous state, and new state

5. **Read-Only Mode:**
   - Bulk actions disabled when viewing historical days
   - Disabled when global day is "MUN-End"

## User Experience

### Selection Behavior
- Only **user role** accounts can be bulk-selected
- Frozen users cannot be selected for bulk edit/delete
- Frozen users CAN be selected for bulk freeze/unfreeze
- Checkbox disabled with tooltip for non-selectable users

### Bulk Actions Available
1. **Bulk Edit** - Edit diet, bags, attendance, etc.
2. **Bulk Freeze** - Freeze selected users (blue button)
3. **Bulk Unfreeze** - Unfreeze selected users
4. **Bulk Delete** - Delete selected users (red button)

### Confirmation Dialog
- Shows number of selected users
- Explains what will happen
- Lists automatic skip conditions:
  - Admin users
  - Yourself
  - Users already in desired state
- Displays results summary after operation

### Result Handling
- **Updated:** Count of successfully modified users
- **Forbidden:** Users that couldn't be modified (with reasons)
- **Missing:** User IDs that don't exist in database
- Operation succeeds even if some users are skipped

## Technical Implementation

### State Management
```typescript
const [bulkFreezeLoading, setBulkFreezeLoading] = useState(false)
const [bulkFreezeOpen, setBulkFreezeOpen] = useState(false)
const [bulkFreezeAction, setBulkFreezeAction] = useState<'freeze' | 'unfreeze'>('freeze')
const [bulkFreezeResult, setBulkFreezeResult] = useState<null | {
    updated: number;
    missing: number;
    forbidden: number
}>(null)
```

### API Call Pattern
```typescript
const res = await csrfFetch(PATCH.USERS_FREEZE_BULK, {
    method: 'PATCH',
    body: JSON.stringify({
        userIds: Array.from(selectedIds),
        isFrozen: bulkFreezeAction === 'freeze'
    })
})
```

### Audit Log Entry
```typescript
await createAuditLog({
    actorId: user.id,
    targetUserId: targetUser.id,
    action: isFrozen ? "user_frozen" : "user_unfrozen",
    details: {
        targetName: targetUser.name,
        targetEmail: targetUser.email,
        previousState: !isFrozen,
        newState: isFrozen,
        bulkOperation: true
    },
    ipAddress: request.headers.get("x-forwarded-for") || undefined,
    userAgent: request.headers.get("user-agent") || undefined,
})
```

## Usage Scenarios

### Scenario 1: Freeze Multiple Delegates
**Use Case:** Conference ends, admin wants to preserve delegate data

1. Select multiple user role delegates
2. Click "Bulk Freeze"
3. Confirm action
4. Users are now protected from modification

### Scenario 2: Unfreeze for Updates
**Use Case:** Need to update frozen users' information

1. Select frozen users
2. Click "Bulk Unfreeze"
3. Confirm action
4. Users can now be edited

### Scenario 3: Mixed Selection Handling
**Use Case:** Selected users include forbidden accounts

**Selection:**
- 5 user role accounts
- 1 admin account
- 1 is yourself

**Result:**
- 5 users frozen successfully
- 2 skipped (admin and yourself)
- Summary shows: Updated: 5, Forbidden: 2

## Error Handling

### Client-Side
- Validates at least one user selected
- Shows loading state during operation
- Displays success/error messages
- Retries available on failure

### Server-Side
- Validates request body
- Checks permissions
- Validates user exists
- Checks freeze eligibility
- Transaction-like behavior (validates all before updating)

## Integration Points

1. **Admin Panel:**
   - Located in User Management tab
   - Requires admin role
   - Works with day view selector

2. **Sync System:**
   - Updates local version after operation
   - Prevents false positive notifications

3. **Audit System:**
   - Individual logs for each user
   - Includes bulk operation flag
   - Tracks actor and target

## Notes

- **Role Limitation:** Only user role accounts can be bulk-frozen. This is by design to prevent accidental freezing of critical staff accounts.
- **Individual Control:** Admin, security, and overseer roles must use the individual freeze button (snowflake icon) if freezing is needed.
- **Frozen State:** Frozen users show blue "Frozen" badge in the table
- **Button Styling:** Bulk Freeze button uses blue styling to match the freeze theme
- **Selection Logic:** Only unfrozen user role accounts can be selected for bulk edit/delete
- **Unfreeze Selection:** Frozen users CAN be selected for bulk freeze/unfreeze operations
