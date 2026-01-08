# syncDB.js - Unified Database Management Tool

## 🎯 Overview

`syncDB.js` is a comprehensive, all-in-one database management tool that combines:

- ✅ **Database Setup & Migrations** (replaces setupSQL.py)
- ✅ **Health Checks & Verification**
- ✅ **Day State Management**
- ✅ **Verbose Logging & Error Reporting**

**This single script replaces both `setupSQL.py` and `syncGlobalDayState.js`**

## 🚀 Quick Start

### Health Check (Default)

```bash
node scripts/syncDB.js
# or
npm run db:check
```

### Initialize/Migrate Database

```bash
node scripts/syncDB.js --setup
# or
npm run db:setup
```

### Update Day State

```bash
node scripts/syncDB.js --day day2 --admin <admin-user-id>
```

## 📋 Features

### 1. Database Setup & Migration

- Creates all required tables
- Creates indexes for performance
- Creates triggers and functions
- Creates views for analytics
- Initializes default data
- **All SQL checks if objects exist before creating them**

### 2. Health Checks

- Verifies database connection
- Checks all 9 required tables exist
- Validates table schemas (column checking)
- Verifies views exist
- Verifies functions exist
- Ensures global_day_config is initialized

### 3. Day State Management

- Updates global day state (day1, day2, day3, MUN-End)
- Creates audit log entries
- Validates day values
- Prevents duplicate updates

### 4. Verbose Logging

- Color-coded log levels (ERROR, WARN, INFO, SUCCESS, DEBUG)
- ISO 8601 timestamps on every log
- Detailed error context with stack traces
- JSON-formatted details for complex data

## 📖 Usage

### Command Line Options

```bash
node scripts/syncDB.js [options]
```

**Options:**

- `(no options)` - Health check only (default)
- `--setup, -s` - Initialize/migrate database
- `--day <day>, -d <day>` - Update global day state
- `--admin <id>, -a <id>` - Admin user ID (required with --day)
- `--help, -h` - Display help message

### Valid Day Values

- `day1` - First day of MUN
- `day2` - Second day of MUN
- `day3` - Third day of MUN
- `MUN-End` - Event concluded

## 💡 Examples

### 1. First Time Setup

```bash
# Initialize the database
node scripts/syncDB.js --setup

# Verify everything is working
node scripts/syncDB.js
```

### 2. Daily Health Checks (CI/CD)

```bash
# Add to your deployment pipeline
npm run db:check || exit 1
```

### 3. Update Day State

```bash
# Move to day 2
node scripts/syncDB.js --day day2 --admin 550e8400-e29b-41d4-a716-446655440000

# Move to day 3 (short form)
node scripts/syncDB.js -d day3 -a 550e8400-e29b-41d4-a716-446655440000
```

### 4. Re-run Migrations

```bash
# Safe to run multiple times - uses IF NOT EXISTS checks
npm run db:setup
```

## 🏗️ What Gets Created

### Tables (9)

1. **roles** - User role definitions (user, security, overseer, admin)
2. **users** - User accounts with approval workflow
3. **profiles** - Legacy user profiles
4. **nfc_links** - NFC tag to user associations
5. **audit_logs** - Complete audit trail
6. **rate_limits** - API rate limiting data
7. **session_tokens** - User session management
8. **global_day_config** - Global day state (singleton)
9. **day_records** - Day-scoped user data

### Enums (2)

- **user_role** - Enum for user roles
- **diet_type** - Enum for dietary preferences (veg, nonveg)

### Functions (3)

- **update_updated_at_column()** - Auto-update timestamps
- **update_day_records_updated_at()** - Day records timestamps
- **migrate_profiles_to_day1()** - Migration helper

### Views (1)

- **daily_statistics** - Aggregated daily stats with percentages

### Triggers (3)

- **update_users_updated_at** - Auto-update users.updated_at
- **update_profiles_updated_at** - Auto-update profiles.updated_at
- **trigger_update_day_records_updated_at** - Auto-update day_records.updated_at

### Indexes (20+)

- All critical foreign keys indexed
- Search optimization indexes
- Performance indexes for common queries

## 🚦 Exit Codes

| Code | Status               | Description                                   |
|------|----------------------|-----------------------------------------------|
| 0    | ✅ Success            | All operations completed successfully         |
| 1    | 🔴 Connection Failed | Cannot connect to database                    |
| 2    | 🔴 Missing Tables    | Required tables don't exist (run --setup)     |
| 3    | 🔴 Schema Invalid    | Missing columns or wrong schema (run --setup) |
| 4    | 🔴 Update Failed     | Day state update failed                       |
| 5    | 🔴 Invalid Args      | Wrong command syntax                          |
| 6    | 🔴 Setup Failed      | Database setup/migration failed               |

## 📊 SQL Safety Features

All SQL operations use safe patterns:

```sql
-- Tables use IF NOT EXISTS
CREATE TABLE IF NOT EXISTS users
(...);

-- Indexes use IF NOT EXISTS
CREATE INDEX IF NOT EXISTS idx_users_email ON users (email);

-- Enums check before creating
DO
$$
    BEGIN
        IF NOT EXISTS (SELECT 1 FROM pg_type WHERE typname = 'user_role') THEN
            CREATE TYPE user_role AS ENUM (...);
        END IF;
    END
$$;

-- Triggers check before creating
DO
$$
    BEGIN
        IF NOT EXISTS (SELECT 1 FROM pg_trigger WHERE tgname = 'update_users_updated_at') THEN
            CREATE TRIGGER update_users_updated_at ...;
        END IF;
    END
$$;

-- Functions use CREATE OR REPLACE
CREATE OR REPLACE FUNCTION update_updated_at_column() ...;

-- Views use CREATE OR REPLACE
CREATE OR REPLACE VIEW daily_statistics AS ...;

-- Inserts use ON CONFLICT
INSERT INTO roles (name, description)
VALUES (...)
ON CONFLICT (name) DO NOTHING;
```

**Result:** Safe to run `--setup` multiple times without errors!

## 🔍 Verification Phases

### Health Check Mode (Default)

1. **Connection Test** - Verify database is accessible
2. **Table Check** - Ensure all 9 tables exist
3. **Schema Validation** - Verify all required columns present
4. **Views Check** - Ensure daily_statistics exists
5. **Functions Check** - Verify stored procedures
6. **Config Check** - Ensure global_day_config initialized

### Setup Mode (--setup)

1. **Connection Test** - Verify database is accessible
2. **Execute SQL** - Run complete setup script
3. **Verify Success** - Check for errors

### Update Mode (--day)

1. **All Health Checks** - Full verification first
2. **Validate Day** - Ensure valid day value
3. **Check Current State** - Get current day
4. **Update State** - Change to new day
5. **Create Audit Log** - Record the change

## 🔐 Security

- ✅ Never logs DATABASE_URL
- ✅ Uses parameterized queries (prevents SQL injection)
- ✅ Creates audit logs for state changes
- ✅ Supports SSL/TLS connections
- ✅ Optional CA certificate validation

## 🎨 Log Levels

**Color-coded for easy reading:**

```
2026-01-07T12:00:00.000Z [ERROR] Critical failure
2026-01-07T12:00:00.100Z [WARN] Non-critical warning
2026-01-07T12:00:00.200Z [INFO] General information
2026-01-07T12:00:00.300Z [SUCCESS] Operation succeeded
2026-01-07T12:00:00.400Z [DEBUG] Detailed diagnostics
```

## 📦 NPM Scripts

Add to your workflow:

```json
{
  "scripts": {
    "db:check": "node scripts/syncDB.js",
    "db:setup": "node scripts/syncDB.js --setup",
    "db:healthcheck": "node scripts/syncDB.js",
    "pretest": "npm run db:check",
    "predeploy": "npm run db:check"
  }
}
```

## 🐛 Troubleshooting

### "DATABASE_URL environment variable is not set"

**Fix:**

```bash
export DATABASE_URL="postgresql://user:pass@host:port/db"
node scripts/syncDB.js
```

### "Table 'xyz' is MISSING!"

**Fix:**

```bash
npm run db:setup
```

### "Schema validation failed"

**Fix:**

```bash
# Re-run setup to add missing columns
npm run db:setup
```

### Setup fails with permission errors

**Fix:**
Ensure your database user has:

- CREATE TABLE
- CREATE INDEX
- CREATE FUNCTION
- CREATE VIEW
- CREATE TYPE
- CREATE TRIGGER

## 🔄 Migration from setupSQL.py

**Before (2 scripts):**

```bash
python scripts/setupSQL.py        # Setup database
node scripts/syncGlobalDayState.js  # Health check
```

**After (1 script):**

```bash
node scripts/syncDB.js --setup    # Setup database
node scripts/syncDB.js            # Health check
```

**Benefits:**

- ✅ Single language (JavaScript)
- ✅ One script to maintain
- ✅ Consistent logging
- ✅ Better error handling
- ✅ Same exit codes
- ✅ CI/CD friendly

## 🚀 CI/CD Integration

### GitHub Actions

```yaml
- name: Database Health Check
  env:
    DATABASE_URL: ${{ secrets.DATABASE_URL }}
  run: npm run db:check
```

### Docker Health Check

```dockerfile
HEALTHCHECK --interval=5m --timeout=10s \
  CMD node scripts/syncDB.js || exit 1
```

### Pre-deployment

```bash
#!/bin/bash
echo "Checking database health..."
npm run db:check || {
    echo "Database health check failed!"
    exit 1
}

echo "Deploying application..."
npm run build && npm start
```

## 📈 Performance

- Fast table checks (uses information_schema)
- Efficient schema validation
- Minimal database queries
- Connection pooling ready
- Safe for frequent runs

## ✅ Testing

```bash
# Test health check
npm run db:check

# Test setup (safe to run multiple times)
npm run db:setup

# Test day update
node scripts/syncDB.js --day day2 --admin test-admin-id

# Test with bad DATABASE_URL (should fail gracefully)
DATABASE_URL="invalid" npm run db:check
```

## 📚 Related Files

- `.github/workflows/database-health-check.yml` - Automated CI/CD checks
- `scripts/sql/migrationDaySystem.sql` - SQL reference (now integrated)
- `package.json` - NPM scripts configuration

## 🎯 Best Practices

1. **Run health checks before deployments**
   ```bash
   npm run db:check && npm run build
   ```

2. **Run setup after schema changes**
   ```bash
   # After modifying SQL in syncDB.js
   npm run db:setup
   ```

3. **Monitor exit codes in CI/CD**
   ```bash
   npm run db:check || exit 1
   ```

4. **Keep DATABASE_URL secure**
    - Use environment variables
    - Never commit to git
    - Rotate regularly

---

**Version:** 2.0  
**Last Updated:** January 7, 2026  
**Maintained by:** WESMUN Development Team

