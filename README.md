# Marlon Lopez Vega

**GTM Engineer** · Outbound systems, RevOps automation and AI agents

I build outbound and RevOps systems that run on signals, keep a human approval step, and cost close to USD 0 to operate.

**Stack:** Make · Zapier · Clay · Python · Apps Script · Chrome MV3 · Claude Code · Codex · Multi-agent orchestration

---

## Architecture

![GTM Engineering and Outbound AI multi-agent architecture](architecture/gtm-multi-agent-architecture.png)

Editable source: [gtm-multi-agent-architecture.excalidraw](architecture/gtm-multi-agent-architecture.excalidraw) (open in [Excalidraw](https://excalidraw.com)) · [SVG](architecture/gtm-multi-agent-architecture.svg)

---

## 1. Multi-Account LinkedIn Operations & Modular Skills Engine

Runs LinkedIn outreach across several sender accounts from one pipeline: incoming batches and signals are filtered locally, follow-ups are drafted by AI, a person approves them, and each send is logged back to the CRM sheet.

```mermaid
flowchart LR
  A[Batches and signals] --> B[Local prefilter<br/>USD 0]
  B --> C[AI follow-up drafts]
  C --> D{Human approval}
  D --> E[Send from isolated<br/>account sessions]
  E --> F[Log to CRM sheet]
  F --> G[Quality check<br/>and reply radar]
  G -. next touch .-> B
```

**How the modular Skills work** (the skill files stay private):

- **One skill per step.** Each skill owns a single job (review a batch, draft follow-ups, send and log) with its own inputs, rules and output.
- **A router skill decides the flow.** It reads the request, picks which skills run and in what order, and skips expensive AI steps when a batch is already done.
- **Scripts do the cheap work.** Local scripts pick who is due, apply stop rules (already replied, do-not-contact, left the company) and flag drafts, so the AI only handles judgment.

A deeper architecture walkthrough is available on request, link only.

---

## 2. Multi-Agent Automation & Orchestration

Coordinates several AI agents: a local task runtime wakes the right agent, event webhooks replace paid polling, a read-only browser bridge reports what happens on screen, and supervisors restart anything that stops.

| Building block | What it does | Repo |
|---|---|---|
| Local task runtime | Queues tasks and wakes agents only when needed, USD 0 | covered by the supervisor repo |
| Incremental webhooks | Apps Script delta sync with `syncToken`, signed with HMAC-SHA256 | [zero-cost-apps-script-webhooks](https://github.com/marlonlopezvega/zero-cost-apps-script-webhooks) |
| Read-only DOM bridge | Chrome MV3 observer sends signed events to `127.0.0.1` | [dom-event-webhook-bridge](https://github.com/marlonlopezvega/dom-event-webhook-bridge) |
| Self-healing supervisor | `flock`, heartbeat checks and auto-relaunch | [self-healing-automation-ops](https://github.com/marlonlopezvega/self-healing-automation-ops) |

---

## 3. Make.com Ready-to-Import GTM Templates

Sanitized blueprints with no client data or credentials. Download the JSON, then in Make use **Import Blueprint**.

| Template | What it does | View | Download |
|---|---|---|---|
| Two-Way Task & Notion Sync | Syncs only on real field changes, no loops | [View JSON](https://github.com/marlonlopezvega/make-zapier-gtm-playbooks/blob/main/blueprints/01-two-way-task-notion-sync.blueprint.json) | [Download JSON](https://raw.githubusercontent.com/marlonlopezvega/make-zapier-gtm-playbooks/main/blueprints/01-two-way-task-notion-sync.blueprint.json) |
| Inbound Email Filter & Webhook | Drops noise, forwards real emails to a webhook | [View JSON](https://github.com/marlonlopezvega/make-zapier-gtm-playbooks/blob/main/blueprints/02-inbound-email-filter-webhook.blueprint.json) | [Download JSON](https://raw.githubusercontent.com/marlonlopezvega/make-zapier-gtm-playbooks/main/blueprints/02-inbound-email-filter-webhook.blueprint.json) |
| Signal-Scored Outbound Router | Routes leads by tier to approval or nurture | [View JSON](https://github.com/marlonlopezvega/make-zapier-gtm-playbooks/blob/main/blueprints/03-signal-scored-outbound-router.blueprint.json) | [Download JSON](https://raw.githubusercontent.com/marlonlopezvega/make-zapier-gtm-playbooks/main/blueprints/03-signal-scored-outbound-router.blueprint.json) |

Setup guide: [RUN-WITH-CLAUDE-OR-CODEX.md](https://github.com/marlonlopezvega/make-zapier-gtm-playbooks/blob/main/RUN-WITH-CLAUDE-OR-CODEX.md) · Full catalog: [make-zapier-gtm-playbooks](https://github.com/marlonlopezvega/make-zapier-gtm-playbooks)

<!-- MAKE-PUBLIC-LINKS: add public make.com template links here when published -->
