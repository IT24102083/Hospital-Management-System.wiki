# 👨‍⚕️ Doctor User Guide

Complete guide for doctors using HealthFirst Hospital Management System.

## 📋 Table of Contents

1. [Getting Started](#getting-started)
2. [Doctor Dashboard](#doctor-dashboard)
3. [Managing Appointments](#managing-appointments)
4. [Medical Records](#medical-records)
5. [Prescriptions](#prescriptions)
6. [Patient History](#patient-history)
7. [Availability Schedule](#availability-schedule)
8. [Profile Management](#profile-management)

## 🚀 Getting Started

### First-Time Login

1. **Access the System:**
   - URL: `http://localhost:8080/login`
   - Use credentials provided by admin

2. **Initial Setup:**
   - Complete your profile
   - Set your availability schedule
   - Review system features

3. **Dashboard Access:**
   - URL: `http://localhost:8080/doctor/dashboard`

### Changing Your Password

**Steps:**
```
1. Click on your profile icon (top-right)
2. Select "Profile Settings"
3. Click "Change Password"
4. Enter current password
5. Enter new password (twice)
6. Click "Update Password"
```

**Password Requirements:**
- Minimum 8 characters
- At least one uppercase letter
- At least one number
- At least one special character

## 🏠 Doctor Dashboard

### Dashboard Overview

The doctor dashboard displays:

| Widget | Information |
|--------|-------------|
| **Today's Appointments** | List of scheduled appointments for today |
| **Pending Consultations** | Patients waiting to be seen |
| **Recent Medical Records** | Last 10 records you've created |
| **Upcoming Schedule** | Next 7 days appointments |
| **Patient Statistics** | Total patients, consultations this month |
| **Quick Actions** | Shortcuts to common tasks |

### Dashboard Widgets

#### Today's Appointments Widget

```
┌─────────────────────────────────────────┐
│ Today's Appointments (5)                 │
├─────────────────────────────────────────┤
│ 09:00 AM - John Smith                   │
│              Reason: Regular Checkup    │
│              [Start Consultation]       │
├─────────────────────────────────────────┤
│ 10:00 AM - Sarah Johnson                │
│              Reason: Follow-up          │
│              [Start Consultation]       │
└─────────────────────────────────────────┘
```

#### Quick Actions

- 📋 Create New Medical Record
- 💊 Issue Prescription
- 📅 View Full Schedule
- 📊 Patient Reports
- ⏰ Update Availability

## 📅 Managing Appointments

### View Appointments

**Navigation:** Dashboard → Appointments

**Filter Options:**
```
By Date:
- Today
- Tomorrow
- This Week
- Custom Range

By Status:
- Scheduled
- Completed
- Cancelled
- No-show

By Patient:
- Search by name
- Filter by existing patients
```

### Appointment Details

Click on any appointment to view:

```
Patient Information:
├── Name: John Smith
├── Age: 45 years
├── Gender: Male
├── Phone: +1-555-0123
├── Email: john.smith@email.com
└── Blood Type: O+

Appointment Details:
├── Date: 2025-10-24
├── Time: 09:00 AM - 09:30 AM
├── Type: Regular Checkup
├── Status: Scheduled
└── Notes: Patient requested morning slot

Medical History:
├── Last Visit: 2025-09-15
├── Chronic Conditions: Hypertension
├── Current Medications: Lisinopril 10mg
└── Allergies: Penicillin
```

### Start Consultation

**Steps:**

1. Click **"Start Consultation"** on appointment
2. System marks appointment as "In Progress"
3. Patient details displayed
4. Access medical history
5. Create medical record
6. Issue prescription if needed
7. Mark consultation as complete

### Complete Appointment

**Post-Consultation Actions:**

```
Required:
✓ Create Medical Record
✓ Update vital signs
✓ Add diagnosis

Optional:
□ Issue Prescription
□ Request Lab Tests
□ Schedule Follow-up
□ Add Clinical Notes
```

### Cancel/Reschedule Appointment

**Cancel Appointment:**
```
1. Select appointment
2. Click "Cancel Appointment"
3. Select reason:
   - Doctor unavailable
   - Emergency
   - Patient request
   - Other
4. Add cancellation note
5. Confirm cancellation
6. Patient notified via email
```

**Reschedule Appointment:**
```
1. Select appointment
2. Click "Reschedule"
3. Choose new date/time
4. Add rescheduling reason
5. Confirm changes
6. Patient notified automatically
```

## 📋 Medical Records

### Create New Medical Record

**Navigation:** Dashboard → Medical Records → Create New

**Required Information:**

#### 1. Patient Vital Signs

```
Height: _____ cm
Weight: _____ kg
BMI: (Auto-calculated)
Blood Pressure: ___/___  mmHg
Heart Rate: _____ bpm
Temperature: _____ °F
Respiratory Rate: _____ /min
Oxygen Saturation: _____ %
```

#### 2. Chief Complaint

```
Primary Complaint: _______________________
Duration: _______________________________
Severity: [Mild / Moderate / Severe]
Associated Symptoms: ____________________
```

#### 3. Physical Examination

```
General Appearance: _____________________
Cardiovascular: _________________________
Respiratory: ____________________________
Abdomen: ________________________________
Neurological: ___________________________
Other Systems: __________________________
```

#### 4. Diagnosis

```
Primary Diagnosis: ______________________
ICD-10 Code: ____________________________
Secondary Diagnosis (if any): ___________
Differential Diagnosis: _________________
```

#### 5. Treatment Plan

```
Medications Prescribed: _________________
Dosage & Frequency: _____________________
Duration: _______________________________
Lifestyle Recommendations: ______________
Follow-up Instructions: _________________
Next Visit: _____________________________
```

#### 6. Additional Information

```
Lab Tests Ordered: ______________________
Imaging Required: _______________________
Referrals: ______________________________
Patient Education Provided: _____________
```

### Save Medical Record

**Options:**

1. **Save as Draft**
   - Incomplete records
   - Continue later
   - Not visible to patient

2. **Save & Complete**
   - Finalize record
   - Visible to patient
   - Cannot be edited (only appended)

3. **Save & Issue Prescription**
   - Saves record
   - Opens prescription form
   - Links prescription to record

### View Patient's Medical History

**Navigation:** Medical Records → Select Patient

**Timeline View:**

```
┌─────────────────────────────────────────┐
│ Medical History - John Smith             │
├─────────────────────────────────────────┤
│ [2025-10-24] Regular Checkup            │
│ Dr. Sarah Wilson                         │
│ Diagnosis: Hypertension - controlled    │
│ [View Details] [View Prescription]      │
├─────────────────────────────────────────┤
│ [2025-09-15] Follow-up Visit            │
│ Dr. Sarah Wilson                         │
│ Diagnosis: Hypertension                  │
│ [View Details]                          │
├─────────────────────────────────────────┤
│ [2025-08-10] Initial Consultation       │
│ Dr. John Carter                          │
│ Diagnosis: Essential Hypertension       │
│ [View Details] [View Prescription]      │
└─────────────────────────────────────────┘
```

### Edit Medical Record

⚠️ **Note:** Complete records cannot be edited, only amended.

**Add Addendum:**
```
1. Open medical record
2. Click "Add Addendum"
3. Enter additional information
4. Save addendum
5. Addendum timestamp recorded
```

## 💊 Prescriptions

### Issue Prescription

**Navigation:** Dashboard → Prescriptions → Issue New

**Method 1: From Medical Record**
```
1. Create/Open medical record
2. Click "Issue Prescription"
3. Record automatically linked
```

**Method 2: Standalone Prescription**
```
1. Go to Prescriptions → Issue New
2. Select patient
3. Link to medical record (optional)
```

### Prescription Form

**Required Fields:**

```
Patient Information:
├── Name: (Auto-filled)
├── Age: (Auto-filled)
├── Gender: (Auto-filled)
└── Medical Record #: (If linked)

Prescription Details:
├── Date of Issue: 2025-10-24
├── Valid Until: 2025-11-24 (30 days)
└── Prescription Type: [Regular / Urgent / Controlled Substance]

Medications:
```

**Add Medication:**

```
Medication 1:
├── Medicine Name: Lisinopril
├── Strength: 10 mg
├── Form: Tablet
├── Dosage: 1 tablet
├── Frequency: Once daily
├── Route: Oral
├── Duration: 30 days
├── Quantity: 30 tablets
├── Refills: 2
└── Instructions: Take in the morning with water

[+ Add Another Medication]
```

**Additional Instructions:**

```
General Instructions:
_________________________________________
_________________________________________

Dietary Recommendations:
_________________________________________

Precautions:
_________________________________________

Follow-up:
□ Schedule follow-up in ___ weeks/months
□ Return if symptoms worsen
□ Lab tests required: _______________
```

### Prescription Actions

| Action | Description |
|--------|-------------|
| **Save as Draft** | Save incomplete prescription |
| **Issue Prescription** | Finalize and send to patient |
| **Print** | Generate PDF for patient |
| **Email to Patient** | Send digital copy |
| **Send to Pharmacy** | Forward to hospital pharmacy |

### View Prescription History

**Filter Options:**

```
By Patient: [Search patient name]
By Date Range: [From: ___] [To: ___]
By Status: 
  ○ Active
  ○ Expired
  ○ Fulfilled
  ○ All

By Medicine: [Search medicine name]
```

### Prescription Templates

**Create Template for Common Prescriptions:**

```
Template Name: Hypertension - Initial Treatment
Medications:
1. Lisinopril 10mg - Once daily - 30 days
2. Aspirin 81mg - Once daily - 30 days

Instructions: Monitor blood pressure daily

[Save Template]
```

**Use Template:**
```
1. Click "Use Template"
2. Select template
3. Modify as needed
4. Issue prescription
```

## 📊 Patient History

### Comprehensive Patient View

**Navigation:** Patients → Select Patient → Full History

**Information Available:**

#### 1. Demographics

```
Personal Information:
├── Full Name: John Smith
├── Date of Birth: 1980-05-15 (45 years)
├── Gender: Male
├── Blood Type: O+
├── Contact: +1-555-0123
├── Email: john.smith@email.com
└── Address: 123 Main St, City, State

Emergency Contact:
├── Name: Jane Smith
├── Relationship: Spouse
└── Phone: +1-555-0456
```

#### 2. Medical History

```
Chronic Conditions:
├── Hypertension (diagnosed 2023-08-10)
├── Type 2 Diabetes (diagnosed 2022-03-15)
└── Hyperlipidemia (diagnosed 2021-11-20)

Past Surgeries:
├── Appendectomy (2015-06-10)
└── None others

Allergies:
├── Medications: Penicillin (rash)
├── Food: None
└── Environmental: Pollen
```

#### 3. Consultation History

```
Total Consultations: 24
Last Visit: 2025-10-24
Average Visits per Year: 6

Recent Consultations:
[2025-10-24] Regular Checkup
[2025-09-15] Follow-up
[2025-08-10] Medication Review
[View All]
```

#### 4. Medication History

```
Current Medications:
├── Lisinopril 10mg - Once daily (Active)
├── Metformin 500mg - Twice daily (Active)
└── Atorvastatin 20mg - Once daily (Active)

Past Medications:
├── Hydrochlorothiazide 25mg (Discontinued 2024-05-10)
└── Amlodipine 5mg (Discontinued 2023-12-15)
```

#### 5. Lab Results

```
Recent Lab Tests:
[2025-10-01] Complete Blood Count
  - Hemoglobin: 14.5 g/dL (Normal)
  - WBC: 7,500 /μL (Normal)
  - Platelets: 250,000 /μL (Normal)

[2025-09-15] Lipid Panel
  - Total Cholesterol: 190 mg/dL (Normal)
  - LDL: 110 mg/dL (Normal)
  - HDL: 55 mg/dL (Normal)
  - Triglycerides: 125 mg/dL (Normal)

[View All Lab Results]
```

#### 6. Vital Signs Trend

```
Blood Pressure Trend (Last 6 months):
Oct: 128/82
Sep: 130/85
Aug: 135/88
Jul: 140/90
Jun: 142/92
May: 145/95

[View Chart]
```

### Export Patient History

```
1. Click "Export History"
2. Select data to include:
   ☑ Demographics
   ☑ Medical Records
   ☑ Prescriptions
   ☑ Lab Results
   ☑ Vital Signs
3. Choose format: [PDF / Excel]
4. Click "Generate Report"
```

## ⏰ Availability Schedule

### Set Your Availability

**Navigation:** Dashboard → Profile → Manage Availability

**Weekly Schedule:**

```
┌──────────┬──────────┬──────────┬─────────┐
│   Day    │  Status  │   Time   │ Actions │
├──────────┼──────────┼──────────┼─────────┤
│ Monday   │ ✓ Active │ 09:00 AM │ [Edit]  │
│          │          │    to    │ [Off]   │
│          │          │ 05:00 PM │         │
├──────────┼──────────┼──────────┼─────────┤
│ Tuesday  │ ✓ Active │ 09:00 AM │ [Edit]  │
│          │          │    to    │ [Off]   │
│          │          │ 05:00 PM │         │
├──────────┼──────────┼──────────┼─────────┤
│Wednesday │ ✗ OFF    │    -     │ [On]    │
├──────────┼──────────┼──────────┼─────────┤
│Thursday  │ ✓ Active │ 09:00 AM │ [Edit]  │
│          │          │    to    │ [Off]   │
│          │          │ 05:00 PM │         │
├──────────┼──────────┼──────────┼─────────┤
│ Friday   │ ✓ Active │ 09:00 AM │ [Edit]  │
│          │          │    to    │ [Off]   │
│          │          │ 05:00 PM │         │
├──────────┼──────────┼──────────┼─────────┤
│Saturday  │ ✓ Active │ 09:00 AM │ [Edit]  │
│          │          │    to    │ [Off]   │
│          │          │ 01:00 PM │         │
├──────────┼──────────┼──────────┼─────────┤
│ Sunday   │ ✗ OFF    │    -     │ [On]    │
└──────────┴──────────┴──────────┴─────────┘
```

### Edit Availability

**Steps:**

```
1. Click "Edit" on the day
2. Modify time:
   Start Time: [09:00 AM ▼]
   End Time: [05:00 PM ▼]
3. Set slot duration: [30 minutes ▼]
4. Click "Save"
```

### Block Time Slots

**For Meetings, Breaks, or Personal Time:**

```
1. Go to Availability
2. Click "Block Time"
3. Select date and time range
4. Add reason (optional)
5. Click "Block"
```

**Blocked Time Example:**
```
Date: 2025-10-25
Time: 12:00 PM - 01:00 PM
Reason: Lunch Break
Status: Blocked
```

### Set Vacation/Leave

**Steps:**

```
1. Navigate to Availability
2. Click "Request Leave"
3. Select date range:
   From: 2025-11-01
   To: 2025-11-05
4. Reason: Annual Leave
5. Submit request
6. Admin notified for approval
```

### Emergency Availability Override

**Urgent situations:**

```
1. Toggle "Emergency Available"
2. System immediately:
   - Marks you as available
   - Allows emergency bookings
   - Notifies admin
3. Normal schedule resumes after emergency
```

## 👤 Profile Management

### View Your Profile

**Navigation:** Profile Icon → View Profile

**Profile Information:**

```
Professional Details:
├── Name: Dr. Sarah Wilson
├── Specialization: Cardiology
├── License Number: MED-12345
├── Years of Experience: 10
├── Qualifications: MBBS, MD, FACC
├── Email: sarah.wilson@hospital.com
└── Phone: +1-555-0789

Professional Summary:
Board-certified cardiologist with 10 years of 
experience in treating cardiovascular diseases...

Languages Spoken:
├── English (Fluent)
├── Spanish (Conversational)
└── French (Basic)

Consultation Fee: $150
```

### Edit Profile

**Editable Fields:**

```
Personal:
- Profile Photo
- Phone Number
- Email Address
- Biography

Professional:
- Specialization
- Qualifications
- Years of Experience
- Languages Spoken
- Consultation Fee

Preferences:
- Email Notifications
- SMS Alerts
- Dashboard Layout
```

### Professional Credentials

**Upload Documents:**

```
Documents:
├── Medical License: [Upload] [View]
├── Board Certification: [Upload] [View]
├── Continuing Education: [Upload] [View]
└── Malpractice Insurance: [Upload] [View]

Status: All documents verified ✓
```

## 📊 Reports & Statistics

### Personal Statistics

**View Your Performance:**

```
This Month:
├── Total Consultations: 42
├── New Patients: 8
├── Follow-ups: 34
├── Prescriptions Issued: 38
├── Average Consultation Time: 25 min
└── Patient Satisfaction: 4.8/5.0

This Year:
├── Total Consultations: 485
├── Unique Patients: 156
├── Revenue Generated: $72,750
└── Most Common Diagnosis: Hypertension
```

### Generate Reports

**Available Reports:**

1. **Monthly Consultation Report**
   - Total patients seen
   - New vs returning patients
   - Revenue breakdown

2. **Diagnosis Report**
   - Common diagnoses
   - Treatment success rate
   - Follow-up compliance

3. **Prescription Analysis**
   - Most prescribed medications
   - Average medications per patient
   - Prescription trends

**Export Options:**
- PDF
- Excel
- CSV

## 🔔 Notifications

### Notification Types

```
📅 Appointment Reminders
├── 1 hour before appointment
├── New appointment booked
└── Appointment cancelled

💊 Prescription Alerts
├── Prescription about to expire
└── Refill requested

📋 Medical Records
├── Patient uploaded documents
└── Lab results available

⚠️ System Alerts
├── Schedule conflicts
└── System maintenance notices
```

### Notification Settings

```
Email Notifications:
☑ New appointments
☑ Cancellations
☑ Lab results ready
☐ System updates

SMS Notifications:
☑ Emergency appointments
☐ Daily schedule summary
☐ Missed appointments

In-App Notifications:
☑ All notifications
```

## 💡 Tips & Best Practices

### Efficient Workflow

1. **Start Your Day:**
   - Review today's appointments (15 min before)
   - Check patient medical history in advance
   - Prepare notes for follow-ups

2. **During Consultations:**
   - Document in real-time
   - Use prescription templates
   - Set follow-up reminders

3. **End of Day:**
   - Complete pending records
   - Review tomorrow's schedule
   - Update availability if needed

### Keyboard Shortcuts

```
Ctrl + N : New Medical Record
Ctrl + P : New Prescription
Ctrl + A : View Appointments
Ctrl + S : Save Current Form
Ctrl + H : Patient History
Esc      : Close Modal
```

### Documentation Tips

✅ **DO:**
- Be specific and detailed
- Use medical terminology appropriately
- Document patient education provided
- Note any deviations from standard care

❌ **DON'T:**
- Use abbreviations not standardized
- Leave fields blank
- Copy/paste previous notes without review
- Delay documentation

## 🆘 Quick Help

### Common Tasks

| Task | Path |
|------|------|
| Start consultation | Dashboard → Appointments → Start |
| Create medical record | Medical Records → Create New |
| Issue prescription | Prescriptions → Issue New |
| View patient history | Patients → Select Patient → History |
| Update availability | Profile → Manage Availability |
| Change password | Profile → Settings → Change Password |

### Getting Support

```
📧 Technical Support: support@healthfirst.com
📞 Help Desk: +1-555-HELP (4357)
💬 Live Chat: Available in dashboard
📖 Documentation: Click "Help" in any page
```

## 📚 Related Documentation

- [Medical Records Best Practices](Medical-Records-Guide)
- [Prescription Guidelines](Prescription-Guide)
- [Security & Privacy](Security-Implementation)
- [FAQ](FAQ)

---

**Questions?** Contact IT Support: it24102083@my.sliit.lk  
**Last Updated:** 2025-10-24