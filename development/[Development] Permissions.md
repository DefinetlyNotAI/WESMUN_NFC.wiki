# Permissions System Documentation

This document describes the permissions system used in the WESMUN NFC application.

## Overview

The permissions system provides fine-grained access control for different user roles. Each role has a specific set of
permissions that determine what actions they can perform in the application.

**Key Principle**: All authorization in the system is **permission-based**, not role-based. Never check roles directly
in code - always use the provided helper functions.

## Permission Types

All available permissions are defined in the `Permission` type in `types/permissions.ts`:

```typescript
export type Permission =
    | "canViewAdminPanel"      // View permissions (pages/data reading)
    | "canViewAllUsers"
    | "canViewUsers"
    | "canViewStats"
    | "canViewAlerts"
    | "canViewAuditLogs"
    | "canSetBagsChecked"      // Action permissions (user metadata)
    | "canUnsetBagsChecked"
    | "canSetAttendance"
    | "canUnsetAttendance"
    | "canSetFoodReceived"
    | "canUnsetFoodReceived"
    | "canUpdateDiet"
    | "canUpdateAllergens"
    | "canManageUsers"         // Administrative permissions
    | "canFreezeUsers"
    | "canUnfreezeUsers"
    | "canApproveUsers"
    | "canUpdateGlobalDayState"
    | "canModifyAuditLogs"
    | "canModifyAlerts"
```

## Permission Definitions

### View Permissions (Page Access & Data Reading)

- **canViewAdminPanel**: Can access the admin panel page (`/admin`)
- **canViewUsers**: Can access user data via scanning (scan page and NFC endpoints)
- **canViewAllUsers**: Can view the full users list and access `/users` page at any time (also enables export)
- **canViewStats**: Can view statistics dashboard (real-time attendance, bags, food distribution, scan frequency)
- **canViewAlerts**: Can view security alerts from intelligent activity detection system
- **canViewAuditLogs**: Can read audit logs (Audit Logs page and `/api/audit` endpoints)

### Action Permissions (User Metadata Modification)

- **canSetBagsChecked**: Can mark bags as checked (set `bags_checked` to `true`)
- **canUnsetBagsChecked**: Can unmark bags as checked (set `bags_checked` to `false`)
- **canSetAttendance**: Can mark attendance as true (check-in scanning or manual check-in)
- **canUnsetAttendance**: Can mark attendance as false (check-out or undo check-in)
- **canSetFoodReceived**: Can mark food as received (set `received_food` to `true`)
- **canUnsetFoodReceived**: Can unmark food as received (set `received_food` to `false`)
- **canUpdateDiet**: Can modify user diet information (dietary preferences data field)
- **canUpdateAllergens**: Can modify user allergen information (medical/safety data field)

### Administrative Permissions (System State Modification)

- **canManageUsers**: Full user management actions (create, update, delete, bulk operations, role changes where allowed)
- **canFreezeUsers**: Can freeze user accounts (prevent user actions while keeping the account active)
- **canUnfreezeUsers**: Can unfreeze user accounts (restore access to frozen accounts)
- **canApproveUsers**: Can approve or reject pending users (Admin approval queue and related endpoints) - *Note:
  Currently defined but approval endpoints use `canManageUsers` instead*
- **canUpdateGlobalDayState**: Can update the global day state (day1, day2, day3, MUN-End)
- **canModifyAuditLogs**: Can modify or delete audit logs (not granted to any role by default)
- **canModifyAlerts**: Can modify or delete alert logs (not granted to any role by default)

## Role Permission Matrix

The permissions for each role are defined in `lib/shared/data/permissions.ts`:

| Role         | canViewAdminPanel | canViewAllUsers | canViewUsers | canManageUsers | canFreezeUsers | canUnfreezeUsers | canSetAttendance | canSetBagsChecked | canSetFoodReceived | canUpdateDiet | canViewStats | canViewAlerts | canViewAuditLogs | canUpdateGlobalDayState |
|--------------|-------------------|-----------------|--------------|----------------|----------------|------------------|------------------|-------------------|--------------------|---------------|--------------|---------------|------------------|-------------------------|
| **user**     | ❌                 | ❌               | ❌            | ❌              | ❌              | ❌                | ❌                | ❌                 | ❌                  | ❌             | ❌            | ❌             | ❌                | ❌                       |
| **overseer** | ❌                 | ❌               | ✅            | ❌              | ❌              | ❌                | ❌                | ❌                 | ❌                  | ❌             | ❌            | ❌             | ❌                | ❌                       |
| **security** | ❌                 | ❌               | ✅            | ❌              | ❌              | ❌                | ✅                | ✅                 | ✅                  | ✅             | ❌            | ❌             | ❌                | ❌                       |
| **admin**    | ✅                 | ✅               | ✅            | ✅              | ✅              | ✅                | ✅                | ✅                 | ✅                  | ✅             | ✅            | ✅             | ❌                | ✅                       |

## Helper Functions

The permissions system provides several helper functions in `lib/shared/utils/permissions.ts`:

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

### Field-Specific Update Checks

```
canUpdateBagsChecked(role: UserRole, value: boolean): boolean
canUpdateAttendance(role: UserRole, value: boolean): boolean
canUpdateFoodReceived(role: UserRole, value: boolean): boolean
canUpdateField(role: UserRole, field: "diet" | "allergens"): boolean
```

Check if a role can update specific fields. For boolean fields, this enforces separate permissions for setting and
unsetting values.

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

// Check diet/allergen update permissions
if (canUpdateField(role, "diet")) {
    // Allow diet update
}
```

### Utility Functions

```
isProtectedRole(role: UserRole): boolean
```

Check if a user with the given role is protected from deletion in bulk operations. Protected users include those with
elevated permissions (admin, security, overseer).

**Example:**

```typescript
if (isProtectedRole(user.role)) {
    // Cannot be bulk deleted
}
```

## Usage in API Routes

```typescript
import {hasPermission} from "@/lib/shared/utils/permissions"
import {getCurrentUser} from "@/lib/shared/utils/session"
import {NextResponse} from "next/server"

export async function GET(request: Request) {
    const user = await getCurrentUser()

    if (!user) {
        return NextResponse.json({error: "Unauthorized"}, {status: 401})
    }

    // Check specific permission
    if (!hasPermission(user.role, "canViewAllUsers")) {
        return NextResponse.json({error: "Forbidden"}, {status: 403})
    }

    // Proceed with action...
}
```

## Usage in Pages (Server Components)

```tsx
import {redirect} from "next/navigation"
import {hasPermission} from "@/lib/shared/utils/permissions"
import {getCurrentUser} from "@/lib/shared/utils/session"

export default async function AdminPage() {
    const user = await getCurrentUser()

    if (!user) {
        redirect("/auth/signin")
    }

    // Check permission instead of role
    if (!hasPermission(user.role, "canViewAdminPanel")) {
        redirect("/")
    }

    return <AdminPanel />
}
```

## Usage in Client Components

```tsx
"use client"
import {hasPermission, canUpdateBagsChecked} from "@/lib/shared/utils/permissions"
import {useSession} from "next-auth/react"

export function ScannerInterface() {
    const {data: session} = useSession()
    const userRole = session?.user?.role

    if (!userRole) return null

    const canSetBags = canUpdateBagsChecked(userRole, true)
    const canUnsetBags = canUpdateBagsChecked(userRole, false)

    return (
        <div>
            {canSetBags && <button>Mark Bags Checked</button>}
            {canUnsetBags && <button>Unmark Bags</button>}
        </div>
    )
}
```

## Current Implementation: API Routes & Page Permissions

This section documents the actual permission requirements for all pages and API endpoints in the system.

### Pages

| Page Path     | Required Permission                                                            | Description                                         |
|---------------|--------------------------------------------------------------------------------|-----------------------------------------------------|
| `/admin`      | `canViewAdminPanel` + `canViewAllUsers` + `canApproveUsers` + `canManageUsers` | Admin panel with user management and approval queue |
| `/users`      | `canViewAllUsers`                                                              | Full users list view and management                 |
| `/scan`       | `canViewUsers`                                                                 | Scanner interface for NFC scanning                  |
| `/nfc/[uuid]` | `canViewUsers`                                                                 | Individual NFC scan result view                     |
| `/stats`      | `canViewStats`                                                                 | Statistics dashboard                                |
| `/alerts`     | `canViewAlerts`                                                                | Security alerts view                                |
| `/audit`      | `canViewAuditLogs`                                                             | Audit logs viewer                                   |

**Note**: The admin page requires multiple permissions because the AdminPanel component uses various APIs that each have
their own permission requirements.

### API Endpoints

#### User Management APIs

| Endpoint                          | Method   | Required Permission(s)                     | Description                                            |
|-----------------------------------|----------|--------------------------------------------|--------------------------------------------------------|
| `/api/users/get`                  | GET      | `canViewAllUsers`                          | Get all users with profiles                            |
| `/api/users/export`               | GET/POST | `canViewAllUsers`                          | Export user data as CSV/PDF                            |
| `/api/users/bulk/update`          | PATCH    | `canManageUsers` + field-level permissions | Bulk update user profiles/roles (validates each field) |
| `/api/users/bulk/delete`          | POST     | `canManageUsers`                           | Bulk delete users (with role protection)               |
| `/api/users/create/[userId]`      | PATCH    | `canManageUsers`                           | Update individual user data                            |
| `/api/users/create/dataOnly`      | POST     | `canManageUsers`                           | Create user data without auth                          |
| `/api/users/create/users/bulk`    | POST     | `canManageUsers`                           | Bulk create users                                      |
| `/api/users/create/dataOnly/bulk` | POST     | `canManageUsers`                           | Bulk create user data                                  |

#### Admin APIs

| Endpoint                 | Method | Required Permission(s) | Description                    |
|--------------------------|--------|------------------------|--------------------------------|
| `/api/admin/getPending`  | GET    | `canApproveUsers`      | Get pending user approvals     |
| `/api/admin/approveUser` | POST   | `canApproveUsers`      | Approve or reject pending user |

#### NFC/Scanning APIs

| Endpoint                   | Method | Required Permission(s) | Description                                     |
|----------------------------|--------|------------------------|-------------------------------------------------|
| `/api/users/update/[uuid]` | GET    | `canViewUsers`         | Get user data by NFC UUID (scans automatically) |
| `/api/users/link`          | POST   | `canManageUsers`       | Create NFC link for user                        |

#### Stats & Monitoring APIs

| Endpoint          | Method | Required Permission(s) | Description         |
|-------------------|--------|------------------------|---------------------|
| `/api/get/stats`  | GET    | `canViewStats`         | Get statistics data |
| `/api/get/alerts` | GET    | `canViewAlerts`        | Get security alerts |

#### Audit APIs

| Endpoint                | Method | Required Permission(s) | Description                 |
|-------------------------|--------|------------------------|-----------------------------|
| `/api/audit`            | GET    | `canViewAuditLogs`     | Get audit logs with filters |
| `/api/audit/[id]`       | DELETE | `canModifyAuditLogs`   | Delete single audit log     |
| `/api/audit/bulkDelete` | DELETE | `canModifyAuditLogs`   | Bulk delete audit logs      |

#### Day System APIs

| Endpoint                            | Method | Required Permission(s)    | Description                  |
|-------------------------------------|--------|---------------------------|------------------------------|
| `/api/daySystem/globalState/get`    | GET    | Authenticated only        | Get current global day state |
| `/api/daySystem/globalState/update` | PATCH  | `canUpdateGlobalDayState` | Update global day state      |

#### Auth APIs

| Endpoint                 | Method | Required Permission(s) | Description           |
|--------------------------|--------|------------------------|-----------------------|
| `/api/auth/login`        | POST   | None (public)          | User login            |
| `/api/auth/register`     | POST   | None (public)          | User registration     |
| `/api/auth/logout`       | POST   | Authenticated only     | User logout           |
| `/api/auth/validateUser` | POST   | Authenticated only     | Validate user session |
| `/api/auth/csrf`         | GET    | None (public)          | Get CSRF token        |

### Field-Level Permissions (Used in Client Components)

When updating user profiles, client components check fine-grained permissions:

| Field           | Set Permission       | Unset Permission       | Notes                                       |
|-----------------|----------------------|------------------------|---------------------------------------------|
| `bags_checked`  | `canSetBagsChecked`  | `canUnsetBagsChecked`  | Security can set/unset, admin can set/unset |
| `attendance`    | `canSetAttendance`   | `canUnsetAttendance`   | Security can set/unset, admin can set/unset |
| `received_food` | `canSetFoodReceived` | `canUnsetFoodReceived` | Security can set only, admin can set/unset  |
| `diet`          | `canUpdateDiet`      | `canUpdateDiet`        | Security and admin can update               |
| `allergens`     | `canUpdateAllergens` | `canUpdateAllergens`   | Admin only can update                       |

**Implementation Location**: These checks are performed in:

- Client: `components/nfc/nfcScanView.tsx`
- Server: `app/api/users/bulk/update/route.ts`

### Permission Check Patterns

#### Server-Side (API Routes)

```typescript
const user = await getCurrentUser()
if (!user) {
    return NextResponse.json({error: "Unauthorized"}, {status: 401})
}
if (!hasPermission(user.role, "canViewAllUsers")) {
    return NextResponse.json({error: "Forbidden"}, {status: 403})
}
```

#### Server-Side (Pages)

```typescript
const user = await getCurrentUser()
if (!user) {
    redirect("/auth/signin")
}
if (!hasPermission(user.role, "canViewAdminPanel")) {
    redirect("/")
}
```

#### Client-Side (React Components)

```typescript
const canSetBags = canUpdateBagsChecked(userRole as UserRole, true)
const canUnsetBags = canUpdateBagsChecked(userRole as UserRole, false)
const canUpdateDiet = hasPermission(userRole as UserRole, "canUpdateDiet")
```

## Adding New Permissions

To add a new permission:

1. **Update the Permission type** in `types/permissions.ts`:
   ```typescript
   export type Permission = 
       | "canViewAdminPanel"
       // ... existing permissions
       | "canNewPermission"  // Add here
   ```

2. **Add the permission to all roles** in `lib/shared/data/permissions.ts`:
   ```typescript
   export const PERMISSIONS: Record<UserRole, PermissionConfig> = {
       user: {
           // ... existing permissions
           canNewPermission: false,
       },
       overseer: {
           // ... existing permissions
           canNewPermission: false,
       },
       security: {
           // ... existing permissions
           canNewPermission: false,
       },
       admin: {
           // ... existing permissions
           canNewPermission: true,  // Grant to admin
       },
   }
   ```

3. **Document the permission** in the JSDoc comment at the top of `lib/shared/data/permissions.ts`:
   ```typescript
   /**
    * ## Permission meanings (applies across all roles):
    * ...
    * - canNewPermission: Description of what this permission allows
    */
   ```

4. **Use the permission** in your code:
   ```typescript
   if (hasPermission(user.role, "canNewPermission")) {
       // Execute action
   }
   ```

5. **Update this documentation** to reflect the new permission in:
    - Permission Definitions section
    - Role Permission Matrix
    - API/Page permissions table (if applicable)

## Best Practices

1. **Always check permissions on the server side** - Client-side checks are for UI only
2. **Use the most specific permission** - Don't use `canManageUsers` if you only need `canViewAllUsers`
3. **Check both set and unset permissions** - For boolean fields, always verify both directions
4. **Use helper functions** - They provide better type safety and clearer intent
5. **Document permission requirements** - Always document which permissions an API endpoint requires
6. **Fail securely** - Default to denying access if permissions are unclear

## Security Notes

- **All authorization is permission-based** - No role-only checks exist in the system
- All permissions are checked server-side in API routes
- Client-side permission checks are only for UI rendering
- Never check roles directly - always use `hasPermission()` or related helper functions
- Never trust client-provided role information
- Always validate permissions on every API request
- Permissions are defined per role in the PERMISSIONS configuration
- Each role can have any combination of permissions - make no assumptions about which roles have which permissions
