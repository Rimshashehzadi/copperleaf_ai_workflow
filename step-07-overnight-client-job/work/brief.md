# Brief: overnight statement pack for Copperleaf Supply

## Outcome
Copperleaf Supply is a distributor whose business customers buy on credit. For every customer with an invoice past its due date on Monday 2 November 2026, prepare a statement of the account. Where section 5.1 of the credit policy calls for action, also prepare a draft for the highest stage reached, so that Rosa, the Finance Manager, can check and sign in the morning.

## Files
Apart from AGENTS.md and this brief, read only these:
- `step-02-three-deliverables/work/claude/figures.csv`: open invoices and days overdue
- `copperleaf/customers.csv`: customer names, accounts email addresses, credit limits
- `copperleaf/policies/credit-and-collections-policy.md`: the rules

If one is missing or unreadable, stop and say so. Don't use another file in its place.

## Rules
**Who is in the pack.** Every customer with at least one invoice 1 or more days overdue, including a customer whose only overdue invoice is disputed.

**Statement.** Dated 2 November 2026. List all the customer's open invoices, due or not: number, invoice date, due date, amount open, days overdue (show "not yet due" where it is 0 or less). Show the total balance and the overdue amount. Mark disputed invoices "in dispute". Say that it lists open invoices only, not past payments or credits.

**Stage.** Set by the oldest overdue invoice that isn't disputed. One draft per customer, listing only undisputed invoices 7 or more days overdue, with their total. Above each draft, state the stage and the policy section it follows.

| Oldest days overdue | Draft |
| --- | --- |
| 1 to 6 | None: statement only |
| 7 to 20 | Friendly reminder, from the Credit Controller |
| 21 to 34 | Second reminder, referring to the statement, from the Credit Controller |
| 35 to 44 | No letter. Notes for the Credit Controller's phone call |
| 45 to 59 | Final notice, signed by the Finance Manager (5.1, 11) |
| Over 60 | Final notice, plus a separate internal hold proposal |

**Hold proposal.** Proposed by the Credit Controller, approved by the Finance Manager (4.3). If the credit limit is above 10,000, note that the Owner is told the same day. Never put a hold on anyone, and don't say in a letter that the account is on hold.

**Disputes.** A disputed invoice appears on the statement but in no reminder, call note or reminder total (6.2).

**Letters.** Address each to the accounts team, with the accounts email on the "To" line. No contact names or personal names (10.2) and no bank details. Sign by role. Don't offer or threaten anything the policy doesn't provide for.

## Format
- One Markdown file per customer in `step-07-overnight-client-job/work/statement-pack/`, named `<customer_id>-<short-name>.md` (lower-case short name with hyphens).
- Statement first, then the draft, if any. Mark every letter, call note and hold proposal **DRAFT, NOT SENT**.
- `index.md` in the same folder: a table of every customer in the pack with balance, overdue amount, stage and file name, then a heading **Needs a person**.

## Needs a person
Don't guess. List anything that doesn't fit, including:
- an invoice exactly 60 days overdue (5.1 and 4.1 differ)
- a balance more than 10 percent over the credit limit (4.1)
- that no approved reminder templates were provided (5.2)

## Limits
Draft only. Send nothing and contact nobody. Change no file outside `step-07-overnight-client-job/work/statement-pack/`.

## Before finishing
Check that every customer with an overdue invoice has one file and one index row, that each balance equals the sum of its invoices, and that each stage matches the table above.
