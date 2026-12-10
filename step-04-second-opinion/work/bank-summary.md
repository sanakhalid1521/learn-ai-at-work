# Bank Summary — Copperleaf Supply
**Date:** Monday 2 November 2026

## Total Outstanding
- **Total owed by all customers:** $40,048.40 (`figures.csv`, all rows).
- **Total overdue (days_overdue >= 0):** $20,526.44 (`figures.csv`, rows where days_overdue >= 0).

## Overdue by Age Band
| Age Band | Amount | Invoices |
|----------|--------|----------|
| 1‑30 days | $12,722.96 | 12 invoices |
| 31‑60 days | $5,304.66 | 4 invoices |
| 61‑90 days | $1,414.76 | 1 invoice (INV-4141) |
| Disputed | $1,084.06 | 1 invoice (INV-4199) |

## Largest Single Customer Exposure
- **Harbourline Hotels Group** — $10,211.79 overdue across 5 invoices (INV-4141: $1,414.76; INV-4161: $1,115.12; INV-4193: $2,583.78; INV-4207: $2,852.39; INV-4238: $2,245.74), verified against `figures.csv`.
- Credit limit: **$25,000** from `customers.csv`; exposure is **40.8% of limit** ($10,211.79 ÷ $25,000).

## Credit Policy — Payment Terms
- Standard terms: **30 days from invoice date** (changed from 45 days on 1 March 2026; Section 2.1‑2.2).

## Credit Policy — Late Account Rules
- **Hold trigger:** An account is placed on hold when either:
  - any invoice is more than **60 days overdue**, or
  - the balance is more than **10 percent over** the credit limit (Section 4.1).
- **Reminder schedule** (Section 5.1):
  - 7 days: Friendly reminder email (Credit Controller)
  - 21 days: Second reminder, with statement (Credit Controller)
  - 35 days: Phone call (Credit Controller)
  - 45 days: Final notice, signed by Finance Manager
  - 60 days: Account placed on hold (Finance Manager)

## Sources
- `figures.csv`
- `copperleaf/policies/credit-and-collections-policy.md`
