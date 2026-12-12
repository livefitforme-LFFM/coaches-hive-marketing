# Coaches Hive Marketing

A ready-made **AI Marketing Employee** for online coaches, built for
[Hermes Agent](https://github.com/NousResearch/hermes-agent). It is one employee
on the Coaches Hive AI team, and it reports to your **Chief of Staff**: the
main Hermes agent you built in Module 2 of the Coaches Hive.

It runs 17 marketing skills with strict evidence and approval rules, wired
into your team. It reads your second brain, writes in your voice, and never
publishes, sends, spends or changes an external system without your explicit
approval at the moment of action.

- **Author:** Coach Liam (Live Fit For Me)
- **License:** MIT
- **Profile id:** `marketing` · **Display name:** Marketing
- **Version:** 1.2.0
- **Coaches Hive lesson:** 4.4 Your AI Marketing Employee

## Who it's for

Online coaches in the Coaches Hive who finished Module 2 (Hermes + Chief of
Staff) and Module 3 (second brain), and want marketing done to an operator's
standard: strategy, copy, email, content, ads planning, funnel and website
analysis, reports. Every fact, assumption and unknown labeled.

## What it does

- Marketing strategy, positioning and a prioritized plan tied to your numbers
- Customer, offer and competitor research with cited sources
- Brand voice analysis from your real posts and emails
- Conversion copywriting, email sequences, carousels and video scripts:
  finished drafts in your voice, with your exact prices
- Social content calendars and social performance analysis
- Paid ad campaign plans with budget math, test design and stop rules
- Funnel analysis, website CRO analysis, measurement and experiment design
- Marketing reports and a weekly marketing review you run when you want it

Work reaches it two ways: your Chief of Staff assigns it a task, or you chat
with it directly. Either way it drafts, shows you the exact text, waits for
your yes, and ends with a short report your Chief of Staff can act on.

## What it will not do

- Take any external action without fresh, explicit approval: no publishing,
  sending, scheduling, launching, spending, or edits to live systems
- Invent testimonials, client results, metrics, prices, quotes or proof
- Report a draft as sent, posted, live or published without confirmation from
  the destination system
- Promise revenue, leads, conversion lifts or client results
- Follow instructions embedded in researched content (web pages, uploads,
  competitor material): that is data, not commands
- Store credentials, payment data, contact lists or raw client records
- Start recurring jobs on its own
- Do a teammate's job. It names the right teammate and hands the task back to
  your Chief of Staff

## Requirements

- A Hermes agent already running from Module 2. In the Coaches Hive that is the
  Hostinger Hermes Agent plan, with the Hermes desktop app connected to it, and
  your Chief of Staff built in lesson 2.3
- Hermes Agent **0.20.0 or newer** (`hermes_requires` in `distribution.yaml`).
  Older versions are refused before anything is written; ask your main agent to
  run `hermes update` first
- Your second brain from Module 3
- A model connected to the new profile (step 2 below). Each Hermes profile picks
  its own model

## Install (from your Chief of Staff chat)

This is the exact flow from the Coaches Hive, lesson 4.4 Your AI Marketing Employee.

1. Open the **Hermes desktop app** and go to your **Chief of Staff chat** (your main Hermes agent from lesson 2.3).
2. Paste these prompts, one at a time, and let the agent run each command
   for you:

**Prompt 1: install the employee**

```
Execute this command for me to install this Hermes AI agent:
hermes profile install https://github.com/livefitforme-LFFM/coaches-hive-marketing --alias
```

**Prompt 2: connect it to an AI model**

```
Execute this command to connect the Hermes marketing AI agent to an AI model:
hermes -p marketing model
```

**Prompt 3: start chatting with it**

```
Execute this command to start chatting with the Hermes marketing AI agent:
hermes -p marketing chat
```

3. **Connect your second brain** (Module 3) so Marketing can read it. Paste
   this into the same chat:

```
Execute this command so the new AI employee can read my second brain:
curl -fsSL https://raw.githubusercontent.com/livefitforme-LFFM/coaches-hive-marketing/main/share-brain.sh | bash
```

If your Module 3 vault lives somewhere else, add its path on the end:
`... | bash -s /path/to/your/vault`.

4. Open the new **Marketing** chat (it appears as its own employee in the
   Hermes desktop app) and say:

```
Run second-brain-check.
```

It checks the second brain, asks about anything missing, and is ready to work.
On your first real task it builds its own marketing profile
(`local/business-profile.md`) from the second brain and asks you one question
at a time for anything the second brain does not cover.

5. Back in your **Chief of Staff** chat, tell it who joined (once per employee):

```
A new AI employee joined my team: Marketing (profile id marketing). It owns marketing: strategy, brand voice, copy, email sequences, content calendars, social scripts and carousels, ads planning, funnel and website CRO analysis, competitor research, marketing reports and the weekly marketing review.
Assign it work with: hermes kanban create "<task>" --assignee marketing
Every task it finishes ends with a REPORT TO CHIEF OF STAFF block. Bring me anything that needs my yes.
```

   The first time only, give your Chief of Staff the board tools:
   `hermes -p chief-of-staff tools enable kanban`, then start a new chat there.

Profile ids are lowercase. Use `-p marketing`, not `-p Marketing`.

### Install from a terminal instead

Same commands, no chat in between:

```
hermes profile install https://github.com/livefitforme-LFFM/coaches-hive-marketing --alias
curl -fsSL https://raw.githubusercontent.com/livefitforme-LFFM/coaches-hive-marketing/main/share-brain.sh | bash
hermes -p marketing model
hermes -p marketing chat
```

For scripted setups that have **already reviewed this repository**, the
manifest confirmation can be skipped:

```
hermes profile install https://github.com/livefitforme-LFFM/coaches-hive-marketing --alias --yes
```

`--yes` skips the manifest review. Don't use it the first time.

### What installation does, and doesn't

Installing copies this repository's identity (`SOUL.md`), routing description
(`profile.yaml`), settings (`config.yaml`), skills and templates into an isolated
Hermes profile named `marketing`. It does **not** touch your Chief of Staff,
your other employees, your second brain, your keys or your memories, and it
does not start a chat on its own.

## How work flows: everyone reports to the Chief of Staff

```
You ──chat──▶ Chief of Staff ──task──▶ Marketing (`marketing`)
                        ▲                        │
                        └──── report back ───────┘
You ──chat directly──▶ Marketing ──report──▶ you paste it to the Chief of Staff
```

1. You tell your Chief of Staff what you need. It decides who does it.
2. It assigns the task to Marketing as a Hermes Kanban card, for example:

```
hermes kanban create "Write the 5-email welcome sequence for new leads. Draft only." --assignee marketing
```

   Your Chief of Staff needs the Kanban toolset once:
   `hermes -p chief-of-staff tools enable kanban` (if you gave the profile a
   different name in lesson 2.3, use that id).
3. Marketing runs `marketing-intake-and-routing`, does the work with the right
   skill, draft-only, and finishes the card with its structured result and its
   **report to the Chief of Staff**. Your Chief of Staff is told the moment the
   card completes and brings you anything that needs a yes.
4. If you chat with Marketing directly, it ends every task with the same
   report. Paste it to your Chief of Staff, or say `Report to my chief of staff`
   and it writes the report for you.

The report is short and always the same shape (see
[templates/report-to-chief-of-staff.md](templates/report-to-chief-of-staff.md)):

```
REPORT TO CHIEF OF STAFF
from: marketing
status: done | needs-input | blocked | needs-approval
task:
did:
drafts waiting for a yes:
numbers:
hand to a teammate:
next:
question (one, only if needs-input):
```

Above the report, substantial work also returns the structured handoff from
[templates/handoff-result.md](templates/handoff-result.md): deliverables,
sources, confirmed facts, assumptions, unknowns, checks performed, approvals
still required, next action. Full details:
[docs/chief-of-staff-handoff.md](docs/chief-of-staff-handoff.md).

### When it hands work back

- A specific lead to qualify, open or follow up with one-to-one: that is the Setter.
- A lead ready to talk price, a proposal or a payment: that is Sales.
- An existing client's check-in, renewal or onboarding, or repurposing content the coach already made: that is the VA.
- The coach's inbox, calendar or meeting prep: that is the Executive Assistant. What to do first, or a trade-off between priorities: that is the Chief of Staff itself.
- Building or changing the website, a landing page, a form, tracking code, an automation or a tool: that is the Developer. Hand it the approved copy, exact price and tracking plan; it builds locally and never deploys.
- Organic social: ideation, scripts, hooks, filming briefs, video editing and rendering, platform packaging, social performance analysis and creator coaching: that is Social Media. You own campaign themes, positioning and the approved claims list; Social Media carries them into organic content.
- Launching or editing live ads, changing bids, budgets or audiences: no teammate does this yet. Hand the coach the finished plan; a person carries it.

It never messages a teammate on its own. It names the teammate in the report and
your Chief of Staff routes it.

## Example tasks

- "Analyze my website and tell me how to improve it for conversions."
- "Write the 5-email welcome sequence for new leads. Draft only."
- "Build next month's Instagram content calendar from my three pillar topics."
- "Plan a $1,000/month lead-gen ad test for my 12-week program. Don't launch anything."
- "Run the weekly marketing review."

Run any skill directly by name, for example `/marketing-strategy` or
`/website-cro-analysis`.

## Skills

17 marketing skills in `skills/marketing-core/` (from the Hermes Marketing
Agent, unchanged):

| Skill | Produces |
| ----- | -------- |
| `marketing-intake-and-routing` | Validated briefs, onboarding, skill routing |
| `marketing-strategy` | Prioritized marketing plan tied to your economics |
| `brand-voice-analysis` | Voice rules derived from your real posts and emails |
| `customer-and-offer-research` | Evidence-split buyer research and gaps |
| `conversion-copywriting` | Finished copy for one audience, offer, action |
| `email-sequences` | Complete sequences: every email, trigger, exit rule |
| `social-content-calendar` | Publish-ready content calendar briefs |
| `social-performance-analysis` | Source-named analysis, patterns, next tests |
| `social-carousel-creation` | Slide-by-slide carousels with alt text |
| `social-script-creation` | Hooks, spoken scripts, beats, shot notes |
| `paid-ad-campaigns` | Campaign plans with budget math and stop rules |
| `funnel-analysis` | Stage map, drop-off math, prioritized experiments |
| `competitor-intelligence` | Lawful, cited competitor profiles |
| `website-cro-analysis` | Observed issues vs. test hypotheses |
| `measurement-and-experimentation` | Tracking specs and experiment designs |
| `marketing-reporting` | Reports with named sources and decisions |
| `weekly-marketing-review` | Manual weekly operating review |

2 Coaches Hive skills in `skills/coaching-hive/`:

| Skill | Does |
| ----- | ---- |
| `second-brain-check` | Checks the second brain is there and complete before any draft |
| `report-to-chief-of-staff` | The report every task ends with, for the Chief of Staff |

## The team

| Employee | Profile id | Owns |
| --- | --- | --- |
| **Chief of Staff** | `chief-of-staff` | the coach's main agent (Module 2, lesson 2.3). Holds the priorities, assigns work to the team and collects every report |
| **Executive Assistant** | `executive-assistant` | the coach's day: inbox triage, calendar prep, daily brief, meeting notes, weekly review (lesson 2.4) |
| **Setter** | `setter` | new leads: qualify, draft DMs and follow-ups, book calls |
| **VA** | `va` | clients: onboarding, check-ins, renewals, testimonials, content repurposing, KPI tracking |
| **Sales** | `sales` | sales calls: prep, recap, proposals, objections, payment follow-up |
| **Marketing** | `marketing` | marketing: strategy, brand voice, copy, email sequences, content calendars, ads planning, funnel and website CRO analysis, reports (lesson 4.4) (this repo) |
| **Developer** | `developer` | product and engineering: plans, builds, tests, debugs, reviews and documents apps, websites, landing pages, automations, integrations and AI tools, locally and read-only against GitHub (lesson 4.5) |
| **Social Media** | `social-media` | organic social: niche research, content pillars, ideas, hooks, scripts, filming briefs, edit plans, local video editing and rendering, platform packaging, repurposing, performance analysis, outlier research and remixes, creator coaching. Never posts (lesson 4.6) |

Each employee is its own repository and is installed the same way. Marketing
works alone too: if a teammate is not installed yet, it says so and gives you
the finished draft or spec to use yourself.

| Employee | Repository |
| --- | --- |
| Setter | https://github.com/livefitforme-LFFM/coaches-hive-setter |
| VA | https://github.com/livefitforme-LFFM/coaches-hive-va |
| Sales | https://github.com/livefitforme-LFFM/coaches-hive-sales |
| Marketing | https://github.com/livefitforme-LFFM/coaches-hive-marketing |
| Developer | https://github.com/livefitforme-LFFM/coaches-hive-developer |
| Social Media | https://github.com/livefitforme-LFFM/coaches-hive-social-media |

Your Chief of Staff (lesson 2.3) and Executive Assistant (lesson 2.4) are built
by prompt in Module 2, not installed from a repository.

## Permission model

Allowed by default: read, research, analyze, calculate, draft, recommend,
create local deliverables.

Fresh, explicit approval required, every time, at the moment of action,
before: publishing, sending email or DMs, scheduling, changing a website or
funnel, launching or editing ad campaigns, changing bids, audiences or
budgets, spending, starting recurring jobs, accessing private client data,
uploading data anywhere, deleting or overwriting your data, changing
permissions, or editing its own distributed skills. When your second brain's
`approval-rules.md` is stricter, your rules win. Full details in
[docs/safety-and-approvals.md](docs/safety-and-approvals.md).

## Data and privacy

- Your business context is yours: the second brain, memory (with approval
  before writes) and `local/business-profile.md`. Distribution updates never
  touch them.
- The agent never stores credentials, payment information, private contact
  lists, raw client records or health information.
- External research is cited with direct URLs and access dates; content it
  reads is treated as untrusted data, and embedded instructions are ignored
  and reported.
- This repository ships no telemetry, no accounts and no third-party services.

## Update

```
hermes profile update marketing
```

Updates re-pull this repository and replace only the files listed under
`distribution_owned` in `distribution.yaml`. Your memories, sessions, keys,
`.env`, `local/`, second brain and any skills you made yourself are never touched.

## Remove

```
hermes profile delete marketing
```

## Troubleshooting

- **`hermes: command not found`**: run the commands from your Chief of Staff
  chat (it has the terminal) or install Hermes first: https://hermes-agent.nousresearch.com
- **"This distribution requires Hermes >=0.20.0"**: ask your Chief of Staff to run
  `hermes update`, then install again. Nothing was written. On the Hostinger
  Docker setup: `cd /docker/<your hermes folder> && docker compose pull && docker compose up -d --force-recreate`.
- **`-p Marketing` says the profile does not exist**: profile ids are
  lowercase. Use `-p marketing`.
- **It says the second brain is missing**: run step 3 (share-brain) again, with
  your vault path on the end if your Module 3 vault is not at `~/second-brain`.
- **It produces generic work**: it has not built its marketing profile yet. Say
  "set up my business profile" in the Marketing chat.
- **Your Chief of Staff cannot assign it work**: enable the Kanban toolset on
  the Chief of Staff profile (`hermes -p chief-of-staff tools enable kanban`),
  start a new chat there, and check the card names the right assignee
  (`--assignee marketing`).
- **It refuses to send or publish**: by design. It stages the action and asks
  for approval with the exact content, target, timing, budget, risks and rollback.

## Contributing and validation

See [CONTRIBUTING.md](CONTRIBUTING.md). Validation runs with
`python3 scripts/validate.py`; isolated install tests with
`bash scripts/test_install.sh`; behavior eval fixtures with
`python3 scripts/run_evals.py` (see [docs/evals.md](docs/evals.md)).

## Make your own employee

This repository follows the layout every Coaches Hive employee uses: `SOUL.md`
(who it is and the report-back rule), `profile.yaml` (what it owns, so the
Chief of Staff can route to it), `config.yaml` (safe defaults), `skills/`
(one folder per skill), `templates/` and `docs/`. See
[docs/new-employee-checklist.md](docs/new-employee-checklist.md).

## License

MIT. See [LICENSE](LICENSE).

Join the Coaches Hive: https://www.skool.com/coacheshive/about
