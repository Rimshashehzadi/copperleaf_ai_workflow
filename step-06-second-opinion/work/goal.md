# Goal and grading guide: Copperleaf bank summary

## Goal

A one-page summary, as of **Monday 2 November 2026**, for Copperleaf's bank, which is considering renewing the overdraft. It states what customers owe: the total, how much of it is overdue by age band, the largest single exposure, and what Copperleaf's credit policy does about late accounts.

It must be true to `step-05-behind-the-screen/start/figures.csv` (the checked copy of the step 04 figures) and to `copperleaf/policies/credit-and-collections-policy.md` (version 4.0). A bank reader should need nothing explained. Rosa signs it only if every figure is right.

## How to grade

Grade each criterion 1, 2 or 3. The summary passes when every criterion is at least 2 (10 or more out of 15). A wrong figure or a wrong policy statement caps that criterion at 1, however well the page reads. A grade is an opinion. The human check of every figure against its source is what confirms the summary.

### 1. The figures are right
- **1 (not yet):** The total owed or any overdue figure does not match figures.csv, or the age bands do not add up to the total.
- **2 (meets):** The total owed, the overdue total, and each age band (not yet due, 1-30, 31-60, 61-90) match figures.csv. The bands add up to the total. Any disputed amount is shown separately and its treatment is stated, not hidden in a band.
- **3 (exceeds):** Meets 2, and the page shows how the bands reconcile to the total and the overdue total, so the bank can check the sum at a glance. Amounts use one format and currency throughout.

### 2. The largest exposure is named correctly
- **1 (not yet):** The largest single exposure is missing, or it is the wrong customer or the wrong amount.
- **2 (meets):** It names the customer with the largest total balance in figures.csv, gives the amount owed, and says how much of that is overdue.
- **3 (exceeds):** Meets 2, and also states it as a share of the total owed and its position against that customer's credit limit in customers.csv, with no unsupported comment on the customer.

### 3. The credit policy on late accounts is stated correctly
- **1 (not yet):** A policy statement is wrong, comes from a superseded rule (45-day terms, the 90-day hold), or is missing.
- **2 (meets):** It states the current rules accurately: 30-day terms, the reminder schedule, and the credit hold at more than 60 days overdue or more than 10 percent over the limit, with no new credit orders while on hold. It says disputed invoices are not chased.
- **3 (exceeds):** Meets 2, and links the policy to this position, saying plainly which accounts the rules affect today and what the bank can rely on. Every claim comes from the policy's own words, with no inference.

### 4. Nothing a bank would need explained
- **1 (not yet):** It uses internal shorthand or terms of art, or has figures or bands with no definition. A banker would have to ask what something means.
- **2 (meets):** Plain language throughout. Each band, the overdue definition and any disputed or on-hold item are explained in a few words where they first appear. It contains no customer contact names, bank details or internal staff chatter.
- **3 (exceeds):** Meets 2, and a banker with no knowledge of Copperleaf could read it once, understand the position and trust it, with no filler and nothing a lender would query.

### 5. One page, dated, sourced and honest
- **1 (not yet):** It runs past one page, has no as-of date, or has claims with no source, such as forecasts, opinions or promises.
- **2 (meets):** It fits on one page, states "as of 2 November 2026", names its sources at the end, and contains only facts from figures.csv and the policy.
- **3 (exceeds):** Meets 2, and is laid out so the total, the overdue position and the largest exposure can be found in seconds. It is clear where it leaves out what the files do not show.
