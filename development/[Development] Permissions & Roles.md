# Permissions & Roles

This document describes the role-based access control (RBAC) system and permissions in NFC WESMUN.

---

## User Roles

The system has four distinct user roles, each with specific permissions and capabilities.

> NOTE: All permissions are based on the defaults, you can change anything in `permissions.ts` file

### 1. User (Delegate)

**Role Name:** `user`  
**Description:** Regular conference attendee/delegate

> Purely data-only

**Use Cases:**

- Conference delegates/attendees data tracking
- Default role for registered users
- Zero system access
- Primarily data subjects, not system users

**Notes:**

- Most restrictive role
- Cannot make any modifications
- Profile updates must be done by admins

---

### 2. Security

**Role Name:** `security`  
**Description:** Security personnel with scanning and check-in privileges  
**Default Role:** For @wesmun.com team members created via bulk import

**Use Cases:**

- Security checkpoint staff
- Bag check operations
- Attendance/check-in scanning
- Entry point monitoring
- Default role for wesmun team member accounts

**Typical Workflow:**

1. Scan delegate's NFC tag at entrance
2. Mark bags_checked if bags inspected (cannot undo)
3. Mark attendance to confirm check-in (cannot undo)
4. Mark received_food when distributing food (cannot undo)
5. View delegate information for verification

**Notes:**

- Cannot modify dietary or allergen information
- Cannot create or delete users
- Limited to operational fields only
- Can only mark fields as true, not false (security measure to prevent accidental data removal)
- Ideal for front-line staff
- Default role for @wesmun.com email accounts
- Wesmun team members created via bulk import are automatically assigned this role

---

### 3. Overseer

**Role Name:** `overseer`  
**Description:** Observer role with read-only access to user data

**Use Cases:**

- Conference organizers (read-only)
- Monitoring/reporting staff
- External observers
- Quality assurance personnel

**Typical Workflow:**

1. View user lists and statistics
2. Monitor attendance and check-in rates
3. No modification capabilities

**Notes:**

- Pure read-only role
- Cannot make any modifications
- Useful for delegation without risk

---

### 4. Admin

**Role Name:** `admin`  
**Description:** System administrator with full access

**Use Cases:**

- System administrators
- Conference IT staff
- User management
- Full system control

**Typical Workflow:**

1. Approve pending user registrations
2. Create data-only users (bulk import)
3. Modify user profiles and roles
4. Manage NFC links
5. Delete users if needed
6. Export data for reporting

**Notes:**

- Most powerful regular role
- Cannot view audit logs (security measure)
- Can perform bulk operations
- Can change roles (for @wesmun.com emails only)

---

### 5. Emergency Admin

**Special Role:** Not a database role, but a permission level

**Identification:**

- Email matches `EMERGENCY_ADMIN_USERNAME` environment variable
- OR name is "Emergency Admin"

**Use Cases:**

- Emergency system access
- Security investigations
- Compliance requests (GDPR)
- Audit log management

**Notes:**

- Bypass normal permission checks
- Should be used sparingly
- Consider two-factor authentication
- Log all emergency admin actions

---

## Field-Level Permissions

Different roles have different permissions for updating specific profile fields.

This is all set in the `permissions.ts` file and controls role-permissions.

### bags_checked

**Permissions:**

- `canSetBagsChecked` - Required to set bags_checked to true (mark as checked)
- `canUnsetBagsChecked` - Required to set bags_checked to false (unmark)

**Use Case:** Mark when bags have been checked at security checkpoint

**Typical Values:**

- `false` - Bags not checked (default)
- `true` - Bags checked and cleared

**Security Note:** Security role can only mark bags as checked (set to true), not unmark (set to false). This prevents
accidental removal of bag check records.

---

### attendance

**Permissions:**

- `canSetAttendance` - Required to set attendance to true (check-in)
- `canUnsetAttendance` - Required to set attendance to false (check-out)

**Use Case:** Mark when user has checked in/out of the event

**Typical Values:**

- `false` - Not checked in (default)
- `true` - Checked in and present

**Security Note:** Security role can only check-in users (set to true), not check-out (set to false). This prevents
accidental or unauthorized removal of attendance records.

---

### received_food

**Permissions:**

- `canSetFoodReceived` - Required to set received_food to true (mark as received)
- `canUnsetFoodReceived` - Required to set received_food to false (unmark)

**Use Case:** Track food distribution

**Typical Values:**

- `false` - Food not received (default)
- `true` - Food received

**Security Note:** Security role can only mark food as received (set to true), not unmark (set to false). This prevents
accidental removal of food distribution records.

---

### diet

**Permission:** `canUpdateDiet`

**Use Case:** Manage dietary preferences for food planning

**Allowed Values:**

- `"veg"` - Vegetarian
- `"nonveg"` - Non-vegetarian

**Default:** `"nonveg"`

---

### allergens

**Permission:** `canUpdateAllergens`

**Use Case:** Track allergen information for safety

**Format:** Free text (max 500 characters)

**Examples:**

- `"peanuts, tree nuts"`
- `"gluten, dairy"`
- `"shellfish"`
- `null` - No allergens

---

## Permission Helper Functions

### hasPermission Function

```typescript
function hasPermission(
    role: UserRole,
    permission: keyof typeof PERMISSIONS.admin
): boolean {
}
```

**Usage:**

```typescript
if (hasPermission(user.role, "canManageUsers")) {
    // User can manage users
}
```

**Available Permissions:**

* `canViewOwnProfile`: User can view their own profile details (e.g., on /users/me) and related API reads.
* `canUpdateOwnProfile`: User can update their own profile fields (non-admin self-service edits only).
* `canViewAllUsers`: Can view the full users list and read other users' profiles (e.g., Users page, GET /api/users).
* `canSetBagsChecked`: Can mark bags as checked (set bags_checked to true).
* `canUnsetBagsChecked`: Can unmark bags as checked (set bags_checked to false).
* `canSetAttendance`: Can mark attendance as true (check-in scanning or manual check-in).
* `canUnsetAttendance`: Can mark attendance as false (check-out or undo check-in).
* `canSetFoodReceived`: Can mark food as received (set received_food to true).
* `canUnsetFoodReceived`: Can unmark food as received (set received_food to false).
* `canUpdateDiet`: Can modify user diet information (e.g., dietary preferences or needs data field).
* `canUpdateAllergens`: Can modify user allergen information (medical/safety data field).
* `canManageUsers`: Full user management actions (create, update, delete, bulk ops, role changes where allowed).
* `canViewAuditLogs`: Can read audit logs (Audit Logs page and /api/audit endpoints).
* `canApproveUsers`: Can approve or reject pending users (Admin approval queue and related endpoints).

---

### canUpdateField Function

```typescript
function canUpdateField(
    role: UserRole,
    field: "diet" | "allergens"
): boolean {
}
```

**Usage:**

```typescript
if (canUpdateField(user.role, "diet")) {
    // User can update diet field
}
```

**Field to Permission Mapping:**

- `diet` → `canUpdateDiet`
- `allergens` → `canUpdateAllergens`

**Note:** For attendance, bags_checked, and received_food fields, use their specific value-based functions:
`canUpdateAttendance()`, `canUpdateBagsChecked()`, and `canUpdateFoodReceived()`.

---

### canUpdateBagsChecked Function

```typescript
function canUpdateBagsChecked(
    role: UserRole,
    value: boolean
): boolean {
}
```

**Usage:**

```typescript
if (canUpdateBagsChecked(user.role, true)) {
    // User can mark bags as checked (set to true)
}

if (canUpdateBagsChecked(user.role, false)) {
    // User can unmark bags (set to false)
}
```

**Permission Mapping:**

- `value: true` → `canSetBagsChecked`
- `value: false` → `canUnsetBagsChecked`

---

### canUpdateAttendance Function

```typescript
function canUpdateAttendance(
    role: UserRole,
    value: boolean
): boolean {
}
```

**Usage:**

```typescript
if (canUpdateAttendance(user.role, true)) {
    // User can check-in (set attendance to true)
}

if (canUpdateAttendance(user.role, false)) {
    // User can check-out (set attendance to false)
}
```

**Permission Mapping:**

- `value: true` → `canSetAttendance`
- `value: false` → `canUnsetAttendance`

---

## Day System Permissions

### Day Viewing (All Roles)

**Permission:** Available to **all authenticated roles** (user, security, overseer, admin)

**What you can do:**

- View Day 1, 2, or 3 data
- Switch between days using `DayViewSelector` component
- View historical data from previous days
- View upcoming day data (if records exist)

**Restrictions:**

- Can only **view** non-current days (read-only)
- Cannot modify data on days other than the current global day
- No "Current Day" option in selector - must choose specific day (1, 2, or 3)

**Use Cases:**

- Security checking yesterday's attendance
- Overseer reviewing all three days
- Admin verifying data across multiple days
- All roles can audit and verify day-specific records

---

### Global Day State Management (Admin Only)

**Permission:** `admin` role only

**What you can do:**

- Change the current global day via Admin Panel
- Switch between: `day1`, `day2`, `day3`, `MUN-End`
- Control which day is writable for everyone

**Restrictions:**

- Only admins can change the global day
- All other roles can only view, not change
- Changing global day affects all users system-wide

**API Endpoint:**

- `PATCH /api/day-system/global-state/update` (admin only)

**Use Cases:**

- Admin switching from Day 1 to Day 2 at conference start
- Admin marking conference end with `MUN-End` state
- Emergency day rollback if needed

---

### Day-Based Record Editing

**Permission:** Based on role + global day state

**Rules:**

1. **Current Global Day:**
   - **Security:** Can update `bags_checked`, `attendance`, `received_food` (cannot undo)
   - **Overseer:** Read-only (cannot edit even on current day)
   - **Admin:** Can update all fields including `diet` and `allergens`
   - **User:** NO ACCESS to system

2. **Non-Current Days:**
   - **All staff roles:** Read-only (no modifications allowed)
   - Data is preserved but locked from editing
   - User role has no access at all

3. **MUN-End State:**
   - **All staff roles:** Complete read-only across all days
   - No modifications possible until admin changes global day
   - User role has no access at all

**Example:**

```
Global Day = day2

Day 1: Read-only for all staff
Day 2: Editable for security & admin (overseer still read-only)
Day 3: Read-only for all staff

User role: No access to any pages
```

---

## API Endpoint Permissions

### Authentication Endpoints

| Endpoint                | Required Auth     | Required Permission |
|-------------------------|-------------------|---------------------|
| POST /api/auth/login    | ❌                 | None                |
| POST /api/auth/register | ❌                 | None                |
| POST /api/auth/logout   | ⚠️ Uses to delete | None                |
| GET  /api/auth/validate | ✅                 | None                |
| POST /api/auth/validate | ❌                 | None                |

---

### User Management Endpoints

| Endpoint                              | Required Auth | Required Permission |
|---------------------------------------|---------------|---------------------|
| GET /api/users                        | ✅             | canViewAllUsers     |
| PATCH /api/users/[userId]             | ✅             | canManageUsers      |
| DELETE /api/users/[userId]            | ✅             | canManageUsers      |
| PATCH /api/users/bulk-update          | ✅             | canManageUsers      |
| POST /api/users/bulk-delete           | ✅             | canManageUsers      |
| GET /api/users/export                 | ✅             | canViewAllUsers     |
| POST /api/users/export                | ✅             | canViewAllUsers     |
| POST /api/users/create-data-only      | ✅             | Admin only          |
| POST /api/users/create-data-only/bulk | ✅             | Admin only          |

---

### Admin Endpoints

| Endpoint                     | Required Auth | Required Permission |
|------------------------------|---------------|---------------------|
| GET /api/admin/pending-users | ✅             | canManageUsers      |
| POST /api/admin/approve-user | ✅             | canManageUsers      |

---

### NFC Endpoints

| Endpoint                     | Required Auth | Required Permission           |
|------------------------------|---------------|-------------------------------|
| GET /api/nfc/[uuid]          | ✅             | Any (Returns 204 if not auth) |
| PATCH /api/nfc/[uuid]/update | ✅             | Field-specific (see below)    |
| POST /api/nfc-links          | ✅             | canManageUsers                |

**Field-specific permissions for PATCH /api/nfc/[uuid]/update:**

- `bags_checked: true`: canSetBagsChecked
- `bags_checked: false`: canUnsetBagsChecked
- `attendance: true`: canSetAttendance
- `attendance: false`: canUnsetAttendance
- `received_food: true`: canSetFoodReceived
- `received_food: false`: canUnsetFoodReceived
- `diet`: canUpdateDiet
- `allergens`: canUpdateAllergens

---

### Audit Endpoints

| Endpoint                      | Required Auth | Required Permission  |
|-------------------------------|---------------|----------------------|
| GET /api/audit                | ✅             | Emergency Admin only |
| DELETE /api/audit/[id]        | ✅             | Emergency Admin only |
| DELETE /api/audit/bulk-delete | ✅             | Emergency Admin only |

---

## Role Assignment Rules

### Default Role

- All new registrations: `user`
- Cannot be changed during registration
- Must be changed by admin after approval

### Role Changes

**Restrictions:**

1. Only admins can change roles
2. Only users with @wesmun.com email can have non-user roles
3. Cannot change own role (must be done by another admin)

**API Validation:**

```typescript
// Check if email is eligible for role change
const isWesmunEmail = email.toLowerCase().endsWith("@wesmun.com");

if (!isWesmunEmail && newRole !== "user") {
    throw new Error("Only @wesmun.com emails can have elevated roles");
}
```

---

## Security Considerations

### Principle of 'Least Privilege'

- Users get minimum permissions needed for their role
- No role has unnecessary access
- Separate roles for different operational needs

### Defense in Depth

1. **Authentication:** Session-based with HTTP-only cookies
2. **Authorization:** Role-based permission checks
3. **Field-Level:** Granular permissions per field
4. **Audit Logging:** All actions logged
5. **Email Restrictions:** Elevated roles require @wesmun.com email

### Permission Check Order

1. **Authentication:** Is user logged in?
2. **Session Valid:** Is session not expired?
3. **User Approved:** Is user approval_status = "approved"?
4. **Role Permission:** Does role have required permission?
5. **Field Permission:** (If applicable) Can role update this field?
6. **Resource Access:** Does user have access to this specific resource?

---

## Common Permission Patterns

### Check User Can View All Users

```typescript
import {getCurrentUser} from '@/lib/session';
import {hasPermission} from '@/lib/permissions';

export async function GET() {
    const user = await getCurrentUser();

    if (!user) {
        return NextResponse.json({error: "Unauthorized"}, {status: 401});
    }

    if (!hasPermission(user.role, "canViewAllUsers")) {
        return NextResponse.json({error: "Forbidden"}, {status: 403});
    }

    // Proceed with logic
}
```

### Check Multiple Field Permissions

```typescript
import {canUpdateField} from '@/lib/permissions';

const updates: UpdateProfileRequest = await request.json();

// Check each field individually
if (updates.bags_checked !== undefined) {
    if (!canUpdateField(user.role, "bags_checked")) {
        return NextResponse.json(
            {error: "Forbidden: Cannot update bags_checked"},
            {status: 403}
        );
    }
}

if (updates.diet !== undefined) {
    if (!canUpdateField(user.role, "diet")) {
        return NextResponse.json(
            {error: "Forbidden: Cannot update diet"},
            {status: 403}
        );
    }
}
```

### Check Emergency Admin

```typescript
const isEmergencyAdmin =
    user.email === process.env.EMERGENCY_ADMIN_USERNAME ||
    user.name === "Emergency Admin";

if (!isEmergencyAdmin) {
    return NextResponse.json({error: "Forbidden"}, {status: 403});
}
```

---

## Role Assignment Rules

### Email-Based Role Restrictions

The system enforces strict role assignment rules based on email domains to maintain security and proper access control.

#### @wesmun.com Email Accounts

**Restrictions:**

- **CANNOT** be assigned the `user` role
- **MUST** use one of: `security`, `overseer`, or `admin`
- Role changes are **only allowed** for @wesmun.com emails
- Default role for bulk-created wesmun accounts: `security`

**Validation:**

- Applied at API level (cannot be bypassed)
- Returns `403 Forbidden` if attempting to assign `user` role
- Client-side UI hides `user` role option for wesmun emails

**Rationale:**

- Wesmun emails represent team members, not attendees
- Team members need operational/administrative access
- Prevents accidental downgrade of team member privileges
- Maintains clear separation between staff and delegates

**Endpoints Affected:**

- `PATCH /api/users/[userId]` - Single user role update
- `PATCH /api/users/bulk-update` - Bulk user role update
- `POST /api/auth/register` - Self-registration (creates with `security` role)
- `POST /api/users/create-wesmun-users/bulk` - Bulk team member creation

**Error Message:**

```json
{
  "error": "Wesmun email accounts cannot be assigned the 'user' role. Please use 'security', 'overseer', or 'admin' instead."
}
```

#### Non-wesmun Email Accounts

**Restrictions:**

- **Cannot** have roles changed at all
- Permanently assigned `user` role
- Created as data-only accounts (no login)
- Include NFC links for tracking

**Validation:**

- Role selector is disabled in UI
- API returns `403 Forbidden` if role change attempted
- Clear messaging: "Role changes only allowed for @wesmun.com accounts"

**Rationale:**

- These are delegate/attendee accounts
- Should not have system access
- Role changes could compromise security
- NFC-based tracking only

#### Summary Table

| Email Domain  | Allowed Roles             | Can Change Role? | Has NFC Link? | Can Login? |
|---------------|---------------------------|------------------|---------------|------------|
| @wesmun.com   | security, overseer, admin | ✅ Yes            | ❌ No          | ✅ Yes      |
| Other domains | user (only)               | ❌ No             | ✅ Yes         | ❌ No       |

### Role Assignment Methods

#### 1. Self-Registration

```typescript
// lib/auth.ts - registerUser()
// Wesmun emails register with 'security' role (pending approval)
role_id: 2  // security role
approval_status: 'pending'
```

#### 2. Bulk Wesmun Team Member Creation

```typescript
// lib/auth.ts - createWesmunUser()
// Admin-created wesmun accounts default to 'security'
role_id: 2  // security role
approval_status: 'approved'
has_password: true
creates_nfc_link: false
```

#### 3. Bulk Regular User Creation

```typescript
// lib/auth.ts - createDataOnlyUser()
// Regular users are data-only attendees
role_id: 1  // user role
approval_status: 'approved'
has_password: false
creates_nfc_link: true
```

#### 4. Manual Role Change (Admin Only)

```typescript
// Only for @wesmun.com emails
// Cannot assign 'user' role
// Can assign: security, overseer, admin
```

---

## Best Practices

### For API Development

1. **Always Authenticate First:** Check authentication before authorization
2. **Explicit Denials:** Return 403 for permission failures (not 404)
3. **Audit All Actions:** Log permission-gated operations
4. **Test All Roles:** Verify each role's access in tests
5. **Document Permissions:** Clearly state required permissions in API docs

### For Frontend Development

1. **Hide Unavailable Actions:** Don't show buttons users can't use
2. **Client-Side Checks:** Mirror server permissions in UI
3. **Graceful Degradation:** Handle 403 errors appropriately
4. **Role-Based Rendering:** Show different UI for different roles

### For System Administration

1. **Regular Audits:** Review user roles periodically
2. **Minimal Escalation:** Don't give admin unless necessary
3. **Email Verification:** Verify @wesmun.com emails before role changes
4. **Document Decisions:** Keep records of why roles were assigned
5. **Emergency Admin Sparingly:** Use only when absolutely necessary

---

## Migration & Setup

### Initial Roles Setup

```sql
INSERT INTO roles (name, description)
VALUES ('user', 'Regular conference attendee/delegate'),
       ('security', 'Security personnel with scanning privileges'),
       ('overseer', 'Observer with read-only access'),
       ('admin', 'System administrator with full access');
```

### Promote User to Admin

```sql
UPDATE users
SET role_id = (SELECT id FROM roles WHERE name = 'admin')
WHERE email = 'admin@wesmun.com';
```

### Find Users by Role

```sql
SELECT u.email, u.name, r.name as role
FROM users u
         JOIN roles r ON u.role_id = r.id
WHERE r.name = 'admin';
```

---

