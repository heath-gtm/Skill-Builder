# Quota to Action

> Turn a quota into what to do every week and every day, on your own numbers instead of the company average. A coached conversation, not a calculator: it takes off the pipeline you already have, works the gap back through your funnel, counts your real selling days (holidays, PTO, slow weeks), and lands on touches a day, new people a day and new accounts a week, with the math shown at every step.

## Install

**Claude app (claude.ai or desktop):** download `quota-to-action.zip` from this folder and upload it under Skills. Then say "I just got my number."

**Claude Code:** paste this into your terminal:

```bash
mkdir -p ~/.claude/skills/quota-to-action && curl -fsSL https://raw.githubusercontent.com/heath-gtm/Skill-Builder/main/skills/quota-to-action/SKILL.md -o ~/.claude/skills/quota-to-action/SKILL.md && curl -fsSL https://raw.githubusercontent.com/heath-gtm/Skill-Builder/main/skills/quota-to-action/plan-page.html -o ~/.claude/skills/quota-to-action/plan-page.html && echo "Installed quota-to-action. Restart Claude Code."
```

**ChatGPT, Gemini or Copilot:** paste the contents of `SKILL.md` into a custom GPT, Gem or agent's instructions.

## Try it on practice data first

`practice-data/` holds a fictional eight-rep sales team: each rep's monthly activity, closed-won deals and open pipeline, the company averages, and an answer key with the plan the skill should land on for every rep. Attach one rep's three files and the averages, say "I just got my Q1 number", and answer from that rep's row in `team-roster-q1-2027.csv`.

## What's in this folder

| File | What it is |
|---|---|
| `SKILL.md` | The skill: one page of plain English. Edit it to coach the way you coach |
| `plan-page.html` | The interactive plan page the skill builds where your AI can make pages: move any rate, the target or PTO and watch the plan change |
| `quota-to-action.zip` | The two files above, packaged for upload to the Claude app |
| `practice-data/` | Fictional team data and the answer key |

Browse the full library at **[builtgtm.ai/tools](https://builtgtm.ai/tools)**.
