# Statement pack: 2 November 2026

All letters, call notes and the hold proposal are **DRAFT, NOT SENT**.

| Customer | Balance | Overdue | Stage | File |
| --- | ---: | ---: | --- | --- |
| C001 Harbourline Hotels Group | 10,211.79 | 10,211.79 | Final notice and internal hold proposal | C001-harbourline-hotels-group.md |
| C004 Brickyard Bistro | 1,880.25 | 1,084.06 | Statement only (overdue invoice in dispute) | C004-brickyard-bistro.md |
| C005 Morning Tide Coffee | 1,539.89 | 202.72 | Statement only (under 7 days) | C005-morning-tide-coffee.md |
| C009 Pocket Espresso Bar | 339.22 | 339.22 | Phone call notes | C009-pocket-espresso-bar.md |
| C010 Riverside Deli | 1,144.43 | 495.46 | Friendly reminder | C010-riverside-deli.md |
| C019 Westgate College Catering | 4,699.53 | 3,978.99 | Friendly reminder | C019-westgate-college-catering.md |
| C024 Maple Court Care Home | 2,417.84 | 1,487.44 | Friendly reminder | C024-maple-court-care-home.md |
| C025 Fig & Honey Patisserie | 1,316.03 | 708.88 | Friendly reminder | C025-fig-and-honey-patisserie.md |
| C030 Seven Bridges Hostel | 341.14 | 341.14 | Friendly reminder | C030-seven-bridges-hostel.md |
| **Total (9 customers)** | **23,890.12** | **18,849.70** | | |

Overdue includes 1,084.06 in dispute. Overdue and not in dispute: 17,765.64.

## Needs a person

1. **No approved reminder templates were provided (5.2).** The letters are plain wording written for this pack.
2. **The ledger check in 5.2 is not done.** Amounts come from `figures.csv`. No ledger or payment file was in the list to read, so check that nothing has been paid or credited before releasing any letter.
3. **C001, hold.** INV-4141 is 72 days overdue. The customer list shows "Active - under review"; the files read don't say why.
4. **C001, INV-4161** is 58 days overdue on 2 November and reaches 60 days on 4 November.
5. **C004, INV-4199** is marked disputed in `figures.csv`. The files read give no reason, date or evidence for the dispute (6.1).
6. **C009, phone call.** The files read hold no phone number for the accounts team.

No invoice is exactly 60 days overdue, and no customer with an overdue invoice is over its credit limit.

---

## Run notes

**Finished:** Saturday 12 December 2026, 00:44 (UTC-08:00). The pack is dated 2 November 2026, as the brief says.

**Run:** simulated: not run unattended. It was run in a chat, not as a scheduled task.

**Files read for the job:**

- `AGENTS.md` (read earlier in the same chat)
- `step-07-overnight-client-job/work/brief.md` (also attached to the chat)
- `step-02-three-deliverables/work/claude/figures.csv`
- `copperleaf/customers.csv`
- `copperleaf/policies/credit-and-collections-policy.md`

**What I wasn't sure of:**

- **This was not a fresh start.** Earlier in the same chat I had read `step-07-overnight-client-job/README.md`, including its "Check your answer" block. I did not use it for this pack, but this run is not an independent test of the brief.
- **Which figures file.** I used the path in the brief, under `step-02-three-deliverables`. There is another `figures.csv` under `step-05-behind-the-screen/start/`, which I did not open. Whether your figures passed their checks is not recorded in anything I read for the job.
- **C004 is in the pack** because the brief includes a customer whose only overdue invoice is disputed.
- **The final notice does not mention a hold** or give a payment deadline. The brief bars saying the account is on hold, and the policy sets no deadline. Add wording if you want a warning of a possible hold.
- **C001's final notice leaves out INV-4238** (5 days overdue), because drafts list only invoices 7 or more days overdue. It is on the statement.
- **C025's reminder leaves out INV-4245** (2 days overdue), for the same reason.
