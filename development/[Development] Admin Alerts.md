# Admin Alerts System

## Overview

The Admin Alerts system provides intelligent security monitoring and anomaly detection for the WESMUN NFC system. It analyzes audit logs and system activity to detect unusual patterns that may indicate security issues.

## Features

### Access Control
- **Emergency Admin Only by Default**: Only the emergency admin (superadmin) can access alerts by default
- **Permission-Based Access**: Users with the `canViewAlerts` permission can also access the system
- Configure permissions in `lib/shared/data/permissions.ts`

### Alert Detection Algorithms

The system uses sophisticated detection algorithms that avoid false positives from legitimate staff operations:

1. **Failed Login Spike Detection**
   - Detects multiple failed login attempts from same IP or for same user
   - Default threshold: 5 failed attempts in 15 minutes
   - Severity: Medium (5-9 attempts), High (10+ attempts)

2. **Unusual Scan Pattern Detection**
   - Detects non-security users scanning many different people quickly
   - Excludes security and admin roles (normal scanning behavior)
   - Default threshold: 20 unique scans in 5 minutes
   - Severity: Medium (20-29 scans), High (30+ scans)

3. **Activity Spike Detection**
   - Detects when current activity is significantly higher than historical average
   - Compares with 7-day average
   - Default threshold: 3x normal activity
   - Severity: Medium (3x-5x), High (5x+)

4. **Unusual Hour Access Detection**
   - Detects significant activity outside normal hours
   - Default normal hours: 6 AM - 10 PM
   - Minimum 10 events to trigger
   - Severity: Low (10-49 events), Medium (50+ events)

5. **Role Change Spike Detection**
   - Detects multiple role changes in short period
   - Default threshold: 5 role changes in 1 hour
   - Severity: Medium (5-9 changes), High (10+ changes)

6. **Bulk Operation Spike Detection**
   - Detects suspicious bulk operations (deletions, updates)
   - Default threshold: 10 affected records in 5 minutes
   - Severity: High (10-49 records), Critical (50+ records)

### Alert Management

- **Status Workflow**: new → acknowledged → resolved
- **Alternative Actions**: Alerts can be dismissed instead of resolved
- **Audit Trail**: All alert actions are logged in audit logs
- **Emergency Admin Only Deletion**: Only emergency admin can delete alerts
- **Detailed Metadata**: Each alert includes context-specific details (IPs, user IDs, counts, etc.)

## Installation

### 1. Run Database Migration

```bash
# Using psql
psql $DATABASE_URL -f scripts/sql/migrationAlerts.sql

# Or using node
node scripts/runAlertMigration.js
```

### 2. Verify Installation

Check that the `admin_alerts` table was created:

```sql
-- noinspection SqlResolve
SELECT *
FROM admin_alerts
LIMIT 1;
```

### 3. Test Alert Detection

As emergency admin, navigate to the Alerts page and click "Run Detection" to test the system.

## Usage

### Accessing Alerts

1. **Emergency Admin**: Navigate to home page → "🚨 Security Alerts" button
2. **Other Users**: Must have `canViewAlerts` permission enabled in permissions config

### Running Detection

- **Manual**: Click "Run Detection" button on the Alerts page
- **Automatic**: Can be configured to run on a schedule (see Automation section below)

### Managing Alerts

1. **View Details**: Click the eye icon to see full alert details and metadata
2. **Acknowledge**: Mark alert as seen and being investigated
3. **Resolve**: Mark alert as investigated and resolved
4. **Dismiss**: Mark alert as false positive or not requiring action

## Configuration

### Detection Thresholds

Edit thresholds in `types/alerts.ts`:

```typescript
export const DEFAULT_THRESHOLDS: DetectionThresholds = {
    failedLoginThreshold: 5,
    failedLoginWindow: 15,
    scanCountThreshold: 20,
    scanTimeWindow: 5,
    activitySpikeMultiplier: 3,
    activitySpikeWindow: 30,
    normalHourStart: 6,
    normalHourEnd: 22,
    roleChangeThreshold: 5,
    roleChangeWindow: 1,
    bulkOperationThreshold: 10,
    bulkOperationWindow: 5,
}
```

### Permission Configuration

Grant `canViewAlerts` permission to specific roles in `lib/shared/data/permissions.ts`:

```
admin: {
    // ...other permissions
    canViewAlerts: true,  // Enable for regular admins
},
```

## Automation (Optional)

### Scheduled Detection with Cron

Create a cron job to run detection automatically:

```bash
# Run every 30 minutes
*/30 * * * * curl -X GET "https://your-domain.com/api/alerts?runDetection=true" -H "Authorization: Bearer YOUR_ADMIN_TOKEN"
```

### Background Worker

For production environments, consider implementing a background worker:

```typescript
// Example using node-cron
import cron from 'node-cron';
import {runAllDetections} from '@/lib/server/utils/alertDetection';

// Run every 15 minutes
cron.schedule('*/15 * * * *', async () => {
    console.log('Running alert detection...');
    await runAllDetections();
});
```

## API Endpoints

### GET /api/alerts

Fetch alerts with optional filters and run detection.

**Query Parameters:**
- `limit` (default: 50, max: 500)
- `offset` (default: 0)
- `status` (new, acknowledged, resolved, dismissed)
- `severity` (low, medium, high, critical)
- `alertType` (see AlertType in types/alerts.ts)
- `runDetection` (true/false) - Run detection before fetching

**Response:**
```json
{
    "alerts": ["..."],
    "total": 42
}
```

### PATCH /api/alerts/[id]

Update alert status.

**Body:**
```
{
    "status": "acknowledged" | "resolved" | "dismissed"
}
```

### DELETE /api/alerts/[id]

Delete an alert (emergency admin only).

## Database Schema

```sql
CREATE TABLE admin_alerts (
    id SERIAL PRIMARY KEY,
    alert_type VARCHAR(100) NOT NULL,
    severity VARCHAR(20) NOT NULL,
    title VARCHAR(255) NOT NULL,
    description TEXT NOT NULL,
    metadata JSONB,
    status VARCHAR(20) NOT NULL DEFAULT 'new',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    acknowledged_at TIMESTAMP WITH TIME ZONE,
    acknowledged_by UUID REFERENCES users(id),
    resolved_at TIMESTAMP WITH TIME ZONE,
    resolved_by UUID REFERENCES users(id),
    dismissed_at TIMESTAMP WITH TIME ZONE,
    dismissed_by UUID REFERENCES users(id)
);
```

## Troubleshooting

### No Alerts Generated

1. Check that there is sufficient audit log data
2. Verify thresholds are appropriate for your usage patterns
3. Run detection manually to see console output

### Performance Issues

1. Ensure database indexes are created (automatically done by migration)
2. Consider adjusting detection windows to reduce query complexity
3. Archive old resolved/dismissed alerts

### False Positives

1. Adjust detection thresholds in `types/alerts.ts`
2. Review and dismiss false positives
3. Consider excluding specific users/roles from certain detections

## Security Considerations

- All alert actions are logged in audit logs
- Only emergency admin can delete alerts by default
- Alert metadata may contain sensitive information (IPs, user IDs)
- Access is restricted to emergency admin and users with explicit permission
- Detection algorithms are designed to avoid flagging normal staff operations

## Future Enhancements

- Email/push notifications for high-severity alerts
- Auto-resolution when conditions normalize
- Configurable thresholds via admin UI
- Alert retention policies and auto-archiving
- More sophisticated ML-based detection algorithms
- Integration with external security monitoring tools

