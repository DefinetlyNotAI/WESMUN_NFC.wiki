# PBAC System

## Overview

This document describes the major architectural transformation from **Role-Based Access Control (RBAC)** to **Permission-Based Access Control (PBAC)** completed on January 10, 2026.

## What Changed

### Before: Role-Based Access Control (RBAC)
```typescript
// ❌ OLD WAY - Direct role checks
if (user.role === "admin") {
    // Allow access
}

if (user.role === "security" || user.role === "admin") {
    // Allow scanner access
}
```

### After: Permission-Based Access Control (PBAC)
```typescript
// ✅ NEW WAY - Permission checks
if (hasPermission(user.role, "canManageUsers")) {
    // Allow access
}

if (hasPermission(user.role, "canSetBagsChecked") || hasPermission(user.role, "canSetAttendance")) {
    // Allow scanner access
}
```

## Key Principles

### 1. All Authorization is Permission-Based

**No role-only checks exist in the system.** Every authorization decision must use the `hasPermission()` function or related permission helpers.

### 2. Roles are Organizational Containers

Roles (user, security, overseer, admin) are simply named groups of permissions. They exist for:
- **Organization**: Easier to assign a role than individual permissions
- **Clarity**: "Security" is clearer than "user with 8 specific permissions"
- **Database structure**: Maintains existing role_id column

**Important**: Do not make assumptions about which roles have which permissions. Always check permissions explicitly using the helper functions.

## Permission Configuration

Current role-to-permissions mapping in `lib/shared/data/permissions.ts`:

```typescript
export const PERMISSIONS: Record<UserRole, PermissionConfig> = {
    user: {
        // All permissions: false (no access)
    },
    security: {
        canViewAllUsers: true,
        canSetBagsChecked: true,
        canSetAttendance: true,
        canUnsetAttendance: true,
        canSetFoodReceived: true,
        canUpdateDiet: true,
        // Other permissions: false
    },
    overseer: {
        canViewAllUsers: true,
        canViewStats: true,
        // Other permissions: false
    },
    admin: {
        // All permissions: true (complete access)
    }
}
```

## Code Examples

### Page Authorization

```
// ✅ Correct - Permission-based
export default async function AdminPage() {
    const user = await getCurrentUser()
    
    if (!hasPermission(user.role, "canManageUsers")) {
        redirect("/")
    }
    
    return <AdminPanel />
}

// ❌ Incorrect - Role-based
export default async function AdminPage() {
    const user = await getCurrentUser()
    
    if (user.role !== "admin") {  // DON'T DO THIS
        redirect("/")
    }
    
    return <AdminPanel />
}
```

### API Route Authorization

```typescript
// ✅ Correct - Permission-based
export async function POST(request: Request) {
    const user = await getCurrentUser()
    
    if (!hasPermission(user.role, "canManageUsers")) {
        return NextResponse.json({error: "Forbidden"}, {status: 403})
    }
    
    // Process request
}

// ❌ Incorrect - Role-based
export async function POST(request: Request) {
    const user = await getCurrentUser()
    
    if (user.role !== "admin") {  // DON'T DO THIS
        return NextResponse.json({error: "Forbidden"}, {status: 403})
    }
    
    // Process request
}
```

### Component Rendering

```
// ✅ Correct - Dynamic permission-based rendering
export function HomePageClient({user}: Props) {
    const permissions = PERMISSIONS[user.role]
    const hasPermission = (perm: Permission) => permissions[perm]
    
    return (
        <>
            {hasPermission("canManageUsers") && (
                <Link href="/admin">Admin Panel</Link>
            )}
            
            {hasPermission("canViewStats") && (
                <Link href="/stats">Statistics</Link>
            )}
        </>
    )
}

// ❌ Incorrect - Role-based rendering
export function HomePageClient({user}: Props) {
    return (
        <>
            {user.role === "admin" && (  // DON'T DO THIS
                <Link href="/admin">Admin Panel</Link>
            )}
            
            {(user.role === "overseer" || user.role === "admin") && (  // DON'T DO THIS
                <Link href="/stats">Statistics</Link>
            )}
        </>
    )
}
```

## Acceptable Role Value Checks

### Business Logic Validation (OK)

These are **data validation rules**, not authorization:

```typescript
// ✅ Acceptable - Business rule validation
if (isWesmunEmail && newRole === 'user') {
    return NextResponse.json({
        error: "Wesmun email accounts cannot be assigned 'user' role"
    }, {status: 403})
}

// ✅ Acceptable - Bulk delete safety check
if (userData.role === 'admin' || userData.role === 'security') {
    // Prevent accidental bulk deletion of elevated roles
    forbidden.push(userId)
}
```

These checks validate **what role value is being assigned**, not **who has permission to perform the action**. Authorization is still handled separately via `hasPermission(user.role, "canManageUsers")`.

## Benefits of Permission-Based Approach

### 1. **Granular Control**
- Can grant/revoke individual permissions without changing roles
- Easier to customize access for specific use cases

### 2. **Better Scalability**
- Add new permissions without touching role logic
- Roles can evolve independently of permissions

### 3. **Clearer Intent**
- `hasPermission(role, "canViewStats")` is more explicit than `role === "overseer"`
- Self-documenting code

### 4. **Type Safety**
- All permissions are typed
- Typos caught at compile time

### 5. **Future-Proof**
- Easy to add attribute-based rules later
- Can implement permission overrides per user
- Foundation for ABAC (Attribute-Based Access Control)

## Future Enhancements

While not currently implemented, the permission-based architecture enables:

### User-Specific Permission Overrides
```typescript
// Future possibility
interface UserPermissionOverride {
    userId: string
    permissionOverrides: Partial<PermissionConfig>
}

// Could grant specific user extra permission
{
    userId: "user-123"
    permissionOverrides: {canViewAuditLogs: true}  // Override for this specific user
}
```

### Attribute-Based Access Control (ABAC)
```typescript
// Future possibility
function hasPermission(user: User, permission: Permission, resource?: Resource): boolean {
    // Could check user attributes, resource attributes, time of day, etc.
    const basePermission = PERMISSIONS[user.role][permission]
    
    // Add context-aware rules
    if (permission === "canViewAuditLogs" && isBusinessHours()) {
        return basePermission && user.department === "IT"
    }
    
    return basePermission
}
```

## Testing Considerations

When testing authorization:

```typescript
// ✅ Test permissions, not roles
describe("Admin Panel Access", () => {
    it("grants access with canManageUsers permission", () => {
        // Test that any role WITH the permission can access
    })
    
    it("denies access without canManageUsers permission", () => {
        // Test that any role WITHOUT the permission is denied
    })
})

// ❌ Don't test roles
describe("Admin Panel Access", () => {
    it("grants access to admin role", () => {
        // This couples tests to role implementation
    })
})
```
