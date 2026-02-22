# 🌐 Web Interface Guide

## Accessing the Web Panel

### Start the Web Server

> **From CLI:**
> ```bash
> run webpanel -p 5000
> ```
>
> **Directly:**
> ```bash
> python run_web.py
> ```

### Access URL

> ```
> http://localhost:5000
> ```

### Default Login

> **Username:** `root`  
> **Password:** `root`

---

## 📊 Dashboard

The dashboard is your main overview page.

### Features

> - **Stats Cards**: Total records, users, database size
> - **Quick Actions**: Add, search, export, backup
> - **Recent Records**: Last 5 entries
> - **Reminders**: Due reminders widget
> - **Joke of the Day**: Fun programming joke

### Stats Cards

> | Card | Description |
> |------|-------------|
> | Total Records | Number of records in database |
> | Active Users | Number of system users |
> | Database Size | Size of encrypted data |
> | Security Score | Overall security status |

---

## 📋 Records Page

Manage all your records.

### Features

> - **Table View**: All records with pagination
> - **Search**: Filter records
> - **Sort**: Click column headers
> - **Actions**: View/Delete buttons
> - **Bulk Actions**: Select multiple records

### Table Columns

> | Column | Description |
> |--------|-------------|
> | ID | Unique record identifier |
> | First Name | Person's first name |
> | Last Name | Person's last name |
> | National ID | 10-digit Iranian ID |
> | Phone | Iranian phone number |
> | City | City name |
> | Created | Creation date |
> | Actions | View/Delete buttons |

### Pagination

> - **Rows per page**: 20
> - **Navigation**: Previous/Next buttons
> - **Page numbers**: Click to jump

---

## ➕ Add Record Page

Create new records.

### Form Fields

> | Field | Required | Format |
> |-------|----------|--------|
> | First Name | ✅ | Letters only |
> | Last Name | ✅ | Letters only |
> | National ID | ✅ | 10 digits |
> | Phone | ✅ | +98xxxxxxxxxx |
> | Date of Birth | ❌ | YYYY-MM-DD |
> | City | ✅ | Letters and hyphens |
> | Tags | ❌ | Comma-separated |
> | Notes | ❌ | Any text |

### Live Preview

> As you type, a preview card shows the data in real-time.

### Validation

> - Real-time validation with error messages
> - Green checkmark for valid fields
> - Red X for invalid fields

---

## 👤 Profile Page

Your gamification profile.

### Sections

> **User Card:**
> - Avatar
> - Rank name and level
> - Total points
> - Progress to next rank
>
> **Stats Grid:**
> - Records added
> - Login streak
> - Backups created
> - Searches performed
>
> **Badges Gallery:**
> - All earned badges
> - Badge name and description
> - Points earned
> - Date earned
>
> **Daily Tasks:**
> - Available tasks
> - Points reward
> - Checkmark when completed

---

## 🏆 Leaderboard Page

Compete with other users.

### Features

> - **Top 3 Winners**: Special gold/silver/bronze cards
> - **Leaderboard Table**: All users ranked
> - **Your Position**: Shows your rank
> - **Points to Next Rank**: Progress indicator

### Leaderboard Columns

> | Column | Description |
> |--------|-------------|
> | Rank | Position (1, 2, 3, ...) |
> | User | Username |
> | Points | Total points |
> | Rank | Current rank name |
> | Records | Records added |
> | Streak | Login streak |
> | Badges | Number of badges |

---

## 📈 Reports Page

View analytics and reports.

### Report Types

> | Report | Description |
> |--------|-------------|
> | User Activity | User statistics |
> | Data Quality | Data completeness |
> | System Status | Storage and backup |
> | Security | Security events |

### User Activity Report

> - Total users
> - Total records
> - Users by role

### Data Quality Report

> - Completeness by field
> - Valid national IDs
> - Valid phone numbers

### System Status Report

> - Storage usage
> - Auto-backup status
> - Last backup time

### Security Report

> - Failed logins
> - Security events
> - Recommendations

---

## 💾 Backup Page

Manage backups.

### Features

> - **Create Backup**: Manual backup
> - **Restore**: Restore from backup
> - **Auto-backup**: Configure automatic backups
> - **Backup List**: All available backups

### Auto-backup Settings

> | Mode | Frequency |
> |------|-----------|
> | Daily | Every 24 hours |
> | Weekly | Every 7 days |

### Backup List

> - Filename
> - Creation date
> - File size

---

## 📤 Export Page

Export data to CSV.

### Features

> - **Export Now**: Export all records
> - **Recent Exports**: List of exported files
> - **File Size**: Size of each export

### Export Format

> Currently supports CSV only. More formats coming soon.

---

## 📊 Monitoring Page

Real-time system monitoring.

### Features

> - **CPU Usage**: Real-time graph
> - **Memory Usage**: Current usage
> - **Disk Usage**: Storage space
> - **Process List**: Top processes
> - **System Alerts**: Warnings and errors

### Charts

> - **System Metrics**: Last 60 seconds
> - **CPU/Memory/Disk**: Multi-line chart
> - **Auto-refresh**: Every 5 seconds

### Alerts

> - High CPU usage (>80%)
> - High memory usage (>90%)
> - Low disk space (>85%)
> - No backups found

---

## ⏰ Reminders Page

Manage your reminders.

### Features

> - **Add Reminder**: Create new reminder
> - **Reminder List**: All reminders
> - **Complete**: Mark as done
> - **Due Date**: When to remind

### Reminder Fields

> - Text
> - Days/Hours/Minutes
> - Status (Pending/Completed)

---

## 🎨 Theme Customization

### Dark/Light Mode

> Click the moon/sun icon in the header to toggle between dark and light themes.

### Theme is Saved

> Your theme preference is saved in browser localStorage and persists between sessions.

---

## 📱 Mobile View

The web panel is fully responsive.

### Mobile Features

> - **Collapsible sidebar** (hamburger menu)
> - **Stacked cards** on small screens
> - **Touch-friendly** buttons
> - **Simplified tables** for readability

### Breakpoints

> | Device | Width | Layout |
> |--------|-------|--------|
> | Mobile | <640px | Single column |
> | Tablet | 640-1024px | 2 columns |
> | Desktop | >1024px | Full layout |

---

## 🔒 Security Features

### Session Management

> - Session timeout: 15 minutes
> - Auto-logout on inactivity
> - Secure cookies

### Authentication

> - Password hashing (bcrypt)
> - Role-based access control
> - 2FA ready (coming soon)

### Data Security

> - All data encrypted
> - Secure file permissions
> - Audit logging

---

## 🚀 Tips and Tricks

### Keyboard Shortcuts

> - `Tab` - Navigate between fields
> - `Enter` - Submit forms
> - `Esc` - Close modals

### Quick Actions

> Use the quick action cards on dashboard for:
> - Add Record
> - Search
> - Export
> - Backup

### Bulk Operations

> Select multiple records in the table for bulk delete/export.

---

## ❗ Common Issues

### Page Not Loading

> - Check if web server is running
> - Verify port number
> - Clear browser cache
> - Try incognito mode

### Styles Broken

> - Clear browser cache
> - Check console for errors
> - Reload with Ctrl+F5

### Can't Login

> - Check credentials
> - Caps Lock off?
> - Reset password if forgotten

---

<div align="center">
  <sub>Explore the web panel and enjoy! 🚀</sub>
</div>