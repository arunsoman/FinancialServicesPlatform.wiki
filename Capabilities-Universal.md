# Capabilities – Universal (§3–§5)

Source: MiSME Master Product Blueprint v1.0, Sections 3–5

These capabilities are common across all organisation business personas and individual customers, subject to eligibility and local financial regulations. Every blueprint starts with a subset of these.

## §3 Central Back-Office Management

### 3.1 Organisation Onboarding (17 items)
1. Create organisation profile
2. Business legal name and trading name
3. Business registration number
4. Tax identification number
5. Country and operating jurisdiction
6. Registered and operating addresses
7. Business contact details
8. Business nature and industry classification
9. Primary business persona
10. Additional business activities
11. Ownership and beneficial ownership information
12. Directors, partners and authorised signatories
13. Business registration documents
14. KYB verification
15. Risk classification
16. Approval and activation workflow
17. Organisation status and lifecycle management

### 3.2 Persona Configuration (12 items)
The back office should allow an administrator to:
1. Assign a primary business persona
2. Assign multiple business personas
3. Activate or deactivate modules
4. Configure feature-level permissions
5. Configure country-specific capabilities
6. Configure currency and tax settings
7. Set transaction limits
8. Configure payment instruments
9. Enable financial services
10. Configure approval workflows
11. Set subscription and pricing plans
12. Configure branches and locations

### 3.3 Organisation Lifecycle (9 states)
1. Application submitted
2. Verification pending
3. Additional documents requested
4. Under review
5. Approved
6. Active
7. Temporarily suspended
8. Restricted
9. Closed

### 3.4 User & Access Administration (12 roles)
1. Organisation administrator
2. Business owner
3. Finance manager
4. Accountant
5. Sales manager
6. Sales executive
7. Cashier
8. Collection agent
9. Procurement officer
10. HR/payroll manager
11. Branch manager
12. Auditor / read-only user

> Support configurable role-based access control, permissions, transaction limits and maker-checker-authoriser workflows.

---

## §4 Universal Financial Services

### 4.1 Bank Account Connectivity (14 items)
1. Link existing bank accounts
2. Multiple bank account registration
3. Bank account ownership verification
4. Bank account verification status
5. Balance enquiry
6. Available and current balance display
7. Bank transaction history
8. Bank statement retrieval
9. Bank account aggregation
10. Primary settlement account designation
11. Business and personal account mapping with appropriate permissions
12. Bank account disconnection
13. Transaction matching and reconciliation
14. Bank account access management

> Support two distinct integration capabilities: (1) Account information access through supported open banking or bank connectivity interfaces (AIS); (2) Payment initiation through authorised banking and payment interfaces (PIS).

### 4.2 Wallet & Financial Account Management (18 items)
1. Business wallet/account management
2. Individual wallet/account management
3. Multiple wallet support
4. Available and ledger balance
5. Blocked balance
6. Wallet funding
7. Wallet withdrawal
8. Wallet-to-wallet transfers
9. Wallet-to-bank transfers
10. Bank-to-wallet transfers
11. Internal account transfers
12. Business-to-business transfers
13. Account statements
14. Mini statements
15. Transaction history
16. Beneficiary management
17. Transaction limits
18. Account freeze and unfreeze workflows
19. Transaction reference management

> Wallet issuance and custody must be provided by the appropriately authorised PSP/EMI or financial partner.

### 4.3 Money Transfers (18 items)
1. Person-to-person transfers
2. Business-to-business transfers
3. Domestic bank transfers
4. International remittances
5. Mobile money transfers
6. Wallet transfers
7. Bulk transfers
8. Scheduled transfers
9. Recurring transfers
10. Beneficiary registration
11. Favourite beneficiaries
12. Transfer templates
13. Transfer confirmation
14. Transaction status tracking
15. Failed transfer handling
16. Reversals and refunds
17. Transfer receipts
18. Transfer history

### 4.4 Payment Acceptance (14 items)
1. QR-based payments
2. Dynamic QR codes
3. Static merchant QR codes
4. Payment links
5. Merchant payment requests
6. Wallet payments
7. Bank transfers
8. Mobile money payments
9. Card payments through supported gateways
10. Cash transaction recording
11. Contactless payments where supported
12. Payment confirmation
13. Digital receipts
14. Refund initiation
15. Payment dispute management

### 4.5 Bill Payments & Utility Services (40 items)

**Utilities:** Electricity; Water; Gas; Internet and broadband; Landline and postpaid mobile bills; Television and subscription services

**Telecom:** Prepaid mobile recharge; Postpaid mobile payments; Data bundle purchases; Airtime transfers where supported

**Government and public services:** Municipal payments; Property taxes; Government fees; Business licences and permits; Vehicle registration fees; Road taxes; Customs and duty payments where supported

**Financial obligations:** Loan repayments; EMI repayments; Credit card bill payments; Insurance premium payments; School and university fees; Rent payments; Subscription payments

**Bill payment functionality:** Biller directory; Biller search and categorisation; Biller registration; Customer reference/account number; Bill enquiry; Outstanding amount retrieval; Fixed and variable bill payments; Partial payments where supported; Scheduled payments; Recurring payments; Payment confirmation; Digital receipts; Payment history; Failed transaction handling; Refund and reversal tracking; Favourite billers; Bill payment reminders

> Biller availability should be configurable by country and service provider.

### 4.6 Beneficiary Management (13 items)
1. Add beneficiary
2. Individual beneficiary
3. Business beneficiary
4. Bank account beneficiary
5. Wallet beneficiary
6. Mobile money beneficiary
7. Beneficiary verification
8. Beneficiary approval
9. Beneficiary groups
10. Bulk beneficiary upload
11. Beneficiary modification
12. Beneficiary deletion
13. Beneficiary transaction history

### 4.7 Cards & Payment Instruments (10 items)
> Where supported through partners:
1. Virtual card management
2. Physical prepaid/debit card management
3. Card activation
4. Card blocking
5. Card transaction history
6. Card limits
7. Card PIN management through authorised channels
8. Card-to-wallet funding
9. Card-based payments
10. Card replacement requests

---

## §5 Common Business Management Modules

### 5.1 Customer Management (13 items)
1. Customer registration
2. Individual and business customer profiles
3. Customer KYC/KYB status
4. Contact details
5. Multiple addresses
6. Tax identification
7. Customer categorisation
8. Customer groups
9. Customer credit limits
10. Payment terms
11. Customer ledger
12. Customer transaction history
13. Customer statements
14. Customer relationship history

### 5.2 Supplier Management (12 items)
1. Supplier registration
2. Supplier verification
3. Supplier categories
4. Bank and wallet details
5. Supplier contact information
6. Supplier payment terms
7. Supplier invoices
8. Supplier outstanding balances
9. Supplier ledger
10. Payment history
11. Supplier statements
12. Supplier performance information

### 5.3 Invoicing & Billing (26 items)
1. Standard sales invoice
2. Commercial invoice
3. Proforma invoice
4. Export invoice
5. Tax invoice
6. Credit note
7. Debit note
8. Advance invoice
9. Recurring invoice
10. Invoice numbering
11. Multiple currencies
12. Configurable tax calculations
13. VAT/GST/sales tax support
14. Withholding tax support
15. HSN/HS code and product classification
16. Customer-specific pricing
17. Discounts and additional charges
18. Freight and insurance charges
19. Payment terms and due dates
20. Invoice PDF generation
21. Email/SMS/WhatsApp distribution
22. Payment links and QR codes
23. Partial payments
24. Invoice cancellation and adjustment
25. Invoice status tracking
26. Invoice reminders
27. E-invoice integrations where applicable

### 5.4 Digital Khata & Credit Ledger (17 items)
1. Create customer credit accounts
2. Record credit sales
3. Record credit purchases
4. Record repayments
5. Partial repayment
6. Running outstanding balance
7. Customer-wise credit limit
8. Supplier-wise outstanding
9. Due dates
10. Credit period
11. Automatic reminders
12. Payment links
13. QR-based repayment
14. Disputed transaction tracking
15. Credit ageing reports
16. Historical ledger
17. Exportable statements

> The Khata module should distinguish between a business-recorded trade credit and an actual regulated loan. It should not automatically imply that MiSME is providing credit.

### 5.5 Expense Management (17 items)
1. Record business expenses
2. Expense categories
3. Cash expenses
4. Bank expenses
5. Wallet expenses
6. Employee expense claims
7. Travel expenses
8. Fuel expenses
9. Rent
10. Utilities
11. Maintenance
12. Procurement expenses
13. Expense attachments and receipts
14. Approval workflow
15. Recurring expenses
16. Expense reports
17. Budget versus actual tracking

### 5.6 Cashbook & Financial Records (11 items)
1. Opening balance
2. Cash receipts
3. Cash payments
4. Cash deposits
5. Cash withdrawals
6. Daily cashbook
7. Closing balance
8. Cash reconciliation
9. Petty cash
10. Branch-wise cashbook
11. Digital versus cash transaction summary

### 5.7 Business Accounting (14 items)
> Provide an optional lightweight accounting capability.
1. Chart of accounts
2. General ledger
3. Accounts receivable
4. Accounts payable
5. Income and expense classification
6. Journal entries
7. Trial balance
8. Profit and loss statement
9. Balance sheet
10. Cash flow statement
11. Tax reports
12. Accounting period management
13. Financial year closing
14. Accounting exports and integrations

> Advanced statutory accounting can be an optional extension rather than a mandatory V1 requirement.

---

## Universal Capability Totals

| Section | Items |
|---------|-------|
| §3.1 Organisation Onboarding | 17 |
| §3.2 Persona Configuration | 12 |
| §3.3 Organisation Lifecycle | 9 |
| §3.4 User & Access Administration | 12 |
| §4.1 Bank Account Connectivity | 14 |
| §4.2 Wallet & Financial Account Management | 18 |
| §4.3 Money Transfers | 18 |
| §4.4 Payment Acceptance | 14 |
| §4.5 Bill Payments & Utility Services | 40 |
| §4.6 Beneficiary Management | 13 |
| §4.7 Cards & Payment Instruments | 10 |
| §5.1 Customer Management | 13 |
| §5.2 Supplier Management | 12 |
| §5.3 Invoicing & Billing | 26 |
| §5.4 Digital Khata & Credit Ledger | 17 |
| §5.5 Expense Management | 17 |
| §5.6 Cashbook & Financial Records | 11 |
| §5.7 Business Accounting | 14 |
| **Universal Subtotal** | **286** |