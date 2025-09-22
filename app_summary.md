# Personal Finance App (Laravel + Vue)

## Vision

Record transactions super fast, track cash flow across wallets (cash/e-wallet/bank), and control expenses with budgets + alerts—everything neatly summarized from daily → yearly.

## Target Users

You (individual) who want to:

-   Track income/expenses across multiple wallets/accounts (Cash, BCA, DANA, GoPay, OVO, etc.).
-   Stay disciplined with category budgets and monthly bills.
-   Identify spending trends & patterns over time.

---

## User Flow (E2E)

1. **Registration/Login**
   Email + password (optional: Google/Apple OAuth in the future). Auth via Laravel Sanctum.

2. **Onboarding & Initial Data**
   Create wallets/accounts (with opening balance) → activate preset categories (Food, Transport, Bills, Salary, etc.).

3. **Quick Add Transaction**
   One-screen form (<10 seconds): amount, type (income/expense), category, wallet/account, date, note, optional receipt attachment.

4. **Dashboard**

    - Total & per-account balance
    - Monthly cashflow (in vs out)
    - Top 5 expense categories
    - Trend chart (30-day / current month)
    - Latest 5 transactions
    - Calendar: due bills & recurring transactions

5. **Reports (Day/Week/Month/Year)**
   Income vs expense summary, net cashflow, period comparison, category pie chart, bar/line trend chart. Export CSV/XLSX (PDF optional).

6. **Budgets & Alerts**
   Set category/account/monthly limits → notify at 80% & 100%.

7. **Recurring & Bill Reminders**
   Salary/rent/subscriptions → auto-post based on frequency; reminders for due bills.

8. **Reconciliation & Audit**
   Adjust balances, transaction logs (who/what/when).

9. **Backup/Restore**
   Export/Import CSV (standard template).

---

## Core Features (MVP)

-   Authentication + Profile (currency, timezone, dark mode).
-   Multi-wallet/account: opening balance, transfers (double-entry linked).
-   Income/expense categories (optional hierarchy, color/icon).
-   Transaction CRUD + receipt attachment.
-   Aggregate reports: daily/weekly/monthly/yearly (in/out, net cashflow, daily average, trends).
-   Category/account budgets + alerts (80%/100%).
-   Recurring transactions & bill reminders (daily/weekly/monthly).
-   CSV/XLSX export & import.
-   Advanced filtering & search (date, category, wallet, amount, text).
-   Accessibility (keyboard-first) & responsive mobile UI.

### Nice-to-Have (Phase 2)

-   Transaction tags (e.g., “business”, “personal”), location data.
-   Saving goals (target amount + progress).
-   Auto-categorization rules (based on description/amount).
-   Multi-currency per account + manual FX conversion.
-   Receipt OCR → auto-fill amount & date.

---

## Key Calculations

-   **Wallet balance** = opening balance + Σ income – Σ expense – Σ transfers out + Σ transfers in.
-   **Net cashflow (period)** = Σ income – Σ expense.
-   **Avg. daily (monthly)** = total monthly expense ÷ days elapsed.
-   **Savings rate** = (income – expense) ÷ income.
-   **Budget progress** = category actual ÷ limit.
-   **Transfers**: must always be paired (debit & credit) to keep global balance consistent.

---

## Data Model (Simplified)

-   **users**: id, name, email, currency, timezone
-   **wallets**: id, user_id, name, type(enum: cash/bank/ewallet), balance_opening
-   **categories**: id, user_id, name, type(enum: income/expense), color, icon, parent_id?
-   **transactions**: id, user_id, wallet_id, category_id?, type(enum: income/expense/transfer), amount(decimal), date, note, attachment_url, transfer_pair_id?
-   **budgets**: id, user_id, period(YYYY-MM), category_id?, wallet_id?, limit_amount
-   **recurrings**: id, user_id, template_transaction_id, frequency(enum: daily/weekly/monthly), next_run_at, end_at?
-   **bills**: id, user_id, name, amount, due_date, repeat_rule?, status(enum: upcoming/paid/overdue)
-   **audit_logs**: id, user_id, entity, entity_id, action, diff(json), created_at

Key indexes: (user_id, date), wallet_id, category_id, type.

---

## API Surface (Examples)

-   `POST /auth/register|login|logout`
-   `GET /me`
-   `GET/POST/PATCH/DELETE /wallets`
-   `GET/POST/PATCH/DELETE /categories`
-   `GET/POST/PATCH/DELETE /transactions?date_from&date_to&wallet_id&category_id&type&q`
-   `POST /transactions/transfer`
-   `GET /reports/summary?granularity=day|week|month|year`
-   `GET /reports/category-breakdown?period=YYYY-MM`
-   `GET/POST /budgets` + `GET /budgets/progress?period=YYYY-MM`
-   `GET/POST /recurrings` + `POST /recurrings/run-due`
-   `GET/POST /bills` + `GET /bills/upcoming`
-   `POST /import` / `GET /export`

---

## Main UI

-   **Dashboard**: Total Balance card, Monthly Net Cashflow, Budget Progress (color chips: green/yellow/red), 30-day trend chart, calendar of bills/recurring, Latest 5 transactions.
-   **Transactions**: table + filters, “+ Quick Add” modal, CSV import, receipt upload.
-   **Reports**: tabs (Daily | Weekly | Monthly | Yearly), line/bar charts, category pie, comparison tables.
-   **Budgets**: list of budgets with colored progress bars, quick-edit limits.
-   **Wallets**: account cards + transfer action.
-   **Reminders**: upcoming bills & recurring list.

---

## Technical Architecture

-   **Backend**: Laravel 11 (REST API), Sanctum (auth), FormRequest validation, Policies, Jobs + Scheduler (queues) for recurring & reminders, Laravel-Excel (CSV/XLSX), Local/S3 storage.
-   **Frontend**: Vue 3 + Pinia + Vue Router, Tailwind CSS, Chart.js/Recharts for charts, Headless UI/PrimeVue for components.
-   **Database**: MySQL/PostgreSQL.
-   **Observability**: Laravel Telescope/Log viewer; Sentry (optional).
-   **Security**: Rate limiting, CSRF (if SSR), file upload validation (size/type), soft-delete.

---

## Acceptance Criteria (MVP)

-   Quick Add transaction in <10 seconds; dashboard & balance update real-time.
-   Daily/weekly/monthly/yearly reports match transaction data exactly.
-   Budget status: OK (<80%), Warning (≥80%), Exceeded (>100%), shown on dashboard.
-   Account transfers do not affect global balance.
-   Recurring auto-posts based on schedule; bills appear in Calendar & Upcoming.
-   Export CSV respects active filters; Import CSV requires at least: date, amount, type, category, wallet.

---

## Success KPIs

-   Day-7 retention ≥ 35%
-   ≥ 60% transactions logged via Quick Add
-   ≥ 80% users activate at least 1 budget
-   Import error rate < 3%

---

## Roadmap (First 3 Sprints)

-   **M1 (Foundation)**: Auth & Profile, Wallets, Categories, Transaction CRUD, Basic Dashboard, Monthly Report, CSV Export.
-   **M2 (Controls)**: Daily/Weekly/Yearly Reports, Budgets + Alerts, CSV/XLSX Import, Account Transfers, Bill Calendar.
-   **M3 (Automation)**: Recurring + Bill reminders (scheduler), Reconciliation & Audit Log, Enhanced filtering & search.

---

## Backlog (Sample Priority User Stories)

-   **US-01**: As a user, I can create wallets with opening balances so total balance is accurate.
-   **US-02**: I can Quick Add income/expense from the dashboard in <10 seconds.
-   **US-03**: I can transfer between wallets; global balance remains unchanged.
-   **US-04**: I see monthly cashflow and latest 5 transactions on dashboard.
-   **US-05**: I see reports (day/week/month/year) with trend & category charts.
-   **US-06**: I can set category budgets and receive alerts at 80%/100%.
-   **US-07**: I can set recurring transactions (salary, rent) & bill reminders (internet, electricity).
-   **US-08**: I can export/import CSV for backup & migration.
-   **US-09**: I can upload receipts for transactions and view them later.
-   **US-10**: I can filter transactions by date, category, wallet, amount, and keyword.

---

## Indonesia Presets (Ready-to-Use)

-   **Default Wallets**: Cash, BCA, BRI, Mandiri, DANA, GoPay, OVO.
-   **Income Categories**: Salary, Bonus, Sales, Other.
-   **Expense Categories**: Food & Drinks, Transport, Shopping, Bills (Electricity/Internet), Entertainment, Health, Education, Donation.

---

## Important Edge Cases

-   **Backdated transactions** update historical balances & period reports.
-   **Wallet deletion** blocked if transactions exist; offer migration option.
-   **Category changes** don’t erase history; reports follow current categories (with audit log).
-   **Import**: auto-map categories/wallets; unknowns default to \[Uncategorized] and reported.
