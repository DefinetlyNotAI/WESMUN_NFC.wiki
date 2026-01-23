# Frozen User Feature - Visual Guide

## What Staff/Admins Will See

### 1Users List View (Normal User)
```
┌─────────────────────────────────────────────────────┐
│ 👤 John Doe                                         │
│    [user] [🔵 Frozen]                               │
│    john.doe@example.com                             │
│                                                      │
│    ✅ Bags Checked    ✅ Attendance    ❌ Food      │
│    🍴 Non-Veg                                       │
│                                                      │
│    [✏️ Edit] [👁️ View QR]                          │
└─────────────────────────────────────────────────────┘
```

### Admin Panel Table
```
┌──────────────────────────────────────────────────────────────────┐
│ Name                    │ Role      │ Status         │ Actions   │
├──────────────────────────────────────────────────────────────────┤
│ John Doe [🔵 Frozen]   │ security  │ ✅✅❌         │ ❄️ 🗑️    │
│ john@wesmun.com         │           │                │           │
└──────────────────────────────────────────────────────────────────┘
```
Note: The ❄️ (snowflake) icon is BLUE when user is frozen

### Edit Dialog for Frozen User

```
┌───────────────────────────────────────────────────────────────┐
│ Edit User [🔵 Frozen]                                    ✕    │
├───────────────────────────────────────────────────────────────┤
│                                                                │
│ ╔════════════════════════════════════════════════════════════╗
│ ║  🔒  Account Frozen                                        ║
│ ║                                                             ║
│ ║  This user account has been frozen by an administrator.    ║
│ ║  All fields are read-only and cannot be modified until     ║
│ ║  the account is unfrozen.                                  ║
│ ╚════════════════════════════════════════════════════════════╝
│                                                                │
│ ┌─────────────────────────────────────────────────────────┐   │
│ │ ℹ️ Note: Changes to Bags Checked, Attendance, and      │   │
│ │ Received Food will only affect the current day's        │   │
│ │ records. Diet and Allergens apply across all days.      │   │
│ └─────────────────────────────────────────────────────────┘   │
│                                                                │
│ User Info                                                      │
│ ┌─────────────────────────────────────────────────────────┐   │
│ │ John Doe                                                 │   │
│ │ john.doe@example.com                                     │   │
│ │ [security]                                               │   │
│ └─────────────────────────────────────────────────────────┘   │
│                                                                │
│ Diet Preference                                                │
│ ┌─────────────────────────────────────────────────────────┐   │
│ │ Non-Vegetarian                            ▼ (disabled)   │   │
│ └─────────────────────────────────────────────────────────┘   │
│                                                                │
│ Allergens (0/500)                                              │
│ ┌─────────────────────────────────────────────────────────┐   │
│ │ Peanuts, shellfish                      (disabled)       │   │
│ │                                                           │   │
│ └─────────────────────────────────────────────────────────┘   │
│                                                                │
│ ☑ Bags Checked (disabled)                                     │
│ ☑ Attendance Marked (disabled)                                │
│ ☐ Received Food (disabled)                                    │
│                                                                │
│                                   [Close]                      │
│                                                                │
└───────────────────────────────────────────────────────────────┘
```

### Edit Dialog for Normal (Unfrozen) User

```
┌───────────────────────────────────────────────────────────────┐
│ Edit User                                               ✕     │
├───────────────────────────────────────────────────────────────┤
│                                                                │
│ ┌─────────────────────────────────────────────────────────┐   │
│ │ ℹ️ Note: Changes to Bags Checked, Attendance, and      │   │
│ │ Received Food will only affect the current day's        │   │
│ │ records. Diet and Allergens apply across all days.      │   │
│ └─────────────────────────────────────────────────────────┘   │
│                                                                │
│ User Info                                                      │
│ ┌─────────────────────────────────────────────────────────┐   │
│ │ Jane Smith                                               │   │
│ │ jane.smith@example.com                                   │   │
│ │ [user]                                                   │   │
│ └─────────────────────────────────────────────────────────┘   │
│                                                                │
│ Diet Preference                                                │
│ ┌─────────────────────────────────────────────────────────┐   │
│ │ Vegetarian                                ▼             │   │
│ └─────────────────────────────────────────────────────────┘   │
│                                                                │
│ Allergens (12/500)                                             │
│ ┌─────────────────────────────────────────────────────────┐   │
│ │ Gluten-free                                              │   │
│ │                                                           │   │
│ └─────────────────────────────────────────────────────────┘   │
│                                                                │
│ ☑ Bags Checked                                                │
│ ☑ Attendance Marked                                           │
│ ☐ Received Food                                               │
│                                                                │
│                        [Cancel]  [Save Changes]               │
│                                                                │
└───────────────────────────────────────────────────────────────┘
```

## Color Reference

### Frozen Badge
- **Background**: `#2563eb` (Blue 600)
- **Text**: `#ffffff` (White)
- **Border**: `#1d4ed8` (Blue 700)
- **Icon**: Lock/Padlock (white)

### Frozen Alert Box
- **Background (Light)**: `#eff6ff` (Blue 50)
- **Background (Dark)**: `#172554` (Blue 950 with opacity)
- **Border**: `#3b82f6` (Blue 500, 2px)
- **Text (Light)**: `#1e3a8a` (Blue 900)
- **Text (Dark)**: `#dbeafe` (Blue 100)
- **Icon**: Blue lock, large size

### Disabled Fields
- **Background**: Lighter gray (native disabled style)
- **Text**: Gray/muted
- **Cursor**: `not-allowed`
- **Border**: Lighter than normal

## Responsive Behavior

### Desktop (> 640px)
- Badges show full text: "Frozen"
- Lock icon + text visible
- Edit dialog: 600px max width
- Alert box: Full width with padding

### Mobile (< 640px)
- Badges may be slightly smaller
- Lock icon always visible
- Text may wrap on very small screens
- Edit dialog: 95vw width
- Alert box: Full width, responsive padding

## Badge Sizes by Context

### Users List Card
```
[🔵 Frozen]
Size: text-xs (12px)
Padding: px-2 py-1
Height: ~24px
```

### Admin Panel Table
```
[🔵 Frozen]
Size: text-[10px]
Padding: px-1 py-0
Height: ~18px (compact)
```

### Dialog Title
```
[🔵 Frozen]
Size: text-xs (12px)
Padding: px-2 py-1
Height: ~24px
```

## State Indicators

### Snowflake Button States

**Normal (Unfrozen)**
```
[ ❄️ ]  (Gray/Ghost)
```

**Frozen**
```
[ ❄️ ]  (Blue background, white icon)
```

**Hover (can freeze)**
```
[ ❄️ ]  (Slight highlight)
Title: "Freeze user"
```

**Hover (can unfreeze)**
```
[ ❄️ ]  (Slight highlight)
Title: "Unfreeze user"
```

**Disabled**
```
[ ❄️ ]  (Grayed out, cursor: not-allowed)
Title: "Cannot freeze admin users" / "Read-only mode"
```

## Icon Reference

### Lock Icon (SVG)
```svg
<svg viewBox="0 0 24 24">
  <path d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/>
</svg>
```

Used in:
- Frozen badge (small, h-3 w-3)
- Frozen alert box (large, h-6 w-6 or h-10 w-10)

### Snowflake Icon
```
From lucide-react: <Snowflake />
```

Used in:
- UserActions freeze button

## Day View Integration

### Day View Selector with Frozen User

When viewing a frozen user's day records, the day status badge shows "Frozen" instead of the normal "Edit" or "Read-Only" text:

```
┌─────────────────────────────────────────────────────────────┐
│  Day Selector                                                │
│  ┌────────────────────┐                                      │
│  │ Current: Day 2  ▼ │  [🔵 Frozen]                         │
│  └────────────────────┘                                      │
│                                                               │
│  ╔════════════════════════════════════════════════════════╗ │
│  ║  🔒  Account Frozen                                    ║ │
│  ║                                                         ║ │
│  ║  This user account has been frozen by an              ║ │
│  ║  administrator. All fields are read-only and cannot   ║ │
│  ║  be modified until the account is unfrozen.           ║ │
│  ╚════════════════════════════════════════════════════════╝ │
└─────────────────────────────────────────────────────────────┘
```

### Day Status Badge States

**Normal User - Current Day**
```
[✏️ Edit]  (Green/Success badge)
```

**Normal User - Non-Current Day**
```
[🔒 Read-Only]  (Amber/Warning badge)
```

**Normal User - MUN-End**
```
[🔒 Read-Only]  (Red/Destructive badge)
```

**Frozen User - Any Day**
```
[🔵 Frozen]  (Blue badge)
```

### Badge Styling

**Frozen Status Badge (Day View)**
- **Background**: `bg-blue-500`
- **Text**: `text-white`
- **Border**: None (solid background)
- **Icon**: Lock (h-3 w-3)
- **Text**: "Frozen" (text-xs)
- **Gap**: gap-1

## User-Facing Messages

### Frozen Alert (Edit Dialog)
```
🔒 Account Frozen

This user account has been frozen by an administrator.
All fields are read-only and cannot be modified until
the account is unfrozen.
```

### Frozen Alert (Day View - NFC Scan)
```
🔒 Account Frozen

This user account has been frozen by an administrator.
All fields are read-only and cannot be modified until
the account is unfrozen.
```

### API Error (If bypass attempted)
```
{
  "error": "Cannot modify a frozen account"
}
```

### Bulk Update Error
```
{
  "error": "Cannot modify frozen accounts",
  "frozenUsers": [
    {"id": "user-123", "email": "john@wesmun.com"},
    {"id": "user-456", "email": "jane@wesmun.com"}
  ]
}
```

### Button Tooltips
- Freeze button (unfrozen user): "Freeze user"
- Freeze button (frozen user): "Unfreeze user"
- Freeze button (admin user): "Cannot freeze admin users"
- Freeze button (read-only): "Read-only mode - change global day to freeze"

## Animation & Transitions

### Badge Appearance
- Fades in when user is frozen
- No animation needed (instant is fine)

### Snowflake Button
- Background color transition on freeze/unfreeze
- Smooth color change (150ms duration)

### Dialog Alert
- Appears at top of dialog content
- No animation (instant display)

### Form Fields
- Disabled state applies immediately
- Native browser disabled styling

---

**Note**: All colors follow the application's color scheme and support both light and dark modes with appropriate variations.