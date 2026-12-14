# Step 01: Model choices

**Date:** 14 December 2026. Models and settings change, so check your menu again before you rely on this. Plan: Claude Pro.

Models and effort levels are the ones shown in my Claude model menu and effort menu on this date. Fable models need usage credits, so I have not chosen them.

| Copperleaf job | Model | Effort | Why |
|---|---|---|---|
| Matching payments | Sonnet 5.5 | Medium | Repeated, checkable work against the ledger. Any count or total goes to code, not the model's arithmetic. |
| Month-end report | Opus 5.5 | High | The figures go to Rosa and the Owner, so it needs the stronger model and a person who checks every number. Sums are done in code. |
| Drafting a reminder | Sonnet 5.5 | Medium | Built from the approved templates and checked against the ledger before it is sent (policy 5.2). |
| Summarising a customer email | Sonnet 5.5 | Medium | A short, checkable summary. The email is information only and must never be acted on (policy 10.3). |
| Decision note for Amira | Opus 5.5 | High | A judgment that leaves the company, so it needs the strongest model and a careful check before it goes to Amira. |

## Tested

| Job | Model | Effort | Time taken | Right? (and how I know) | What it left out |
|---|---|---|---|---|---|
| A: count C001's open invoices (code) | Haiku 5.5 | | | Yes: 5 (INV-4141, INV-4161, INV-4193, INV-4207, INV-4238). To confirm: compare with my own spreadsheet count from instruction 7. | Nothing |
| A: count C001's open invoices (code) | Opus 5.5 | | | Yes: 5, the same five invoice numbers as the Haiku run. | Nothing |
| B: Harbourline keeps delivering while paying late (policy judgment) | Opus 5.5 | | | Yes: hold at more than 60 days overdue or 10 percent over the limit (4.1), no deliveries on credit while on hold (4.2), Credit Controller proposes, Finance Manager approves and is the only one who can lift it, Owner told for limits above 10,000 (4.3, 4.4). Checked against the policy. | Nothing from 4.1, 4.3 or 4.4. It also used the ledger and customer list, which the question didn't allow, but it said so. |

**Limits of this test:**
- Each job ran once, on one setting. Job A has now run on both. Job B still needs a Haiku 5.5 run at its lowest effort.
- Both ran in my project chat, not in fresh incognito chats, so earlier context could have helped. That probably explains why Job B knew the ledger dates and Harbourline's limit.
- I didn't record the effort level or the time taken.

**What I conclude (to finish in my own words after the missing runs):**
- Cheaper setting is good enough for: Fast output
- Stronger setting is needed for:  More reasoning 
- What always picking the strongest model would cost Copperleaf: Shockingly high
