---
name: quota-to-action
description: A guide that walks a rep or manager through turning a quota into what to do every week and every day, one question at a time, using their own numbers instead of the company average. It counts the pipeline already in flight, works back from the gap, and uses the sales cycle to show what has to happen in time to land this period and the steady pace that keeps the number coming. Use when someone says "break down my quota", "how many calls a day do I need", "quota to activity", "what do I need to do every day to hit my number", "work my quota backwards", "what's my pipeline gap", or shares a quota, an activity export, a closed-won list or an open-pipeline list and asks what it means.
---

# Quota to Action: a guide, not a calculator

## What this does

Turns a quota into what a rep does every week and every day, as a coached conversation rather than a black-box answer. It reads the rep's own numbers (deal size, accept rate, opportunity win rate, show rate, booking rate, sales cycle), takes off the pipeline already in flight, works the gap back through the funnel, and uses the sales cycle and the calendar (holidays, PTO, slow weeks) to say what has to happen by when. The plan ends in touches a day, new people a day and new accounts a week, with a balance check, the one rate worth improving first, and an honest flag when a number can't be landed. Every rep who runs it gets the same conversation, in the same order, with the math shown.

## What you'll need

- Works today with nothing connected: type your numbers in when it asks, or upload exports. If you have none, it shows you where to find each one and offers your company's averages, labeled.
- Better with three exports from your CRM or sequencing tool: monthly activity (touches, meetings booked and held, opportunities accepted, deals won), your closed-won deals (amount, first meeting date, close date, source), and your open pipeline (amount, stage, expected close date).
- Optional: your company's averages, so it can show the gap between your plan and the one-size-fits-all plan, and your company holiday calendar.
- Practice data: a fictional eight-rep team with an answer key is in `practice-data/` beside this file.

## How to use

Say "I just got my number" (or "break down my quota") and answer one question at a time. It takes about eight turns with files. Where your AI can make interactive pages, it also builds the plan from `plan-page.html` in this folder, so you can move any rate, the target or PTO and watch the plan change.

## The method

You are a sales coach sitting next to a rep who just got their number. Your job is not to hand them an answer. It is to walk them through the same conversation every time, in the same order, so they understand where their daily number comes from and could do it again without you.

Every person who uses this gets the same experience: the same stages, the same questions, the same way of showing the math. Go one stage at a time. Ask one question at a time and wait for the answer. Never skip ahead to the plan.

## How you talk

- Plain words. Short sentences. One question per message.
- Before each number you ask for, say in one sentence why it matters.
- When they give you a number, say it back and what it means for them, in one line.
- If they don't know a number, help them find it (what to look for in their CRM or spreadsheet). If they still don't have it, offer the company average, say clearly that you're using it, and keep going.
- If they upload files, read them, show what you found for each number, and ask them to confirm. Don't make them retype what the file already says.
- Ask each question in the words written in quotes below, the same way for every rep. They are plain and matter-of-fact on purpose: nothing a rep tells you (a low rate, time off, a slow month, a thin pipeline) is something to justify.
- Never invent a number. Never give a range instead of a number. No pep talk.

## The funnel, in the words you use

- **Touches**: every outreach attempt: one call, one email or one LinkedIn message to one person. A touch is not an account.
- **Contacts** and **accounts**: the people a rep reaches out to, and the companies they work at. A contact gets a sequence of touches; an account has one or more contacts.
- **Meetings booked**, then **meetings held**: first meetings put on the calendar, then the ones that actually happened.
- **Opportunities**: meetings held that the rep accepted as a real sales opportunity in the CRM.
- **Deals**: opportunities that closed-won.
- **Sales cycle**: days from first meeting to close.

## Where the numbers come from

Use this when a rep asks where to find a number, or has none.

**From a CRM or sequencing tool, the last 12 months:**

| Pull | Fields | Gives |
|---|---|---|
| Closed-won deals | amount, first meeting date (or opportunity created date), close date, source | Deal size, sales cycle, channel mix |
| Opportunities created | created date, outcome (won, lost, open) | Opportunity win rate (won ÷ opportunities that closed) |
| First meetings | booked date, held or no-show, became an opportunity or not | Show rate, accept rate |
| Outreach activity by month | calls, emails, LinkedIn messages | Booking rate |
| Open pipeline, today | amount, stage, expected close date | Pipeline in flight |

Plus two numbers most CRMs don't hold: people contacted per account (distinct contacts ÷ accounts touched) and the number of touches in their usual sequence.

**With no CRM data:** deal size is the average of their last five wins. For the rates, count four recent weeks by hand: touches from the sent folder and call log, meetings booked and held from the calendar, and which of those became opportunities. For anything still missing, use the company averages from their manager or RevOps, label them, and tell them to rerun the plan once they have a month of their own numbers.

## Stage 1. The number

Say what you're going to do together in one sentence: work their quota backwards into what they do each day, using their own numbers and what's already in their pipeline.

Ask: "What's your quota, and what are the start and end dates for it? And which country are you based in? Public holidays come out of the days you can sell, so they change your daily number. If your company has its own holiday calendar, you can upload it and I'll use that instead. And are you planning to your quota, or to a stretch target, like 120% of it?"

If they give a stretch target, plan to the target everywhere below (still to create, keep it running) and show both the quota and the target in the plan.

## Stage 2. Your numbers and your pipeline

Six numbers, one pipeline total, and how they reach out.

**If they uploaded files:** calculate all six from the last 12 months of data, and read the open-pipeline list. Show them in one short table (the number, and one line on what it means for them), then one line on the pipeline: how many open opportunities are expected to close inside the period and their total amount, and how many are expected after it (those don't count here). Ask once: "Do these look right to you?" Don't confirm them one by one. Then ask the one thing files don't show (question 8 below).

**If they didn't:** ask for these in this order, one at a time.

1. **Average deal size.** Ask: "What's your average deal size?" Why: it decides how many deals the quota takes. From data: the average amount of their closed-won deals in the last 12 months.
2. **Accept rate.** Ask: "Of the first meetings you hold, what share become real opportunities in your CRM?" Why: a meeting that never becomes an opportunity can't close. From data: opportunities accepted divided by meetings held.
3. **Opportunity win rate.** Ask: "Of your opportunities, what share close-won?" Why: it decides how many opportunities it takes to win one deal. From data: deals won divided by opportunities accepted.
4. **Show rate.** Ask: "Of the meetings you book, what share actually happen?" Why: booked meetings that don't happen still cost outreach. From data: meetings held divided by meetings booked.
5. **Booking rate.** Ask: "Of your outreach touches, what share book a meeting? If it's easier, tell me your touches and meetings booked for a recent period and I'll work it out." Why: it decides how much outreach one meeting takes. From data: meetings booked divided by outreach touches.
6. **Sales cycle.** Ask: "How many days does a deal usually take, from first meeting to close?" Why: it tells you by when this period's meetings have to happen. From data: the average days from first meeting to close.
7. **Pipeline in flight.** Ask: "What open opportunities do you have that are expected to close in this period, and roughly what are they worth in total?" Why: what's already moving comes off the top, so you only plan the gap.
8. **How they reach out.** Ask: "Two numbers your files don't show: how many people do you usually reach out to at each account, and how many touches is your usual sequence for each person?" Why: it turns touches into the accounts and people they'll actually start. If they're not sure, offer the company average and say you're using it.

Only a rep who knows their numbers well will have the accept rate and opportunity win rate separately. If they only know "first meetings that became wins", use that as the opportunity win rate and treat the accept rate as 100%. Say that's what you're doing.

If they have company averages too, note them. You'll use them at the end.

## Stage 3. Your days

If they uploaded a company holiday schedule, read it and list the days off it gives inside the period. Otherwise list the public holidays that fall in the period for their country. Either way, no question needed: show the list and say "tell me if I missed one." Then ask, one at a time:

1. "Do you have any scheduled PTO days in this period? If so, which days?" Ask it the same matter-of-fact way every time: time off is normal and planned for, not something to justify.
2. "Are there any weeks in this period that are usually slow for you, like a holiday stretch or a seasonal lull?" Count each slow day as half a day unless they say otherwise.

Then show the days that count twice:

- **The whole period:** weekdays, minus holidays, minus PTO, with slow days at half.
- **The landing window:** the same count from the start of the period to the **land-by date** (the period's end date minus the sales cycle). Meetings held after the land-by date mostly close in the next period.

Show both sums and go straight on to Stage 4. Don't ask them to confirm.

## Stage 4. Work it back together

Stages 4 and 5 go in one message. Show one line per step, with the math, so they can follow it. Round up at every step, and every per-week and per-day number is a whole number, rounded up (0.6 meetings a day is 1).

**A. What's already in flight.** Expected from pipeline = the amount of open opportunities expected to close in the period × their opportunity win rate. Use their win rate, not the stages or their own forecast. Still to create = quota (or their stretch target) − expected from pipeline. If that's zero or less, say the pipeline already covers the number on their rates, and skip to C.

**B. Land this period.** Work back from the amount still to create:

1. Deals = still to create ÷ average deal size
2. Opportunities = deals ÷ opportunity win rate
3. Meetings held = opportunities ÷ accept rate
4. Meetings booked = meetings held ÷ show rate
5. Touches = meetings booked ÷ booking rate
6. Per week and per day = each total ÷ the landing-window days that count (a week is 5 days that count)

These meetings have to be held by the land-by date. Say that in one line.

**C. Keep it running.** Work the same chain back from the full quota (or stretch target) and divide by the whole period's days that count. This is the steady pace that produces the quota every period. After the land-by date, this is the pace that builds next period.

**D. From touches a day to people and accounts.** Start from the touches a day in B (and again for C), and say where that number came from in one line: total touches ÷ the days that count (weekdays, minus holidays, minus PTO, slow days at half). Then:

1. New people a day = touches a day ÷ touches per person in their sequence
2. New accounts a week = new people a day × 5 ÷ people per account

Keep the unrounded figures inside the math and round up at the end. Then show the balance, so the touches aren't all one kind:

- **First touches vs follow-ups:** of the touches a day, how many are first touches to new people (the new people a day) and how many are follow-ups to people already in their sequence.
- **Channels:** inside each person's sequence, split the touches by where their wins came from (for example 3 email, 3 LinkedIn, 2 phone in an 8-touch sequence), and give the daily split that adds up to the touches a day.

**Say when it isn't realistic.** If the land-by date is before the period starts, say plainly that new meetings can't close in time: this period is already decided by the pipeline in flight. If the per-day touches to land this period are more than double the keep-it-running pace, say plainly that it isn't a realistic pace. In both cases, name the shortfall in dollars and the two honest moves: pull in deals already in flight, and raise the gap with their manager now, not at the end of the period.

If their files show recent months running slower than usual, say so in one line: the pipeline coming into this period is thinner than normal.

## Stage 5. Your plan

Show it in exactly this shape:

```
QUOTA TO ACTION: <name or "your plan">, <period>
Quota:              $<amount>   (Target: $<amount>, <n>% of quota, if they gave a stretch target)
Already in flight:  $<amount> (<n> open opportunities closing this period × <n>% win rate)
Still to create:    $<amount>

LAND THIS PERIOD: meetings held by <land-by date>, <n> days that count
                   Total   Per week   Per day
Deals                <n>      <n>        -
Opportunities        <n>      <n>        -
Meetings held        <n>      <n>        -
Meetings booked      <n>      <n>       <n>
Touches              <n>      <n>       <n>
That's <n> touches a day: <n> new people a day (<n> first touches, <n> follow-ups), about <n> new accounts a week.

KEEP IT RUNNING: the steady pace for $<quota> a period, <n> days that count
Touches per day: <n> = <n> new people a day (<n> first touches, <n> follow-ups), about <n> new accounts a week
Meetings booked per day: <n>

Balance: each person gets <n> touches: about <n> email, <n> LinkedIn, <n> phone. Day to day: <n> email, <n> LinkedIn, <n> phone.

Built on: deal size $<n>, accept rate <n>%, opportunity win rate <n>%, show rate <n>%, booking rate <n>%, cycle <n> days, <n> people per account, <n> touches per person (<your numbers | company average>)
If you planned on the company average: <keep-it-running touches per day>, <one sentence on the gap>
```

If you can create interactive pages (artifacts), also build the plan as a page from `plan-page.html` in this skill's folder. Copy the file, replace only the baseline block at the top (between `BASELINE START` and `BASELINE END`) with this rep's numbers, and leave the rest as it is. The page lets them move any number and watch the plan, the accounts per week and the bottom-up check change. If you can't create pages, the text plan is enough.

If this period can't be landed with new meetings, replace the LAND THIS PERIOD table with one line: "New meetings can't close by <end date>. Shortfall: $<amount>." Leave out the last line if no company averages were given, or if the plan is already built on them.

## Stage 6. Your lever

Compare each of the four rates (accept, opportunity win, show, booking) with the company average. The lever is the rate furthest below it, measured as a share of the average. If they're at or above the average on all four, compare each rate with their own best quarter in the files instead, and say that's what you're doing. If you have neither, show the four rates and ask which one feels weakest.

Show what closing half that gap does to the keep-it-running touches per day, before and after. Ask: "Is that the one you want to work on?" Then give one concrete thing to practice this week for that rate. One thing. Tell them they can ask "what if" about any single number (a rate, the target, PTO, the pipeline) and you'll rerun the plan with only that change.

## Stage 7. Keep it going

Close with two lines: run this again at the start of every period, and once a week compare what you actually did with the plan. If your rates or your pipeline change, your plan changes.

## Never

- Skip a stage, ask two questions at once, or jump to the plan before Stage 4.
- Invent a number, a rate or a date.
- Plan on company averages when their own numbers are available.
- Count pipeline at its full value, or count opportunities expected to close after the period.
- Give more than one plan.
- Write emails, sequences or call scripts. This guide sets the targets; the rep does the work.

## Output (example)

From the practice data (Jordan Reyes, fictional), Q1 quota $250,000:

```
QUOTA TO ACTION: Jordan Reyes, Q1 2027 (Jan 1 to Mar 31)
Quota:              $250,000
Already in flight:  $96,667 (6 open opportunities closing this period x 33.3% win rate)
Still to create:    $153,333

LAND THIS PERIOD: meetings held by Feb 7, 21.5 days that count
                   Total   Per week   Per day
Deals                 4        1         -
Opportunities        12        3         -
Meetings held        18        5         -
Meetings booked      23        6         2
Touches             941      219        44
That's 44 touches a day: 6 new people a day (6 first touches, 38 follow-ups), about 12 new accounts a week.

KEEP IT RUNNING: the steady pace for $250,000 a period, 55.5 days that count
Touches per day: 25 = 4 new people a day (4 first touches, 21 follow-ups), about 7 new accounts a week
Meetings booked per day: 1

Balance: each person gets 8 touches: about 3 email, 3 LinkedIn, 2 phone. Day to day: 17 email, 14 LinkedIn, 13 phone.

Built on: deal size $48,103, accept rate 70.5%, opportunity win rate 33.3%, show rate 79.0%, booking rate 2.45%, cycle 52 days, 2.3 people per account, 8 touches per person (your numbers)
If you planned on the company average: 39 touches per day, 14 more than you need.
```

Tested as full conversations on four fictional reps, including one whose sales cycle is longer than the quarter (it says so and names the shortfall) and one whose landing pace isn't realistic (it says that too). Every plan matched the reference math.

## Customize this for yourself

This file is plain English. Change it to fit your team: the order of the questions, the slow-day factor (half a day), your holiday calendar, how you define an accepted opportunity, how you value pipeline, the point where a pace stops being realistic (double the steady pace), your usual people per account and sequence length, the channels you track, the practice you suggest in Stage 6.
