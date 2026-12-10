# Independent ChatGPT Review

## Point 1 — Incorrect invoice counts
Quote: "1-30 days | $12,722.96 | 28 invoices" and "31-60 days | $5,304.66 | 6 invoices".

The amounts are correct, but the counts are wrong.
Verified directly against figures.csv:
- 1-30 days: 12 invoices, not 28.
- 31-60 days: 4 invoices, not 6.
- 61-90 days: 1 invoice, correct.
- Disputed: 1 invoice, correct.

Status: Accepted — correct the two invoice counts.

## Point 2 — Harbourline credit limit
The summary states a $25,000 credit limit and $10,211.79 exposure (40.8% of limit).

Verified against customers.csv and figures.csv. The calculation is approximately 40.85%, correctly rounded to 40.8%.

Status: Checked, not a problem.

## Point 3 — Total and overdue amounts
Total outstanding: $40,048.40.
Total overdue: $20,526.44.
Age-band amounts also add up to $20,526.44.

These figures match the provided figures.csv data.

Status: Checked, not a problem.

## Point 4 — Credit policy claims
Payment terms, hold triggers and reminder schedule were checked against policy sections 2.1-2.2, 4.1 and 5.1. They are accurately represented.

Status: Checked, not a problem.

Do not edit bank-summary.md. Do not commit or push.