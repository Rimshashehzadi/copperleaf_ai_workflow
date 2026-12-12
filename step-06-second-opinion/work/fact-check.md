# Fact-check list: Copperleaf bank summary

This list covers every figure and every policy claim in `work/bank-summary.md`, one per line, with exactly where each comes from. The last column is empty on purpose: it is for you to fill in after you have checked the source yourself, with "yes" or what you found.

**Files the sources point to**

- `figures.csv` means `step-05-behind-the-screen/start/figures.csv`, the checked copy the summary names. A "line" is a line of that file, with the header as line 1, so the 40 invoices are lines 2 to 41. Lines 2 to 17 are the 16 overdue invoices, and lines 18 to 41 are the 24 not yet due.
- The policy means `copperleaf/policies/credit-and-collections-policy.md`, version 4.0. Sources are given as section number and the sentence relied on.
- `customers.csv` is not used: the summary quotes no credit limit and no customer-list row. The customer names come from figures.csv.

**Marks**

- ⚠ means the source only partly supports the wording, or another file says something that bears on it. Look at these first.
- "Derived" means the summary's number is arithmetic on the figures.csv rows named in that line.

## A. Context

| # | In the summary | Where it comes from | Confirmed by me |
| --- | --- | --- | --- |
| 1 | "as of 2 November 2026" (title) | `step-06-second-opinion/README.md`, "Facts for this step": "The date is **Monday 2 November 2026**." The `days_overdue` column in figures.csv is counted to this date. | |
| 2 | "This summary is for Copperleaf's bank." | `step-06-second-opinion/README.md`, "Copperleaf's ask": the bank wants a one-page summary of what customers owe before it renews the overdraft. | |
| 3 | "invoices that are still open" | figures.csv, column `amount_open`: every one of the 40 rows is an open amount. | |

## B. Totals

| # | In the summary | Where it comes from | Confirmed by me |
| --- | --- | --- | --- |
| 4 | Total owed "36,878.25" | Derived: the sum of `amount_open` over all 40 rows, lines 2 to 41. | |
| 5 | "40 open invoices" | Count of data rows in figures.csv, lines 2 to 41. | |
| 6 | "19 customers" | Count of different `customer_id` values in figures.csv: C001, C002, C004, C005, C006, C007, C009, C010, C014, C015, C016, C017, C018, C019, C024, C025, C026, C028, C030. | |
| 7 | "18,849.70 ... is overdue" | Derived: the sum of `amount_open` where `days_overdue` is above 0, lines 2 to 17 (16 invoices). | |
| 8 | "(51.1%)" | Derived: 18,849.70 ÷ 36,878.25. | |
| 9 | "18,028.55 is not yet due" | Derived: the sum of `amount_open` where `age_band` is "not yet due", lines 18 to 41 (24 invoices). | |
| 10 | "The overdue total of 18,849.70 is the four overdue lines added together." | Derived: the table's four overdue lines, 12,441.91 + 3,908.97 + 1,414.76 + 1,084.06. | |

## C. Definitions and terms

| # | In the summary | Where it comes from | Confirmed by me |
| --- | --- | --- | --- |
| 11 | "An invoice is overdue when it is past its due date and not fully paid." | Policy Appendix B, "Overdue: past the due date and not fully paid." | |
| 12 | "Copperleaf's standard payment terms are 30 days from the invoice date." | Policy 2.1: "Our standard payment terms are **30 days from the invoice date**." | |
| 13 | "The age band is the number of days an invoice is past its due date." ⚠ | figures.csv columns `days_overdue` and `age_band`. The bands (1-30, 31-60, 61-90, disputed, not yet due) are figures.csv's own labels, not a policy definition. The policy only says the schedule is "counted in days after the due date" (5.1). | |

## D. Age-band table

| # | In the summary | Where it comes from | Confirmed by me |
| --- | --- | --- | --- |
| 14 | Not yet due: 24 invoices | `age_band` = "not yet due", lines 18 to 41. | |
| 15 | Not yet due: 18,028.55 | Derived: `amount_open` summed over lines 18 to 41. | |
| 16 | Overdue 1 to 30 days: 11 invoices | `age_band` = "1-30", lines 7 to 17: INV-4206, 4207, 4217, 4220, 4221, 4224, 4231, 4234, 4237, 4238, 4245. | |
| 17 | Overdue 1 to 30 days: 12,441.91 | Derived: `amount_open` summed over lines 7 to 17. | |
| 18 | Overdue 31 to 60 days: 3 invoices | `age_band` = "31-60", lines 3 to 5: INV-4161, INV-4193, INV-4196. | |
| 19 | Overdue 31 to 60 days: 3,908.97 | Derived: 1,115.12 (INV-4161) + 2,583.78 (INV-4193) + 210.07 (INV-4196). | |
| 20 | Overdue 61 to 90 days: 1 invoice | `age_band` = "61-90", line 2: INV-4141. | |
| 21 | Overdue 61 to 90 days: 1,414.76 | `amount_open` on line 2, INV-4141. | |
| 22 | Overdue, disputed by the customer: 1 invoice | `age_band` = "disputed", line 6: INV-4199. | |
| 23 | Overdue, disputed by the customer: 1,084.06 | `amount_open` on line 6, INV-4199. | |
| 24 | Total owed: 40 invoices | Same as row 5 above (24 + 11 + 3 + 1 + 1 = 40). | |
| 25 | Total owed: 36,878.25 | Same as row 4 above (18,028.55 + 12,441.91 + 3,908.97 + 1,414.76 + 1,084.06). | |
| 26 | "The disputed invoice is 33 days overdue." | `days_overdue` = 33 on line 6, INV-4199 (due 2026-09-30). | |
| 27 | "shown on its own line because the customer has raised a dispute about it" ⚠ | figures.csv only gives the label "disputed" on INV-4199. That the customer raised it is shown in `copperleaf/emails/02-brickyard-dispute.md` and in `copperleaf/invoices.csv` (INV-4199, status "Disputed"), neither of which the summary names as a source. Policy 6.1 uses the same wording, "of the customer raising it". | |
| 28 | "There are no invoices more than 90 days overdue." | Largest `days_overdue` in figures.csv is 72 (line 2, INV-4141); there is no band above 61-90. | |

## E. Largest single exposure

| # | In the summary | Where it comes from | Confirmed by me |
| --- | --- | --- | --- |
| 29 | "Harbourline Hotels Group" is "the largest amount owed by one customer" | Derived: `amount_open` summed by `customer_id`. C001 Harbourline is 10,211.79. The next largest is C015 The Lantern Room at 6,484.91, then C019 Westgate College Catering at 4,699.53. | |
| 30 | "10,211.79" | Derived: lines 2, 3, 4, 8 and 16, which are 1,414.76 + 1,115.12 + 2,583.78 + 2,852.39 + 2,245.74. | |
| 31 | "27.7% of the total owed" | Derived: 10,211.79 ÷ 36,878.25. | |
| 32 | "5 invoices" | C001 rows: INV-4141, 4161, 4193, 4207, 4238 (lines 2, 3, 4, 8, 16). | |
| 33 | "all 10,211.79 of it is overdue" | `days_overdue` on those five lines: 72, 58, 38, 29 and 5, all above 0. | |
| 34 | "One of the invoices, for 1,414.76, is 72 days overdue." | Line 2, INV-4141: `amount_open` 1414.76, `days_overdue` 72. | |

## F. Policy claims: version and reminders

| # | In the summary | Where it comes from | Confirmed by me |
| --- | --- | --- | --- |
| 35 | "version 4.0" | Policy header table, "Version: 4.0". | |
| 36 | "in force since 1 March 2026" | Policy header table, "Effective from: 1 March 2026". | |
| 37 | "chased on a fixed schedule, counted from the due date" | Policy 5.1: "Overdue invoices are chased on this schedule, counted in days after the due date". | |
| 38 | "a friendly reminder at 7 days" | Policy 5.1 table, row 7: "Friendly reminder email". | |
| 39 | "a second reminder with a statement of the account ... at 21 days" | Policy 5.1 table, row 21: "Second reminder, with a statement of the account". | |
| 40 | "(a list of the customer's open invoices, payments and credits, with its balance)" | Policy Appendix B, "Statement: a list of a customer's open invoices, payments and credits, with the balance." | |
| 41 | "a phone call to the customer at 35 days" ⚠ | Policy 5.1 table, row 35: "Phone call to the customer's accounts contact". The summary says "the customer", the policy says the accounts contact: a small shortening. | |
| 42 | "a final notice signed by the Finance Manager at 45 days" | Policy 5.1 table, row 45: "Final notice, signed by the Finance Manager". | |
| 43 | "A person reads and sends every customer message." | Policy 5.3: "A person reads and sends every customer message." | |
| 44 | "Nothing is sent automatically." ⚠ | Policy 5.3, first sentence: "No reminder may be sent by any tool automatically." The summary's "Nothing" is wider than "No reminder", though the second sentence of 5.3 covers every customer message. | |

## G. Policy claims: credit hold

| # | In the summary | Where it comes from | Confirmed by me |
| --- | --- | --- | --- |
| 45 | "placed on hold when any invoice is more than 60 days overdue" | Policy 4.1, first bullet: "any invoice is more than **60 days overdue**". | |
| 46 | "or when its balance is more than 10 percent over its credit limit" | Policy 4.1, second bullet: "the balance is more than **10 percent over** the credit limit". | |
| 47 | "(the most the customer may owe at any time, including invoices not yet due)" | Policy 3.1: "the most it may owe Copperleaf at any time, including invoices not yet due". | |
| 48 | "While an account is on hold, no new orders are delivered on credit." | Policy 4.2: "While an account is on hold, no new orders are delivered on credit." | |
| 49 | "The Finance Manager approves each hold" | Policy 4.3: "The Credit Controller proposes a hold. The Finance Manager approves it." | |
| 50 | "and is the only person who can lift one, once the cause has been cleared or a written payment plan has been agreed" | Policy 4.4: "Only the Finance Manager may lift a hold, and only when the cause in 4.1 has been cleared or a written payment plan has been agreed." | |

## H. Policy claims: disputes

| # | In the summary | Where it comes from | Confirmed by me |
| --- | --- | --- | --- |
| 51 | "A dispute is logged within 2 working days." | Policy 6.1: "A dispute is logged within **2 working days** of the customer raising it". | |
| 52 | "Reminders stop for a disputed invoice until it is settled." | Policy 6.2: "Reminders stop for a disputed invoice until the dispute is settled." | |
| 53 | "Other invoices on the same account are still chased." | Policy 6.2: "Other invoices on the same account are still chased." | |

## I. Where accounts stand today

| # | In the summary | Where it comes from | Confirmed by me |
| --- | --- | --- | --- |
| 54 | "Harbourline Hotels Group has two invoices past the 45-day point (72 and 58 days)" | figures.csv line 2 (INV-4141, 72 days) and line 3 (INV-4161, 58 days), both above the 45 days in policy 5.1 row 45. "Past the point" is the summary's own comparison. | |
| 55 | "and one past the 35-day point (38 days)" | figures.csv line 4 (INV-4193, 38 days), above 35 (policy 5.1 row 35) and not above 45. Derived comparison. | |
| 56 | "Pocket Espresso Bar has one invoice past the 35-day point (37 days)" | figures.csv line 5 (INV-4196, C009, 37 days), above 35 (policy 5.1 row 35) and not above 45. Derived comparison. | |
| 57 | "Harbourline's 72-day invoice also meets the first hold condition above." | figures.csv line 2 (72 days) against policy 4.1, first bullet (more than 60 days overdue). Derived comparison. | |
| 58 | "No other account has an invoice more than 60 days overdue." | In figures.csv only line 2 (INV-4141) is above 60. The next highest are 58 (INV-4161, also Harbourline) and 38 (INV-4193, also Harbourline). | |
| 59 | "The files do not record whether the reminder steps or a hold have been carried out." ⚠ | Not found in figures.csv or the policy, which have no reminder or hold record. But "the files" is wider than those two. `copperleaf/emails/01-harbourline-payment-delay.md` (29 Oct 2026) opens "Thank you for your reminder", so a reminder to Harbourline appears to have gone out, and `copperleaf/customers.csv` shows C001 with account_status "Active - under review". Whether either counts as a record of the steps is for you to decide. | |
| 60 | "Credit limits were not assessed in this summary, so it does not say whether any account is more than 10 percent over its limit." | A statement about what the summary did not do, not a claim from the files. Credit limits are in `copperleaf/customers.csv`, column `credit_limit`; the summary uses none. | |

## J. Sources line

| # | In the summary | Where it comes from | Confirmed by me |
| --- | --- | --- | --- |
| 61 | "`step-05-behind-the-screen/start/figures.csv` (checked copy of the step 04 figures)" | `step-06-second-opinion/README.md`, "Facts for this step": use that file as the checked copy if your step 04 figures didn't pass. The file exists at that path. | |
| 62 | "`copperleaf/policies/credit-and-collections-policy.md` (version 4.0), sections 2, 3, 4, 5 and 6 and Appendix B" | Section 2 is used in row 12, section 3 in row 47, section 4 in rows 45 to 50, section 5 in rows 37 to 44, section 6 in rows 51 to 53 and Appendix B in rows 11 and 40 of this list. | |
