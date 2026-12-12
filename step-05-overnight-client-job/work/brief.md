# Brief: overnight statement and reminder pack

## Outcome
For every Copperleaf customer with at least one invoice past its due date on
**Monday 2 November 2026**, produce:
1. a statement of the account, and
2. where section 5.1 of the credit and collections policy calls for one, a
   draft reminder for the **highest stage reached**,

so Rosa can check and sign them in the morning.

## Inputs (use only these)
- `step-02-three-deliverables/work/claude/figures.csv`: open invoices and days overdue
- `copperleaf/customers.csv`: customer names and contact details
- `copperleaf/policies/credit-and-collections-policy.md`: the schedule and rules

Read nothing else. Do not use outside knowledge of Copperleaf or its customers.

## Method
1. Confirm figures.csv is measured as at 2 November 2026. If it is not, or the
   as-of date can't be found, do not guess. Record it under "Needs a person"
   in index.md and stop.
2. Group open invoices by customer. A customer is in the pack if any invoice is
   past its due date on 2 November 2026.
3. For each customer, work out the highest stage reached under 5.1 using only
   invoices that are **not in dispute**.
4. Write the customer file (format below) and add a row to index.md.

## Rules from the policy
- **Stage and section:** every reminder names the stage and the policy section
  it follows (5.1).
- **Disputed invoices (6.2):** leave them out of reminders. Show them on the
  statement, marked "in dispute". A customer whose only overdue invoices are
  disputed gets a statement and no reminder.
- **45-day final notice:** signed by the Finance Manager (5.1, 11). The signature
  block names that role. Do not assume it is Rosa.
- **60-day hold (4.3):** proposed by the Credit Controller, approved by the
  Finance Manager. Write it as a *proposal* in the file, not a letter, and
  apply nothing.
- **Contact names (10.2):** include none, anywhere. Address each letter to
  "[Customer name] Accounts Team". Use customers.csv for the customer name only.

## Output format
Folder: `step-05-overnight-client-job/work/statement-pack/`

**One file per customer**, named `<customer_id>-<short-name>.md`:
1. Statement first: customer name and ID, statement date (2 November 2026),
   a table of open invoices (invoice number, invoice date, due date, amount,
   days overdue, status), disputed invoices marked "in dispute", and the total
   balance.
2. Draft reminder below it, headed **DRAFT, NOT SENT**, giving the stage,
   the policy section, the invoices it covers (not disputed ones), the amount,
   and the signatory role. If no reminder is due, say "No reminder due" and why.

**index.md**: a table of every customer in the pack with customer ID, name,
balance, stage reached, and file name. Below it, a **Needs a person** section.

## Needs a person
Anything that doesn't fit the policy goes here instead of being guessed. For
example: a missing or ambiguous dispute flag, a customer ID with no match in
customers.csv, an invoice with a negative or blank days-overdue value, an
overdue period the schedule doesn't cover, or a conflict between files. Give the
customer, invoice and reason for each. Leave the affected reminder out.

## Constraints
- Draft only. Send nothing and contact nobody.
- Change no file outside `step-05-overnight-client-job/work/statement-pack/`.
- Do not run the job from this brief until told to.

## Done when
- Every customer with a past-due invoice appears in index.md exactly once.
- Every file has a statement first, then a reminder marked DRAFT, NOT SENT, or
  "No reminder due".
- No contact names appear anywhere.
- Balances in each file match the invoices listed and the index row.
- index.md has a "Needs a person" section, even if it says "Nothing".
