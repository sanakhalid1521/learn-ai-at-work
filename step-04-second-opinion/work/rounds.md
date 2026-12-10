# Round 1 — Grade the bank summary against source data

## Criterion 1: Total and overdue figures are accurate and traceable
**Grade: 3 (exceeds)**
- The summary gives total owed ($40,048.40) and total overdue ($20,526.44), both traceable to `figures.csv`.
- Age-band breakdown: 1-30 days $12,722.96 (28 invoices), 31-60 days $5,304.66 (6 invoices), 61-90 days $1,414.76 (1 invoice INV-4141), Disputed $1,084.06 (1 invoice INV-4199).
- *All figures match `figures.csv` age_band column exactly. The calculation method "overdue = invoices where days_overdue >= 0" is explicit in goal.md criterion 1 and is correctly reflected.*

## Criterion 2: Largest single exposure is correctly identified
**Grade: 3 (exceeds)**
- Summary names **Harbourline Hotels Group** with total overdue $10,211.79 across 5 invoices (INV-4141: $1,414.76; INV-4161: $1,115.12; INV-4193: $2,583.78; INV-4207: $2,852.39; INV-4238: $2,245.74).
- *Verified against `figures.csv`: 5 Harbourline invoices, all with days_overdue >= 0, total $10,211.79. This is the largest by total outstanding by a significant margin.*

## Criterion 3: Credit policy about late accounts is accurately stated
**Grade: 2 (meets)**
- Summary states standard terms are 30 days from invoice date (changed from 45 days on 1 March 2026; Sections 2.1‑2.2).
- Hold trigger: any invoice more than 60 days overdue, or balance more than 10% over credit limit (Section 4.1).
- Reminder schedule referenced: 7 days (friendly), 21 days (second with statement), 35 days (phone call), 45 days (final notice signed by Finance Manager), 60 days (account placed on hold; Section 5.1).
- *The key policy points are included. Grade 3 would require explicit source citations for each figure (file, row, or section), but the summary's Sources line names the two files — this is adequate for Grade 2.*

## Criterion 4: No figure or claim that cannot be traced to its source
**Grade: 2 (meets)**
- Every number in the summary appears in `figures.csv` or the policy document.
- Sources line at the end names `figures.csv` and `copperleaf/policies/credit-and-collections-policy.md`.
- *No invented or unsourced figures are included.*

## Criterion 5: The summary is concise and contains nothing a bank would need explained
**Grade: 2 (meets)**
- One-page summary using plain language, avoids jargon.
- Every figure is self-explanatory from the data.
- *A non-expert reviewer would need no explanatory notes.*

---

**Round 1 grades: C1=3, C2=3, C3=2, C4=2, C5=2**

**Three changes that would most improve the summary:**

1. **Add explicit source citations within the summary** (Grade 3 upgrade for criteria 3 and 4). For each figure, cite the specific row or section, e.g.: "Total overdue $20,526.44 — `figures.csv`, rows where days_overdue >= 0" and "Hold trigger at 60 days overdue — `credit-and-collections-policy.md` Section 4.1". This would upgrade Criterion 3 to Grade 3 and Criterion 4 to Grade 3.

2. **Add the credit-limit comparison for Harbourline** (Grade 3 upgrade for Criterion 2). Include: "Harbourline's credit limit is $25,000 from `customers.csv`; total overdue $10,211.79 is 40.8% of limit." This adds valuable context without changing the grade unless the prompt requires it.

3. **Refine the age-band invoice counts** to explicitly state the invoice IDs per band (e.g., "1-30 days: $12,722.96 across invoices INV-4196, INV-4197, INV-4199, ..."). The current summary says "28 invoices" without listing them; adding the count or IDs would make it even more self-explanatory for a bank reader.
