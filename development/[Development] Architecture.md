# WESMUN NFC System - Complete Architecture

## System Overview

This document provides a comprehensive technical architecture of the WESMUN NFC attendance and user management system,
built with Next.js 16, React 18, and Neon Serverless PostgreSQL.

---

## Full System Architecture Diagram

```mermaid
flowchart TB
%% ===================================================================
%% CLEANER TOP-TO-BOTTOM ARCHITECTURE DIAGRAM (LINTER SAFE)
%% ===================================================================
    CLIENT["🌐 CLIENT LAYER\n━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\nBrowser/Mobile App (React + Capacitor)\n\nComponents:\n• Auth (SignIn, Session, SignOut)\n• Users Management View\n• NFC Scanner\n• Admin Panel\n• Audit Logs Viewer\n• Statistics Dashboard\n• Day System Control\n\nState Management:\n• Hooks: useSync, useSyncNotification\n• Context: SessionProvider, ThemeProvider\n• Cookies: session_token, csrf_token (HttpOnly)\n\nNative Features:\n• Android/iOS builds\n• Network detection\n• Offline support"]
    FRONTEND["⚛️ FRONTEND LAYER\n━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\nNext.js App Router (Server Components)\n\nPages:\n/ → Dashboard\n/auth/signin → Login\n/users → User Management\n/nfc/[uuid] → NFC Profile View\n/scan → Scanner Interface\n/admin → Admin Dashboard\n/audit → Audit Logs\n/stats → Statistics\n/alerts → System Alerts"]
    API["🔌 API LAYER\n━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\nNext.js Route Handlers (REST APIs)\n\nAuth APIs:\n• POST /api/auth/login (session creation)\n• POST /api/auth/logout (session termination)\n• POST /api/auth/register (user registration)\n• GET /api/auth/validateUser (session check)\n• GET /api/auth/csrf (token generation)\n\nUser APIs:\n• GET /api/users/get (fetch users)\n• POST /api/users/create/[userId]\n• POST /api/users/bulk/create\n• PATCH /api/users/bulk/update\n• DELETE /api/users/bulk/delete\n• GET /api/users/export (PDF)\n\nNFC APIs:\n• GET /api/nfc/[uuid] (scan resolution)\n• PATCH /api/nfc/[uuid]/update\n• POST /api/nfc/link\n\nAdmin APIs:\n• POST /api/admin/approveUser\n• GET /api/admin/getPending\n\nSystem APIs:\n• GET /api/daySystem/globalState/get\n• POST /api/daySystem/globalState/update\n• GET /api/get/stats\n• GET /api/get/alerts\n• GET /api/get/syncVersion"]
    BLL["🧠 BUSINESS LOGIC LAYER\n━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\nlib/ folder (Server-only modules)\n\nAuthentication (lib/server/utils/auth.ts):\n• loginUser() → password hash, session creation\n• registerUser() → email validation, approval flow\n• validateSession() → token verification\n• getCurrentUser() → session resolution\n\nSecurity:\n• CSRF: generateCsrfToken(), validateCsrfToken()\n• Permissions: hasPermission(), role-based checks\n• Rate limiting enforcement\n\nDay System (lib/server/utils/daySys.ts):\n• getGlobalDayState()\n• setGlobalDayState()\n\nAudit (lib/server/utils/audit.ts):\n• createAuditLog() → automatic logging\n• Actor/target resolution\n\nDatabase Core (lib/server/utils/db.ts):\n• query() → parameterized SQL execution\n• Neon serverless client (lazy init)\n• Auto snake_case → camelCase\n\nData Access:\n• User CRUD operations\n• Day records management\n• NFC operations\n• Alert detection\n• PDF export (pdf-lib)"]
    DATABASE["🗄️ DATABASE LAYER\n━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\nNeon Serverless PostgreSQL (TCP/IP over TLS)\n\nCore Tables:\n• roles (id, name, description)\n• users (id, email, name, role_id, password_hash, approval_status, approved_by)\n\nDay-Based System:\n• day_records (user_id, day, bags_checked, attendance, received_food, diet) UNIQUE(user_id, day)\n• global_day_config (id=1 singleton, current_day, updated_at, updated_by)\n\nAuthentication:\n• session_tokens (user_id, token_hash, expires_at)\n• rate_limits (identifier, action, count, window_start)\n\nTracking:\n• nfc_links (user_id, uuid, scan_count) UNIQUE(uuid)\n• audit_logs (actor_id, target_user_id, action, details JSONB, ip_address INET, snapshots)\n• admin_alerts (alert_type, severity, title, status)\n\nViews: daily_statistics (aggregated stats)\n\nFunctions:\n• update_updated_at_column() → auto timestamps\n• migrate_profiles_to_day1() → migration helper\n\nInfrastructure:\n• Auto-scaling, Connection pooling\n• PgBouncer (optional)"]
    INFRA["🌍 INFRASTRUCTURE\n━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\n• HTTPS/TLS (secure transport)\n• Vercel Edge Network (API hosting)\n• Vercel Analytics (monitoring)\n• Capacitor Native APIs (mobile)"]
%% ===================================================================
%% MAIN DATA FLOW (TOP TO BOTTOM)
%% ===================================================================
    CLIENT -->|" 1. HTTPS Request\n(with session_token + csrf_token cookies) "| FRONTEND
    FRONTEND -->|" 2. Server Component\nrenders or calls API "| API
    API -->|" 3. Validates session, CSRF\nChecks permissions "| BLL
    BLL -->|" 4. SQL Query\n(parameterized: $1, $2, ...) "| DATABASE
    DATABASE -->|" 5. Returns rows\n(auto-transformed to camelCase) "| BLL
    BLL -->|" 6. Business logic\nSide effects: audit logs, alerts "| API
    API -->|" 7. JSON Response "| FRONTEND
    FRONTEND -->|" 8. HTML/JSON "| CLIENT
%% Infrastructure connections
    CLIENT -.->|" Native APIs "| INFRA
    DATABASE -.->|" Hosted on "| INFRA
%% ===================================================================
%% CRITICAL FLOWS (SIDE-BY-SIDE)
%% ===================================================================

    subgraph FLOWS[Critical Flows]
        direction LR
        FLOW_AUTH["🔑 AUTHENTICATION FLOW\n━━━━━━━━━━━━━━━━━━━━━━━\n1. User enters email + password\n2. POST /api/auth/login + CSRF\n3. Validate CSRF token\n4. loginUser() hashes password\n5. Query users table\n6. Check rate_limits\n7. Generate & hash session token\n8. INSERT into session_tokens\n9. Set HttpOnly cookie\n10. CREATE audit log\n11. Return user data"]
        FLOW_NFC["📱 NFC SCAN FLOW\n━━━━━━━━━━━━━━━━━━━━━━━\n1. Scan NFC tag → UUID\n2. GET /api/nfc/[uuid]?day=X\n3. Check canViewUsers permission\n4. Get global day state\n5. JOIN users + nfc_links + day_records\n6. Return user profile\n7. User updates attendance/bags\n8. PATCH with CSRF validation\n9. UPDATE day_records\n10. CREATE audit log\n11. Detect & create alerts\n12. Increment scan_count"]
        FLOW_DAY["🗓️ DAY STATE MANAGEMENT\n━━━━━━━━━━━━━━━━━━━━━━━\n1. Admin opens DaySystemControl\n2. GET current day from global_day_config\n3. Display day1/day2/day3/MUN-End\n4. Admin selects new day\n5. POST with CSRF + permission check\n6. UPDATE global_day_config\n7. CREATE audit log\n8. All users see new context"]
        FLOW_AUDIT["📋 AUDIT LOGGING\n━━━━━━━━━━━━━━━━━━━━━━━\n1. Critical action occurs\n2. createAuditLog() called\n3. Resolve actor name + email\n4. Resolve target (if applicable)\n5. INSERT with JSONB details\n6. Store static snapshots\n7. Admin views via /api/audit\n8. Filter & paginate results"]
    end

    DATABASE --> FLOWS
%% ===================================================================
%% SECURITY FEATURES (SIDE-BY-SIDE)
%% ===================================================================

    subgraph SECURITY [Security Features]
        direction LR
        SEC_AUTH["🔐 Authentication\n━━━━━━━━━━━━━━━━━\n• SHA-256 password hashing\n• 64-char session tokens\n• HttpOnly cookies\n• 24-hour expiry\n• Rate limiting\n(5 attempts/15min)"]
        SEC_CSRF["🛡️ CSRF Protection\n━━━━━━━━━━━━━━━━━\n• Double-submit pattern\n• HMAC-SHA256 signature\n• Timing-safe comparison\n• Required on mutations"]
        SEC_PERM["👤 Permissions\n━━━━━━━━━━━━━━━━━\nuser: basic access\noverseer: read-only all\nsecurity: update attendance\nadmin: full system access"]
        SEC_SQL["🔒 SQL Injection\n━━━━━━━━━━━━━━━━━\n• Parameterized queries\n• No string interpolation\n• TypeScript type safety\n• Neon client validation"]
    end

    DATABASE --> SECURITY
%% ===================================================================
%% MINIMAL STYLING
%% ===================================================================
    classDef layerStyle fill: #f8fafc, stroke: #475569, stroke-width: 2px, color: #0f172a
    classDef flowStyle fill: #fef3c7, stroke: #d97706, stroke-width: 2px, color: #78350f
    classDef secStyle fill: #dcfce7, stroke: #16a34a, stroke-width: 2px, color: #14532d
    class CLIENT layerStyle
    class FRONTEND layerStyle
    class API layerStyle
    class BLL layerStyle
    class DATABASE layerStyle
    class INFRA layerStyle
    class FLOWS flowStyle
    class FLOW_AUTH flowStyle
    class FLOW_NFC flowStyle
    class FLOW_DAY flowStyle
    class FLOW_AUDIT flowStyle
    class SECURITY secStyle
    class SEC_AUTH secStyle
    class SEC_CSRF secStyle
    class SEC_PERM secStyle
    class SEC_SQL secStyle

```

---

## Layer Descriptions

### Layer 1: Client/Browser

**Purpose**: User interface and client-side state management

**Components**:

- **React Components**: UI widgets using Radix UI primitives (Dialog, Dropdown, Tabs, etc.)
- **Custom Hooks**: `useSync` for data synchronization polling, `useSyncNotification` for change detection
- **State Management**: Local component state, Context API (SyncContext, ThemeProvider)
- **Cookies**:
    - `session_token` (HttpOnly, Secure, SameSite=Strict) - authentication
    - `csrf_token` (HttpOnly, Secure, SameSite=Strict) - CSRF protection
- **Capacitor**: Native mobile capabilities (Android/iOS builds, network detection, status bar)

**Technologies**: React 18, TypeScript, Tailwind CSS, Radix UI, Capacitor 7

---

### Layer 2: Frontend (Next.js Pages)

**Purpose**: Server-side rendering and routing

**Key Pages**:

- `/` - Home dashboard
- `/auth/signin` - Authentication flow
- `/users` - User management interface
- `/nfc/[uuid]` - NFC user profile view
- `/scan` - NFC scanner interface
- `/admin` - Admin panel (user approval, alerts)
- `/audit` - Audit log viewer
- `/stats` - Statistics dashboard

**Routing**: Next.js App Router (file-system based)

**Middleware**: Session validation, theme persistence

**Technologies**: Next.js 16 (App Router), Server Components, Server Actions

---

### Layer 3: API Layer (Route Handlers)

**Purpose**: RESTful API endpoints with role-based access control

**API Groups**:

1. **Authentication** (`/api/auth/*`)
    - `/login` - Session creation with rate limiting
    - `/logout` - Session termination
    - `/register` - New user registration (pending approval)
    - `/validateUser` - Session validation
    - `/csrf` - CSRF token generation

2. **User Management** (`/api/users/*`)
    - `/get` - Fetch users (filtered by permissions)
    - `/create/[userId]` - Create single user
    - `/bulk/create` - Bulk user creation
    - `/bulk/update` - Bulk updates (bags, attendance, food)
    - `/bulk/delete` - Bulk deletion
    - `/export` - PDF export

3. **NFC** (`/api/nfc/*`)
    - `/[uuid]` - NFC scan resolution (GET), returns user + day_records
    - `/[uuid]/update` - Update attendance/bags/food (PATCH)
    - `/link` - Link NFC tag to user

4. **Admin** (`/api/admin/*`)
    - `/approveUser` - Approve/reject pending users
    - `/getPending` - Fetch pending approvals

5. **Audit** (`/api/audit/*`)
    - `/` - Fetch audit logs (GET), bulk delete (DELETE)
    - `/[id]` - Single log operations

6. **System** (`/api/daySystem/*`, `/api/get/*`)
    - `/daySystem/globalState/get` - Get current day
    - `/daySystem/globalState/update` - Set day state (admin only)
    - `/get/stats` - Statistics aggregation
    - `/get/alerts` - Admin alerts
    - `/get/syncVersion` - Data version for sync detection

**Security**: CSRF validation on all mutations, session validation, permission checks

**Technologies**: Next.js Route Handlers, TypeScript

---

### Layer 4: Business Logic Layer (lib/)

**Purpose**: Core application logic, separated from API routes

**Modules**:

1. **Authentication & Security** (`lib/server/utils/auth.ts`)
    - `loginUser()` - Password verification (SHA-256), session creation
    - `registerUser()` - Email validation (@wesmun.com), approval flow
    - `validateSession()` - Token hash verification
    - `getCurrentUser()` - Session-to-user resolution
    - Rate limiting enforcement

2. **CSRF Protection** (`lib/server/utils/csrf.ts`)
    - `generateCsrfToken()` - HMAC-based token generation
    - `validateCsrfToken()` - Timing-safe comparison
    - Cookie management

3. **Permission System** (`lib/shared/utils/permissions.ts`)
    - Role-based permissions (user, overseer, security, admin)
    - Action-specific checks:
        - `canViewUsers` - View user data
        - `canManageUsers` - Approve/create/delete users
        - `canUpdateAttendance` - Modify bags/attendance
        - `canManageSystem` - Change global day state
        - `canViewAudit` - Access audit logs

4. **Day System** (`lib/server/utils/daySys.ts`)
    - `getGlobalDayState()` - Fetch current day from singleton table
    - `setGlobalDayState()` - Update global day (day1/day2/day3/MUN-End)
    - Day-scoped data filtering

5. **Audit Logging** (`lib/server/utils/audit.ts`)
    - `createAuditLog()` - Automatic action logging
    - Actor/target resolution (name + email snapshot)
    - JSONB details storage
    - IP address & user agent capture

6. **Alert Detection** (`lib/server/utils/alertDetection.ts`)
    - Rule-based alert generation
    - Severity classification
    - Alert metadata (JSONB)

7. **Database Core** (`lib/server/utils/db.ts`)
    - `query()` - Parameterized SQL execution
    - Neon serverless client initialization (lazy)
    - Automatic snake_case → camelCase transformation
    - Error handling with detailed logging

8. **Data Export** (`lib/server/utils/exportUserData.ts`)
    - PDF generation (pdf-lib)
    - User data formatting

**Side Effects**:

- Every mutation creates an audit log
- Alert detection runs after profile updates
- Rate limiting updates on auth attempts
- Session cleanup on logout

**Technologies**: TypeScript, Node.js crypto, @neondatabase/serverless, pdf-lib

---

### Layer 5: Database Layer

**Purpose**: Persistent data storage with strong relational integrity

**Database**: Neon Serverless PostgreSQL (PostgreSQL 15+)

**Tables**:

1. **Core Tables**:
    - `roles` - Role definitions (user, overseer, security, admin)
    - `users` - User accounts (email, name, role_id, approval_status, password_hash)
    - `profiles` - **DEPRECATED** (replaced by day_records)

2. **Day-Based System**:
    - `day_records` - Per-day user records (user_id, day, bags_checked, attendance, received_food, diet, allergens)
        - Unique constraint: `(user_id, day)`
        - Indexed by: user_id, day, user_id+day
    - `global_day_config` - Singleton table (current_day, updated_at, updated_by)
        - Constraint: `id = 1` (only one row allowed)

3. **Authentication**:
    - `session_tokens` - Active sessions (user_id, token_hash, expires_at, last_used_at)
    - `rate_limits` - Rate limiting counters (identifier, action, count, window_start)
        - Unique: `(identifier, action, window_start)`

4. **Tracking**:
    - `nfc_links` - NFC tag mappings (user_id, uuid, scan_count, last_scanned_at)
        - Unique: uuid, user_id
    - `audit_logs` - Action history (actor_id, target_user_id, action, details, ip_address, user_agent, actor_name,
      actor_email, target_user_name, target_user_email)
        - JSONB details for flexible metadata
        - INET type for IP addresses
    - `admin_alerts` - System alerts (alert_type, severity, title, description, status, metadata)

**Views**:

- `daily_statistics` - Aggregated attendance/food stats per day

**Functions & Triggers**:

- `update_updated_at_column()` - Auto-update `updated_at` timestamp
- `migrate_profiles_to_day1()` - Migration helper
- Triggers on `users`, `profiles`, `day_records` for timestamp updates

**Indexes**:

- `idx_users_email` (UNIQUE)
- `idx_nfc_links_uuid` (UNIQUE)
- `idx_day_records_user_day` (UNIQUE, composite)
- `idx_audit_logs_created_at` (DESC for recent-first queries)
- `idx_session_tokens_expires_at` (for cleanup)

**Connection**:

- Protocol: TCP/IP over TLS
- Library: `@neondatabase/serverless` (Neon's HTTP-based client)
- Connection pooling: PgBouncer (optional, for serverless deployments)
- Parameterized queries with `$1, $2, ...` placeholders (SQL injection prevention)

**Infrastructure**:

- Neon Serverless: Auto-scaling, branch-based development, point-in-time recovery
- Lazy connection initialization (on first query)

---

### Layer 6: Infrastructure & External

**Purpose**: Production deployment and monitoring

**Components**:

- **HTTPS/TLS**: Encrypted transport for all client-server communication
- **Vercel Analytics**: Performance monitoring, usage tracking
- **Capacitor Native**: Android APK builds, iOS support
- **Network Detection**: Offline/online state management
- **Status Bar**: Native mobile status bar control

---

## Critical Request Lifecycles

### 1. User Authentication Flow

```
1. User enters email + password → SignInForm component
2. Client sends POST /api/auth/login
   Headers: { "x-csrf-token": "TOKEN_FROM_COOKIE" }
   Cookies: { csrf_token: "TOKEN" }
   Body: { email, password }
3. API validates CSRF token (cookie must match header)
4. Call loginUser() in BLL:
   a. Hash password with SHA-256
   b. Query users table: SELECT * WHERE email = $1
   c. Compare password_hash
   d. Check rate_limits table (max 5 attempts per 15 min)
   e. Verify approval_status = 'approved'
5. Database returns user record with role
6. Generate random session token (32 bytes)
7. Hash token with SHA-256
8. INSERT into session_tokens (user_id, token_hash, expires_at)
9. Set HttpOnly cookie: session_token=PLAIN_TOKEN
10. INSERT audit log: action='USER_LOGIN', actor_id=user.id
11. Return { success: true, user: {...} }
12. Client stores user in SessionProvider context
```

**Security Features**:

- CSRF double-submit cookie pattern
- HttpOnly cookies (no JavaScript access)
- SHA-256 password hashing
- Rate limiting (5 attempts per 15 min per IP)
- Session token expiry (24 hours)
- Audit trail

---

### 2. NFC Scan & Update Flow

```
GET /api/nfc/[uuid]?day=day2
1. ScannerView captures NFC UUID from device
2. Client sends GET /api/nfc/[uuid]
   Cookies: { session_token: "TOKEN" }
3. API validates session → getCurrentUser()
4. Check permission: hasPermission(user.role, "canViewUsers")
5. Get global day: SELECT current_day FROM global_day_config LIMIT 1
6. Query database:
   SELECT u.*, 
          day_records.*,
          nfc_links.*,
          roles.*
   FROM users u
   JOIN nfc_links n ON n.user_id = u.id
   LEFT JOIN day_records dr ON dr.user_id = u.id AND dr.day = $2
   JOIN roles r ON u.role_id = r.id
   WHERE n.uuid = $1
   Parameters: [uuid, 'day2']
7. Transform snake_case → camelCase
8. Return { user, profile, nfcLink, role }
9. Client displays user data in NfcScanView

PATCH /api/nfc/[uuid]/update
10. User toggles attendance checkbox → triggers update
11. Client sends PATCH /api/nfc/[uuid]/update
    Headers: { "x-csrf-token": "TOKEN" }
    Body: { attendance: true, bagsChecked: true }
12. API validates CSRF + session
13. Check permission: hasPermission(user.role, "canUpdateAttendance")
14. Update day_records:
    UPDATE day_records
    SET attendance = $1, bags_checked = $2, updated_at = NOW()
    WHERE user_id = $3 AND day = $4
15. Update nfc_links:
    UPDATE nfc_links
    SET scan_count = scan_count + 1, last_scanned_at = NOW()
    WHERE uuid = $1
16. INSERT audit log: action='UPDATE_USER_PROFILE', details={ changes: {...} }
17. Run alert detection (e.g., duplicate scans, missing bags)
18. Return updated profile data
19. Client updates UI optimistically
```

**Features**:

- UUID validation (reject invalid formats)
- Numeric user ID → UUID redirect support
- Day-scoped data filtering
- Automatic scan count increment
- Alert generation on suspicious patterns

---

### 3. Global Day State Management

```
1. Admin opens DaySystemControl component
2. Client sends GET /api/daySystem/globalState/get
3. API validates session + permission: canManageSystem
4. Query: SELECT * FROM global_day_config LIMIT 1
5. Return { currentDay: 'day1', updatedAt: '...', updatedBy: 'admin@wesmun.com' }
6. Admin selects "day2" from dropdown
7. Client sends POST /api/daySystem/globalState/update
   Body: { day: 'day2' }
   Headers: { "x-csrf-token": "TOKEN" }
8. API validates CSRF + permission
9. Call setGlobalDayState('day2', adminUserId)
10. UPDATE global_day_config
    SET current_day = 'day2', updated_at = NOW(), updated_by = $1
    WHERE id = 1
11. INSERT audit log: action='UPDATE_GLOBAL_DAY', details={ oldDay: 'day1', newDay: 'day2' }
12. Return new state
13. All subsequent NFC scans use day2 records
14. Client shows success notification
```

**Impact**:

- Changes data context for all users globally
- New day_records created for users on first scan
- Statistics views filter by current day
- Audit log preserves history

---

### 4. Audit Logging

```
Triggered by: Any critical action (login, update, delete, approval, etc.)

1. Action occurs in API route (e.g., user approval)
2. API calls createAuditLog({
     actorId: currentUser.id,
     targetUserId: approvedUser.id,
     action: 'APPROVE_USER',
     details: { status: 'approved', reason: '...' },
     ipAddress: request.headers.get('x-forwarded-for'),
     userAgent: request.headers.get('user-agent')
   })
3. BLL resolves actor:
   SELECT name, email FROM users WHERE id = $1
4. BLL resolves target (if applicable):
   SELECT name, email FROM users WHERE id = $1
5. INSERT into audit_logs (
     actor_id, actor_name, actor_email,
     target_user_id, target_user_name, target_user_email,
     action, details, ip_address, user_agent, created_at
   ) VALUES (...)
6. Log stored with snapshot of user data (preserves info even if user deleted)
7. Admin views /audit page → GET /api/audit?action=APPROVE_USER&limit=50
8. Query audit_logs with filters:
   SELECT * FROM audit_logs
   WHERE action = $1
   ORDER BY created_at DESC
   LIMIT $2
9. Return paginated results with actor/target names
```

**Logged Actions**:

- `USER_LOGIN`, `USER_LOGOUT`, `USER_REGISTER`
- `CREATE_USER`, `UPDATE_USER_PROFILE`, `DELETE_USER`
- `APPROVE_USER`, `REJECT_USER`
- `UPDATE_GLOBAL_DAY`
- `CREATE_ALERT`, `RESOLVE_ALERT`
- `LINK_NFC`

**Retention**: Indefinite (admin can bulk delete old logs)

---

## Security Architecture

### Authentication

- **Password Storage**: SHA-256 hashing (client-side hashing disabled to prevent rainbow tables)
- **Session Management**: Random 64-char hex tokens, hashed with SHA-256 before storage
- **Cookie Security**: HttpOnly, Secure (production), SameSite=Strict
- **Session Expiry**: 24 hours, extendable on activity
- More info can be found in the [Security](%5BDevelopment%5D%20Security.md) wiki page.

### CSRF Protection

- **Method**: Double-submit cookie pattern
- **Token Generation**: HMAC-SHA256(random_value, secret)
- **Validation**: Cookie value must match header value, signature must be valid
- **Timing-Safe Comparison**: `timingSafeEqual()` to prevent timing attacks
- More info can be found in the [CSRF Protection](%5BDevelopment%5D%20CSRF%20Protection.md)
  and [CSRF Examples](%5BDevelopment%5D%20CSRF%20Examples.md) wiki page.

### Rate Limiting

- **Login Attempts**: 5 attempts per IP per 15 minutes
- **Storage**: `rate_limits` table with `(identifier, action, window_start)` unique constraint
- **Enforcement**: Checked before password verification

### RBAC Permission Model

- **Roles**: user, overseer, security, admin
- More info can be found in the [Permissions](%5BDevelopment%5D%20Permissions.md) wiki page.

### SQL Injection Prevention

- **Parameterized Queries**: All queries use `$1, $2, ...` placeholders
- **No String Interpolation**: Never concatenate user input into SQL
- **Type Safety**: TypeScript types enforce correct parameter types

---

## Database Schema (ERD Highlights)

```
users (1) ──> (∞) day_records       [One user, many day records]
users (1) ──> (1) nfc_links          [One user, one NFC link]
users (1) ──> (∞) session_tokens    [One user, many sessions]
users (1) ──> (∞) audit_logs (actor) [One user, many actions]
roles (1) ──> (∞) users              [One role, many users]
global_day_config (1 row only)       [Singleton table]
```

**Key Constraints**:

- `day_records.UNIQUE(user_id, day)` - Each user has exactly one record per day
- `nfc_links.UNIQUE(uuid)` - Each NFC tag maps to one user
- `global_day_config.CHECK(id = 1)` - Only one global state row
- `users.CHECK(approval_status IN ('pending','approved','rejected'))` - Enum-like constraint

---

## Serverless-Specific Behaviors

### Cold Start Handling

- Lazy database connection initialization (first query triggers connection)
- Neon's HTTP-based protocol reduces cold start overhead vs traditional TCP
- Connection reuse within same Lambda/Edge function instance

### Stateless Architecture

- No in-memory session storage (all sessions in database)
- Global day state in database (not environment variables)
- Rate limits in database (not Redis/memory)

### Connection Pooling

- Neon automatically pools connections server-side
- Optional PgBouncer for high-concurrency scenarios
- No max connection limit configuration needed

### Auto-Scaling

- Neon scales storage and compute independently
- API routes scale horizontally via Vercel Edge Network
- No manual scaling configuration required

---

## Data Synchronization

### Sync Version System

```
1. Client polls GET /api/get/syncVersion every 10 seconds
2. API returns hash of:
   - Latest audit_logs.created_at
   - global_day_config.updated_at
   - users.updated_at (max)
3. Client compares with local version
4. If changed by OTHER user → show notification
5. User clicks "Refresh" → full data reload
```

**Prevents**:

- Overwriting other users' changes
- Stale data display
- Conflicts in multi-user scenarios

---

## Mobile App Architecture (Capacitor)

### Build Process

```
1. npm run build → Next.js static export
2. npx cap sync android → Copy to android/app/src/main/assets
3. ./gradlew assembleRelease → Build APK
4. Sign with wesmun-release.keystore
5. Output: app-release.apk
```

### Native Features

- **Status Bar**: Color control via `@capacitor/status-bar`
- **Network**: Online/offline detection via `@capacitor/network`
- **Splash Screen**: Custom branding via `@capacitor/splash-screen`

### Offline Mode

- Fallback `offline.html` shown when network unavailable
- Service worker cache (future enhancement)
- Local storage for session persistence

---

## Performance Optimizations

1. **Database Indexes**: 15+ indexes on frequently queried columns
2. **Query Optimization**: JOINs instead of N+1 queries
3. **Lazy Loading**: Database connection initialized on first use
4. **Caching**: Server Components cache by default (Next.js)
5. **Incremental Static Regeneration**: Statistics page revalidates every 60s
6. **Edge Functions**: API routes deployed to Vercel Edge Network (low latency)

---

## Deployment Architecture

```
GitHub Repo → Vercel (CI/CD) → Edge Network → Next.js API Routes
                                              ↓
                                        Neon Serverless PostgreSQL
                                              ↓
                                        PgBouncer (optional pooling)
```

**Environments**:

- **Production**: `wesmun.vercel.app` → Neon production database
- **Development**: Local Next.js dev server → Neon development branch

**Environment Variables**:

- `DATABASE_URL` - Neon connection string
- `CSRF_SECRET` - HMAC secret for CSRF tokens
- `NODE_ENV` - Controls cookie security settings

---

## Future Enhancements

1. **Real-time Sync**: Replace polling with WebSockets/Server-Sent Events
2. **Offline-First**: IndexedDB for local data storage
3. **Two-Factor Authentication**: TOTP-based 2FA for admin accounts
4. **Advanced Analytics**: Recharts integration for trend analysis
5. **Backup System**: Automated database snapshots
6. **API Rate Limiting**: Per-user API quotas
7. **GraphQL API**: Alternative to REST for complex queries

---

## Maintenance Scripts

| Script                 | Purpose                                 | Usage                               |
|------------------------|-----------------------------------------|-------------------------------------|
| `syncDB.js`            | Schema setup, migrations, health checks | `node scripts/syncDB.js --setup`    |
| `ensureDayRecords.js`  | Create missing day_records for users    | `node scripts/ensureDayRecords.js`  |
| `runAlertMigration.js` | Migrate alerts to new schema            | `node scripts/runAlertMigration.js` |
| `testDBConnection.js`  | Verify database connectivity            | `node scripts/testDBConnection.js`  |

---
