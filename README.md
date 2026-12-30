# Marlon Lopez Vega

**GTM Engineer · Outbound, RevOps & AI Agent Automation**

![Role](https://img.shields.io/badge/Role-GTM%20Engineer-0A66C2?style=flat-square)
![Automation](https://img.shields.io/badge/Automation-Make%20%7C%20Zapier%20%7C%20Clay-6D28D9?style=flat-square)
![Code](https://img.shields.io/badge/Code-Python%20%7C%20JavaScript%20%7C%20Apps%20Script%20%7C%20Bash-0F766E?style=flat-square)
![AI](https://img.shields.io/badge/AI-Claude%20Code%20%7C%20Codex%20%7C%20Agent%20Skills-D97706?style=flat-square)
![Ops](https://img.shields.io/badge/Ops-Notion%20%7C%20Chrome%20MV3%20%7C%20SQLite-1E293B?style=flat-square)

I build the systems behind outbound and RevOps: account scoring, cadence tracking, CRM sync, inbox and calendar signals, and AI-drafted follow-ups. They run inside the tools your revenue team already uses.

**Three rules I build by:**

- **Filter before you pay.** Deterministic checks run before every Clay credit, Make operation, or LLM call.
- **Humans own the CRM.** Automation adds data. It never overwrites notes, Do-Not-Contact flags, or reply logs.
- **Events over polling.** I replace paid polling with signed webhooks and small local scripts that cost **USD 0** to run.

**Hiring a GTM Engineer?** Start with [Shipped Systems](#what-ive-shipped) and [Featured Repositories](#featured-public-repositories).
**Need a Make/Zapier/AI workflow built?** Go to [Make.com Ready-to-Import Templates](#makecom-ready-to-import-templates), [Automations I Build](#automations-i-build) and [Work With Me](#open-to).

---

## Make.com Ready-to-Import Templates

**Three sanitized Make.com blueprints you can inspect and import directly into your own account.** They contain no client data or credentials.

| Template | What it solves | View on GitHub | Raw JSON | Setup Guide |
|---|---|---|---|---|
| **Two-Way Task & Notion Sync** | Updates Notion from task events only when a field actually changes, preventing sync loops and removing manual copy-paste. | [View blueprint](https://github.com/marlonlopezvega/make-zapier-gtm-playbooks/blob/main/blueprints/01-two-way-task-notion-sync.blueprint.json) | **[Download JSON](https://raw.githubusercontent.com/marlonlopezvega/make-zapier-gtm-playbooks/main/blueprints/01-two-way-task-notion-sync.blueprint.json)** | [`RUN-WITH-CLAUDE-OR-CODEX.md`](https://github.com/marlonlopezvega/make-zapier-gtm-playbooks/blob/main/RUN-WITH-CLAUDE-OR-CODEX.md) |
| **Inbound Email Noise Filter** | Drops newsletters, bounces, out-of-office replies, and self-loops, then forwards relevant emails to a webhook. | [View blueprint](https://github.com/marlonlopezvega/make-zapier-gtm-playbooks/blob/main/blueprints/02-inbound-email-filter-webhook.blueprint.json) | **[Download JSON](https://raw.githubusercontent.com/marlonlopezvega/make-zapier-gtm-playbooks/main/blueprints/02-inbound-email-filter-webhook.blueprint.json)** | [`RUN-WITH-CLAUDE-OR-CODEX.md`](https://github.com/marlonlopezvega/make-zapier-gtm-playbooks/blob/main/RUN-WITH-CLAUDE-OR-CODEX.md) |
| **Signal-Scored Outbound Router** | Routes fresh Tier A signals to an approval queue for AI drafts and Tier B leads to weekly nurture, while excluding Tier C and Do-Not-Contact records. | [View blueprint](https://github.com/marlonlopezvega/make-zapier-gtm-playbooks/blob/main/blueprints/03-signal-scored-outbound-router.blueprint.json) | **[Download JSON](https://raw.githubusercontent.com/marlonlopezvega/make-zapier-gtm-playbooks/main/blueprints/03-signal-scored-outbound-router.blueprint.json)** | [`RUN-WITH-CLAUDE-OR-CODEX.md`](https://github.com/marlonlopezvega/make-zapier-gtm-playbooks/blob/main/RUN-WITH-CLAUDE-OR-CODEX.md) |

### Import into Make in 30 Seconds

1. Click **Download JSON** for a template and save the raw file with its original `.json` name (Ctrl+S / Cmd+S).
2. In Make, go to **Scenarios -> Create a new scenario**, then open **More (...) -> Import Blueprint** and select the saved file.
3. Connect your own accounts, replace every `{{PLACEHOLDER}}` value, and run once with sample data before enabling the scenario.

---

## What I've Shipped

- **USD 0 event layer:** Replaced polling for calendar, inbox, and task sync with signed Google Apps Script webhooks and local Python runtimes.
- **Signal-based outbound:** A/B/C account scoring from hiring and public intent signals, multi-account cadence tracking, and AI-drafted follow-ups that use each account's context.
- **Human-in-the-loop by default:** Write-protected CRM columns, an approval queue before any outbound send, and a separate workspace for each client so accounts never mix.
- **Self-healing ops:** Local supervisors with lockfiles, heartbeat checks, and check-only diagnostics keep background watchers running 24/7.

---

## How I Got Here

I started by building company operations in **Notion**: knowledge base, SOPs, CRM-style trackers, tasks, and an activity log.

Then I hit the limit of Notion's native automations. Notion is good for structured information. It is not built for reliable, event-driven workflows across mailboxes, calendars, dialers, CRMs, and sequencers.

To close that gap I moved to **AI agents** plus a hybrid stack: **Make**, **Zapier**, **Clay**, and custom **Python**, **JavaScript (Chrome MV3)**, **Bash**, and **Google Apps Script**. Notion is still the workspace people read. Agents and scripts handle scoring, routing, deduplication, and reconciliation in the background.

---

## End-to-End GTM Automation Architecture

```mermaid
flowchart LR
  subgraph Signals[1. GTM Signals & Sources]
    S1[Hiring & Intent Signals]
    S2[Inbound Email & Web Chat]
    S3[Calendar & Meeting Changes]
    S4[Task & Notion Updates]
  end

  subgraph Gate[2. Deterministic Gate & Scoring]
    G1[Noise, Echo & Past-Event Filter]
    G2[A/B/C Account & Urgency Scoring]
    G3[HMAC-SHA256 Signed Delivery]
  end

  subgraph Engine[3. AI & Workflow Execution]
    E1[AI Contextual Follow-Up Drafts]
    E2[Human-in-the-Loop Approval Queue]
    E3[Two-Way CRM & Notion Sync]
    E4[Reply Radar & SLA Alerts]
  end

  subgraph Ops[4. Reliability & Isolation]
    O1[Isolated Workspace Profiles]
    O2[Local SQLite History & CSV]
    O3[Self-Healing Supervisors]
  end

  S1 --> G2
  S2 --> G1
  S3 --> G1
  S4 --> G1
  G1 --> G3
  G2 --> E1
  G3 --> E3
  G3 --> E4
  E1 --> E2
  E2 --> E3
  E4 --> O2
  O1 -. protects .-> Engine
  O3 -. monitors .-> Gate
```

---

## Case Study: AI-Assisted Social Selling & Multi-Account Outbound Engine

**Context (anonymized):** A B2B outbound team ran social selling across several sender accounts. Lead lists were cold, tracking lived in spreadsheets, and imports kept overwriting what reps had typed into the CRM.

**What I built:**

1. **Signal-first A/B/C tiering:** Scans target accounts for active hiring and recent executive activity, and ranks accounts with fresh signals (<=30 days) above cold lists.
2. **Multi-account cadence reconciliation:** Tracks invites, acceptances, withdrawals, and wave-2 re-engagement for each isolated sender profile, using composite keys. Sequencer exports are reconciled against the live CRM sheet.
3. **Write-protected CRM layer:** Imports update metrics and status but never touch notes, Do-Not-Contact flags, or reply logs that people entered.
4. **Batch AI follow-ups with approval:** Claude CLI drafts follow-ups matched to each persona and signal, using few tokens. Every draft waits in an approval queue until a person signs off.
5. **Reply Radar & SLA tracking:** Watches replies across all accounts and escalates unanswered threads by urgency.

**Outcome:** Outreach goes to accounts with live signals, follow-ups reference the reason for reaching out, and automated imports no longer overwrite the CRM.

Full breakdown: [make-zapier-gtm-playbooks](https://github.com/marlonlopezvega/make-zapier-gtm-playbooks).

---

## Automations I Build

| Solution | What it does | Replaces | Result |
|---|---|---|---|
| **AI Social Selling & Outbound Engine** | A/B/C signal scoring, multi-account cadence reconciliation, batch AI follow-ups, Reply Radar | Spreadsheet tracking, generic cold blasts | More relevant replies, clean CRM |
| **Two-Way Task & Notion Sync** | Mirrors task tools and Notion only on real field changes, with anti-loop baseline checks | Copy-paste updates, polling that burns Make ops | One source of truth, in Make or USD 0 Python |
| **Inbound Email to Signed Webhook** | Drops newsletters, bounces, and reply loops before routing real leads | Paid inbox watchers, manual triage | Faster speed-to-lead, no noise |
| **Calendar Change Webhook (Apps Script)** | Delta sync via `syncToken`, skips past events, HMAC-SHA256 signed payload | Zapier/Make calendar polling | Live scheduling signals at USD 0 |
| **Read-Only DOM Event Bridge (Chrome MV3)** | Detects incoming calls and chat toasts in <1s without opening threads; scores urgency; writes SQLite + CSV | Fragile browser bots, missed calls | Local-only, kill-switch, USD 0 |
| **Unread Signal Watcher** | Monitors web inbox tab signals without changing read state | Manual tab refreshing | No false "read" states |
| **Fingerprint-Gated Metrics Renderer** | Rebuilds embedded Notion dashboards only when the data fingerprint changes | Scheduled rebuilds that waste ops | Clean executive reporting |
| **Self-Healing Ops Supervisor** | Checks watchers every 30s with `flock`, stale-heartbeat detection, auto-relaunch | Paid uptime monitors, silent crashes | 24/7 uptime at USD 0 |
| **Isolated Multi-Workspace Profiles** | Separate browser profiles, locks, and data stores per client | Shared sessions that clobber cookies | No cross-client leakage |

---

## Featured Public Repositories

| Repository | Focus | Includes |
|---|---|---|
| [make-zapier-gtm-playbooks](https://github.com/marlonlopezvega/make-zapier-gtm-playbooks) | Productized GTM & RevOps automation catalog (Make, Zapier, Notion -> AI, Social Selling) | 9 playbooks, 3 importable Make JSON blueprints, `RUN-WITH-CLAUDE-OR-CODEX.md` |
| [dom-event-webhook-bridge](https://github.com/marlonlopezvega/dom-event-webhook-bridge) | Read-only Chrome MV3 extension + localhost Python webhook bridge | Architecture, HMAC + anti-replay contract (`hmac_contract.py`), read-only verifier (`verify_readonly.sh`) |
| [zero-cost-apps-script-webhooks](https://github.com/marlonlopezvega/zero-cost-apps-script-webhooks) | Signed calendar delta webhooks in Google Apps Script at USD 0 | Sanitized production `Code.gs` with `syncToken`, past-event filter, HMAC-SHA256 |
| [self-healing-automation-ops](https://github.com/marlonlopezvega/self-healing-automation-ops) | Process supervisor for local GTM watchers and task runtimes | Sanitized `supervisor.sh` with `flock`, `--check-only`, `services.conf.example` |

> **Try them in minutes:** Open [`RUN-WITH-CLAUDE-OR-CODEX.md`](https://github.com/marlonlopezvega/make-zapier-gtm-playbooks/blob/main/RUN-WITH-CLAUDE-OR-CODEX.md) to import the Make blueprints and adapt any workflow with **Claude Code** or **Codex**.

---

## Agent Skills & Operational Playbooks (Available on Demand / Live Demo)

I maintain a library of **11+ versioned Agent Skills**. Each one turns a repeatable GTM task into a workflow an AI agent can run under fixed rules, with a record you can audit.

| Skill Domain | Scope |
|---|---|
| **Account & Signal Scoring** | Single-pass ICP qualification, hiring/job-board signal verification, A/B/C tiering |
| **Multi-Account Outbound Sequencing** | Profile qualification, pacing rules, invite reconciliation, wave-2 re-engagement |
| **AI Contextual Messaging** | Follow-up drafts based on persona and signal, with tone guardrails and human approval |
| **Inbox Triage & Reply Radar** | Unread detection, cross-channel reply monitoring, SLA escalation |
| **CRM Hygiene & Reconciliation** | Write-protected sheet/CRM sync, weekly funnel rollups, activity ledgers |
| **Multi-Agent Governance** | Workspace isolation locks, zero-leak checks, cost budgeting (Clay/Make vs. local code) |

*The raw skill files stay private to protect client confidentiality and proprietary scoring rules. I can give sanitized walkthroughs and live technical demos **on request**, for GTM Engineering interviews and automation clients.*

---

## Technical Stack

- **GTM & Automation:** Make, Zapier, Clay (credit & limit modeling), webhook orchestration
- **Languages:** Python, JavaScript / Node.js, Google Apps Script, Bash, SQL (SQLite)
- **AI Engineering:** Claude Code CLI, Codex CLI, modular Agent Skills, human-in-the-loop workflows
- **Browser & Ops:** Chrome Manifest V3 (read-only DOM observers), isolated profiles, Notion API, Google Sheets, CSV/SQLite pipelines

---

## Open To

- **Full-time roles:** GTM Engineer or RevOps Automation Engineer at B2B SaaS companies, outbound engineering teams, and AI-native revenue teams.
- **Automation engagements:** I scope, build, and document Make, Zapier, Clay, Notion, or USD 0 script pipelines. You get only the tools the job needs and a handoff your team can maintain.

Contact details are on my GitHub profile. I'm happy to walk through any system above live.
