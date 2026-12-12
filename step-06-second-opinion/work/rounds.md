# Rounds

## Round 1

**Reviewer note:** this review was done in the same chat that wrote the draft, not in a separate thread, so it is **not independent**. Treat the grades as the writer's own opinion until a separate reviewer or the human check confirms them. The figures were recomputed from `step-05-behind-the-screen/start/figures.csv`, re-read from disk (`step-04-three-deliverables/work/claude/figures.csv` does not exist). The summary was not edited.

### Figure check (every figure in the summary)

| Figure in summary | Recomputed from figures.csv | Result |
| --- | --- | --- |
| Total owed 36,878.25, 40 invoices, 19 customers | 36,878.25, 40 rows, 19 customer ids | Matches |
| Not yet due 18,028.55, 24 invoices | 18,028.55, 24 | Matches |
| Overdue 1 to 30: 12,441.91, 11 invoices | 12,441.91, 11 | Matches |
| Overdue 31 to 60: 3,908.97, 3 invoices | 3,908.97, 3 | Matches |
| Overdue 61 to 90: 1,414.76, 1 invoice | 1,414.76, 1 | Matches |
| Disputed 1,084.06, 1 invoice, 33 days overdue | INV-4199, 1,084.06, 33 days | Matches |
| Overdue total 18,849.70 (51.1%) | 18,849.70 (51.11%) | Matches |
| No invoice more than 90 days overdue | Maximum is 72 days | Matches |
| Harbourline Hotels Group 10,211.79, 27.7%, 5 invoices, all overdue, one at 72 days (1,414.76) | 10,211.79, 27.69%, 5, all overdue, INV-4141 at 72 days | Matches |
| Harbourline is the only account with an invoice over 60 days overdue | Only INV-4141 | Matches |

The bands add up to the total. Every `days_overdue` agrees with its due date as of 2 November 2026, and every `age_band` agrees with its days, except INV-4199, which the file deliberately labels "disputed" instead of "31-60". No figure is wrong.

Policy claims checked against the policy: 30-day terms (2.1), version 4.0 effective 1 March 2026, the reminder schedule (5.1), no automatic sending (5.3), the hold triggers and effect (4.1, 4.2), approval and lifting of holds (4.3, 4.4), disputes logged within 2 working days (6.1), reminders stopping for a disputed invoice while other invoices are still chased (6.2, 5.2). All match. No superseded rule is used.

### Grades

| # | Criterion | Grade |
| --- | --- | :---: |
| 1 | The figures are right | 2 |
| 2 | The largest exposure is named correctly | 2 |
| 3 | The credit policy on late accounts is stated correctly | 2 |
| 4 | Nothing a bank would need explained | 2 |
| 5 | One page, dated, sourced and honest | 2 |
| | **Total** | **10 / 15** |

Every criterion is at least 2, so this meets the pass rule in goal.md.

**1. Figures: 2.** Earns 2: "Customers owe Copperleaf **36,878.25** in total, across 40 open invoices from 19 customers", with every band matching and the disputed amount on its own line with its treatment stated. Held back from 3: there is no currency anywhere in the summary, and the 3 grade needs "one format and currency". The reconciliation is otherwise good ("The overdue total of 18,849.70 is the four overdue lines added together").

**2. Largest exposure: 2.** Earns 2: "**Harbourline Hotels Group: 10,211.79**, or 27.7% of the total owed". The customer, amount and share are right. It does not state the overdue amount as a figure, only "5 invoices, all of them overdue", so a reader has to infer that all 10,211.79 is overdue. Held back from 3: it gives no position against Harbourline's credit limit, because the writer was told to use only figures.csv and the policy.

**3. Policy: 2.** Earns 2: "An account is placed on hold when any invoice is more than 60 days overdue, or when its balance is more than 10 percent over its credit limit. While an account is on hold, no new orders are delivered on credit." Terms, reminders, hold and disputes are all stated correctly. Held back from 3: "One account currently meets the first of these hold conditions" is a deduction, not a policy statement, and the page never says whether any account meets the second condition (10 percent over the limit), so the bank cannot tell if it was checked. It also does not say which accounts are at which reminder stage today. From figures.csv, Harbourline is at or past the 45-day final notice and Pocket Espresso Bar is past the 35-day call.

**4. Nothing a bank needs explained: 2.** Earns 2: "An invoice is overdue when it is past its due date and not fully paid" and "The age band is the number of days an invoice is past its due date", plus "no new orders are delivered on credit" to explain a hold. No contact names or bank details. Held back from 3: no currency, so a banker would have to ask what the figures are in. "Credit limit" and "a statement of the account" are used without a gloss, and the summary never mentions the overdraft the bank is considering.

**5. One page, dated, sourced, honest: 2.** Earns 2: "as of 2 November 2026" in the title, a closing "Sources:" line naming both files and the policy sections, and nothing in it that is not in the files or simple arithmetic on them. About 400 words with one table, so it should fit one page (not checked as a rendered page). Held back from 3: nothing says what the files do not show, such as credit limits or whether any account is over its limit.

### Three changes that would most improve it

1. **Say the currency.** Neither source file names one, so this has to come from Rosa. Put it once, near the top ("All amounts are in X"). This lifts criteria 1 and 4.
2. **Say what was and was not checked against credit limits, and state the overdue amount for Harbourline.** Either bring in `customers.csv` to give Harbourline's balance against its limit and check the 10 percent condition for every account, or add one line saying limits were not assessed in this summary. Also write "all 10,211.79 of it is overdue". This lifts criteria 2, 3 and 5.
3. **Tie the policy to today's accounts and define the remaining terms.** Replace the single hold sentence with a statement of where accounts stand now, for example which accounts have reached the 35-day call or the 45-day final notice. Add a few words for "credit limit" and "statement of the account". This lifts criteria 3 and 4.

## Round 2

**Reviewer note:** as in Round 1, this review was done in the same chat that edited the summary, not in a separate thread, so it is **not independent**. The writer's changes were limited to what Round 1 asked for. The new figures and claims were re-checked against `step-05-behind-the-screen/start/figures.csv` and the policy. All earlier figures are unchanged and still match.

### What changed in the summary

- Largest exposure: now says "all 10,211.79 of it is overdue" (Round 1, change 2).
- Added a glossary phrase for "statement of the account" (policy Appendix B) and for "credit limit" (policy 3.1) (Round 1, change 3).
- Replaced the single hold sentence with "Where accounts stand today" (Round 1, changes 2 and 3). It says that Harbourline has two invoices past the 45-day point (72 and 58 days) and one past the 35-day point (38 days), that Pocket Espresso Bar has one past the 35-day point (37 days), that no other account has an invoice over 60 days overdue, that the files do not record whether reminders or a hold have been carried out, and that credit limits were not assessed.
- Sources line now also names policy section 3 and Appendix B, because the new wording draws on them.
- **Not done: the currency (Round 1, change 1).** It is in neither file. It has to come from Rosa and was not invented.

### Check of the new claims

| New claim | Source | Result |
| --- | --- | --- |
| All 10,211.79 of Harbourline's balance is overdue | figures.csv: all 5 invoices overdue, total 10,211.79 | Matches |
| Harbourline invoices at 72 and 58 days are past 45 days | INV-4141 (72), INV-4161 (58) | Matches |
| One Harbourline invoice is past 35 days but under 45 | INV-4193 (38) | Matches |
| Pocket Espresso Bar has one invoice past 35 days | INV-4196 (37) | Matches |
| No other account has an invoice over 60 days overdue | Only INV-4141 is over 60 | Matches |
| Statement of the account defined as a list of open invoices, payments and credits, with the balance | Policy Appendix B | Matches |
| Credit limit defined as the most a customer may owe at any time, including invoices not yet due | Policy 3.1 | Matches |

### Grades

| # | Criterion | Round 1 | Round 2 |
| --- | --- | :---: | :---: |
| 1 | The figures are right | 2 | 2 |
| 2 | The largest exposure is named correctly | 2 | 2 |
| 3 | The credit policy on late accounts is stated correctly | 2 | 3 |
| 4 | Nothing a bank would need explained | 2 | 2 |
| 5 | One page, dated, sourced and honest | 2 | 2 |
| | **Total** | **10 / 15** | **11 / 15** |

**1. Figures: 2.** Still no currency, which the 3 grade needs. Nothing else is wrong.

**2. Largest exposure: 2.** Now earns the full 2: "and all 10,211.79 of it is overdue". Held back from 3 because there is still no position against Harbourline's credit limit. The page says "Credit limits were not assessed in this summary", which is honest but is not the comparison the 3 grade asks for.

**3. Policy: 3.** Earns 3: "Harbourline Hotels Group has two invoices past the 45-day point (72 and 58 days) and one past the 35-day point (38 days), and Pocket Espresso Bar has one invoice past the 35-day point (37 days)". The page now says which accounts the rules affect today, and it says what the bank cannot rely on: "The files do not record whether the reminder steps or a hold have been carried out." Borderline: this paragraph is derived from the figures and the policy's thresholds, not quoted from the policy, and the 10 percent condition is left unassessed. A stricter reviewer could hold it at 2.

**4. Nothing a bank needs explained: 2.** Credit limit and statement of the account are now explained in the text. Still held back from 3 by the missing currency. The overdraft the bank is considering is never mentioned.

**5. One page, dated, sourced, honest: 2.** The page now says what it did not assess: "Credit limits were not assessed in this summary". Held back from 3 because the missing currency is left out without a flag. The summary is now about 480 words with one table, so it should still fit one page (not checked as a rendered page).

### Three changes that would most improve it

1. **Get the currency from Rosa and state it once near the top.** This is the last thing between criteria 1, 4 and 5 and a 3. If it cannot be confirmed, the summary should say so instead of leaving it out silently.
2. **Decide on credit limits.** Either bring in `customers.csv` so the summary gives Harbourline's balance against its limit and checks the 10 percent condition for every account, or keep the current "not assessed" line. Only the first can lift criterion 2 to 3, and it goes beyond the "only figures.csv and the policy" instruction.
3. **Check it fits one page.** Export or print the summary, and if it spills over, shorten the reminders bullet first.
