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
│ Pharmacist Dashboard                     │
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
│ Inventory Overview                       │
├─────────────────────────────────────────┤
│ Total Medicines: 245                    │
│ In Stock: 220                           │
│ Low Stock (<10): 12                     │
│ Out of Stock: 13                        │
│ Expiring Soon (30 days): 8             │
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
│ Patient: John Smith                      │
│ Doctor: Dr. Sarah Wilson                 │
│ Medicines: 2 items                       │
│ Priority: Normal                         │
│ [Process] [View Details]                 │
├─────────────────────────────────────────┤
│ RX-2025-1024-002                        │
│ Patient: Mary Johnson                    │
│ Doctor: Dr. Michael Chen                 │
│ Medicines: 3 items                       │
│ Priority: Urgent                         │
│ [Process] [View Details]                 │
└─────────────────────────────────────────┘
```

#### Recent Orders

```
┌─────────────────────────────────────────┐
│ Today's Orders                          │
├─────────────────────────────────────────┤
│ #ORD-001 | John Smith    | $45.50      │
│ #ORD-002 | Sarah Lee     | $32.00      │
│ #ORD-003 | Mike Brown    | $78.25      │
│                                         │
│ Total: 23 orders | Revenue: $1,245.50  │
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
┌─────────────────────────────────────────────────────────┐
│ Search: [__________] 🔍  Filter: [All ▼]  Sort: [Name ▼]│
├─────────────────────────────────────────────────────────┤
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

Showing 1-10 of 245 |
