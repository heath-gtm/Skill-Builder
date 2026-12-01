# Ridgeline Software practice data (fictional)

Everything here is made up. No real people, companies or deals. Use it to try the Quota to Action skill before you run it on your own numbers. It stands in for a CRM export.

Ridgeline is a fictional software company with eight reps. Each rep has the three files the Quota to Action guide reads, plus one file of company averages.

## The files

| File | What's in it |
|---|---|
| `team-roster-q1-2027.csv` | Each rep: segment, country, Q1 2027 quota, PTO dates, slow week, and what makes them a useful test |
| `reps/<rep>-activity-2026.csv` | One row per month of 2026: touches, meetings booked, meetings held, opportunities accepted, deals won, PTO days |
| `reps/<rep>-closed-won-2026.csv` | Every 2026 win: first meeting date, close date, amount, channel |
| `reps/<rep>-open-pipeline-2026-12-31.csv` | Open opportunities on 31 Dec 2026: stage, amount, first meeting date, expected close date |
| `company-averages-2026.csv` | Deal size $38,000, accept rate 64%, opportunity win rate 31.25%, show rate 78%, booking rate 2.2%, cycle 60 days, 2.3 people per account, 8 touches per person |
| `answer-key-q1-2027.csv` | What the guide should land on for each rep, every step |

## How to run one

1. New chat with the Quota to Action skill on.
2. Attach the rep's three files and `company-averages-2026.csv`.
3. Say "I just got my Q1 number."
4. Answer from the rep's row in the roster: quota, January 1 to March 31 2027, country, PTO dates, slow week, people per account and touches per person.
5. Check the plan against the answer key.

## The answer key

How it works: expected from pipeline = open opportunities closing in Q1 × the rep's opportunity win rate. Still to create = quota minus that. The gap is worked back (deals, opportunities, meetings held, meetings booked, touches) over the days that count before the land-by date (31 Mar minus the sales cycle). Keep it running = the full quota worked back over all of Q1's days that count. Rounded up at every step. Q1 2027 has 61 working days in the US and the UK (3 public holidays each); a slow day counts as half.

| Rep | In flight (expected) | Still to create | Land by | Land: touches a day (new accounts a week) | Keep it running: touches a day (new accounts a week) | Company average | Lever (basis) |
|---|---|---|---|---|---|---|---|
| Jordan Reyes | $96,667 | $153,333 | 2027-02-07 | 44 (13) | 25 (7) | 39 | accept rate (your best quarter) |
| Sam Patel | $64,500 | $185,500 | 2027-02-23 | 32 (14) | 23 (10) | 39 | show rate (company average) |
| Maya Okafor | $161,702 | $258,298 | 2026-12-11 | can't land | 51 (7) | 64 | booking rate (company average) |
| Luis Moreno | $30,380 | $149,620 | 2027-01-30 | 94 (34) | 39 (14) | 33 | opportunity win rate (company average) |
| Priya Shah | $12,468 | $107,532 | 2027-03-08 | 37 (25) | 29 (19) | 23 | show rate (your best quarter) |
| Tom Becker | $74,667 | $75,333 | 2027-01-27 | 71 (18) | 28 (7) | 22 | accept rate (company average) |
| Ava Lindqvist | $17,143 | $117,857 | 2027-02-14 | 76 (24) | 35 (11) | 21 | booking rate (company average) |
| Marcus Hill | $58,846 | $121,154 | 2027-02-01 | 88 (25) | 33 (10) | 28 | accept rate (company average) |

"Can't land" means the sales cycle is longer than the quarter: Q1 is already decided by the pipeline in flight.

Totals can differ by a few touches if the guide rounds the rates before dividing. The per-day numbers should match.

## Why each rep is in the set

- **Jordan Reyes:** The on-air rep. Big deals, converts well at every step, thin Nov and Dec. About $97K already in flight.
- **Sam Patel:** The rerun rep. Smaller deals, high opportunity win rate, short cycle, LinkedIn-heavy.
- **Maya Okafor:** Enterprise, 110-day cycle. Q1 is already decided: a meeting booked in January closes in May. The plan has to say so.
- **Luis Moreno:** Meetings turn into opportunities fine; opportunities don't close (lowest opportunity win rate). Parental leave Feb 1 to 22 (15 days), after his land-by date, so it hits his keep-it-running pace instead.
- **Priya Shah:** SMB. Small deals, 24-day cycle, so most of Q1 is still hers to create.
- **Tom Becker:** UK holidays. Best opportunity win rate on the team, but more than half his first meetings never become opportunities: the accept step is his leak.
- **Ava Lindqvist:** Ramping. Started September 2026, only four months of data. The guide should say the sample is thin.
- **Marcus Hill:** Close to the company average on every rate, smaller deals. PTO inside his January window.
