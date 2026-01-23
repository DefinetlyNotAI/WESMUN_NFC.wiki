# Bulk User Creation

This document describes the bulk user creation features and workflows in NFC WESMUN.

---

## Overview

The system supports two distinct types of bulk user creation, each designed for different use cases:

1. **Regular Users (Delegates)** - Attendees with NFC tracking
2. **Team Members (Wesmun Staff)** - Staff with login credentials

---

## Regular User Bulk Creation

### Purpose

Create multiple conference attendees/delegates at once without login credentials.

### Endpoint

`POST /api/users/create-data-only/bulk`

### Required Role

`security` or `admin`

### Format

**CSV Format:** `email, name, allergens?, veg?`

**Optional Fields:**
- `allergens?` - Optional. Allergen information (e.g., "peanuts", "dairy")
- `veg?` - Optional. Vegetarian preference (`yes`/`true`/`1` for vegetarian, defaults to non-vegetarian)

**CSV Escaping Rules:**

When names or allergens contain commas or special characters, use quotes:

```csv
# Simple format (no special characters)
user@example.com, John Doe, peanuts, yes

# Quoted name with comma
joe@example.com, "Joe, Jr", dairy, no

# Quoted allergens with comma
alice@example.com, Alice Smith, "peanuts, dairy", yes

# Escaped quotes inside quoted fields (use double quotes)
bob@example.com, "Bob ""The Great"" Doe", gluten, no
```

**Supported Quote Types:**
- Double quotes: `"Joe, Jr"`
- Single quotes: `'Jane, Smith'`
- Escaped quotes: `""` inside double quotes, `''` inside single quotes

**Example:**

```csv
delegate1@gmail.com, John Delegate, peanuts, yes
attendee@university.edu, Jane Attendee, dairy, no
participant@company.com, "Bob, Jr", "gluten, peanuts", 1
simple@example.com, Alice Jones
complex@example.com, "Smith, John ""Jr.""", none, true
```

### Features

- ✅ Creates NFC links automatically
- ✅ Pre-approved (no pending status)
- ✅ Data-only accounts (no passwords)
- ❌ Cannot login
- ❌ No system access

### Validation Rules

1. **Email must be valid format**
2. **Name must be at least 2 characters**
3. **Email must NOT be @wesmun.com domain**
    - Wesmun emails rejected with clear error
    - Error: "wesmun.com emails not allowed for regular users. Use the Team Members tab instead."

### Created User Properties

```
{
  "role": "user",           // role_id 1
  "approval_status": "approved",
  "password_hash": "",      // empty - no login
  "has_nfc_link": true,
  "nfc_uuid": "auto-generated",
  "diet": "nonveg",         // defaults to non-veg if not specified
  "allergens": null         // null if not provided
}
```

### UI Location

**Admin Panel → Create Users → Bulk Import (CSV) → Regular Users (Non-Wesmun) Tab**

### Example Response

```json
{
  "success": true,
  "results": [
    {
      "email": "delegate@example.com",
      "success": true,
      "message": "Data-only user created successfully",
      "user": {
        "id": "uuid-123",
        "email": "delegate@example.com",
        "name": "John Delegate",
        "nfcUuid": "kptfal4nobb-esj3nkod5g"
      }
    }
  ]
}
```

---

## Team Member Bulk Creation

### Purpose

Create multiple wesmun team members with login credentials for system access.

### Endpoint

`POST /api/users/create-wesmun-users/bulk`

### Required Role

`admin` (only)

### Format

**CSV Format:** `email, name, password`

**Example:**

```
security1@wesmun.com, Security Staff One, SecurePass123
organizer@wesmun.com, Event Organizer, OrganizerPass456
admin@wesmun.com, System Admin, AdminPass789
```

### Features

- ✅ Can log in with credentials
- ✅ Pre-approved (no pending status)
- ✅ Default 'overseer' role
- ✅ Full system access
- ❌ No NFC links created
- ❌ Not tracked via NFC scans

### Validation Rules

1. **Email must be valid format**
2. **Name must be at least 2 characters**
3. **Email MUST be @wesmun.com domain**
    - Non-wesmun emails rejected
    - Error: "Only wesmun.com emails allowed for team members"
4. **Password must be at least 6 characters**

### Created User Properties

```
{
  role: 'overseer',       // role_id 3 (default)
  approval_status: 'approved',
  password_hash: 'SHA256-hash',
  has_nfc_link: false,    // NO NFC link
  can_login: true
}
```

### UI Location

**Admin Panel → Create Users → Bulk Import (CSV) → Team Members (Wesmun) Tab**

### Example Response

```json
{
  "success": true,
  "results": [
    {
      "email": "security@wesmun.com",
      "success": true,
      "message": "Wesmun team member created successfully",
      "user": {
        "id": "uuid-456",
        "email": "security@wesmun.com",
        "name": "Security Staff"
      }
    }
  ]
}
```

// Note: No nfcUuid field

---

## Comparison Table

| Feature               | Regular Users                    | Team Members                    |
|-----------------------|----------------------------------|---------------------------------|
| **Email Domain**      | Any domain that is not protected | Protected domains only          |
| **CSV Format**        | email, name                      | email, name, password           |
| **Password**          | None                             | Required (min 6 chars)          |
| **Default Role**      | user                             | overseer                        |
| **Has NFC Link**      | Yes                              | No                              |
| **Use Case**          | Attendee tracking                | Staff access                    |
| **Bulk Deletion**     | Allowed                          | Protected (use singular delete) |
| **Singular Deletion** | Allowed                          | Allowed                         |
| **Can Be Frozen**     | Yes                              | Yes (except admins)             |
| **Default Frozen**    | No                               | No                              |

**Note:** All users can be frozen after creation using the freeze/unfreeze feature in the admin panel, except for users with the admin role.

---

## UI Implementation

### Tab Structure

```
Create Users
├── Single User
└── Bulk Import (CSV)
    ├── Regular Users (Non-Wesmun)
    └── Team Members (Wesmun)
```

### Regular Users Tab

**Format Help:**

```
Format: email, name
Note: wesmun.com emails are not allowed here. Use the Team Members tab instead.
```

**Placeholder:**

```
user1@gmail.com, John Doe
user2@example.com, Jane Smith
```

### Team Members Tab

**Format Help:**

```
Format: email, name, password
Note: Only wesmun.com emails are allowed here. Password must be at least 6 characters.
```

**Placeholder:**

```
admin@wesmun.com, Admin User, SecurePass123
organizer@wesmun.com, Organizer Name, Password456
```

---

## Results Display

### Success Cards

The UI shows different information based on user type:

**Regular Users:**

```
✅ user@example.com
   NFC Link: https://domain.com/nfc/uuid-123
   [Copy Link Button]
```

**Team Members:**

```
✅ admin@wesmun.com
   Team member - uses email/password to sign in
```

### Error Display

```
❌ invalid@example.com
   Error: Email already exists
```

### Dynamic Card Description

- If results include NFC links: "Share the NFC link with security to add to cards"
- If no NFC links: "Team members can now sign in with their credentials"

---

## Audit Logging

### Regular User Creation

**Action:** `create_data_only_user`

**Details:**

```json
{
  "email": "user@example.com",
  "name": "John Doe",
  "userId": "uuid",
  "diet": "nonveg",
  "allergens": null,
  "nfcUuid": "kptfal4nobb-esj3nkod5g",
  "actor_name": "Admin Name",
  "actor_email": "admin@wesmun.com"
}
```

### Team Member Creation

**Action:** `create_wesmun_user`

**Details:**

```json
{
  "email": "security@wesmun.com",
  "name": "Security Staff",
  "userId": "uuid",
  "diet": "nonveg",
  "allergens": null,
  "actor_name": "Admin Name",
  "actor_email": "admin@wesmun.com"
}
```

// Note: No nfcUuid, no password

---

## Error Handling

### Client-Side Validation

**Regular Users:**

- Check email format
- Check name length (min 2 chars)
- **Reject @wesmun.com emails** with helpful message
- Show row number for errors

**Team Members:**

- Check email format
- Check name length (min 2 chars)
- **Require @wesmun.com emails** with helpful message
- Check password length (min 6 chars)
- Show row number for errors

### Server-Side Validation

Both endpoints perform the same validations and return clear error messages:

```javascript
// Regular users
if (email.endsWith('@wesmun.com')) {
    return {
        success: false,
        message: "wesmun.com emails not allowed. Use Team Members tab."
    }
}

// Team members
if (!email.endsWith('@wesmun.com')) {
    return {
        success: false,
        message: "Only @wesmun.com emails allowed for team members"
    }
}
```

### Partial Success Handling

Both endpoints process all users and return individual results:

```json
{
  "success": true,
  "results": [
    {
      "email": "valid1@example.com",
      "success": true,
      "user": {}
    },
    {
      "email": "exists@example.com",
      "success": false,
      "message": "User already exists"
    },
    {
      "email": "valid2@example.com",
      "success": true,
      "user": {}
    }
  ]
}
```

---

## Best Practices

### For Administrators

1. **Use correct tab** - Regular users vs Team members
2. **Verify email domains** before importing
3. **Test with small batch** first (2-3 users)
4. **Review results** before distributing NFC links
5. **Secure password sharing** for team members (use secure channels)

### For Developers

1. **Always validate email domain** (both client and server)
2. **Show clear error messages** with tab guidance
3. **Handle partial failures** gracefully
4. **Log all creations** for audit trail
5. **Never log passwords** in audit logs

### For Security

1. **Team member passwords** should be changed on first login
2. **Regular users** should never receive login credentials
3. **NFC links** should be distributed securely
4. **Monitor audit logs** for bulk creation patterns

---

## Code Examples

### Client-Side Validation (Regular Users)

```typescript
const users = bulkData
    .split("\n")
    .filter(line => line.trim())
    .map(line => {
        const [email, name] = line.split(",").map(s => s.trim())
        return {email, name}
    })

const invalidUsers: string[] = []
users.forEach((u, idx) => {
    // Reject wesmun emails
    if (u.email.toLowerCase().endsWith("@wesmun.com")) {
        invalidUsers.push(
            `Row ${idx + 1}: wesmun.com emails not allowed. Use Team Members tab.`
        )
    }
})
```

### Client-Side Validation (Team Members)

```typescript
const users = bulkWesmunData
    .split("\n")
    .filter(line => line.trim())
    .map(line => {
        const [email, name, password] = line.split(",").map(s => s.trim())
        return {email, name, password}
    })

const invalidUsers: string[] = []
users.forEach((u, idx) => {
    // Require wesmun emails
    if (!u.email.toLowerCase().endsWith("@wesmun.com")) {
        invalidUsers.push(
            `Row ${idx + 1}: Only wesmun.com emails allowed for team members`
        )
    }
    if (!u.password || u.password.length < 6) {
        invalidUsers.push(
            `Row ${idx + 1}: Password must be at least 6 characters`
        )
    }
})
```

---

## User Deletion Rules

### Singular Deletion

**Endpoint:** `DELETE /api/users/[userId]`

**Allowed:**

- ✅ All user types (regular users and team members)
- ✅ All roles (user, security, overseer, admin)
- ✅ Wesmun.com email accounts
- ✅ Non-wesmun email accounts

**Restrictions:**

- ❌ Cannot delete self
- ❌ Cannot delete Emergency Admin account

**Use Case:** When you need to remove a specific team member or user account

### Bulk Deletion

**Endpoint:** `POST /api/users/bulk-delete`

**Allowed:**

- ✅ Regular 'user' role accounts with non-wesmun emails only

**Protected (Automatically Skipped):**

- ❌ Admin role accounts
- ❌ Security role accounts
- ❌ Overseer role accounts
- ❌ Emergency Admin account
- ❌ **All @wesmun.com email accounts**
- ❌ Self (current user)

**Use Case:** Mass cleanup of regular attendee/delegate accounts

**Important Notes:**

- Bulk deletion is designed for regular attendees only
- To delete wesmun.com members, use the singular delete button for each user
- Protected accounts are reported in the `forbidden` array in response
- UI shows warning: "To delete wesmun.com members, use the singular delete button"

### Why the Restriction?

Wesmun.com emails represent team members with system access. The restriction on bulk deletion:

1. **Prevents accidental mass deletion** of staff accounts
2. **Forces deliberate action** - admin must click delete for each team member
3. **Provides safety net** - harder to accidentally delete entire team
4. **Maintains audit trail** - each team member deletion is a separate action

---

## Migration Notes

If you need to migrate from old bulk creation system:

1. Separate existing CSV by email domain (@wesmun.com vs others)
2. Regular users: Use "Regular Users" tab (remove password column if exists)
3. Team members: Use "Team Members" tab (ensure password column exists)
4. Review and update any existing scripts/automation
