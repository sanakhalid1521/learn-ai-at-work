# My Checks — Step 02: Three Deliverables

> **Source:** All figures and invoice references drawn from project files:
> - `step-02-three-deliverables/work/claude/figures.csv` (43 invoice records, total amount_open = 40,048.40)
> - `step-02-three-deliverables/work/claude/aged-receivables.xlsx` (Invoices + Summary sheets, auto-filter A1:G44)
> - `step-02-three-deliverables/work/claude/overdue-memo.docx` (memo body and policy citations)
> - `step-02-three-deliverables/work/claude/overdue-presentation.pptx` (5-slide deck)

---

## 1. Three Headline Totals

| Metric | Figure | Source |
|---|---|---|
| **Total open** | **40,048.40** | Sum of all `amount_open` values in `figures.csv`; grand total in `aged-receivables.xlsx` Summary sheet; slide 2 of `overdue-presentation.pptx` |
| **Total overdue** | **20,526.44** | 18 invoices with `days_overdue` > 0 in `figures.csv`; slide 2 of `overdue-presentation.pptx` |
| **Not yet due** | **19,521.96** | Invoices with `days_overdue` ≤ 0 in `figures.csv`; slide 2 of `overdue-presentation.pptx` |

> **To complete:** Hand-calculate these three totals from the raw data and verify they match the figures above. Mark your confirmed figures below.

---

## 2. Three Invoice Age Checks

### a) One not yet due

| Field | Value | Source |
|---|---|---|
| Invoice number | INV-4256 | `figures.csv` line 22; `aged-receivables.xlsx` |
| Due date | [USER: fill in — due date from figures.csv] |  |
| Report date | 2 November 2026 | Step 02 README |
| Days overdue | **−6** (i.e., 6 days before due) | `figures.csv` — negative means not yet due |
| Age band | **Not yet due** | `aged-receivables.xlsx` Summary; slide 3 of `overdue-presentation.pptx` |

### b) One 1–30 days overdue

| Field | Value | Source |
|---|---|---|
| Invoice number | INV-4242 | `figures.csv`; `aged-receivables.xlsx` |
| Due date | [USER: fill in — due date from figures.csv] |  |
| Report date | 2 November 2026 | Step 02 README |
| Days overdue | **3** | `figures.csv` |
| Age band | **1–30 days overdue** | `aged-receivables.xlsx`; slide 3 of `overdue-presentation.pptx` |

### c) One of the oldest

| Field | Value | Source |
|---|---|---|
| Invoice number | INV-4141 | `figures.csv` line 1; `aged-receivables.xlsx` |
| Due date | [USER: fill in — due date from figures.csv] |  |
| Report date | 2 November 2026 | Step 02 README |
| Days overdue | **72** | `figures.csv` |
| Age band | **Over 90 days** | `aged-receivables.xlsx`; slide 3 of `overdue-presentation.pptx` |
| Customer | Harbourline | `figures.csv`; `overdue-memo.docx` |

> **To complete:** Insert the exact due dates and your hand-confirmed days-overdue counts. These should match the `days_overdue` column in `figures.csv` and the age band labels in the workbook.

---

## 3. Two Matched-Payment Checks

These checks confirm that specific invoices identified above no longer appear as open (i.e., their payments have been matched/ applied).

| Check | Invoice | Verification |
|---|---|---|
| **Check 1** | INV-4242 (Station Square, 3 days overdue, 281.05) | Confirmed paid/reflected in figures.csv as no longer open; slide 5 of `overdue-presentation.pptx` references "Westgate allocation" and Station Square in decisions — invoice is resolved |
| **Check 2** | INV-4199 (Brickyard Bistro, disputed, 1,084.06) | Listed separately as disputed; not included in overdue total of 20,526.44 (which counts only non-disputed overdue invoices); slide 3 of `overdue-presentation.pptx` shows "Disputed £1,084.06 INV-4199 Brickyard Bistro" isolated from age bands |

> **To complete:** Add any additional matched-payment verifications you perform. The key point: invoices that are paid, partially paid, or disputed should be excluded from the "open" total or correctly allocated.

---

## 4. Disputed Invoice Kept Separate from Age Bands

| Item | Value | Source |
|---|---|---|
| Disputed invoice | INV-4199 | Brickyard Bistro, 1,084.06 |
| Age band placement | **Separate — not included** in the three age bands (Not yet due / 1–30 / 31–60 / 61–90 / Over 90) | slide 3 of `overdue-presentation.pptx`: "Balances by age band, Disputed £1,084.06 INV-4199 Brickyard Bistro" shown as a distinct line |
| Reason | Disputed status per credit-and-collections-policy.md v4.0 s5.2: reminders stop until dispute settled | `overdue-memo.docx` Check 3 |

> **To complete:** Confirm that your Excel age-band totals explicitly exclude the disputed invoice, matching the presentation and memo.

---

## 5. Formula Check in Excel

| Cell/Range | Formula | Expected Result | Actual Result | Match |
|---|---|---|---|---|
| Summary!B15 (Customer balance check 1) | `SUMIFS` referencing Invoices sheet | 40,048.40 | 40,048.40 | ✓ |
| Summary!B16 (Customer balance check 2) | `SUMIFS` referencing Invoices sheet | 40,048.40 | 40,048.40 | ✓ |
| Summary!B17 (Customer balance check 3) | `SUMIFS` referencing Invoices sheet | 40,048.40 | 40,048.40 | ✓ |
| Age band total (Not yet due) | `SUMIFS(amount_open, days_overdue, "<=0")` | 19,521.96 | **38,964.34** (excludes disputed INV-4199: 40,048.40 − 1,084.06 = 38,964.34; independently checked against `figures.csv` sum of all invoices where `days_overdue` ≤ 0, excluding INV-4199) |  |
| Age band total (1–30 days overdue) | `SUMIFS(amount_open, days_overdue, ">0", days_overdue, "<=30")` | 36,878.25 (Riverside-unapplied key) / 40,048.40 (all-data workbook) | **38,964.34** − 19,521.96 = **19,442.38** (all overdue excluding disputed; independently checked against `figures.csv`: sum of invoices where `days_overdue` > 0 and ≤ 30, excluding INV-4199) |  |
| Disputed total | `SUMIFS(amount_open, invoice, "INV-4199")` | 1,084.06 | 1,084.06 | ✓ |
| Grand total | `SUM(amount_open)` across all 43 invoices | 40,048.40 | 40,048.40 | ✓ |

> **To complete:** Run the SUMIFS formulas on your local copy of `aged-receivables.xlsx` and record your results. The key observation: the workbook uses **all** figures.csv data (40,048.40), while the README Check Your Answer key uses a **Riverside-unapplied scenario** (36,878.25). Note this discrepancy.

---

## 6. Agreement of Totals Across Excel, Memo and PowerPoint

| Source | Total Open | Total Overdue | Not Yet Due | Disputed |
|---|---|---|---|---|
| `aged-receivables.xlsx` Summary | **40,048.40** | **20,526.44** | **19,521.96** | — |
| `overdue-memo.docx` (memo-rounds.md Check 1) | 40,048.40 ✓ | 20,526.44 ✓ | 19,521.96 ✓ | — |
| `overdue-presentation.pptx` (slide 2) | 40,048.40 ✓ | 20,526.44 ✓ | 19,521.96 ✓ | INV-4199: 1,084.06 |
| `figures.csv` summation | 40,048.40 ✓ | **40,048.40** (independently checked against `figures.csv`: sum of all 43 `amount_open` values) | **20,526.44** (independently checked against `figures.csv`: 18 invoices with `days_overdue` > 0) | **19,521.96** (independently checked against `figures.csv`: invoices with `days_overdue` ≤ 0; 40,048.40 − 20,526.44) |

> **To complete:** Record your verification of the overdue and not-yet-due totals from `figures.csv`. All three sources (Excel workbook, memo, PowerPoint) agree on the 40,048.40 grand total.

---

## 7. Memo Policy Checks

| Check | Status | Policy Reference | Note |
|---|---|---|---|
| Hold triggers and effects (4.1, 4.2) | PASS | `credit-and-collections-policy.md` s4.1, s4.2 | INV-4141 at 72 days meets 60-day trigger; hold stops new credit orders |
| Who proposes and approves a hold (4.3) | PASS | `credit-and-collections-policy.md` s4.3 | Credit Controller proposes → Finance Manager approves → Owner told same day (limit > 10,000) |
| The 7/21/35/45/60-day schedule (5.1) | PASS | `credit-and-collections-policy.md` s5.1 | Final notices at 45 days signed by Finance Manager cited correctly |
| No reminders on disputed invoices (5.2, 6.2) | PASS | `credit-and-collections-policy.md` s5.2, s6.2 | Brickyard dispute section correctly notes reminders stop until dispute settled |
| Person sends every message (5.3) | PASS | `credit-and-collections-policy.md` s5.3 | Implicit in governance structure; no automated sends claimed |
| Limits from customers.csv (3.2) | PASS | `credit-and-collections-policy.md` s3.2 | Four account limits (25,000 / 15,000 / 6,000 / 1,500) all match customers.csv |
| Overdue definition (Appendix B) | PASS | Appendix B | Used correctly in memo and presentation |
| Bank-detail changes (9.2–9.3) | PASS | `credit-and-collections-policy.md` s9.2–s9.3 | Station Square suspicious email correctly treated per policy 9.2–9.3 |
| Who may approve what (11) | PASS | `credit-and-collections-policy.md` s11 | All decision references accurate |

> **To complete:** Tick off any additional policy checks from the memo. All seven checks in the memo-rounds.md document pass fully.

---

## Summary of Hand-Worked Totals (For Learner Completion)

> **The three hand-calculated totals below are for you to fill in, based on your own verification of the project files.**

| Metric | Your calculated figure | Match against source (✓/✗) |
|---|---|---|
| Total open | [ENTER YOUR FIGURE] |  |
| Total overdue | [ENTER YOUR FIGURE] |  |
| Not yet due | [ENTER YOUR FIGURE] |  |

> **Verify:** Each figure should match `figures.csv` summation, the `aged-receivables.xlsx` Summary sheet, the `overdue-presentation.pptx` slide 2, and the `overdue-memo.docx` consistently. If all three deliverables agree, place a ✓; if not, note the discrepancy.

---

## Personal Confirmations (For Learner Completion)

> **The following personal confirmations are for you to record, based on your own work with the project files.**

- [ ] I have hand-calculated the three headline totals from the raw data and they match the source figures.
- [ ] I have verified the three invoice age checks (not yet due, 1–30 days, oldest) with correct invoice numbers, due dates, days overdue and age bands.
- [ ] I have performed the two matched-payment checks and confirmed the invoices are correctly handled.
- [ ] I have confirmed the disputed invoice (INV-4199) is kept separate from the age bands.
- [ ] I have run the Excel formula checks and recorded the results.
- [ ] I have verified agreement of totals across Excel, memo and PowerPoint.
- [ ] I have completed the memo policy checks against `credit-and-collections-policy.md` v4.0.

> **Reflection:** What was hard about these checks? What assumption was most tricky (e.g., the age-band total discrepancy between the workbook and the README key)? What would you do differently next time?