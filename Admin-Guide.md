# 👨‍⚕️ Admin User Guide

Complete guide for system administrators using HealthFirst Hospital Management System.

## 📋 Table of Contents

1. [Admin Dashboard Overview](#admin-dashboard-overview)
2. [User Management](#user-management)
3. [Doctor Management](#doctor-management)
4. [Appointment Management](#appointment-management)
5. [System Configuration](#system-configuration)
6. [Reports & Analytics](#reports--analytics)
7. [Audit Logs](#audit-logs)

## 🏠 Admin Dashboard Overview

### Accessing the Dashboard

1. **Login:**
   - URL: `http://localhost:8080/login`
   - Username: `admin`
   - Password: `password` (change immediately!)

2. **Dashboard URL:**
   - After login: `http://localhost:8080/admin/dashboard`

### Dashboard Widgets

The admin dashboard displays:

| Widget | Description |
|--------|-------------|
| **Total Users** | Count of all system users |
| **Active Doctors** | Number of registered doctors |
| **Today's Appointments** | Appointments scheduled for today |
| **Pending Invoices** | Outstanding payment count |
| **Low Stock Medicines** | Pharmacy inventory alerts |
| **Recent Activities** | Latest system activities |

## 👥 User Management

### View All Users

**Navigation:** Dashboard → Users → All Users

```
📍 URL: /admin/users
```

**Features:**
- View all registered users
- Filter by role (Patient, Doctor, Pharmacist, etc.)
- Search by name or email
- Sort by registration date

### Add New User

**Steps:**

1. Click **"Add New User"** button
2. Fill in user details:
   ```
   - Full Name
   - Email Address
   - Username
   - Phone Number
   - Role (Admin/Doctor/Patient/Pharmacist/Accountant/Receptionist)
   - Initial Password
   ```
3. Click **"Create User"**
4. User receives welcome email

**Code Example:**
```java
// UserController.java
@PostMapping("/admin/users/create")
public String createUser(@ModelAttribute User user) {
    userService.createUser(user);
    return "redirect:/admin/users?success";
}
```

### Edit User

**Steps:**

1. Navigate to user list
2. Click **"Edit"** next to user
3. Modify user information
4. Click **"Update User"**

**Editable Fields:**
- Name
- Email
- Phone
- Role
- Account Status (Active/Inactive)

### Delete User

⚠️ **Warning:** This action cannot be undone!

**Steps:**

1. Navigate to user list
2. Click **"Delete"** button
3. Confirm deletion in popup
4. User and associated data will be removed

**Cascade Deletion:**
- User profile deleted
- Associated appointments marked as cancelled
- Audit log entry created

### Reset User Password

**Steps:**

1. Select user from list
2. Click **"Reset Password"**
3. New temporary password generated
4. Password sent to user's email

## 👨‍⚕️ Doctor Management

### Add New Doctor

**Navigation:** Dashboard → Doctors → Add Doctor

**Required Information:**

```
Personal Details:
- Full Name *
- Email Address *
- Phone Number *
- Date of Birth
- Gender

Professional Details:
- Specialization * (e.g., Cardiology)
- License Number *
- Years of Experience
- Qualifications (comma-separated)

Account Details:
- Username *
- Password *

Additional:
- Profile Photo (optional)
- Biography
```

**Example:**
```
Name: Dr. Sarah Johnson
Specialization: Cardiology
License: MED-12345
Experience: 10 years
Qualifications: MBBS, MD, FACC
```

### Manage Doctor Availability

**Steps:**

1. Go to Doctors list
2. Click **"Manage Schedule"**
3. Set available days and time slots:
   ```
   Monday: 09:00 AM - 05:00 PM
   Tuesday: 09:00 AM - 05:00 PM
   Wednesday: OFF
   Thursday: 09:00 AM - 05:00 PM
   Friday: 09:00 AM - 05:00 PM
   Saturday: 09:00 AM - 01:00 PM
   Sunday: OFF
   ```
4. Save changes

### View Doctor Statistics

**Available Metrics:**
- Total appointments
- Completed consultations
- Patient satisfaction rate
- Average consultation time
- Revenue generated

## 📅 Appointment Management

### View All Appointments

**Navigation:** Dashboard → Appointments

**Filter Options:**
- By Date Range
- By Doctor
- By Status (Scheduled/Completed/Cancelled)
- By Patient

### Modify Appointment

**Actions Available:**

| Action | Description |
|--------|-------------|
| **Reschedule** | Change date/time |
| **Reassign** | Assign to different doctor |
| **Cancel** | Cancel with reason |
| **Add Notes** | Administrative notes |

### Appointment Reports

**Generate Reports:**

```
1. Select date range
2. Choose report type:
   - Daily Appointment Summary
   - Doctor-wise Appointments
   - Cancellation Analysis
   - No-show Report
3. Export as PDF/Excel
```

## ⚙️ System Configuration

### Email Settings

**Navigation:** Dashboard → Settings → Email Configuration

```properties
SMTP Host: smtp.gmail.com
SMTP Port: 587
Username: admin@hospital.com
Password: ************
From Name: HealthFirst Hospital
```

**Test Email:**
```
1. Click "Send Test Email"
2. Enter recipient email
3. Verify delivery
```

### System Preferences

**Configurable Settings:**

```
Appointment Settings:
✓ Slot Duration: 30 minutes
✓ Advance Booking: 30 days
✓ Cancellation Policy: 24 hours notice

Business Hours:
✓ Opening Time: 09:00 AM
✓ Closing Time: 05:00 PM
✓ Working Days: Monday - Saturday

Payment Settings:
✓ Card Processing Fee: 2.5%
✓ Late Payment Penalty: 5%
✓ Payment Plan Options: 3-12 months
```

### Backup & Restore

**Create Backup:**

```bash
# Manual Database Backup
mysqldump -u root -p hospital_management > backup_$(date +%Y%m%d).sql

# Automated Backup (Cron Job)
0 2 * * * /usr/bin/mysqldump -u root -p hospital_management > /backups/db_$(date +\%Y\%m\%d).sql
```

**Restore from Backup:**

```bash
mysql -u root -p hospital_management < backup_20251024.sql
```

## 📊 Reports & Analytics

### Financial Reports

**Available Reports:**

1. **Revenue Report**
   - Daily/Monthly/Yearly revenue
   - Payment method breakdown
   - Outstanding invoices

2. **Department-wise Revenue**
   - Consultation fees
   - Pharmacy sales
   - Lab services

3. **Payment Collection**
   - Cash vs. Card vs. Bank Transfer
   - Payment plan status

### Operational Reports

1. **Appointment Analytics**
   - Booking trends
   - Doctor utilization
   - Peak hours analysis

2. **Patient Demographics**
   - Age distribution
   - Gender ratio
   - Location-wise patients

3. **Inventory Reports**
   - Stock levels
   - Expiring medicines
   - Reorder recommendations

### Generate Custom Reports

**Steps:**

```
1. Navigate to Reports → Custom Report
2. Select report parameters:
   - Report Type
   - Date Range
   - Filters
3. Preview Report
4. Export (PDF/Excel/CSV)
5. Schedule recurring reports (optional)
```

## 📝 Audit Logs

### View System Logs

**Navigation:** Dashboard → System → Audit Logs

**Log Information:**
- Timestamp
- User who performed action
- Action type (Create/Update/Delete)
- Resource affected
- IP Address
- Status (Success/Failed)

**Example Log Entry:**
```
[2025-10-24 10:30:15] Admin (admin@hospital.com)
Action: USER_CREATED
Resource: User#123 (Dr. John Doe)
IP: 192.168.1.100
Status: SUCCESS
```

### Filter Logs

```
Filter by:
- Date Range
- User
- Action Type
- Resource Type
- Status
```

### Export Logs

```
1. Apply filters
2. Click "Export Logs"
3. Choose format (CSV/JSON)
4. Download file
```

## 🔐 Security Best Practices

### Password Policy

**Enforce Strong Passwords:**
- Minimum 8 characters
- At least one uppercase letter
- At least one number
- At least one special character

### Two-Factor Authentication (Future)

```
Enable 2FA for admin accounts:
1. Go to Security Settings
2. Enable 2FA
3. Scan QR code with authenticator app
4. Verify with code
```

### Session Management

```
Session Timeout: 30 minutes
Maximum Concurrent Sessions: 1
Force Logout on Password Change: Yes
```

## 🚨 Emergency Procedures

### System Down

1. Check server status
2. Verify database connectivity
3. Review application logs
4. Contact technical support

### Data Breach Response

1. Immediately disable affected accounts
2. Reset all passwords
3. Review audit logs
4. Notify affected users
5. Document incident

## 📞 Admin Support

### Common Tasks

| Task | Frequency | Priority |
|------|-----------|----------|
| User Password Resets | Daily | High |
| Doctor Schedule Updates | Weekly | Medium |
| Report Generation | Monthly | Low |
| System Backup | Daily | Critical |
| Audit Log Review | Weekly | High |

### Quick Actions

```
Keyboard Shortcuts:
Ctrl + U : Users Management
Ctrl + D : Doctors List
Ctrl + A : Appointments
Ctrl + R : Reports
Ctrl + S : Settings
```

## 📚 Related Documentation

- [Security Implementation](Security-Implementation)
- [API Reference](API-Reference)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

---

**Need Help?** Contact: kavindusahansilva@gmail.com