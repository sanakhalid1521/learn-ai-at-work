# Step 04 notes

## Goal and grading criteria

**Goal** (from `work/goal.md`): a one-page summary of what Copperleaf's customers owe, for the bank, as of Monday 2 November 2026. It gives the total owed and how much is overdue by age band, names the largest single exposure, and states what the credit policy does about late accounts. Everything is true to `figures.csv` and `copperleaf/policies/credit-and-collections-policy.md`, and the summary contains nothing a bank would need explained.

**Five grading criteria** (each graded 1 = not yet, 2 = meets, 3 = exceeds):

1. Total and overdue figures are accurate and traceable (total owed, total overdue, and the amounts by age band, all traceable to `figures.csv`).
2. The largest single exposure is correctly identified (Harbourline Hotels Group, with its overdue balance and its five invoices).
3. Credit policy about late accounts is accurately stated (30-day terms, the hold triggers, and for a 3 the reminder schedule).
4. No figure or claim that cannot be traced to its source.
5. The summary is concise and contains nothing a bank would need explained.

## Round 1: reviewer scores

Recorded in `work/rounds.md`:

| Criterion | Grade |
|-----------|-------|
| 1. Total and overdue figures | 3 |
| 2. Largest single exposure | 3 |
| 3. Credit policy about late accounts | 2 |
| 4. Nothing untraceable | 2 |
| 5. Concise, nothing to explain | 2 |

All five criteria scored at least 2, so no second round was required (the step's rule is to stop when every criterion is at least 2).

## The independent ChatGPT review

Recorded in `work/chatgpt-review.md`. ChatGPT found one real error and checked three things that were fine:

- **Point 1, incorrect age-band invoice counts: accepted.** The summary said 28 invoices in the 1-30 band and 6 invoices in the 31-60 band. The amounts were right, but the counts were wrong. The Round 1 reviewer's notes had repeated the same 28 and 6.
- **Point 2, Harbourline credit limit: checked, not a problem.** $10,211.79 against a $25,000 limit is 40.8%.
- **Point 3, total and overdue amounts: checked, not a problem.** $40,048.40 and $20,526.44, and the age bands add up to $20,526.44.
- **Point 4, credit policy claims: checked, not a problem.** Sections 2.1-2.2, 4.1 and 5.1 are accurately represented.

## Corrections made

- **Invoice counts:** 1-30 days corrected from 28 to **12 invoices**, and 31-60 days corrected from 6 to **4 invoices**. The 61-90 days band (1 invoice) and the Disputed band (1 invoice) were already right.
- **Fact-check item 18:** the calculation was corrected from 40.8456% to **40.8472%** ($10,211.79 ÷ $25,000 × 100). The rounded result stays **40.8%**.

## Word and PDF versions

- Made `work/Bank summary.docx` (a Word document) and `work/bank-summary.pdf` from `work/bank-summary.md`. The Markdown and fact-check files were not changed by this.
- Compared the final PDF against `work/bank-summary.md` and `work/fact-check.md`. **Result: no mismatches.**
  - Every line of the Markdown appears in the PDF.
  - Every figure, invoice ID, policy claim and source reference matches.
  - All 27 fact-check items match the PDF. Items 12 to 16 also give days overdue, which the summary does not state, so those could not be compared.
  - The age bands add up to $20,526.44, and the five Harbourline invoices add up to $10,211.79.
- The five Harbourline invoice IDs in the Word and PDF files use non-breaking hyphens, so an ID is never split across two lines. They look the same as ordinary hyphens.

## What each reviewer caught

- **Round 1 reviewer (Claude):** graded the summary against the goal and suggested adding source citations, a credit-limit comparison for Harbourline, and invoice counts or IDs per band. It did not catch the wrong counts of 28 and 6.
- **Second reviewer (ChatGPT):** caught the wrong age-band invoice counts.
- **Me:** I learned that independent review is important because the original writer and first reviewer can miss errors. I corrected the invoice counts and verified the calculations against the source data.

## Practice questions

11 out of 11 correct.

## Answers to the case's questions for discussion

(to be filled in by me)

## Hours this step took

(to be filled in by me)

## Check yourself

(my score in each exam domain, and the book sections I will re-read for any domain under 70 percent, to be filled in by me)

## Reflection

What I learned: AI-generated work needs independent review, and financial figures must be checked against original sources.

What was hard and how I got past it: Finding incorrect invoice counts was challenging. I used the source CSV and independent review to correct them.

What I will learn next on my own: I will practise verifying financial data and creating professional Word/PDF reports.
