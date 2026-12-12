# Architecture

This repository is a native **Hermes Profile Distribution**. Installing it
creates (or updates) a persistent Hermes profile named `marketing`: an employee
with its own configuration, memory, sessions and skills that survives across
chats and reports to the coach's Chief of Staff.

## Layers

| Layer | Files | Job |
| --- | --- | --- |
| Distribution manifest | `distribution.yaml` | Name, version, license, Hermes version floor, and the exact list of files the distribution owns |
| Routing metadata | `profile.yaml` | Display name and the description the Chief of Staff and the Kanban orchestrator read to decide what to assign here |
| Identity | `SOUL.md` | Who the employee is, its rules, its team, and the report every task ends with |
| Configuration | `config.yaml` | Safe defaults: approvals before memory or skill writes, no auto-approved subagents |
| Skills | `skills/marketing-core/` | 17 marketing skills, one directory per skill, each with its trigger, procedure, output contract, verification checklist and a skill-local `templates/` directory holding its deliverable format |
| Hive skills | `skills/coaching-hive/` | `second-brain-check` and `report-to-chief-of-staff` |
| Templates | `templates/` | Task brief, result handoff, approval request, business profile, and the report to the Chief of Staff |

Everything else (`README.md`, `docs/`, `evals/`, `examples/`, `scripts/`,
`share-brain.sh`, `CHANGELOG.md`) is for people and never ships into the
installed profile.

## Distribution-owned vs coach-owned

`distribution_owned` in the manifest is the full list of what `hermes profile
update marketing` may replace. Everything the coach owns stays:

- `.env`, keys and connected accounts
- memories and sessions
- the second brain (`~/second-brain`, shared across profiles by `share-brain.sh`)
- config overrides
- `local/`, including `local/business-profile.md`, the marketing context built during onboarding
- any skill outside `skills/marketing-core/` and `skills/coaching-hive/`

## Control flow

```
Coach ──chat──▶ Chief of Staff ──Kanban card──▶ marketing worker
                        ▲                              │
                        └──── kanban_complete(report) ─┘
Coach ──direct chat──▶ marketing ──report at the end of the reply──▶ Coach ──paste──▶ Chief of Staff
```

1. Work arrives as a Kanban card with a brief, or as a direct chat message.
2. `second-brain-check` makes sure the facts are there.
3. `marketing-intake-and-routing` validates the brief and picks the smallest
   skill set; the skill runs its procedure and verification checklist.
   Nothing is sent.
4. The result returns as the structured handoff (`templates/handoff-result.md`)
   and the reply ends with the report (`templates/report-to-chief-of-staff.md`), which
   is also the card's result when the work came through Kanban.
