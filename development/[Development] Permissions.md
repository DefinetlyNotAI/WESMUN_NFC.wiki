# Permissions System Documentation

This document describes the permissions system used in the WESMUN NFC application.

## Overview

The permissions system provides fine-grained access control for different user roles. Each role has a specific set of
permissions that determine what actions they can perform in the application.

## Permission Types

All available permissions are defined in the `Permission` type:

```typescript
export type Permission =
    | "canViewOwnProfile"
    | "canUpdateOwnProfile"
    | "canViewAllUsers"
    | "canSetBagsChecked"
    | "canUnsetBagsChecked"
    | "canSetAttendance"
    | "canUnsetAttendance"
    | "canSetFoodReceived"
    | "canUnsetFoodReceived"
    | "canUpdateDiet"
    | "canUpdateAllergens"
    | "canManageUsers"
    | "canViewAuditLogs"
    | "canApproveUsers"
    | "canUpdateGlobalDayState"
    | "canViewStats"
```

## Permission Definitions

### Profile Permissions

- **canViewOwnProfile**: User can view their own profile details and related API reads
- **canUpdateOwnProfile**: User can update their own profile fields (non-admin self-service edits only)

### User Management Permissions

- **canViewAllUsers**: Can view the full users list and read other users' profiles (e.g., Users page, GET /api/users)
- **canManageUsers**: Full user management actions (create, update, delete, bulk ops, role changes where allowed)
- **canApproveUsers**: Can approve or reject pending users (Admin approval queue and related endpoints)

### Scanning & Tracking Permissions

- **canSetBagsChecked**: Can mark bags as checked (set bags_checked to true)
- **canUnsetBagsChecked**: Can unmark bags as checked (set bags_checked to false)
- **canSetAttendance**: Can mark attendance as true (check-in scanning or manual check-in)
- **canUnsetAttendance**: Can mark attendance as false (check-out or undo check-in)
- **canSetFoodReceived**: Can mark food as received (set received_food to true)
- **canUnsetFoodReceived**: Can unmark food as received (set received_food to false)

### Data Management Permissions

- **canUpdateDiet**: Can modify user diet information (e.g., dietary preferences or needs data field)
- **canUpdateAllergens**: Can modify user allergen information (medical/safety data field)

### System Permissions

- **canViewAuditLogs**: Can read audit logs (Audit Logs page and /api/audit endpoints)
- **canUpdateGlobalDayState**: Can update the global day state (day1, day2, day3, MUN-End) - admin only
- **canViewStats**: Can view statistics dashboard (real-time attendance, bags, food distribution, scan frequency)

## Helper Functions

The permissions system provides several helper functions for checking permissions:

### Basic Permission Check

```
hasPermission(role: UserRole, permission: Permission): boolean
```

Check if a specific role has a specific permission.

**Example:**

```typescript
if (hasPermission(user.role, "canViewAllUsers")) {
    // Show users list
}
```

### Multiple Permission Checks

```
hasAnyPermission(role: UserRole, permissions: Permission[]): boolean
hasAllPermissions(role: UserRole, permissions: Permission[]): boolean
```

Check if a role has ANY or ALL of the specified permissions.

**Examples:**

```typescript
// Check if user can perform any user management action
if (hasAnyPermission(role, ["canManageUsers", "canApproveUsers"])) {
    // Show admin panel
}

// Check if user has all required permissions
if (hasAllPermissions(role, ["canViewAllUsers", "canManageUsers"])) {
    // Show advanced user management features
}
```

### Field-Specific Updates

```
canUpdateBagsChecked(role: UserRole, value: boolean): boolean
canUpdateAttendance(role: UserRole, value: boolean): boolean
canUpdateFoodReceived(role: UserRole, value: boolean): boolean
```

Check if a role can update specific boolean fields to specific values. This enforces separate permissions for setting
and unsetting values.

**Examples:**

```typescript
// Check if user can mark bags as checked
if (canUpdateBagsChecked(role, true)) {
    // Allow marking bags as checked
}

// Check if user can unmark bags
if (canUpdateBagsChecked(role, false)) {
    // Allow unmarking bags
}
```

### Profile Field Updates

```
canUpdateProfileField(
    role: UserRole,
    field: "diet" | "allergens" | "bagsChecked" | "attendance" | "receivedFood",
    newValue?: boolean
): boolean
```

Centralized validator for all profile field updates.

**Example:**

```typescript
if (canUpdateProfileField(role, "diet")) {
    // Allow diet update
}

if (canUpdateProfileField(role, "attendance", true)) {
    // Allow marking attendance
}
```

### Convenience Functions

```
getRolePermissions(role: UserRole): Record<Permission, boolean>
getEnabledPermissions(role: UserRole): Permission[]
canPerformUserManagement(role: UserRole): boolean
canPerformScanActions(role: UserRole): boolean
isAdminRole(role: UserRole): boolean
```

**Examples:**

```typescript
// Get all permissions for a role
const permissions = getRolePermissions("security");

// Get list of enabled permissions
const enabled = getEnabledPermissions("admin");
// Returns: ["canViewOwnProfile", "canUpdateOwnProfile", ...]

// Check if user can perform scanning actions
if (canPerformScanActions(role)) {
    // Show scanner interface
}

// Check if user is admin
if (isAdminRole(role)) {
    // Show admin-only features
}
```

## Usage in API Routes

```typescript
import {hasPermission, canUpdateAttendance} from "@/types"

export async function POST(req: Request) {
    const session = await getServerSession(authOptions)
    if (!session?.user?.role) {
        return NextResponse.json({error: "Unauthorized"}, {status: 401})
    }

    // Check specific permission
    if (!hasPermission(session.user.role, "canViewAllUsers")) {
        return NextResponse.json({error: "Forbidden"}, {status: 403})
    }

    // Check field update permission
    const {attendance} = await req.json()
    if (attendance !== undefined) {
        if (!canUpdateAttendance(session.user.role, attendance)) {
            return NextResponse.json({error: "Insufficient permissions"}, {status: 403})
        }
    }

    // Proceed with action...
}
```

## Usage in Components

```typescript
"use client"
import {hasPermission} from "@/types"
import {useSession} from "next-auth/react"

export function UserManagementPanel() {
    const {data: session} = useSession()
    const userRole = session?.user?.role

    if (!userRole || !hasPermission(userRole, "canManageUsers")) {
        return <div>"Access Denied" < /div>
    }

    return (
        <div>
            {/* User management interface */}
        < /div>
    )
}
```

## Adding New Permissions

To add a new permission:

1. **Update the Permission type** in `lib/shared/data/permissions.ts`:
   ```typescript
   export type Permission = 
       | "canViewOwnProfile"
       // ... existing permissions
       | "canNewPermission"  // Add here
   ```

2. **Add the permission to all roles** in the PERMISSIONS object:
   ```typescript
   export const PERMISSIONS = {
       user: {
           // ... existing permissions
           canNewPermission: false,
       },
       security: {
           // ... existing permissions
           canNewPermission: false,
       },
       // ... etc for all roles
   }
   ```

3. **Document the permission** in the permission meanings section

4. **Use the permission** in your code:
   ```typescript
   if (hasPermission(role, "canNewPermission")) {
       // Execute action
   }
   ```

## Best Practices

1. **Always check permissions on the server side** - Client-side checks are for UI only
2. **Use the most specific permission** - Don't use `canManageUsers` if you only need `canViewAllUsers`
3. **Check both set and unset permissions** - For boolean fields, always verify both directions
4. **Use helper functions** - They provide better type safety and clearer intent
5. **Document permission requirements** - Always document which permissions an API endpoint requires
6. **Fail securely** - Default to denying access if permissions are unclear

## Security Notes

- All permissions are checked server-side in API routes
- Client-side permission checks are only for UI rendering
- Never trust client-provided role information
- Always validate permissions on every API request
- Permissions are immutable once assigned to a role (require code changes to modify)

