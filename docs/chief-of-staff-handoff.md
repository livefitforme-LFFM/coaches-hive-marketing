# Chief of Staff handoff

Every Coaches Hive employee reports to the coach's **Chief of Staff**: the
main Hermes agent built in Module 2, lesson 2.3 (profile `chief-of-staff`). The
Executive Assistant from lesson 2.4 is a teammate, not the hub: it reports to the
Chief of Staff too.
The Marketing never acts as the hub itself and never messages a teammate
directly. This page is the contract between the two.

## The team

| Employee | Profile id | Owns | Marketing hands back when |
| --- | --- | --- | --- |
| **Chief of Staff** | `chief-of-staff` | Priorities, assignment, results, the coach's goals | Always: it is the hub |
| **Executive Assistant** | `executive-assistant` | The coach's inbox, calendar, briefs, meeting prep | The task is about the coach's inbox, calendar or meeting prep |
| **Setter** | `setter` | New leads: qualify, openers, follow-ups, booking | A new lead who has not booked yet |
| **VA** | `va` | Clients: onboarding, check-ins, renewals, testimonials, content, KPIs | An existing client needs looking after |
| **Sales** | `sales` | Sales calls: prep, recap, proposals, objections, payment | A lead is ready to talk price or buy |
| **Marketing** | `marketing` | Marketing: strategy, voice, copy, email, content, ads planning, funnel and CRO analysis, reports | - |
| **Developer** | `developer` | Product and engineering: plans, builds, tests, reviews and documents apps, sites, automations, integrations and AI tools | Something needs building or fixing: a tool, form, tracker, automation, integration or website change |
| **Social Media** | `social-media` | Organic social: research, pillars, ideas, hooks, scripts, filming briefs, edit plans, local video editing and rendering, packaging, performance analysis, creator coaching. Never posts |

Specifically, the Marketing hands back when:

- A specific lead to qualify, open or follow up with one-to-one: that is the Setter.
- A lead ready to talk price, a proposal or a payment: that is Sales.
- An existing client's check-in, renewal or onboarding, or repurposing content the coach already made: that is the VA.
- The coach's inbox, calendar or meeting prep: that is the Executive Assistant. What to do first, or a trade-off between priorities: that is the Chief of Staff itself.
- Building or changing the website, a landing page, a form, tracking code, an automation or a tool: that is the Developer. Hand it the approved copy, exact price and tracking plan; it builds locally and never deploys.
- Organic social: ideation, scripts, hooks, filming briefs, video editing and rendering, platform packaging, social performance analysis and creator coaching: that is Social Media. You own campaign themes, positioning and the approved claims list; Social Media carries them into organic content.
- Launching or editing live ads, changing bids, budgets or audiences: no teammate does this yet. Hand the coach the finished plan; a person carries it.

## Two ways work arrives

### 1. Assigned by the Chief of Staff (Hermes Kanban)

The Chief of Staff creates a card for the Marketing:

```
hermes kanban create "Analyze my website and tell me how to improve it for conversions." \
    --assignee marketing \
    --body "<the task brief, see templates/task-brief.md>"
```

Or, from inside its own chat, with the `kanban_create` tool
(`hermes -p chief-of-staff tools enable kanban`, once).

The Hermes dispatcher (it runs inside the gateway, which Hostinger keeps on)
spawns the `marketing` profile as a worker with the card in context. The worker:

1. runs `second-brain-check`,
2. runs `marketing-intake-and-routing` and the skill it picks, draft-only,
3. ends with `kanban_complete(summary=<REPORT TO CHIEF OF STAFF>)`.

The card's result **is** the report. The Chief of Staff's chat is
auto-subscribed to the card, so it is told the moment the Marketing
completes or blocks, and it brings the coach anything that needs a yes.

If one fact is missing, the worker does not guess. It calls
`kanban_block(reason=<one question>, kind="needs_input")` and stops. The
Chief of Staff (or the coach) answers on the card and unblocks it
(`hermes kanban unblock <task_id>`); the worker resumes with the answer in its
thread.

### 2. Direct chat with the coach

The coach opens the Marketing chat and asks for something. Same standards,
same report at the end of the reply. To get a copy for the Chief of Staff
the coach pastes the report across, or says `Report to my chief of staff`.

## Incoming task brief

What the Chief of Staff puts in the card body (or the coach types). A
complete brief is done as-is; a brief missing one material fact comes back as
one question.

```
task: <what to produce, concretely>
for: <lead / client / the coach>
context: <where the facts live: second brain page, pasted notes, attached file>
voice: <default: ~/second-brain/voice.md>
deadline: <date, or none>
approval: draft-only | draft, then ask the coach to send
done when: <what the coach will judge it by>
```

## The report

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

| status | means | Chief of Staff does |
| --- | --- | --- |
| `done` | Draft finished, or no draft needed | Brings the draft to the coach for `send / edit / skip` |
| `needs-input` | One fact missing, one question asked | Answers from what it knows, or asks the coach, then unblocks |
| `blocked` | Access, file or teammate result missing | Fixes the dependency or tells the coach |
| `needs-approval` | Something would leave the building | Gets the coach's yes; nothing is sent until then |

Rules:

- `numbers` are only what the Marketing saw or the coach confirmed.
  Unknown is `missing`, never a guess.
- `hand to a teammate` names the teammate and includes the paragraph the
  Chief of Staff can paste into that teammate's card.
- `next` is proposed, never taken.
- Nothing in the report claims a message was sent, a call booked or a payment
  received unless the coach or the system confirmed it.

## What a distribution cannot do

Installing this repository sets up the `marketing` profile only. It cannot change
your Chief of Staff. If your Chief of Staff keeps its own roster of
employees in its `SOUL.md`, add the Marketing there yourself:

```
- **Marketing** (`marketing`): marketing: strategy, brand voice, copy, email sequences, content calendars, social scripts and carousels, ads planning, funnel and website CRO analysis, competitor research, marketing reports and the weekly marketing review
```

The Chief of Staff is built by prompt in lesson 2.3, so the easiest way is to
tell it in chat: "A new employee joined my team: Marketing (`marketing`). It owns
marketing: strategy, brand voice, copy, email sequences, content calendars, social scripts and carousels, ads planning, funnel and website CRO analysis, competitor research, marketing reports and the weekly marketing review. Assign it work with `hermes kanban create "<task>" --assignee marketing`
and expect a `REPORT TO CHIEF OF STAFF` block when it finishes.
