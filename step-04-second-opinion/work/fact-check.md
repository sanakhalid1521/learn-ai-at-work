Fact-Check: step-04-second-opinion/work/bank-summary.md (corrected)

1. Total owed: $40,048.40 — VERIFIED: `figures.csv`, all rows, amount_open column sum
2. Total overdue (days_overdue >= 0): $20,526.44 — VERIFIED: `figures.csv`, rows where days_overdue >= 0, amount_open column sum
3. 1-30 days overdue amount: $12,722.96 — VERIFIED: `figures.csv`, 12 invoices with age_band = "1-30", amount_open column sum
4. 1-30 days overdue count: 12 invoices — VERIFIED: `figures.csv`, 12 rows where age_band = "1-30"
5. 31-60 days overdue amount: $5,304.66 — VERIFIED: `figures.csv`, 4 invoices with age_band = "31-60", amount_open column sum
6. 31-60 days overdue count: 4 invoices — VERIFIED: `figures.csv`, 4 rows where age_band = "31-60"
7. 61-90 days overdue amount: $1,414.76 — VERIFIED: `figures.csv`, 1 invoice (INV-4141) with age_band = "61-90", amount_open column sum
8. 61-90 days overdue count: 1 invoice — VERIFIED: `figures.csv`, 1 row where age_band = "61-90"
9. Disputed amount: $1,084.06 — VERIFIED: `figures.csv`, 1 invoice (INV-4199) with age_band = "Disputed", amount_open column sum
10. Disputed count: 1 invoice — VERIFIED: `figures.csv`, 1 row where age_band = "Disputed"
11. Harbourline Hotels Group — $10,211.79 overdue across 5 invoices — VERIFIED: `figures.csv`, 5 rows where customer = "Harbourline Hotels Group" and days_overdue >= 0
12. INV-4141: $1,414.76, 72 days overdue — VERIFIED: `figures.csv`, row 2, invoice_no = INV-4141
13. INV-4161: $1,115.12, 58 days overdue — VERIFIED: `figures.csv`, row 3, invoice_no = INV-4161
14. INV-4193: $2,583.78, 38 days overdue — VERIFIED: `figures.csv`, row 4, invoice_no = INV-4193
15. INV-4207: $2,852.39, 29 days overdue — VERIFIED: `figures.csv`, row 9, invoice_no = INV-4207
16. INV-4238: $2,245.74, 5 days overdue — VERIFIED: `figures.csv`, row 17, invoice_no = INV-4238
17. Credit limit: $25,000 — VERIFIED: `customers.csv`, row 2, customer_id = C001, credit_limit = 25000
18. Exposure as percentage of credit limit: 40.8% — VERIFIED: ($10,211.79 ÷ $25,000) × 100 = 40.8472%, rounded to 40.8%
19. Standard payment terms: 30 days from invoice date — VERIFIED: `credit-and-collections-policy.md`, Section 2.1
20. Terms changed from 45 to 30 days on 1 March 2026 — VERIFIED: `credit-and-collections-policy.md`, Section 2.2
21. Hold trigger: any invoice more than 60 days overdue — VERIFIED: `credit-and-collections-policy.md`, Section 4.1
22. Hold trigger: balance more than 10 percent over credit limit — VERIFIED: `credit-and-collections-policy.md`, Section 4.1
23. Reminder schedule: 7 days — friendly reminder email — VERIFIED: `credit-and-collections-policy.md`, Section 5.1
24. Reminder schedule: 21 days — second reminder with statement — VERIFIED: `credit-and-collections-policy.md`, Section 5.1
25. Reminder schedule: 35 days — phone call — VERIFIED: `credit-and-collections-policy.md`, Section 5.1
26. Reminder schedule: 45 days — final notice signed by Finance Manager — VERIFIED: `credit-and-collections-policy.md`, Section 5.1
27. Reminder schedule: 60 days — account placed on hold — VERIFIED: `credit-and-collections-policy.md`, Section 5.1

Checked by ,