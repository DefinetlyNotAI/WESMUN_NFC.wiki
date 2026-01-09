# Database Naming Convention Guide

## Overview

This project follows a strict naming convention strategy to maintain code quality and prevent confusion:

- **SQL (Database Layer)**: Uses `snake_case` (PostgreSQL standard)
- **TypeScript (Application Layer)**: Uses `camelCase` (JavaScript/TypeScript standard)
- **Automatic Transformation**: A transformer layer handles conversion between the two

## Architecture

```
┌─────────────────────────────────────────┐
│         TypeScript Code                 │
│         (camelCase)                     │
│                                         │
│  userId, createdAt, bagsChecked, etc.   │
└─────────────────┬───────────────────────┘
                  │
                  │  Transformer Layer
                  │  (lib/server/utils/dbTransformer.ts)
                  │
                  ▼
┌─────────────────────────────────────────┐
│         PostgreSQL Database             │
│         (snake_case)                    │
│                                         │
│  user_id, created_at, bags_checked, etc.│
└─────────────────────────────────────────┘
```

## Transformer System

### Location

`lib/server/utils/dbTransformer.ts`

### Automatic Transformation

The `query()` function in `lib/server/utils/db.ts` automatically transforms all query results from snake_case to
camelCase:

```typescript
import {query} from '@/lib/server/utils/db'

// SQL uses snake_case
const users = await query<User>(
    `SELECT user_id, created_at, approval_status FROM users`
)

// Result automatically has camelCase properties
console.log(users[0].userId)        // ✅ Works
console.log(users[0].createdAt)     // ✅ Works
console.log(users[0].approvalStatus) // ✅ Works
```

### Nested Object Support

The transformer recursively handles nested JSON objects:

```typescript
const users = await query<any>(
    `SELECT 
    u.id,
    json_build_object(
      'bags_checked', p.bags_checked,
      'received_food', p.received_food
    ) as profile
   FROM users u
   LEFT JOIN profiles p ON u.id = p.user_id`
)

// Nested objects are also transformed
console.log(users[0].profile.bagsChecked)   // ✅ Works
console.log(users[0].profile.receivedFood)  // ✅ Works
```

## Common Mappings

### Users Table

| SQL (snake_case)  | TypeScript (camelCase) |
|-------------------|------------------------|
| `user_id`         | `userId`               |
| `role_id`         | `roleId`               |
| `created_at`      | `createdAt`            |
| `updated_at`      | `updatedAt`            |
| `password_hash`   | `passwordHash`         |
| `approval_status` | `approvalStatus`       |
| `approved_by`     | `approvedBy`           |
| `approved_at`     | `approvedAt`           |

### Profiles / Day Records

| SQL (snake_case) | TypeScript (camelCase) |
|------------------|------------------------|
| `bags_checked`   | `bagsChecked`          |
| `received_food`  | `receivedFood`         |

### NFC Links

| SQL (snake_case)  | TypeScript (camelCase) |
|-------------------|------------------------|
| `scan_count`      | `scanCount`            |
| `last_scanned_at` | `lastScannedAt`        |

### Audit Logs

| SQL (snake_case)    | TypeScript (camelCase) |
|---------------------|------------------------|
| `actor_id`          | `actorId`              |
| `target_user_id`    | `targetUserId`         |
| `actor_name`        | `actorName`            |
| `actor_email`       | `actorEmail`           |
| `target_user_name`  | `targetUserName`       |
| `target_user_email` | `targetUserEmail`      |
| `ip_address`        | `ipAddress`            |
| `user_agent`        | `userAgent`            |

### Session Tokens

| SQL (snake_case) | TypeScript (camelCase) |
|------------------|------------------------|
| `token_hash`     | `tokenHash`            |
| `expires_at`     | `expiresAt`            |
| `last_used_at`   | `lastUsedAt`           |

### Global Day Config

| SQL (snake_case) | TypeScript (camelCase) |
|------------------|------------------------|
| `current_day`    | `currentDay`           |
| `updated_by`     | `updatedBy`            |

## Table Names

| Purpose           | Table Name (SQL)    |
|-------------------|---------------------|
| User roles        | `roles`             |
| User accounts     | `users`             |
| User profiles     | `profiles`          |
| Day-based records | `day_records`       |
| NFC links         | `nfc_links`         |
| Audit logs        | `audit_logs`        |
| Rate limiting     | `rate_limits`       |
| Session tokens    | `session_tokens`    |
| Day configuration | `global_day_config` |

## Writing Queries

### DO: Write SQL in snake_case

```typescript
const users = await query<UserAuth>(
    `SELECT u.id, u.email, u.created_at, r.name as role_name
   FROM users u
   JOIN roles r ON u.role_id = r.id
   WHERE u.approval_status = 'approved'`
)

// Access results in camelCase
users.forEach(user => {
    console.log(user.createdAt)   // ✅
    console.log(user.roleName)    // ✅
})
```

### DO NOT: Mix naming conventions in SQL

```typescript
// ❌ Bad - don't use camelCase in SQL
const users = await query(
    `SELECT userId, createdAt FROM users`  // Wrong!
)
```

### DO NOT: Manually transform results

```typescript
// ❌ Bad - transformation is automatic
const rawUsers = await query(`SELECT user_id, created_at FROM users`)
const users = rawUsers.map(u => ({
    userId: u.user_id,          // Don't do this!
    createdAt: u.created_at     // Already transformed!
}))
```

## TypeScript Type Definitions

### DO: Use camelCase in types

```typescript
export interface UserAuth {
    id: string
    email: string
    name: string
    roleId: number
    createdAt: Date
    updatedAt: Date
    passwordHash: string
    approvalStatus: "pending" | "approved"
    roleName: UserRole
}
```

### DO NOT: Use snake_case in types

```typescript
// Bad
export interface UserAuth {
    user_id: string      // Wrong!
    created_at: Date     // Wrong!
}
```

## Helper Functions (Available but Optional)

The transformer also exports helper functions for manual use:

```typescript
import {
    snakeToCamel,
    camelToSnake,
    transformRowToCamel,
    transformObjectToSnake
} from '@/lib/server/utils/dbTransformer'

// Convert string
snakeToCamel('user_id')     // Returns: 'userId'
camelToSnake('userId')      // Returns: 'user_id'

// Transform objects
const camelObj = transformRowToCamel({user_id: '123', created_at: new Date()})
// Returns: { userId: '123', createdAt: Date }
```

## Best Practices

1. **Always write SQL in snake_case** - Follow PostgreSQL conventions
2. **Always use camelCase in TypeScript** - Follow JavaScript/TypeScript conventions
3. **Trust the transformer** - Don't manually convert property names
4. **Define types with camelCase** - TypeScript types should match transformed results
5. **Use descriptive names** - `userId` is better than `uid`
6. **Be consistent** - If you add new columns, follow the same pattern

## Common Pitfalls

### ❌ Accessing snake_case properties in TypeScript

```typescript
const users = await query(`SELECT user_id FROM users`)
console.log(users[0].user_id)  // ❌ undefined - use userId instead
console.log(users[0].userId)   // ✅ Correct
```

### ❌ Using camelCase in SQL queries

```typescript
// ❌ Wrong
await query(`INSERT INTO users (userId, createdAt) VALUES ($1, $2)`, [id, date])

// ✅ Correct
await query(`INSERT INTO users (user_id, created_at) VALUES ($1, $2)`, [id, date])
```

### ❌ Forgetting nested objects are transformed

```typescript
const users = await query(`
  SELECT json_build_object('scan_count', n.scan_count) as nfc_link
  FROM users u
  LEFT JOIN nfc_links n ON u.id = n.user_id
`)

console.log(users[0].nfc_link.scan_count)  // ❌ Wrong
console.log(users[0].nfcLink.scanCount)    // ✅ Correct - both levels transformed
```

## Summary

- **Database**: `snake_case` (SQL standard)
- **TypeScript**: `camelCase` (JavaScript standard)
- **Transformer**: Automatic, recursive, handles nested objects

This system ensures type safety, code consistency, and follows industry best practices for both SQL and TypeScript
development.

