# Statements

**Primary field:** Id

Uploaded credit card and bank statements -- the origin point for some Transactions. Each record is one monthly statement from one account. Transactions are created from the CSV rows and linked back here. Field staff also link their statements here for reconciliation tracking.

## Fields

| Field | Type | Description |
|---|---|---|
| **Id** | formula | Auto-generated: Account Type + Period + Reconciler Name. Primary display identifier. |
| **Type** | singleSelect | The account or card this statement is from.<br>Options: CHASE CC · BOA VISA CC · BOA MASTERCARD CC · BOA Checking Account · CHASE Checking Account · BOFA Checking Account - 3275 · BOFA Checking Account - 3288 · Bank of America (Mastercard) · Bank of America (Visa) · Chase (Credit Card) · Chase Checking Account - 8298 · Chase Checking Account - 8538 · Airwallex · Debit · Paypal · Revolut · Transfer · Zambo · ZAMBO - Banco de Bogotá (Cuenta Corriente) · ZAMBO - Banco de Bogotá (Cuenta de Ahorros) · ZAMBO - Banco de Bogotá (Credit Card) |
| **Period** | singleSelect | Calendar month this statement covers (YYYY-M format, e.g. 2026-6).<br>Options: 2025-06 · 2025-07 · 2025-08 · 2025-09 · 2025-10 · 2025-11 · 2025-12 · 2026-1 · 2026-2 · 2026-3 · 2026-4 · 2026-5 · 2026-6 · 2026-7 · 2026-8 · 2026-9 · 2026-10 · 2026-11 · 2026-12 · 2027-1 · 2027-2 · 2027-3 · 2027-4 · 2027-5 · 2027-6 · 2027-7 · 2027-8 · 2027-9 · 2027-10 · 2027-11 · 2027-12 |
| **CSV** | multipleAttachments | The raw statement CSV file. Upload once -- the automation reads it to create Transaction records. |
| **Created** | createdTime | When this statement record was created. |
| **Expenses** | link → Transactions | Link to all transaction records created from this statement. |
| **Autonumber** | autoNumber | System auto-increment. Used in the Id formula. |
| **Field Staff Profiles** | link → Field Staff Profiles | The field staff member this statement belongs to, if it is a personal card/account reconciliation. Can be blank or manually updated through Airtable interfaces. |
| **Email (from Field Staff Profiles)** | lookup | Field staff email pulled from the linked Field Staff Profile. |
| **Reconciler Type** | lookup | Staff Type from the linked Field Staff Profile (Field Staff vs HQ). |
| **Reconciliation Visibility** | formula | Returns "HQ Related" or "Field Related" based on Reconciler Type. Controls which view the statement appears in. |
| **Reconciler Name** | lookup | Full name of the field staff member linked to this statement. |
| **# of Pending+Partial** | rollup | Count of linked Transactions with Status = Pending or Partial. When this reaches 0, the statement is fully reconciled. |
| **Status** | formula | Returns "Reconciled" when # of Pending+Partial = 0; otherwise "Pending". |
| **Record Id** | formula | Returns the Airtable Record ID. Used in the Softr reconciliation URL. |
| **Allocations** | link → Allocations | Allocations linked to transactions from this statement. |
| **CC Last 4 Digits** | singleLineText | Last four digits of the credit card, if applicable. Used to distinguish multiple cards on the same account. |

## Related tables

- **Transactions** -- created from this statement's CSV
- **Field Staff Profiles** -- the person whose card/account this statement covers
- **Allocations** -- expense splits from transactions within this statement

## Notes

- Upload the CSV once and let the automation create Transaction records. Do not manually create transactions from a statement.
- Status becomes "Reconciled" automatically when all transactions from this statement have been allocated through the SOFTR Recon App.
