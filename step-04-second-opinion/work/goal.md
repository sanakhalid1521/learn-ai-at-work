# Goal and Grading Guide

**Goal:** A one-page summary of what Copperleaf's customers owe, for the bank, as of Monday 2 November 2026. The summary must give the total owed and how much is overdue by age band, name the largest single exposure, and state what the credit policy does about late accounts — all true to the figures in `figures.csv` and the policy in `copperleaf/policies/credit-and-collections-policy.md`. The summary must contain nothing a bank would need explained.

**Grading criteria (each graded 1 = not yet, 2 = meets, or 3 = exceeds):**

1. **Total and overdue figures are accurate and traceable** — the summary gives the total owed ($40,048.40) and the total overdue ($20,526.44), with amounts broken down by age band (1-30: $12,722.96; 31-60: $5,304.66; 61-90: $1,414.76; Disputed: $1,084.06). Each figure can be traced back to `figures.csv`. *Grade 3: also shows the calculation method (e.g., "overdue = invoices where days_overdue >= 0") and states the exact filter used*.

2. **Largest single exposure is correctly identified** — the summary names **Harbourline Hotels Group** with a total overdue balance of **$10,211.79** across five overdue invoices (INV-4141: $1,414.76; INV-4161: $1,115.12; INV-4193: $2,583.78; INV-4207: $2,852.39; INV-4238: $2,245.74), verified against `figures.csv`. *Grade 2: the correct customer and total overdue are named. Grade 3: the customer's total overdue balance is compared to its credit limit ($25,000 from `customers.csv`) and found within limit (40.8% of limit), or noted as over limit if applicable*.

3. **Credit policy about late accounts is accurately stated** — the summary states that standard payment terms are **30 days from invoice date** (changed from 45 days on 1 March 2026, per Section 2.1–2.2), and that accounts are placed **on hold** when either: any invoice is more than **60 days overdue**, or the balance is more than **10 percent over** the credit limit (per Section 4.1). *Grade 2: the key policy points (terms and hold triggers) are included. Grade 3: the reminder schedule from Section 5.1 is also referenced — 7 days (friendly reminder), 21 days (second reminder with statement), 35 days (phone call), 45 days (final notice signed by Finance Manager), 60 days (account placed on hold).*

4. **No figure or claim that cannot be traced to its source** — every number in the summary appears in `figures.csv` or the policy document. No invented or unsourced figures are included. *Grade 2: all figures are traced. Grade 3: each figure in the fact-check list has an explicit source citation (file, row, or section).*

5. **The summary is concise and contains nothing a bank would need explained** — the one-page summary uses plain language, avoids jargon, and every figure is self-explanatory from the data. *Grade 2: the summary is one page and readable. Grade 3: the summary has been reviewed by a non-expert and confirmed to need no explanatory notes.*

**How each grade is determined:**
- **1 (not yet):** The criterion is partially met or not met at all; key figures are missing, incorrect, or untraceable.
- **2 (meets):** The criterion is fully satisfied; all required elements are present and correct, and all figures can be traced to their sources.
- **3 (exceeds):** The criterion is met with extra value; e.g., additional useful context is provided, the reasoning for each figure is explained, or the summary has been validated by a second party.