# Emergency Admin Permission Bypass

## Overview

Emergency admin users now **automatically bypass ALL permission checks programmatically**. No manual permission
configuration is needed - the system detects emergency admin users and grants them unrestricted access to all features.

## Quick Start

### How Emergency Admin is Detected

An emergency admin is identified by either:

- **Email** matches `process.env.EMERGENCY_ADMIN_USERNAME`
- **OR** Name equals `"Emergency Admin"`

### What Happens Automatically

When an emergency admin is detected:

- [x] ALL 23 permission checks automatically return `true`
- [x] No role restrictions apply
- [x] Full system access is granted immediately
- [x] Works regardless of the user's assigned role

---

## Implementation Details

### `isEmergencyAdmin()`

```typescript
export function isEmergencyAdmin(user: { email?: string; name?: string }): boolean {}
```

**Purpose**: Check if a user is an emergency admin based on their email or name.

**Parameters**:

- `user` - User object containing at least `email` and/or `name`

**Returns**: `true` if user is emergency admin, `false` otherwise

**Example**:

```typescript
import { isEmergencyAdmin } from "@/lib/shared/utils/permissions"

const emergencyAdmin = { email: "admin@wesmun.com", name: "Emergency Admin" }
const regularUser = { email: "user@example.com", name: "John Doe" }

isEmergencyAdmin(emergencyAdmin) // → true ✅
isEmergencyAdmin(regularUser)    // → false ❌
```

---

### `hasPermission()`

```typescript
export function hasPermission(
    role: UserRole, 
    permission: Permission,
    user?: { email?: string; name?: string }
): boolean {}
```

**Parameters**:

- `role` - The user's role (user, security, overseer, admin)
- `permission` - The permission to check (e.g., "canViewAuditLogs")
- `user` - Optional user object to enable emergency admin bypass

**Returns**: `true` if it has valid permission or is emergency admin, `false` otherwise

**Example**:

```typescript
import { hasPermission } from "@/lib/shared/utils/permissions"

const emergencyAdmin = { email: "admin@wesmun.com", name: "Emergency Admin", role: "admin" }
const regularAdmin = { email: "regular@example.com", name: "Regular Admin", role: "admin" }

// Emergency admin bypasses all checks (even restricted permissions)
hasPermission(emergencyAdmin.role, "canModifyAuditLogs", emergencyAdmin)  // → true ✅

// Regular admin follows normal role-based permissions
hasPermission(regularAdmin.role, "canModifyAuditLogs", regularAdmin)      // → false ❌

// Emergency admin gets access even with "user" role
hasPermission("user", "canManageUsers", emergencyAdmin)                   // → true ✅
```

---

### Also Updated: Helper Functions

All permission helper functions now support emergency admin bypass:

#### `canUpdateField()`

```typescript
export function canUpdateField(
    role: UserRole, 
    field: "diet" | "allergens",
    user?: { email?: string; name?: string }
): boolean {}
```

#### `canUpdateBagsChecked()`

```typescript
export function canUpdateBagsChecked(
    role: UserRole, 
    value: boolean,
    user?: { email?: string; name?: string }
): boolean {}
```

#### `canUpdateAttendance()`

```typescript
export function canUpdateAttendance(
    role: UserRole, 
    value: boolean,
    user?: { email?: string; name?: string }
): boolean {}
```

#### `canUpdateFoodReceived()`

```typescript
export function canUpdateFoodReceived(
    role: UserRole, 
    value: boolean,
    user?: { email?: string; name?: string }
): boolean {}
```

All accept an optional `user` parameter and bypass permission checks for emergency admin.

---

## Usage Guide

### In API Routes

**Before** (old code - still works):

```typescript
import {hasPermission} from "@/lib/shared/utils/permissions"
import {getCurrentUser} from "@/lib/shared/utils/session"

export async function GET(request: NextRequest) {
    const user = await getCurrentUser()

    if (!user) {
        return NextResponse.json({error: "Unauthorized"}, {status: 401})
    }

    // Old usage - no emergency admin bypass
    if (!hasPermission(user.role, "canViewAuditLogs")) {
        return NextResponse.json({error: "Forbidden"}, {status: 403})
    }

    // ... rest of code
}
```

**After** (recommended - with emergency admin bypass):

```typescript
import {hasPermission} from "@/lib/shared/utils/permissions"
import {getCurrentUser} from "@/lib/shared/utils/session"

export async function GET(request: NextRequest) {
    const user = await getCurrentUser()

    if (!user) {
        return NextResponse.json({error: "Unauthorized"}, {status: 401})
    }

    // New usage - emergency admin bypass enabled
    if (!hasPermission(user.role, "canViewAuditLogs", user)) {
        return NextResponse.json({error: "Forbidden"}, {status: 403})
    }

    // ... rest of code
}
```

**What Changed**: Simply add `, user` as the third parameter!

---

### Migration Checklist

To enable emergency admin bypass in existing code:

- [ ] Import `hasPermission` from `@/lib/shared/utils/permissions`
- [ ] Get the current user with `getCurrentUser()`
- [ ] Add `user` as third parameter to all `hasPermission()` calls
- [ ] Add `user` as third parameter to helper functions if used
- [ ] Test with emergency admin credentials

**Search & Replace Pattern**:

```
Find:    hasPermission(user.role, "permission")
Replace: hasPermission(user.role, "permission", user)
```

---

## Test Cases

### Test 1: Regular Admin (No Bypass)

```typescript
const regularAdmin = { 
    email: "admin@example.com", 
    name: "Regular Admin", 
    role: "admin" 
}

// Regular admin follows normal role permissions
hasPermission(regularAdmin.role, "canViewAuditLogs", regularAdmin)     // → false ❌
hasPermission(regularAdmin.role, "canModifyAuditLogs", regularAdmin)   // → false ❌
hasPermission(regularAdmin.role, "canManageUsers", regularAdmin)       // → true ✅
```

### Test 2: Emergency Admin (Full Bypass)

```typescript
const emergencyAdmin = { 
    email: "emergency@wesmun.com",  // Matches EMERGENCY_ADMIN_USERNAME
    name: "Emergency Admin", 
    role: "admin" 
}

// ALL permissions return true for emergency admin
hasPermission(emergencyAdmin.role, "canViewAuditLogs", emergencyAdmin)     // → true ✅
hasPermission(emergencyAdmin.role, "canModifyAuditLogs", emergencyAdmin)   // → true ✅
hasPermission(emergencyAdmin.role, "canModifyAlerts", emergencyAdmin)      // → true ✅
hasPermission(emergencyAdmin.role, "canManageUsers", emergencyAdmin)       // → true ✅
hasPermission(emergencyAdmin.role, "canViewAlerts", emergencyAdmin)        // → true ✅
```

### Test 3: Emergency Admin with "user" Role (Still Full Access)

```typescript
const emergencyAdminAsUser = { 
    email: "emergency@wesmun.com",  // Matches EMERGENCY_ADMIN_USERNAME
    name: "Emergency Admin", 
    role: "user"  // Even with basic role...
}

// Still gets full access due to emergency admin detection
hasPermission("user", "canManageUsers", emergencyAdminAsUser)           // → true ✅
hasPermission("user", "canUpdateGlobalDayState", emergencyAdminAsUser)  // → true ✅
hasPermission("user", "canModifyAuditLogs", emergencyAdminAsUser)       // → true ✅
```

---

## Permissions List

Emergency admin automatically has access to **ALL 23 permissions**:

### View/Read Permissions

1. [x] `canViewUsers` - View user data via scanning
2. [x] `canViewAdminPanel` - Access admin panel page
3. [x] `canViewAllUsers` - View full user list anytime
4. [x] `canViewStats` - View statistics dashboard
5. [x] `canViewAlerts` - View security alerts
6. [x] `canViewAuditLogs` - Read audit logs

### User State/Metadata Actions

7. [x] `canSetBagsChecked` - Mark bags as checked
8. [x] `canUnsetBagsChecked` - Unmark bags as checked
9. [x] `canSetAttendance` - Mark attendance (check-in)
10. [x] `canUnsetAttendance` - Unmark attendance (check-out)
11. [x] `canSetFoodReceived` - Mark food as received
12. [x] `canUnsetFoodReceived` - Unmark food as received
13. [x] `canUpdateDiet` - Modify user diet information
14. [x] `canUpdateAllergens` - Modify user allergen information

### High-Level Administrative Permissions

15. [x] `canManageUsers` - Full user management (create, update, delete)
16. [x] `canApproveUsers` - Approve/reject pending users
17. [x] `canUpdateGlobalDayState` - Update global day state
18. [x] `canModifyAuditLogs` - Modify/delete audit logs
19. [x] `canModifyAlerts` - Modify/delete alert logs

---

## Configuration

### Environment Variables

Set these in your `.env` or `.env.local` file:

```env
EMERGENCY_ADMIN_USERNAME=emergency@wesmun.com
EMERGENCY_ADMIN_PASSWORD=your-secure-password-here
...
```

### How Emergency Admin is Created

1. When someone logs in with credentials matching `NEXT_PUBLIC_EMERGENCY_ADMIN_EMAIL`, `EMERGENCY_ADMIN_PASSWORD` and/or `NEXT_PUBLIC_EMERGENCY_ADMIN_NAME`
2. System automatically creates emergency admin user with role_id = 4 (admin role)
3. User is created with `approval_status = 'approved'`
4. Special audit log entry is created with action `emergency_admin_login`

### First-Time Setup

```bash
# 1. Set environment variables
echo "EMERGENCY_ADMIN_USERNAME=admin@wesmun.com" >> .env.local
echo "EMERGENCY_ADMIN_PASSWORD=SecurePassword123!" >> .env.local

# 2. Restart your application
npm run dev

# 3. Login with emergency admin credentials
# The user will be auto-created on first login
```

---

## Security Considerations

- Emergency admin credentials are checked against environment variables
- The bypass is programmatic - it doesn't modify the database
- Regular admins do NOT have this bypass (only emergency admin)
- All actions are still logged in audit_logs table
- Emergency admin can be identified in logs by email or `emergency_admin_login` action

---

## Benefits

| Benefit          | Description                                            |
|------------------|--------------------------------------------------------|
| **Automatic**    | Emergency admin bypass is automatic and programmatic   |
| **Secure**       | Based on environment variable configuration            |
| **Complete**     | Bypasses ALL permission restrictions                   |
| **Consistent**   | Works across all permission utility functions          |
| **Maintainable** | Single source of truth for emergency admin detection   |
| **Zero Config**  | No database changes or manual permission grants needed |

---

## Troubleshooting

### Emergency Admin Not Getting Access

**Problem**: Emergency admin user doesn't have full access

**Solutions**:

1. [x] Check `NEXT_PUBLIC_EMERGENCY_ADMIN_EMAIL`, `EMERGENCY_ADMIN_PASSWORD` and `NEXT_PUBLIC_EMERGENCY_ADMIN_NAME` are set correctly in `.env`
2. [x] Ensure you're passing `user` object to `hasPermission()` calls
3. [x] Verify email matches exactly (case-insensitive comparison)
4. [x] Check user object has `email` property
5. [x] Restart application after changing `.env` variables

### Permission Checks Not Working

**Problem**: Permission checks return unexpected results

**Solutions**:

1. [x] Ensure you're importing from correct path: `@/lib/shared/utils/permissions`
2. [x] Check that `user` parameter is being passed to enable bypass
3. [x] Verify `getCurrentUser()` returns a valid user object
4. [x] Check for TypeScript errors in IDE

### Environment Variable Not Found

**Problem**: `process.env.EMERGENCY_ADMIN_USERNAME` is undefined

**Solutions**:

1. [x] Create `.env.local` file in project root
2. [x] Add `EMERGENCY_ADMIN_USERNAME=your-email@example.com`
3. [x] Restart development server
4. [x] For production, set environment variables in hosting platform

---

## Related Documentation

- [**[Development] Permissions.md**](%5BDevelopment%5D%20Permissions.md) - Complete permission system documentation
- [**[Development] PBAC System.md**](%5BDevelopment%5D%20PBAC%20System.md) - Permission-Based Access Control overview
- [**[API's] Authentication.md**](../api/%5BAPI's%5D%20Authentication.md) - Emergency admin login flow
- [**[API's] Audit.md**](../api/%5BAPI's%5D%20Audit.md) - Audit logging for emergency admin actions

---

## File Locations

| File                              | Description                              |
|-----------------------------------|------------------------------------------|
| `lib/shared/utils/permissions.ts` | Core implementation of permission bypass |
| `lib/shared/data/permissions.ts`  | Role-based permission definitions        |
| `lib/server/utils/auth.ts`        | Emergency admin creation and login       |
| `types/permissions.ts`            | TypeScript type definitions              |

---
