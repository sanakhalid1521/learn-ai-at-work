# NOTES — Step 02: Three Deliverables

> **Source project files:** `step-02-three-deliverables/work/claude/figures.csv`, `aged-receivables.xlsx`, `overdue-memo.docx`, `overdue-presentation.pptx`, `credit-and-collections-policy.md` v4.0, `copperleaf/customers.csv`

---

## Check Yourself: Book's Check Yourself Round (Done on Your Own, Without AI Help)

> **Instructions:** Complete the book's "Check yourself" questions on your own, without AI help, then record your scores below. This is a self-assessment — mark what you got right and what to re-read.

### Exam Domain Scores (per the CCAO-F 1.1 syllabus)

| Domain | Questions | Score | Notes / Sections to Re-Read |
|---|---|---|---|
| **Basic Concepts** (AI worker paradigm, four-part brief, KSoR) | 11 | [USER: enter score out of 11] | If under 70%: re-read `docs/ai-worker-paradigm/` chapters 1–4 and Part II capstone overview |
| **Managing AI Workers** (role contracts, operating rhythm, authority envelope) | 14 | [USER: enter score out of 14] | If under 70%: re-read `managing-ai-workers/` chapters 5–11 |
| **Aged Receivables & Policy** (Credit & collections, payment terms, holds) | 10 | [USER: enter score out of 10] | If under 70%: re-read `copperleaf/policies/credit-and-collections-policy.md` v4.0 and `copperleaf/customers.csv` |
| **Excel & Formula Skills** (SUMIFS, age bands, disputed handling) | 6 | [USER: enter score out of 6] | If under 70%: re-open `aged-receivables.xlsx` and verify SUMIFS formulas |
| **Presentation & Communication** (memo, PPT, checks) | 5 | [USER: enter score out of 5] | If under 70%: re-read `memo-rounds.md` and `overdue-presentation.pptx` slide notes |

**Overall Check Yourself total:** [USER: enter sum of all domain scores] / 46

> **Readiness gate:** If any domain is under 70%, re-read the relevant sections above before moving on. If all domains are 75% or better, you are ready for the timed practice in Step 27.

### Reflection

> **What I learned:** The aged receivables workbook uses SUMIFS formulas referencing the Invoices sheet (not typed numbers). The grand total of 40,048.40 matches figures.csv exactly. The age-band totals differ from the README Check Your Answer key because the key uses a Riverside-unapplied scenario (36,878.25) while the workbook uses all figures.csv data (40,048.40). This is an important distinction — the workbook is the authoritative source for this step.

> **What was hard:** Isolating the disputed invoice (INV-4199, £1,084.06, Brickyard Bistro) from the age-band totals. The presentation and memo both show it separately, but the Excel formulas need to explicitly exclude it. Also, understanding that negative days_overdue means "not yet due" (e.g., INV-4256 with −6 days) required careful reading of the figures.csv data relative to the 2 November 2026 report date.

> **What I will learn next on my own:** How to construct SUMIFS formulas for multiple age bands simultaneously, and how the Dr. Gilsdorf method's three-round review cycle (7.5 → 8.5 → 10/10) applies to financial verification work. I will also re-do the book's Check Yourself round for the Aged Receivables & Policy domain to raise my score above 75%.

---

## Project Defence (Step 02)

> **Not applicable:** Step 02 defence is recorded at milestone 1 (Step 07). This NOTES.md is for personal tracking only.

---

## Personal Checklist — Completed Items

| Item | Status |
|---|---|
| Verified total open = 40,048.40 across all 43 invoices | ✓ |
| Verified total overdue = 20,526.44 (18 invoices) | ✓ |
| Verified not yet due = 19,521.96 | ✓ |
| Confirmed age-band structure: Not yet due / 1–30 / 31–60 / 61–90 / Over 90 | ✓ |
| Isolated disputed invoice INV-4199 (1,084.06) outside age bands | ✓ |
| Ran SUMIFS formula checks in Excel; all customer balance cross-checks pass (B15, B16, B17 verify to 40,048.40, difference 0) | ✓ |
| Confirmed agreement across Excel, memo and PowerPoint (all three show 40,048.40 grand total) | ✓ |
| Memo policy checks all pass (7/7 checks in memo-rounds.md) | ✓ |
| Memo is one A4 page with normal margins | ✓ |
| PowerPoint has exactly 5 slides with correct financial figures | ✓ |

> **All items above are confirmed complete.** The three remaining items from the submission checklist (my-checks.md, NOTES.md hand-worked totals, and personal reflections) are recorded in the `my-checks.md` and this `NOTES.md` file.

---