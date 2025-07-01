## MVP for iOS Personal Finance Tracker - Payra

### 1. MVP Objectives

- Deliver core value: seamless expense & income tracking, simple budgets, and essential goal management.
- Enable manual & CSV bank-statement import for transaction ingestion.
- Provide basic insights (monthly summary, category breakdown).
- Ensure a secure, performant SwiftUI app foundation.

### 2. Must-Have Features

1. **Onboarding & Setup**

   - Option: Create account with email/password or continue locally.
   - Enter monthly income and select default categories.

2. **Transaction CRUD**

   - **Add Transaction**: amount, date, merchant, category.
   - **Edit/Delete Transaction** from list.
   - **Recurring Expenses**: mark transaction as recurring with frequency.

3. **Bank-Statement Import**

   - Upload CSV via Files picker.
   - Parse CSV rows: date, description, amount.
   - Bulk-assign categories (with default rule engine).

4. **Dashboard & Reports**

   - **Home Screen**: show month-to-date spend vs. income.
   - **Category Breakdown**: pie-chart or bar view of spending by category.
   - **Transaction List**: filter by date range.

5. **Goals**

   - Create simple savings goal: name, target amount, deadline.
   - Display progress bar.

6. **Alerts & Reminders**

   - Schedule bill reminders for recurring transactions.
   - Push notification if >80% of budget spent.

7. **Security**

   - Local passcode / Face ID unlock.
   - Data stored securely in Core Data with encryption layer.

### 3. Data Model (Simplified)

| Entity          | Key Fields                                          |
| --------------- | --------------------------------------------------- |
| **Transaction** | id, date, amount, merchant, categoryId, isRecurring |
| **Category**    | id, name, budgetLimit (optional)                    |
| **Goal**        | id, name, targetAmount, deadline, currentAmount     |
| **Reminder**    | id, transactionId (nullable), date, type            |
| **User**        | id, email (optional), usesBiometry, settings        |

### 4. Screen & Flow Outline

1. **Onboarding**: Income setup → Category defaults
2. **Home Dashboard**
3. **Transaction List & Add Flow**
4. **Import Wizard**

   - File picker → Preview → Save

5. **Goals**
6. **Settings**: Security toggle, category management

### 5. Technical Stack & Architecture

- **Language/UI**: Swift 5 & SwiftUI
- **Persistence**: Core Data + CryptoKit for encryption
- **Parsing**: CSV.swift or SwiftCSV for CSV imports
- **Charts**: Swift Charts framework
- **Notifications**: UNUserNotificationCenter

---
