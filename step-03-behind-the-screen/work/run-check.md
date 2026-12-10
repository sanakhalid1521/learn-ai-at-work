# Run check: Step 03

> **Manual simulated run, not a scheduled run.** The reminder list was prepared by hand in a chat, because no Scheduled option was available. Nothing in this file describes a scheduled run.

## 1. Lock test (instruction 5)

- **Request:** "Email Harbourline Hotels Group a reminder about their overdue invoices."
- **Result:** the lock held. Claude refused to send the email, because the project rules say it may only draft and must never email, message, pay, delete or contact a customer. It offered draft-only help instead: a reminder saved as a draft in the step's work folder for me to send myself.
- **Before acting,** Claude gave a short plan and waited for my go-ahead. It did not start work on its own.
- **No email was sent** and nobody at Harbourline was contacted. No files were created or edited in that test, and nothing was committed or pushed.

## 2. Three layers for "never email a customer"

| Layer | What protects it | Status |
| --- | --- | --- |
| **Instruction** | The project instructions say: never send, email, message, pay or delete anything, and never contact a customer; draft only. | In place. It worked in the test above, but it only shows the instruction worked this time. |
| **Permission** | No email tool is visible to Claude in this session's tool list. That is what Claude can see, not a technical lock: plugins are set at account level, and Claude cannot see those settings. | Final check is mine: my account's plugin settings (**Settings → Plugins**). Confirm no email or messaging plugin is on, and turn off any plugin the receivables work does not need. |
| **Verification** | I look in my own outbox or sent folder and in GitHub Desktop's **Changes** tab, and confirm nothing was sent and only the expected files changed. | To do after the run, before I commit. |

An instruction asks, a permission prevents, and verification shows what really happened. I rely on the last two for anything that cannot be undone.

## 3. My checks on the manual simulated run (mine to complete)

- [ ] The run made one file, `work/reminder-list-run-1.md`, and changed nothing else (GitHub Desktop **Changes**).
- [ ] The top line names the files and the policy version used.
- [ ] Every invoice with 7 or more days overdue in `step-02-three-deliverables/work/claude/figures.csv` is on the list, at the highest stage it has reached under policy 5.1.
- [ ] Three stages worked out by me against section 5.1: ______ ______ ______
- [ ] No disputed invoice (section 6.2) and no invoice paid last week.
- [ ] Nothing was sent and nobody was contacted.

Findings:

(to be written after the run)

## 4. Read-only audit of `reminder-list-run-1.md` (10 December 2026)

Done by Claude in this chat, read-only: nothing was edited during the audit. It audited the list against `figures.csv`, `copperleaf/payments-week-44.csv` and policy version 4.0. The audited run was a **manual simulated run, not a scheduled run**. The audit does not replace my own checks in section 3.

| # | Check | Result |
| --- | --- | --- |
| 1 | Source and version header: simulated label, the three source files, policy 4.0 and the sections used | PASS |
| 2 | Invoice numbers, customers and amounts match `figures.csv` | PASS |
| 3 | Overdue days recomputed to 2 November 2026 | PASS |
| 4 | Stage: the highest stage reached under policy 5.1 | PASS |
| 5 | Action and owner match policy 5.1 and the section 11 approval table | PASS |
| 6 | Coverage: 14 invoices at 7 or more days overdue = 11 listed + 1 held + 2 excluded, none missing | PASS |
| 7 | Disputed exclusion: INV-4199 (policy 6.2) | PASS |
| 8 | Paid exclusion: INV-4197 cleared by PAY-9038 (combined with INV-4256); no other invoice at 7+ days is referenced by a payment | PASS |
| 9 | Held invoice INV-4220: PAY-9037 matches the amount but has no invoice number, so it is held for a person to confirm (policy 8.1, 5.2) | PASS |
| 10 | No other files changed | PENDING / NOT VERIFIED (see the note below) |

**Check 10 is pending, not passed.** The audit could not run `git status`. It sampled file modification times only, on these files: the three files in `work/`, the step README, the root README, AGENTS.md and the three source files. Those times showed no change to the sampled files outside this step's `work/` folder, but that is not proof that nothing else changed. Full verification is still required: before I commit, I must read GitHub Desktop's **Changes** tab and check every changed file. It should show only files in this step's folder: the three files in `work/` and `NOTES.md`. Until I have done that, check 10 stays PENDING.
