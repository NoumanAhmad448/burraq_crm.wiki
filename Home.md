# Dashboard Keys and Application Logic

This document explains the meaning and calculation logic behind each key on the CRM dashboard.

## Inquiry Due Date Logic
status must be follow_up and due_date must be in the past
---
## Total income (this month)
it is the sum of total payment this month and total pending payment this month

## 1. Total Students

**Definition:**
The total number of **active students** in the CRM system.

**Logic:**

* Counts only students marked as active in the CRM.
* Represents the total number of students currently enrolled in courses.

---

## 2. Students (This Month)

**Definition:**
The number of **active students enrolled in the current month**.

**Logic:**

* Counts active students whose enrollment date falls within the current month.
* Shows how many new students joined in the current month.

---

## 3. Total Overdue Students

**Definition:**
The total number of students who have **overdue courses**.

**Logic:**

* A course is considered overdue if its due date is before today.
* Only active enrollments are counted.
* Indicates students who need immediate follow-up for overdue payments.

---

## 4. Total Pending Students

**Definition:**
The total number of students whose **course payments are not fully received**.

**Logic:**

* Compares the total payment received against the total course fee.
* Students are considered pending if they have outstanding balances.
* Helps track students who still owe payment for their courses.

