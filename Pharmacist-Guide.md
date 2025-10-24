# 💊 Pharmacist User Guide

Complete guide for pharmacists using HealthFirst Hospital Management System.

## 📋 Table of Contents

1. [Getting Started](#getting-started)
2. [Pharmacist Dashboard](#pharmacist-dashboard)
3. [Inventory Management](#inventory-management)
4. [Prescription Management](#prescription-management)
5. [Order Fulfillment](#order-fulfillment)
6. [Reports & Analytics](#reports--analytics)
7. [Stock Management](#stock-management)
8. [Best Practices](#best-practices)

## 🚀 Getting Started

### First Login

**Access URL:** `http://localhost:8080/login`

**Default Credentials:**
- Username: `pharmacist1`
- Password: `password` (change immediately!)

**After Login:**
- Redirected to: `http://localhost:8080/pharmacist/dashboard`

### Dashboard Overview

```
┌─────────────────────────────────────────┐
│ Pharmacist Dashboard                    │
├─────────────────────────────────────────┤
│ 📦 Total Medicines: 245                 │
│ ⚠️  Low Stock Items: 12                 │
│ 📋 Pending Prescriptions: 8             │
│ 📊 Today's Orders: 23                   │
│ 💰 Today's Revenue: $1,245.50           │
└─────────────────────────────────────────┘
```

## 🏠 Pharmacist Dashboard

### Dashboard Widgets

#### Inventory Summary

```
┌─────────────────────────────────────────┐
│ Inventory Overview                      │
├─────────────────────────────────────────┤
│ Total Medicines: 245                    │
│ In Stock: 220                           │
│ Low Stock (<10): 12                     │
│ Out of Stock: 13                        │
│ Expiring Soon (30 days): 8              │
│                                         │
│ [View Full Inventory]                   │
└─────────────────────────────────────────┘
```

#### Pending Prescriptions

```
┌─────────────────────────────────────────┐
│ Prescriptions Awaiting Fulfillment (8)  │
├─────────────────────────────────────────┤
│ RX-2025-1024-001                        │
│ Patient: John Smith                     │
│ Doctor: Dr. Sarah Wilson                │
│ Medicines: 2 items                      │
│ Priority: Normal                        │
│ [Process] [View Details]                │
├─────────────────────────────────────────┤
│ RX-2025-1024-002                        │
│ Patient: Mary Johnson                   │
│ Doctor: Dr. Michael Chen                │
│ Medicines: 3 items                      │
│ Priority: Urgent                        │
│ [Process] [View Details]                │
└─────────────────────────────────────────┘
```

#### Recent Orders

```
┌─────────────────────────────────────────┐
│ Today's Orders                          │
├─────────────────────────────────────────┤
│ #ORD-001 | John Smith    | $45.50       │
│ #ORD-002 | Sarah Lee     | $32.00       │
│ #ORD-003 | Mike Brown    | $78.25       │
│                                         │
│ Total: 23 orders | Revenue: $1,245.50   │
└─────────────────────────────────────────┘
```

#### Quick Actions

```
[Add New Medicine]
[Process Prescription]
[Generate Report]
[Stock Alert]
[Order History]
```

## 📦 Inventory Management

### View Inventory

**Navigation:** Dashboard → Inventory → All Medicines

**Medicine List:**

```
┌────────────────────────────────────────────────────────┐
│ Search: [__________] 🔍  Filter: [All ▼] Sort:[Name ▼] │
├────────────────────────────────────────────────────────┤
│ Medicine Name    │ Stock │ Price  │ Expiry    │ Actions│
├──────────────────┼───────┼────────┼───────────┼────────┤
│ Paracetamol 500mg│  150  │ $5.99  │ 2026-03   │ [Edit] │
│                  │       │        │           │ [View] │
├──────────────────┼───────┼────────┼───────────┼────────┤
│ Ibuprofen 200mg  │   45  │ $7.99  │ 2025-12   │ [Edit] │
│                  │       │        │           │ [View] │
├──────────────────┼───────┼────────┼───────────┼────────┤
│ Lisinopril 10mg  │    8  │ $12.50 │ 2026-01   │ [Edit] │
│ ⚠️ Low Stock     │       │        │           │ [View] │
├──────────────────┼───────┼────────┼───────────┼────────┤
│ Metformin 500mg  │    0  │ $8.99  │ 2025-11   │ [Edit] │
│ 🚫 Out of Stock  │       │        │           │ [View] │
└──────────────────┴───────┴────────┴───────────┴────────┘

Showing 1-10 of 245 | [Previous] [1] [2] [3] ... [25] [Next]
```

### Add New Medicine

**Navigation:** Inventory → Add New Medicine

**Required Information:**

```
Basic Information:
├── Medicine Name: _____________________*
├── Generic Name: ______________________*
├── Brand Name: ________________________
├── Manufacturer: ______________________*
├── Category: [Select Category ▼]*
│   Options:
│   - Antibiotics
│   - Analgesics
│   - Cardiovascular
│   - Diabetes
│   - Vitamins & Supplements
│   - Respiratory
│   - Gastrointestinal
│   - Other
└── Description: _______________________

Medication Details:
├── Form: [Select Form ▼]*
│   - Tablet
│   - Capsule
│   - Syrup
│   - Injection
│   - Cream/Ointment
│   - Drops
├── Strength: ____ [mg/ml/g ▼]*
├── Pack Size: ____ units*
└── Route of Administration: ___________

Pricing & Stock:
├── Cost Price: $_____*
├── Selling Price: $_____*
├── Profit Margin: ___% (Auto-calculated)
├── Current Stock: ____ units*
├── Minimum Stock Level: ____ units*
├── Reorder Quantity: ____ units*
└── Shelf Location: ____________________

Important Dates:
├── Manufacture Date: [YYYY-MM-DD]*
├── Expiry Date: [YYYY-MM-DD]*
└── Date Added: 2025-10-24 (Auto)

Storage Information:
├── Storage Conditions: ________________
│   Example: Store at room temperature
├── Controlled Substance: [Yes / No]*
└── Prescription Required: [Yes / No]*

Additional Information:
├── Active Ingredients: ________________
├── Side Effects: ______________________
├── Contraindications: _________________
├── Drug Interactions: _________________
└── Dosage Instructions: _______________

Medicine Image:
[Upload Image] [Take Photo]
Accepted: JPG, PNG (Max 5MB)

Barcode/SKU:
├── SKU: ____________________________ (Auto-generated)
├── Barcode: ________________________
└── [Generate Barcode]

[Save Medicine] [Save & Add Another] [Cancel]
```

**Example Entry:**

```
Medicine Name: Lisinopril
Generic Name: Lisinopril
Brand Name: Prinivil, Zestril
Manufacturer: PharmaCorp Inc.
Category: Cardiovascular

Form: Tablet
Strength: 10 mg
Pack Size: 30 tablets

Cost Price: $8.00
Selling Price: $12.50
Current Stock: 150 units
Min Stock: 20 units
Reorder Qty: 100 units

Manufacture Date: 2024-10-01
Expiry Date: 2026-10-01
```

### Edit Medicine

**Steps:**

```
1. Navigate to Inventory
2. Click [Edit] on medicine
3. Update information
4. Click [Update Medicine]

Editable Fields:
✓ Stock quantity
✓ Pricing
✓ Minimum stock level
✓ Description
✓ Storage location
✗ Cannot edit after orders placed:
  - Medicine name
  - Strength
  - Manufacturer
```

### Medicine Details View

```
Medicine Details: Lisinopril 10mg

┌─────────────────────────────────────────┐
│ [Medicine Image]                        │
│                                         │
│ Lisinopril 10mg Tablets                 │
│ Generic: Lisinopril                     │
│ Brand: Prinivil, Zestril                │
└─────────────────────────────────────────┘

Basic Information:
├── SKU: MED-2025-001
├── Category: Cardiovascular
├── Manufacturer: PharmaCorp Inc.
├── Form: Tablet
├── Strength: 10 mg
└── Pack Size: 30 tablets

Stock Information:
├── Current Stock: 150 units
├── Minimum Level: 20 units
├── Reorder Quantity: 100 units
├── Status: ✓ In Stock
└── Location: Aisle 3, Shelf B

Pricing:
├── Cost Price: $8.00
├── Selling Price: $12.50
├── Profit Margin: 56.25%
└── Last Price Update: 2025-10-15

Dates:
├── Manufacture Date: 2024-10-01
├── Expiry Date: 2026-10-01
├── Days Until Expiry: 707 days
└── Date Added: 2025-01-15

Storage & Safety:
├── Storage: Room temperature (15-30°C)
├── Controlled Substance: No
├── Prescription Required: Yes
└── Active Ingredient: Lisinopril

Clinical Information:
├── Indication: Hypertension, Heart Failure
├── Dosage: As prescribed by physician
├── Contraindications: Pregnancy, Angioedema
├── Side Effects: Dizziness, dry cough, headache
└── Drug Interactions: NSAIDs, Potassium supplements

Sales Statistics:
├── Units Sold (This Month): 45
├── Units Sold (This Year): 520
├── Revenue (This Year): $6,500
└── Average Monthly Sales: 43 units

[Edit Medicine] [Update Stock] [View History] [Delete]
```

### Update Stock

**Quick Stock Update:**

```
Update Stock - Lisinopril 10mg

Current Stock: 150 units

Stock Adjustment:
○ Add Stock (New delivery)
○ Remove Stock (Damage/Expiry)
○ Set Stock (Manual count)

Quantity: [__________] units

Reason: [Select reason ▼]
- New purchase
- Returned goods
- Damaged
- Expired
- Theft/Loss
- Stock count adjustment

Notes (optional):
_________________________________________

Date: 2025-10-24 (Today)

[Update Stock] [Cancel]
```

**After Update:**

```
✓ Stock Updated Successfully!

Previous Stock: 150 units
Adjustment: +100 units
New Stock: 250 units

Action: Stock Added
Reason: New purchase
Updated by: pharmacist1
Date: 2025-10-24 07:29:38
```

### Stock History

```
Stock Movement History - Lisinopril 10mg

┌──────────┬────────┬────────┬─────────┬──────────┐
│   Date   │ Action │ Qty    │ Balance │ By       │
├──────────┼────────┼────────┼─────────┼──────────┤
│2025-10-24│ Added  │ +100   │ 250     │pharmacist│
│          │Newpurch│        │         │          │
├──────────┼────────┼────────┼─────────┼──────────┤
│2025-10-23│ Sold   │ -5     │ 150     │System    │
│          │Order#12│        │         │          │
├──────────┼────────┼────────┼─────────┼──────────┤
│2025-10-22│ Sold   │ -10    │ 155     │System    │
│          │RX-002  │        │         │          │
├──────────┼────────┼────────┼─────────┼──────────┤
│2025-10-20│ Removed│ -15    │ 165     │pharmacist│
│          │Damaged │        │         │          │
└──────────┴────────┴────────┴─────────┴──────────┘

[Export History] [Print]
```

### Low Stock Alerts

**View Low Stock Items:**

```
⚠️ Low Stock Alert

Items Below Minimum Level:

┌──────────────────────┬────────┬─────────┬─────────┐
│ Medicine             │Current │ Minimum │ Reorder │
├──────────────────────┼────────┼─────────┼─────────┤
│ Lisinopril 10mg      │   8    │   20    │   100   │
│ [Reorder Now]                              │
├──────────────────────┼────────┼─────────┼─────────┤
│ Metformin 500mg      │   0    │   15    │    50   │
│ [Reorder Now] [Mark as Out of Stock]      │
├──────────────────────┼────────┼─────────┼─────────┤
│ Aspirin 75mg         │   5    │   25    │    75   │
│ [Reorder Now]                              │
└──────────────────────┴────────┴─────────┴─────────┘

Total Items: 12
Total Reorder Value: $2,450.00

[Generate Purchase Order] [Email Admin]
```

### Expiring Soon

**View Medicines Expiring in 30 Days:**

```
🗓️ Medicines Expiring Soon

┌──────────────────────┬────────┬────────────┬────────┐
│ Medicine             │ Stock  │ Expiry     │Actions │
├──────────────────────┼────────┼────────────┼────────┤
│ Amoxicillin 500mg    │   25   │ 2025-11-15 │[Remove]│
│ Days left: 22                              │[Notify]│
├──────────────────────┼────────┼────────────┼────────┤
│ Vitamin C 1000mg     │   40   │ 2025-11-20 │[Remove]│
│ Days left: 27                              │[Notify]│
└──────────────────────┴────────┴────────────┴────────┘

Recommended Action:
- Offer discount to clear stock
- Return to supplier (if possible)
- Dispose of properly if expired

[Generate Expiry Report] [Mark for Disposal]
```

## 💊 Prescription Management

### View Pending Prescriptions

**Navigation:** Dashboard → Prescriptions → Pending

```
┌─────────────────────────────────────────┐
│ Pending Prescriptions (8)               │
│ Filter: [All ▼] Sort: [Newest ▼]        │
├─────────────────────────────────────────┤
│ RX-2025-1024-001        Priority: Normal│
│ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━│
│ Patient: John Smith (45M)               │
│ Doctor: Dr. Sarah Wilson (Cardiology)   │
│ Date: 2025-10-24                        │
│                                         │
│ Medications:                            │
│ 1. Lisinopril 10mg - 30 tablets         │
│    Dosage: 1 tablet once daily          │
│    ✓ In Stock (150 units)               │
│                                         │
│ 2. Aspirin 75mg - 30 tablets            │
│    Dosage: 1 tablet once daily          │
│    ⚠️ Low Stock (5 units)               │
│                                         │
│ [Process Prescription] [View Full]      │
├─────────────────────────────────────────┤
│ RX-2025-1024-002        Priority: URGENT│
│ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━│
│ Patient: Mary Johnson (38F)             │
│ Doctor: Dr. Michael Chen (General)      │
│ Date: 2025-10-24                        │
│                                         │
│ Medications:                            │
│ 1. Amoxicillin 500mg - 21 capsules      │
│    Dosage: 1 capsule three times daily  │
│    ✓ In Stock (120 units)               |   
│                                         │
│ 2. Paracetamol 500mg - 20 tablets       │
│    Dosage: 1-2 tablets every 6 hours    │
│    ✓ In Stock (150 units)               |
│                                         │
│ 3. Cough Syrup 100ml - 1 bottle         │
│    Dosage: 10ml three times daily       │
│    ✓ In Stock (30 units)                │
│                                         │
│ [Process Prescription] [View Full]      │
└─────────────────────────────────────────┘
```

### Process Prescription

**Step-by-Step Fulfillment:**

**Step 1: Verify Prescription**

```
Prescription Details: RX-2025-1024-001

Patient Information:
├── Name: John Smith
├── Age: 45 years
├── Gender: Male
├── Phone: +1-555-0123
├── Email: john.smith@email.com
└── Known Allergies: Penicillin ⚠️

Prescribing Doctor:
├── Name: Dr. Sarah Wilson
├── Specialization: Cardiology
├── License: MED-12345
└── Date Prescribed: 2025-10-24

Prescription Status:
├── Valid Until: 2025-11-24
├── Refills Remaining: 2
└── Previous Fills: None

☑ Prescription is valid
☑ Doctor credentials verified
☑ Patient identity confirmed

[Continue to Fulfillment] [Flag for Review]
```

**Step 2: Check Availability**

```
Medication Availability Check:

1. Lisinopril 10mg
   ├── Prescribed: 30 tablets
   ├── Available: 150 units ✓
   ├── Location: Aisle 3, Shelf B
   └── Status: Can Fulfill

2. Aspirin 75mg
   ├── Prescribed: 30 tablets
   ├── Available: 5 units ⚠️
   ├── Location: Aisle 1, Shelf C
   └── Status: Insufficient Stock

Options for Aspirin:
○ Partial fulfillment (5 tablets now)
○ Substitute with different strength (Aspirin 81mg)
○ Defer until stock arrives (2 days)
○ Contact doctor for alternative

[Continue] [Adjust Quantities] [Contact Doctor]
```

**Step 3: Prepare Medications**

```
Prescription Fulfillment Checklist:

☑ 1. Lisinopril 10mg
     Quantity: 30 tablets
     Barcode: [Scan or Enter: _______]
     Expiry Check: 2026-10-01 ✓
     Batch Number: BATCH-2024-10-001
     
     Label Information:
     ☑ Patient name
     ☑ Dosage instructions
     ☑ Warnings
     ☑ Expiry date
     [Print Label]

☐ 2. Aspirin 75mg
     Quantity: 5 tablets (Partial)
     Barcode: [Scan or Enter: _______]
     Expiry Check: ___________
     Batch Number: ___________
     
     ⚠️ Partial Fulfillment - Patient notified
     [Print Label]

Counseling Notes:
_________________________________________
- Take Lisinopril in the morning
- Monitor blood pressure daily
- Report persistent dry cough
- Avoid potassium supplements
_________________________________________

[Continue to Payment]
```

**Step 4: Generate Invoice**

```
Create Invoice - RX-2025-1024-001

Patient: John Smith

Items:
┌──────────────────────┬────┬────────┬──────────┐
│ Medicine             │ Qty│ Price  │ Total    │
├──────────────────────┼────┼────────┼──────────┤
│ Lisinopril 10mg      │ 30 │ $12.50 │ $375.00  │
│ (30 tablets)         │    │        │          │
├──────────────────────┼────┼────────┼──────────┤
│ Aspirin 75mg         │  5 │ $ 4.99 │ $ 24.95  │
│ (5 tablets - Partial)│    │        │          │
└──────────────────────┴────┴────────┴──────────┘

Subtotal:              $399.95
Tax (10%):             $ 40.00
───────────────────────────────
Total:                 $439.95

Payment Method:
○ Cash
○ Credit/Debit Card
○ Insurance
○ Account (Bill to Patient Account)

[Process Payment] [Save as Draft]
```

**Step 5: Complete Order**

```
Payment Received: $439.95
Method: Credit Card (****1234)
Transaction ID: TXN-2025-1024-789

✓ Prescription Fulfilled
✓ Invoice Generated: INV-2025-1024-001
✓ Payment Received
✓ Stock Updated
✓ Patient Notified

Actions:
[Print Receipt]
[Email Receipt to Patient]
[Print Medicine Labels]
[Print Counseling Sheet]

Prescription Status: COMPLETED

Next Steps:
- Hand over medications to patient
- Provide counseling
- Remind patient about partial fulfillment
- Schedule notification when Aspirin restocked

[Mark as Collected] [View Receipt]
```

### Prescription Verification

**Red Flags to Watch:**

```
⚠️ Prescription Verification Checklist:

Drug Interactions:
☑ Check for contraindicated combinations
☑ Verify dosage appropriateness
☑ Review patient's current medications

Patient Safety:
☑ Confirm patient allergies
☑ Verify age-appropriate dosage
☑ Check pregnancy/breastfeeding status

Legal Requirements:
☑ Valid prescription (not expired)
☑ Doctor's license verified
☑ Controlled substance documentation
☑ Refill count within limits

Documentation:
☑ Patient ID verified
☑ Prescription signed by doctor
☑ Date within validity period

When in Doubt:
[Flag for Review] [Contact Doctor] [Consult with Supervisor]
```

### Partial Fulfillment

```
Partial Fulfillment Process:

When Stock is Insufficient:

1. Notify Patient:
   ✓ Explain situation
   ✓ Offer partial quantity
   ✓ Provide estimated restock date

2. Document Partial Fill:
   ✓ Record quantity dispensed
   ✓ Note remaining quantity
   ✓ Set reminder for completion

3. Create Backorder:
   ✓ Link to original prescription
   ✓ Reserve stock when available
   ✓ Auto-notify patient

4. Update Prescription:
   ✓ Mark as "Partially Fulfilled"
   ✓ Adjust refill count
   ✓ Add notes

[Create Backorder] [Notify Patient]
```

### Refill Requests

```
Prescription Refill Requests (5)

┌─────────────────────────────────────────┐
│ RX-2025-0915-001 - Refill Request       │
│ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━│
│ Patient: John Smith                     │
│ Original Date: 2025-09-15               │
│ Medication: Lisinopril 10mg (30 tablets)│
│                                         │
│ Refills Remaining: 1 of 2               │
│ Last Filled: 2025-09-15                 │
│ Days Since Last Fill: 39 days           │
│ Request Date: 2025-10-24                │
│                                         │
│ Status: Valid for Refill ✓              │
│                                         │
│ [Approve & Process] [Deny] [Contact Dr.]│
└─────────────────────────────────────────┘

Approval Checklist:
☑ Refills available
☑ Appropriate time elapsed
☑ Prescription still valid
☑ Stock available

[Approve Selected] [Approve All Valid]
```

## 📋 Order Fulfillment

### Online Pharmacy Orders

**View Online Orders:**

```
Online Orders - Pending Fulfillment (15)

┌─────────────────────────────────────────┐
│ Order #ORD-2025-1024-001                │
│ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━│
│ Customer: Sarah Lee                     │
│ Order Date: 2025-10-24 06:45 AM         │
│ Payment: ✓ Paid ($45.99)                |
│ Delivery: Home Delivery                 │
│                                         │
│ Items:                                  │
│ 1. Paracetamol 500mg x2 - $11.98        │
│ 2. Vitamin C 1000mg x1 - $12.99         │
│ 3. Hand Sanitizer x1 - $5.99            │
│                                         │
│ Priority: Standard                      │
│ Estimated Delivery: Oct 26-28           │
│                                         │
│ [Start Packing] [View Details] [Print]  │
└─────────────────────────────────────────┘
```

**Order Fulfillment Process:**

```
Pack Order: ORD-2025-1024-001

Packing Checklist:

☑ 1. Paracetamol 500mg (Pack of 20)
     Quantity: 2 packs
     Barcode: [Scan: _______] ✓
     Expiry: 2026-03-15 ✓
     Location: Aisle 2, Shelf A
     [Mark as Packed]

☑ 2. Vitamin C 1000mg (Pack of 30)
     Quantity: 1 pack
     Barcode: [Scan: _______] ✓
     Expiry: 2026-05-20 ✓
     Location: Aisle 4, Shelf C
     [Mark as Packed]

☑ 3. Hand Sanitizer 500ml
     Quantity: 1 bottle
     Barcode: [Scan: _______] ✓
     Expiry: 2027-01-10 ✓
     Location: Aisle 5, Shelf B
     [Mark as Packed]

Package Information:
├── Box Size: Medium
├── Weight: 0.8 kg
├── Fragile: No
└── Packing Date: 2025-10-24

Documents to Include:
☑ Invoice
☑ Packing Slip
☑ Product Information Leaflets
☑ Return Policy

[Complete Packing] [Print Shipping Label]
```

**After Packing:**

```
✓ Order Packed Successfully!

Order: ORD-2025-1024-001
Items: 3
Package ID: PKG-2025-1024-001

Next Steps:
1. [Print Shipping Label]
2. [Attach Label to Package]
3. [Hand to Delivery Partner]

Delivery Partner: FastShip Express
Tracking Number: TRK-2025-1024-001

✓ Customer Notified via Email
✓ Tracking Link Sent

[Mark as Shipped] [View Details]
```

### Walk-in Customers

```
Walk-in Customer Service

Customer Purchase (No Prescription):

Available Actions:
[Quick Sale]
[Medicine Inquiry]
[Stock Check]
[Consultation]

Quick Sale Process:

1. Search Medicine:
   Search: [___________] 🔍
   
2. Select Items:
   - Paracetamol 500mg
     Qty: [__] x $5.99
     [Add to Cart]
   
3. Review Cart:
   Items: 2
   Total: $11.98
   
4. Process Payment:
   [Cash] [Card] [Mobile Payment]
   
5. Generate Receipt:
   [Print] [Email]

[Complete Sale]
```

## 📊 Reports & Analytics

### Generate Reports

**Navigation:** Dashboard → Reports

**Available Reports:**

```
Report Types:

1. 📦 Inventory Reports
   ├── Current Stock Status
   ├── Low Stock Items
   ├── Out of Stock Items
   ├── Expiring Soon
   ├── Expired Medicines
   ├── Stock Movement History
   └── Dead Stock Analysis

2. 💰 Sales Reports
   ├── Daily Sales Summary
   ├── Monthly Sales Report
   ├── Medicine-wise Sales
   ├── Revenue Analysis
   ├── Profit Margin Report
   └── Payment Method Breakdown

3. 📋 Prescription Reports
   ├── Prescriptions Processed
   ├── Pending Prescriptions
   ├── Refill Requests
   ├── Doctor-wise Prescriptions
   └── Most Prescribed Medicines

4. 📊 Statistical Reports
   ├── Top Selling Medicines
   ├── Slow-Moving Stock
   ├── Customer Purchase Patterns
   ├── Seasonal Trends
   └── Comparative Analysis
```

### Inventory Report

```
Generate Inventory Report

Report Type: [Current Stock Status ▼]

Filters:
├── Category: [All ▼]
├── Stock Status:
│   ☑ In Stock
│   ☑ Low Stock
│   ☑ Out of Stock
├── Date Range: [From: ___ To: ___]
└── Sort By: [Stock Level ▼]

Format:
○ PDF
○ Excel
○ CSV

Include:
☑ Medicine Details
☑ Stock Levels
☑ Pricing Information
☑ Expiry Dates
☑ Supplier Information
☑ Storage Locations

[Generate Report] [Schedule Report]
```

**Sample Report Output:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
     HEALTHFIRST HOSPITAL
        Pharmacy Department
      Inventory Status Report
    
    Date: October 24, 2025
    Generated by: pharmacist1
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SUMMARY:
├── Total Medicines: 245
├── Total Stock Value: $125,450.00
├── In Stock: 220 (90%)
├── Low Stock: 12 (5%)
└── Out of Stock: 13 (5%)

INVENTORY DETAILS:

Category: Cardiovascular
┌────────────────┬───────┬────────┬─────────┐
│ Medicine       │ Stock │ Value  │ Status  │
├────────────────┼───────┼────────┼─────────┤
│Lisinopril 10mg │  250  │$3,125  │ ✓ OK    │
│Atorvastatin 20 │  180  │$5,400  │ ✓ OK    │
│Metoprolol 50mg │   15  │$  450  │ ⚠️ LOW  │
│Amlodipine 5mg  │    0  │$    0  │ 🚫 OUT  │
└────────────────┴───────┴────────┴─────────┘

[Detailed listings continue...]

RECOMMENDATIONS:
⚠️ 12 items require reordering
⚠️ 8 items expiring within 30 days
✓ Overall inventory health: Good

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
End of Report
```

### Sales Report

```
Generate Sales Report

Report Period: [October 2025 ▼]

Metrics to Include:
☑ Total Revenue
☑ Number of Transactions
☑ Average Transaction Value
☑ Top Selling Medicines
☑ Sales by Category
☑ Payment Method Breakdown
☑ Daily Sales Trend

Comparison:
☑ Compare with Previous Month
☑ Compare with Same Month Last Year

[Generate Report]
```

**Sample Sales Dashboard:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
     SALES REPORT - OCTOBER 2025
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

KEY METRICS:
├── Total Revenue: $45,678.50 (▲ 12% vs Sept)
├── Transactions: 1,245 (▲ 8% vs Sept)
├── Avg Transaction: $36.68 (▲ 4% vs Sept)
└── Profit Margin: 42.5%

TOP 10 SELLING MEDICINES:
1. Paracetamol 500mg      - 450 units - $2,695.50
2. Ibuprofen 200mg        - 320 units - $2,556.80
3. Lisinopril 10mg        - 285 units - $3,562.50
4. Metformin 500mg        - 260 units - $2,337.40
5. Vitamin C 1000mg       - 245 units - $3,182.55
6. Amoxicillin 500mg      - 210 units - $3,150.00
7. Aspirin 75mg           - 198 units - $  988.02
8. Omeprazole 20mg        - 185 units - $2,405.00
9. Atorvastatin 20mg      - 175 units - $5,250.00
10. Cetirizine 10mg       - 165 units - $1,237.50

SALES BY CATEGORY:
┌─────────────────────┬────────────┬─────────┐
│ Category            │ Revenue    │ % Share │
├─────────────────────┼────────────┼─────────┤
│ Cardiovascular      │ $12,450.00 │  27.3%  │
│ Analgesics          │ $  8,920.00│  19.5%  │
│ Antibiotics         │ $  7,650.00│  16.7%  │
│ Vitamins & Suppl.   │ $  6,780.00│  14.8%  │
│ Diabetes            │ $  4,890.00│  10.7%  │
│ Others              │ $  4,988.50│  10.9%  │
└─────────────────────┴────────────┴─────────┘

PAYMENT METHODS:
├── Credit/Debit Card: $25,680.00 (56.2%)
├── Cash: $15,450.00 (33.8%)
├── Insurance: $3,890.50 (8.5%)
└── Mobile Payment: $658.00 (1.4%)

DAILY TREND:
[Chart showing daily sales trend]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Email Reports

```
Schedule Automated Reports

Report Configuration:

Report Type: [Inventory Status ▼]

Schedule:
○ Daily (every day at specific time)
○ Weekly (every Monday at 8:00 AM)
○ Monthly (1st of every month)
○ Custom

Time: [08:00 AM ▼]

Recipients:
├── pharmacy@healthfirst.com ☑
├── admin@healthfirst.com ☑
└── [Add more recipients]

Format: [PDF ▼]

Subject: Daily Inventory Report - {date}

Message:
_________________________________________
Please find attached the daily inventory
status report. Review low stock items
and take necessary action.
_________________________________________

[Save Schedule] [Send Test Email]
```

## 🔄 Stock Management

### Purchase Orders

```
Create Purchase Order

Supplier Information:
Supplier: [Select Supplier ▼]
- PharmaCorp Inc.
- MediSupply Ltd.
- HealthDistributors Co.
- [Add New Supplier]

Contact: John Doe
Phone: +1-555-0199
Email: orders@pharmacorp.com

Order Details:

┌──────────────────┬────┬─────────┬──────────┐
│ Medicine         │Qty │UnitPrice│ Total    │
├──────────────────┼────┼─────────┼──────────┤
│ Lisinopril 10mg  │100 │ $8.00   │ $  800.00│
│ [Remove]                                   │
├──────────────────┼────┼─────────┼──────────┤
│ Metformin 500mg  │50  │ $7.00   │ $  350.00│
│ [Remove]                                   │
└──────────────────┴────┴─────────┴──────────┘

[+ Add Medicine]

Subtotal:                  $1,150.00
Shipping:                  $   50.00
Tax (10%):                 $  120.00
───────────────────────────────────
Grand Total:               $1,320.00

Expected Delivery: [YYYY-MM-DD]

Notes:
_________________________________________
Urgent order - low stock situation
_________________________________________

[Create Purchase Order] [Save as Draft]
```

### Receive Stock

```
Receive Purchase Order

PO Number: PO-2025-1020-001
Supplier: PharmaCorp Inc.
Order Date: 2025-10-20
Expected Delivery: 2025-10-24

Ordered Items:

☑ Lisinopril 10mg
  ├── Ordered: 100 units
  ├── Received: [100] units
  ├── Batch No: [BATCH-2024-10-002]
  ├── Mfg Date: [2024-10-01]
  ├── Exp Date: [2026-10-01]
  ├── Condition: ○ Good ○ Damaged
  └── [Accept] [Reject] [Partial]

☑ Metformin 500mg
  ├── Ordered: 50 units
  ├── Received: [50] units
  ├── Batch No: [BATCH-2024-09-015]
  ├── Mfg Date: [2024-09-15]
  ├── Exp Date: [2026-09-15]
  ├── Condition: ○ Good ○ Damaged
  └── [Accept] [Reject] [Partial]

Delivery Information:
├── Delivery Date: 2025-10-24
├── Received By: pharmacist1
├── Delivery Person: Mike Johnson
└── Vehicle No: ABC-1234

Documents Received:
☑ Delivery Challan
☑ Tax Invoice
☑ Quality Certificate
☑ Test Reports

Notes:
_________________________________________
All items received in good condition.
Expiry dates verified.
_________________________________________

[Complete Receiving] [Print GRN]
```

### Return to Supplier

```
Return Goods to Supplier

Reason for Return:
○ Damaged goods
○ Wrong items shipped
○ Expired/Near expiry
○ Quality issues
○ Overstocked
○ Other: ___________

Return Items:

☑ Amoxicillin 500mg
  ├── Quantity: 20 units
  ├── Batch No: BATCH-2024-08-001
  ├── Reason: Near expiry (30 days)
  ├── Original PO: PO-2025-0815-001
  └── Return Value: $300.00

Supplier: PharmaCorp Inc.
Contact: returns@pharmacorp.com

Supporting Documents:
[Upload Images/Documents]

Refund Method:
○ Credit Note
○ Replace with new stock
○ Bank Transfer

[Create Return Request] [Print Return Form]
```

## 💡 Best Practices

### Medication Counseling

**Key Points to Cover:**

```
MEDICATION COUNSELING CHECKLIST

1. Medication Information:
   ☑ Name (brand and generic)
   ☑ Purpose/indication
   ☑ How it works

2. Administration:
   ☑ Dosage and frequency
   ☑ Best time to take
   ☑ With/without food
   ☑ Special instructions

3. Duration:
   ☑ Length of treatment
   ☑ Importance of completion
   ☑ What to do if miss a dose

4. Side Effects:
   ☑ Common side effects
   ☑ Serious side effects
   ☑ When to contact doctor

5. Precautions:
   ☑ Drug interactions
   ☑ Food/alcohol interactions
   ☑ Activity restrictions
   ☑ Pregnancy/breastfeeding

6. Storage:
   ☑ Storage conditions
   ☑ Expiry date
   ☑ Child safety

7. Follow-up:
   ☑ Next refill date
   ☑ Monitoring required
   ☑ Follow-up appointment

[Print Counseling Sheet]
```

### Quality Control

```
Daily Quality Checks:

Morning Routine:
☑ Check refrigerated medicines temperature (2-8°C)
☑ Review expiring medicines (next 30 days)
☑ Verify controlled substance log
☑ Check for low stock alerts
☑ Review pending prescriptions

During Operations:
☑ Verify all prescriptions before dispensing
☑ Double-check dosages
☑ Check for drug interactions
☑ Confirm patient allergies
☑ Ensure proper labeling

End of Day:
☑ Reconcile cash register
☑ Update stock records
☑ Secure controlled substances
☑ Clean work area
☑ Log any incidents

Weekly Tasks:
☑ Physical stock verification (random samples)
☑ Review slow-moving stock
☑ Check storage conditions
☑ Equipment maintenance
☑ Review pending orders
```

### Safety Protocols

```
PHARMACY SAFETY PROTOCOLS

Medication Safety:
├── Always verify "5 Rights":
│   1. Right Patient
│   2. Right Medicine
│   3. Right Dose
│   4. Right Route
│   5. Right Time
├── Double-check high-risk medications
├── Use tall-man lettering for look-alike drugs
└── Maintain separate storage for look-alike/sound-alike drugs

Controlled Substances:
├── Maintain perpetual inventory
├── Double-count on receipt and dispensing
├── Secure storage at all times
├── Dual verification for access
└── Regular audits

Infection Control:
├── Hand hygiene before/after each patient
├── Use gloves when handling medications
├── Clean work surfaces regularly
├── Proper disposal of expired medicines
└── Maintain clean room standards

Emergency Procedures:
├── Fire evacuation plan
├── Spillage procedures
├── Power failure protocol
├── Medical emergency response
└── Security incidents
```

### Documentation Standards

```
DOCUMENTATION BEST PRACTICES

Prescription Records:
✓ Legible and complete
✓ Date and time stamped
✓ Pharmacist signature/ID
✓ Patient counseling documented
✓ Any interventions noted

Stock Records:
✓ All movements recorded
✓ Batch numbers tracked
✓ Expiry dates monitored
✓ Suppliers documented
✓ Returns processed properly

Incident Reports:
✓ Medication errors
✓ Near misses
✓ Patient complaints
✓ Equipment failures
✓ Security issues

Retain for:
├── Prescriptions: 3 years
├── Controlled substances: 7 years
├── Financial records: 7 years
├── Incident reports: Permanent
└── Stock records: 3 years
```

## ⌨️ Keyboard Shortcuts

```
Quick Access:
Ctrl + I : Inventory
Ctrl + P : Pending Prescriptions
Ctrl + O : Orders
Ctrl + R : Reports
Ctrl + S : Stock Update
Ctrl + F : Find Medicine
Ctrl + N : New Medicine
Ctrl + H : Help

Navigation:
Alt + D : Dashboard
Alt + M : My Profile
Alt + L : Logout
Esc : Close Modal
```

## 🆘 Troubleshooting

### Common Issues

**Issue: Medicine Not Found in System**

```
Solution:
1. Check spelling and strength
2. Search by generic name
3. Check if marked as discontinued
4. Add new medicine if not exists
```

**Issue: Prescription Verification Failed**

```
Solution:
1. Verify doctor's credentials in system
2. Check prescription validity date
3. Contact doctor's office for confirmation
4. Flag for admin review if needed
```

**Issue: Stock Discrepancy**

```
Solution:
1. Perform physical count
2. Review stock movement history
3. Check for unreported usage
4. Adjust stock with proper documentation
5. Report to supervisor if significant variance
```

## 📚 Related Documentation

- [Medication Guidelines](Medication-Guidelines)
- [Stock Management Best Practices](Stock-Management-Guide)
- [Prescription Regulations](Prescription-Regulations)
- [FAQ](FAQ)

---

**Support:** it24102083@my.sliit.lk  
**Last Updated:** 2025-10-24 07:29:38 UTC