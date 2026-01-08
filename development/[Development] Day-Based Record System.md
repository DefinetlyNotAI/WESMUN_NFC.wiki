# Day-Based Record System Implementation Guide

## Overview

The Day-Based Record System provides strict day-scoped data management for the WESMUN conference system with global
control and permissions enforcement.

## Key Features

### 1. **Day Records (Per User)**

- Each user has three isolated records: `day1`, `day2`, `day3`
- Each record stores attendance and related data for that specific day only
- No cross-day overwrites or shared fields
- Records are automatically initialized on first access

### 2. **Global Day State**

- A global `selected_day` value stored in the database
- Valid states: `day1`, `day2`, `day3`, `MUN-End`
- Represents the official current conference day
- Only admins can change this value from the admin panel

### 3. **NFC Scan Behavior & Day Viewing**

- System displays data for the current global selected day by default
- **Staff roles only** (admin, security, overseer) can view any day (Day 1, 2, or 3)
- **User role has NO ACCESS** to any pages (purely data subjects)
- Non-current days are strictly **READ-ONLY** for all staff roles
- **Current day editing:**
  - Security: Can update attendance fields (bags, attendance, food)
  - Admin: Can update all fields
  - Overseer: Read-only even on current day
- Only **admins** can change the global day state
- When global state is `MUN-End`:
    - **ALL** day records become READ-ONLY for all staff roles
    - No writes, edits, or attendance changes are allowed

### 4. **Dashboards & Reports**

- All dashboards default to the current global selected day
- **Staff users only** (security, overseer, admin) can switch views between Day 1, 2, and 3
- **User role cannot access** any dashboards or reports
- Only the current global day is writable (for security and admin with appropriate permissions)
- All other days are READ-ONLY for everyone
- Overseer is READ-ONLY even on current day
- Reports and analytics respect the selected day context

### 5. **Database Enforcement**

- Read/write permissions enforced server-side
- Attempted writes to:
    - A non-global day → Rejected with error
    - Any day during `MUN-End` → Rejected with error

## Architecture

### Database Schema

#### `global_day_config` Table

```sql
CREATE TABLE global_day_config
(
    id          INTEGER PRIMARY KEY  DEFAULT 1,
    current_day VARCHAR(20) NOT NULL CHECK (current_day IN ('day1', 'day2', 'day3', 'MUN-End')),
    updated_at  TIMESTAMP   NOT NULL DEFAULT NOW(),
    updated_by  VARCHAR(255),
    CONSTRAINT single_row_check CHECK (id = 1)
);
```

#### `day_records` Table

```sql
CREATE TABLE day_records
(
    id            UUID PRIMARY KEY      DEFAULT gen_random_uuid(),
    user_id       VARCHAR(255) NOT NULL,
    day           VARCHAR(20)  NOT NULL CHECK (day IN ('day1', 'day2', 'day3')),
    bags_checked  BOOLEAN      NOT NULL DEFAULT FALSE,
    attendance    BOOLEAN      NOT NULL DEFAULT FALSE,
    received_food BOOLEAN      NOT NULL DEFAULT FALSE,
    diet          VARCHAR(20)  NOT NULL DEFAULT 'veg',
    allergens     TEXT,
    created_at    TIMESTAMP    NOT NULL DEFAULT NOW(),
    updated_at    TIMESTAMP    NOT NULL DEFAULT NOW(),
    CONSTRAINT unique_user_day UNIQUE (user_id, day)
);
```

### API Endpoints

#### Global Day State Management

**GET** `/api/day-system/global-state`

- Get current global day state
- Accessible to all authenticated users
- Returns: `{ currentDay, updatedAt, updatedBy }`

**PATCH** `/api/day-system/global-state/update`

- Update global day state (admin only)
- Body: `{ day: "day1" | "day2" | "day3" | "MUN-End" }`
- Enforces admin permission
- Creates audit log entry

#### Day Records Management

**GET** `/api/day-system/users/[userId]/records`

- Get all day records for a user
- Returns: `{ userId, records: { day1, day2, day3 } }`

**GET** `/api/day-system/users/[userId]/records/[day]`

- Get specific day record
- Returns: `{ userId, day, record, isWritable, globalDay }`

**PATCH** `/api/day-system/users/[userId]/records/[day]`

- Update day record
- Enforces global day state permissions
- Body: `{ bags_checked?, attendance?, received_food?, diet?, allergens? }`
- Validates write permissions based on global state
- Creates audit log entry

#### Statistics

**GET** `/api/day-system/statistics/[day]`

- Get statistics for a specific day
- Returns attendance, food, and bags counts
- Includes total users, percentages by day

### Permission System

The permission system has been extended to include:

```typescript
canUpdateGlobalDayState: boolean  // Admin only
```

Permissions are enforced at multiple levels:

1. **API level**: All update endpoints validate permissions
2. **UI level**: Controls are disabled based on permissions
3. **Database level**: Foreign keys and constraints prevent invalid updates

## Components

### `DaySystemControl` Component

Location: `components/daySystem/daySystemControl.tsx`

Admin-only component for controlling the global day state.

**Features:**

- Display current global day
- Buttons to switch between day1, day2, day3, MUN-End
- Visual indicators for active day
- Warning messages about READ-ONLY states
- Real-time updates

**Usage:**

```tsx
import {DaySystemControl} from "@/components/daySystem/daySystemControl"

(
    <DaySystemControl
        userRole = {user.role_name}
    />
)
```

### `DayViewSelector` Component

Location: `components/daySystem/dayViewSelector.tsx`

Day selector component used across the application for viewing different days.

**Features:**

- Shows current global day badge
- Day selector dropdown (Day 1, Day 2, Day 3 only - no "Current Day" option)
- **Available to all roles** (admin, security, overseer, user)
- Visual indicators (Edit Mode vs Read-Only)
- Automatic permission enforcement based on global day
- Alert messages for read-only state
- Compact mode support

**Usage:**

```tsx
import {DayViewSelector} from "@/components/daySystem/dayViewSelector"

(<DayViewSelector
    currentDay={currentDay}
    viewDay={viewDay}
    onViewDayChange={setViewDay}
    showAlert={true}
    compact={false}
/>)
```

### `NfcScanView` Component

Location: `components/nfc/nfcScanView.tsx`

Enhanced NFC scan view with day selection support.

**Features:**

- Integrated `DayViewSelector` component
- **All roles can view any day** (Day 1, 2, or 3)
- READ-ONLY mode for non-current days
- Automatic permission enforcement
- Day-specific record display
- Disabled controls for READ-ONLY days
- Only admins can change global day (via admin panel)

**Usage:**

```tsx
import {NfcScanView} from "@/components/nfc/nfcScanView"

(
    <NfcScanView
        uuid={nfcUuid}
        userRole={user.role}
    />
)
```

## Database Management Scripts

### `syncDB.js`

Location: `scripts/syncDB.js`

Unified database management script for setup, health checks, and day state updates.

**Health Check Only:**

```bash
node scripts/syncDB.js
# or
npm run db:check
```

**Initialize/Migrate Database:**

```bash
node scripts/syncDB.js --setup
# or
npm run db:setup
```

**Update Global Day State:**

```bash
node scripts/syncDB.js --day <day> --admin <adminUserId>
```

**Example:**

```bash
# Update to day 2
node scripts/syncDB.js --day day2 --admin admin-user-id-123

# Short form
node scripts/syncDB.js -d day3 -a admin-user-id-123
```

**Features:**

- Validates day state parameter (day1, day2, day3, MUN-End)
- Updates global_day_config table
- Creates audit log entry
- Handles database connection automatically
- Comprehensive error reporting with verbose logging
- Returns detailed result object
- Safe to run multiple times (idempotent)

**Exit Codes:**

- 0: Success
- 1: Database connection failed
- 2: Missing required tables
- 3: Schema validation failed
- 4: Day state update failed
- 5: Invalid arguments
- 6: Database setup/migration failed

## Installation & Setup

### 1. Run Database Migration

Use the unified database management script:

```bash
node scripts/syncDB.js --setup
# or
npm run db:setup
```

This will create all required tables, indexes, functions, and views. The script is idempotent and safe to run multiple
times.

Alternatively, execute the SQL migration manually:

```bash
psql $DATABASE_URL -f scripts/sql/migrationDaySystem.sql
```

### 2. Migrate Existing Data (Optional)

If you have existing `profiles` table data:

```sql
SELECT *
FROM migrate_profiles_to_day1();
```

This will copy all existing profile data to `day1` records.

### 3. Update Environment

Ensure `DATABASE_URL` is set in your `.env` file:

```env
DATABASE_URL=postgresql://user:password@host:port/database
```

### 4. Integrate Components

#### Add Day Control to Admin Panel

Edit `components/admin/adminPanel.tsx`:

```tsx
import {DaySystemControl} from "@/components/daySystem/daySystemControl"

// Add a new tab or section
(
    <TabsContent value = "day-control">
      <DaySystemControl
        userRole = {currentUser.role_name}
      />
    </TabsContent>
)
```

#### Use Day-Based NFC Scan View

Edit your NFC scan page (e.g., `app/nfc/[uuid]/page.tsx`):

```tsx
import {NfcScanViewDayBased} from "@/components/nfc/nfcScanViewDayBased"

// Replace the old NfcScanView with:
(
  <NfcScanViewDayBased
    uuid = {uuid}
    userRole = {user.role_name}
  />
)
```

## Usage Examples

### Admin: Change Global Day

1. Navigate to Admin Panel
2. Go to "Day Control" section
3. Click desired day button (day1, day2, day3, or MUN-End)
4. System updates immediately and creates audit log

### Staff: Scan NFC and Update Record

1. Scan NFC card
2. System displays current global day by default
3. To view other days: Use day selector dropdown
4. To edit: Ensure viewing the current global day
5. Non-current days show READ-ONLY badge
6. Update attendance, bags, food as needed

### MUN-End State

When admin sets state to `MUN-End`:

- All day records become READ-ONLY
- All edit controls are disabled
- Staff can view but not modify any records
- System displays "MUN has ended" messages
- To resume editing: Admin must select a specific day (day1, day2, or day3)

## Security & Permissions

### Permission Levels

| Role     | View Days | Edit Current Day | Edit Other Days | Change Global Day |
|----------|-----------|------------------|-----------------|-------------------|
| User     | ❌         | ❌                | ❌               | ❌                 |
| Security | ✅         | ✅                | ❌               | ❌                 |
| Overseer | ✅         | ❌                | ❌               | ❌                 |
| Admin    | ✅         | ✅                | ❌               | ✅                 |

### Server-Side Validation

All write operations validate:

1. User authentication
2. User role and permissions
3. Global day state
4. Target day matches global day (unless MUN-End)
5. Field-specific permissions (bags, attendance, food)

### Audit Logging

All day system operations are logged:

- `update_global_day_state`: Admin changes global day
- `update_day_record`: Staff updates a day record
- Logs include: actor, target user, previous/new values, timestamp, IP, user agent

## API Response Examples

### Get Global Day State

```json
{
  "currentDay": "day2",
  "updatedAt": "2026-01-05T10:30:00Z",
  "updatedBy": "admin-user-123"
}
```

### Get Day Record

```json
{
  "userId": "user-456",
  "day": "day2",
  "record": {
    "id": "uuid-789",
    "user_id": "user-456",
    "day": "day2",
    "bags_checked": true,
    "attendance": true,
    "received_food": false,
    "diet": "veg",
    "allergens": null,
    "created_at": "2026-01-05T08:00:00Z",
    "updated_at": "2026-01-05T10:15:00Z"
  },
  "isWritable": true,
  "globalDay": "day2"
}
```

### Update Day Record (Success)

```json
{
  "success": true,
  "record": {
    "id": "uuid-789",
    "user_id": "user-456",
    "day": "day2",
    "bags_checked": true,
    "attendance": true,
    "received_food": true,
    "diet": "veg",
    "allergens": null,
    "created_at": "2026-01-05T08:00:00Z",
    "updated_at": "2026-01-05T10:20:00Z"
  }
}
```

### Update Day Record (Error - Wrong Day)

```json
{
  "error": "Cannot update day1 - only day2 is currently writable",
  "currentDay": "day2"
}
```

### Update Day Record (Error - MUN-End)

```json
{
  "error": "Cannot update records - MUN has ended"
}
```

## Testing Checklist

- [ ] Database migration runs successfully (`npm run db:setup`)
- [ ] Health check passes (`npm run db:check`)
- [ ] Global day state can be read
- [ ] Admin can update global day state (via UI or `syncDB.js --day`)
- [ ] Non-admin cannot update global day state
- [ ] Day records are created automatically
- [ ] All day records for a user can be fetched
- [ ] Specific day record can be fetched
- [ ] Day record can be updated when day matches global day
- [ ] Day record update fails when day doesn't match global day
- [ ] All updates fail when global day is MUN-End
- [ ] DaySystemControl component displays correctly
- [ ] Day selector in NFC view works
- [ ] READ-ONLY badge shows for non-writable days
- [ ] Audit logs are created for day state changes
- [ ] Audit logs are created for record updates
- [ ] Statistics endpoint returns correct data
- [ ] syncDB.js script updates global day state correctly
- [ ] Permission checks work for all roles

## Troubleshooting

### Issue: "Table does not exist" error

**Solution:** Run the database setup: `npm run db:setup` or `node scripts/syncDB.js --setup`

### Issue: "Cannot update day record" error

**Solution:** Check that the global day matches the day you're trying to update. Use admin panel to change global day.

### Issue: "Forbidden" error when updating global day

**Solution:** Ensure the user has admin role. Only admins can update global day state.

### Issue: Records not showing in NFC view

**Solution:** Records are created automatically on first access. Try updating a field to initialize the record.

### Issue: All controls are disabled

**Solution:** Check if global day state is "MUN-End". If so, use admin panel to select a specific day.

### Issue: Database schema validation fails

**Solution:** Run `npm run db:setup` to update the schema with any missing tables or columns.

## Future Enhancements

Potential improvements for future versions:

- WebSocket support for real-time day state synchronization
- Scheduled day transitions (auto-switch at specific times)
- Day-specific settings and configurations
- Bulk operations for day records
- Export/import functionality per day
- Day comparison reports
- Historical day state audit trail visualization

## Support

For issues or questions:

1. Check this documentation
2. Review API endpoint responses for error messages
3. Check server logs for detailed error information
4. Verify database schema matches migration script
5. Ensure all dependencies are installed

