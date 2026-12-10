# Desk sheet: Copperleaf's receivables desk

For Rosa, Finance Manager. Prepared 10 December 2026 (Copperleaf's world is set on Monday 2 November 2026). Draft: the learner checks every line against their own setup before keeping it.

## Where the work runs

- **This project, on my computer.** The work runs in a Claude project on my own computer (Claude Desktop). Claude reads Copperleaf's files from my local copy of the `learn-ai-at-work` folder and writes its drafts into the step's `work/` folder there.
- **On a borrowed cloud desk.** A task started in the cloud runs on a temporary desk that is cleared when the job ends. It cannot see my local folder, and anything it makes is lost unless it is saved somewhere lasting. A scheduled task that must read my folder therefore has to run on my computer, and only while Claude Desktop is open and the computer is awake.

## What it can reach

- **Folder:** one folder, my local copy of `learn-ai-at-work`. Claude's file tools in this session are limited to that folder and its subfolders. Nothing else on the computer is reachable through them.
- **Plugins (connectors):** Filesystem and GitHub are the two active plugins, confirmed by me. Filesystem is the local file access described above, and GitHub gives Claude my fork. Claude Docs is an available tool in this session, not necessarily a connected plugin. Claude sees no email, messaging, payment or calendar tool in this session's tool list, but it cannot see my account's plugin settings, so that is not a guarantee. Plugins belong to my whole account, so **Settings → Plugins** is the final check, and I look there again before relying on this list.
- **Web:** web search and fetch are available in this session. Copperleaf's work does not need them, and customer data is never to be pasted into a web search.
- **Not reachable:** the bank, the ledger system, customers' inboxes, and any connected app I have turned off.

## What it may never do

From the project instructions:

- Never send, email, message, pay or delete anything.
- Never contact a customer.
- It may only draft, and drafts go in the step's work folder.
- If a task seems to need any of those actions, stop and ask me.
- Never commit or push: I review, commit and push in GitHub Desktop.
- Never change any `README.md` file or anything in the `copperleaf/` folder.
- Before starting any thread, say what it will do and wait for my go-ahead.

These are instructions, not locks. These are operating instructions, not guaranteed technical locks. I must verify the available tools and account-level plugin permissions, review every file change in GitHub Desktop, and personally control all commits and pushes.

## Who signs

A person signs, never a tool. The policy is `copperleaf/policies/credit-and-collections-policy.md`, version 4.0.

- **A person reads and sends every customer message.** Section 5.3: no reminder may be sent by any tool automatically. Section 5.1 names the Credit Controller (Ben) for the 7-day, 21-day and 35-day steps.
- **Rosa signs final notices.** Section 5.1 and the approval table in section 11: for a final notice at 45 days, the Credit Controller drafts and the Finance Manager signs and sends.
- **The person who uses the AI's work checks it and stays responsible for it.** Section 10.4.
- **Holds, credit notes, write-offs and refunds** follow the approval table in section 11 (for example, the Finance Manager approves a hold, and the Owner approves a write-off above 250).
