# Database Management & Health Check System

This directory contains scripts and workflows for database management and health monitoring in the WESMUN NFC system.

## Table of Contents

- [Overview](#overview)
- [Scripts](#scripts)
- [GitHub Actions Workflow](#github-actions-workflow)
- [Usage](#usage)
- [Exit Codes](#exit-codes)
- [Troubleshooting](#troubleshooting)

## Overview

The database management system provides:

1. ✅ Database setup and migrations
2. ✅ Database connection verification
3. ✅ Table existence and schema validation
4. ✅ Views and functions verification
5. ✅ Global day config management
6. ✅ Health check automation

## Scripts

### `syncDB.js`

A unified database management tool that handles setup, health checks, and day state synchronization.

**Features:**

- Database initialization and migrations
- Full database health check
- Table existence verification
- Schema validation (column checking)
- View and function verification
- Global day config initialization
- Day state updates with audit logging
- Detailed error reporting with verbose, color-coded logging
- Idempotent operations (safe to run multiple times)

**Requirements:**

- Node.js 16+
- PostgreSQL database
- `pg` npm package (already in project dependencies)
- `DATABASE_URL` environment variable

## GitHub Actions Workflow

### Database Health Check Workflow

**File:** `.github/workflows/database-health-check.yml`

**Triggers:**

- Push to main/master/develop/dev branches
- Pull requests to main/master/develop/dev branches
- Manual workflow dispatch

**What it does:**

1. Checks out the repository
2. Sets up Node.js environment
3. Installs dependencies (pg package)
4. Runs comprehensive database health check
5. Reports results in workflow logs
6. On failure: uploads logs and comments on PR

**Secrets Required:**

- `DATABASE_URL` - Neon PostgreSQL connection string

**Example DATABASE_URL:**

```
postgresql://user:password@ep-xxx.region.aws.neon.tech/dbname?sslmode=require
```

## Usage

### Health Check Only (Recommended for CI/CD)

```bash
node scripts/syncDB.js
# or
npm run db:check
```

This will:

- Connect to database
- Verify all tables exist
- Check table schemas
- Verify views and functions
- Check global day config
- Exit with code 0 on success, non-zero on failure

### Database Setup/Migration

```bash
node scripts/syncDB.js --setup
# or
npm run db:setup
```

This will:

- Create all required tables with IF NOT EXISTS
- Create indexes, functions, views, and triggers
- Initialize default data
- Safe to run multiple times (idempotent)
- Exit with code 0 on success, code 6 on failure

### Update Day State (Manual Use)

```bash
node scripts/syncDB.js --day <day> --admin <adminUserId>
```

**Parameters:**

- `--day` or `-d` - Target day state: `day1`, `day2`, `day3`, or `MUN-End`
- `--admin` or `-a` - UUID of admin performing the update

**Example:**

```bash
# Long form
node scripts/syncDB.js --day day2 --admin 550e8400-e29b-41d4-a716-446655440000

# Short form
node scripts/syncDB.js -d day3 -a 550e8400-e29b-41d4-a716-446655440000
```

This will:

1. Run full health check
2. Update global day state if health check passes
3. Create audit log entry
4. Exit with appropriate code

### Get Help

```bash
node scripts/syncDB.js --help
```

## Exit Codes

| Code | Meaning           | Description                         |
|------|-------------------|-------------------------------------|
| 0    | Success           | All checks passed                   |
| 1    | Connection Failed | Cannot connect to database          |
| 2    | Missing Tables    | One or more required tables missing |
| 3    | Schema Invalid    | Table schemas are incorrect         |
| 4    | Update Failed     | Day state update failed             |
| 5    | Invalid Arguments | Wrong number or type of arguments   |
| 6    | Setup Failed      | Database setup/migration failed     |

## Verbose Logging

The script provides detailed, color-coded logging:

- **[ERROR]** - Critical errors that prevent operation
- **[WARN]** - Warnings (non-critical issues)
- **[INFO]** - Informational messages
- **[SUCCESS]** - Successful operations
- **[DEBUG]** - Detailed debug information

Each log entry includes:

- ISO 8601 timestamp
- Log level
- Message
- Optional detailed data (JSON formatted)

## Troubleshooting

### Database Connection Failed (Exit Code 1)

**Symptoms:**

```
[ERROR] Database connection failed!
```

**Solutions:**

1. Verify `DATABASE_URL` environment variable is set
2. Check database credentials are correct
3. Ensure database server is running and accessible
4. Verify SSL certificate if using SSL/TLS
5. Check network connectivity to database host

### Missing Tables (Exit Code 2)

**Symptoms:**

```
[ERROR] ✗ Table 'table_name' is MISSING!
[ERROR] ⚠️  CRITICAL: Required tables are missing!
```

**Solutions:**

1. Run the database setup script:
   ```bash
   npm run db:setup
   # or
   node scripts/syncDB.js --setup
   ```
2. Verify database migrations have been applied
3. Check if you're connected to the correct database

### Schema Validation Failed (Exit Code 3)

**Symptoms:**

```
[ERROR] ✗ Table 'table_name' is missing columns: [column1, column2]
[ERROR] ⚠️  CRITICAL: Schema validation failed!
```

**Solutions:**

1. Run the database setup to add missing columns:
   ```bash
   npm run db:setup
   # or
   node scripts/syncDB.js --setup
   ```
2. Check for incomplete migration scripts
3. Verify you're using the latest version of syncDB.js

### Missing Views/Functions (Warning, Exit Code 0)

**Symptoms:**

```
[WARN] ⚠️  Views verification: WARNING (1 missing)
[WARN] Some views are missing but system can continue
```

**Solutions:**

- These are non-critical warnings
- System will continue to function
- Run setup script to restore missing views and functions:
  ```bash
  npm run db:setup
  ```

### GitHub Actions Workflow Fails

**Check the following:**

1. **DATABASE_URL Secret:**
    - Go to repository Settings → Secrets and variables → Actions
    - Verify `DATABASE_URL` is set correctly
    - Ensure it's accessible from GitHub Actions runners

2. **Database Accessibility:**
    - GitHub Actions runs from cloud IPs
    - Ensure your database accepts connections from GitHub's IP ranges
    - Check firewall rules

3. **Workflow Logs:**
    - Click on failed workflow run
    - Review detailed logs from each step
    - Look for specific error messages

## Best Practices

1. **Run health checks regularly:**
    - Automated on every commit (via GitHub Actions)
    - Before deployments
    - After schema changes

2. **Monitor exit codes:**
    - Set up alerts for non-zero exit codes
    - Review warnings periodically

3. **Keep scripts updated:**
    - Update `REQUIRED_TABLES` when adding new tables
    - Update `REQUIRED_VIEWS` and `REQUIRED_FUNCTIONS` as needed
    - Keep dependency versions current

4. **Review logs:**
    - Check GitHub Actions logs after each run
    - Archive important health check results
    - Investigate warnings before they become errors

## Security Notes

- Never commit `DATABASE_URL` to version control
- Use GitHub Secrets for sensitive credentials
- Rotate database passwords regularly
- Review audit logs for unauthorized changes
- Keep SSL/TLS certificates up to date

## Additional Resources

- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Node.js pg Library](https://node-postgres.com/)
- [WESMUN Project Wiki](../Home.md)

## Support

If you encounter issues not covered in this documentation:

1. Check the [wiki](../Home.md) for additional guidance
2. Review existing GitHub Issues
3. Create a new issue with:
    - Full error message
    - Exit code
    - Relevant log output
    - Steps to reproduce
