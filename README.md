# Skill-Builder

More than 140 Claude skills for people who run go-to-market. Free. One folder each.

I built every one of these to do a job in a real seat first, then stripped out my CRM fields and my thresholds so you can put yours in. Browse the catalog at [thesalesoperator.ai/skills](https://thesalesoperator.ai/skills).

## What a skill is

A skill is a folder with a `SKILL.md` in it. Claude reads the description, and when you ask for something that matches, it runs the skill. You don't write code and you don't wire an API.

Every skill here follows the same shape:

- **What this does**, in a paragraph
- **What you'll need**. Every skill runs on what you paste in today. Connect a CRM or an enrichment tool and it gets sharper, but it's never required
- **Customize this for yourself**. Your CRM, your fields, your thresholds. A skill wired to mine is useless to you
- **It asks before it guesses.** A missing detail is a question, not a blank it fills in

## Install one skill

No clone needed. Swap `<name>` for the folder name under [`skills/`](skills/).

```bash
mkdir -p ~/.claude/skills/<name> && curl -fsSL https://raw.githubusercontent.com/heath-gtm/Skill-Builder/main/skills/<name>/SKILL.md -o ~/.claude/skills/<name>/SKILL.md
```

Restart Claude Code and it shows up in your skill list.

## Install everything

```bash
git clone https://github.com/heath-gtm/Skill-Builder.git
cp -r Skill-Builder/skills/* ~/.claude/skills/
```

## Install a playbook

A playbook is a bundle: a handful of skills that solve one problem, in the order you'd run them. This repo is a Claude Code plugin marketplace, so you can add it once and install by name.

```
/plugin marketplace add heath-gtm/Skill-Builder
/plugin install icp-cortex@built-gtm
```

Not on Claude Code? [INSTALL.md](INSTALL.md) covers Cowork and building a `.skill` file from source.

## The playbooks

| Playbook | Area | What it's for |
|---|---|---|
| `build-your-operator-system` | Foundations | Build your operator system |
| `run-your-gtm-on-github` | Foundations | Run your GTM on GitHub |
| `superhuman-docs-operator-pack` | Productivity | Build docs in Superhuman Docs that look senior, not junior |
| `icp-cortex` | AI-native GTM | ICP Cortex |
| `build-ai-native-gtm` | AI-native GTM | Build the AI-Native GTM Operating System |
| `ep1-run-the-loop` | AI-native GTM | Run the GTM loop on one workflow |
| `ep2-build-context-repo` | AI-native GTM | Build your GTM context repo this week |
| `ep3-signal-to-motion` | AI-native GTM | Wire a signal to a booked motion |
| `ep4-close-the-loop` | AI-native GTM | Close the loop so GTM compounds |
| `get-found-in-ai` | Strategy | Get found in the AI era (AEO/GEO) |
| `icp-playbook` | Strategy | Nail your ICP, then act on it |
| `persona-playbook` | Strategy | Find and message your core personas |
| `gtm-plan` | Strategy | Build a GTM plan you can defend |
| `ai-native-motion` | Strategy | Stand up an AI-native GTM motion |
| `diagnose-the-miss` | Strategy | Diagnose why you are missing the number |
| `reprice-to-derisk-revenue` | Strategy | Reprice to de-risk your revenue |
| `book-a-meeting` | Sales development | Book a meeting at a target account |
| `founder-led-sales` | Sales development | Run founder-led sales, then hand it off |
| `run-a-deal` | Sales | Run a deal from discovery to signature |
| `win-the-competitive-deal` | Sales | Win a deal against an incumbent |
| `score-the-market` | Sales | Score the whole market, then work the top |
| `win-the-committee` | Sales | Win the whole buying committee |
| `work-the-deal-signals` | Sales | Work the deal signals before the forecast slips |
| `save-a-renewal` | Customer success | Save an at-risk renewal |
| `grow-an-account` | Customer success | Find and land the next expansion |
| `onboard-a-customer` | Customer success | Get a new customer to value, and keep them |
| `win-back-churned` | Customer success | Win back churned logos |
| `win-back-the-churned` | Customer success | Win back a churned customer |
| `fix-the-funnel` | RevOps | Find the funnel leak and fix it |
| `learn-from-every-close` | RevOps | Turn closed deals into a repeatable edge |
| `revops-foundation` | RevOps | Stand up the RevOps foundation |
| `weekly-revenue-cadence` | Leadership | Run the weekly revenue cadence |
| `ramp-a-rep` | Leadership | Ramp a new rep to quota, fast |
| `launch-a-product` | Marketing | Take a product or feature to market |
| `build-a-partner-channel` | Marketing | Build a partner channel that produces pipeline |
| `content-engine` | Marketing | Run the content engine |

New here? Start with `icp-cortex`. Everything downstream reads better once your ICP is in a shape your AI can load.

## What's in the repo

```
.
|-- skills/            <- the catalog. One folder per skill, each with a SKILL.md
|-- plugins/           <- the playbooks. Each one bundles skills with a guide
|-- .claude-plugin/    <- marketplace.json, what Claude Code reads to list the playbooks
|-- plugins.json       <- the playbook index the website reads
|-- scripts/           <- packaging and validation (package_skill.py, quick_validate.py)
|-- templates/         <- the starting point for a new skill
|-- scheduled/         <- skills that run on a schedule
|-- INSTALL.md         <- install paths for Cowork and Claude Code
\-- SFDC_FIELD_LIBRARY.md
```

Install from `skills/`. The skill folders sitting at the repo root are earlier copies and a few of my own working skills. They aren't the catalog.

## Make them yours

Open the `SKILL.md`, find the "Customize this for yourself" block, and change it. That's the whole job. Break them, fix them, make them better than I did.

Two things hold across all of them. They never send anything for you. And they tell you what they couldn't verify.

## License

MIT. See [LICENSE](LICENSE).

Built by [Heath Barnett](https://github.com/heath-gtm). The writing and the playbooks are at [thesalesoperator.ai](https://thesalesoperator.ai).
