# Step 03 notes

## What happened with the scheduled task

- No Scheduled option was available, so I did not create a scheduled task.
- The reminder list was prepared by hand in a chat as a **manual simulated run, not a scheduled run**. It is saved as `work/reminder-list-run-1.md`, and its first line says it is simulated.
- Nothing was sent and nobody was contacted.

## What the simulated run used

- **Source files:** `step-02-three-deliverables/work/claude/figures.csv` (open invoices and days overdue), `copperleaf/policies/credit-and-collections-policy.md`, and `copperleaf/payments-week-44.csv` (read to find invoices already paid).
- **Policy version:** 4.0, sections 5.1 (reminder schedule), 5.2 and 5.3 (checks and who sends), 6.2 (disputes) and 8.1 (unmatched payments).
- **As of:** Monday 2 November 2026.
- **Not re-checked:** `figures.csv` was not checked against `copperleaf/invoices.csv` in this run.
- **Result:** 11 reminders to prepare, 1 invoice held for a person to confirm (INV-4220), INV-4199 excluded as disputed and INV-4197 excluded as paid. A read-only audit of the list is recorded in `work/run-check.md`.

## What a real scheduled local run would require

- Claude Desktop must be open and the computer awake when the task is due. A task created on my computer runs only then.
- The task must be created on my computer, not in the project's own cloud task panel, because a cloud task cannot reach my local folder.
- The first run may stop to ask permission, for example before it saves a file, and I would need to allow it.
- Because each run starts fresh, the task's instruction must say everything: the files, the policy section, the exclusions and "draft only: send nothing".

## What a real scheduled run would and wouldn't remember

- **It would use:** its own saved instruction, and whatever files are saved in my folder when it runs.
- **It would not remember:** this chat, my decisions, or an earlier run, unless they were saved in the instruction or in a file. For example, the INV-4220 hold, the exclusion of INV-4197 as paid, and the audit would all be lost unless written down where the run reads.

## Optional: ChatGPT comparison

(not done, or to be filled in by me)

## Hours this step took

(to be filled in by me)

## Check yourself

(my score in each exam domain, and the book sections I will re-read for any domain under 70 percent, to be filled in by me)

## Reflection

What I learned:

What was hard and how I got past it:

What I will learn next on my own:
