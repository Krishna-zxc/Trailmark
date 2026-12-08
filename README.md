<div align="center">

# RecoverIQ

### One case. One trail. Full visibility.

**An AI-assisted, mobile-first debt-collections platform for Indian banks and NBFCs.**
Risk-scored queues, field and digital recovery, gateway-confirmed payments and a tamper-evident audit trail, in one shared case record.

### 🔗 **[trailmark-ai.netlify.app](https://trailmark-ai.netlify.app)**

![Status](https://img.shields.io/badge/status-hackathon_prototype-E5482D?style=flat-square)
![React](https://img.shields.io/badge/React-18-14181A?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-2B4C7E?style=flat-square&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-CSS-0F766E?style=flat-square&logo=tailwindcss&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-C98A1B?style=flat-square)

[**Live Demo**]([LIVE_DEMO_URL]) · [**Walkthrough Video**]([VIDEO_URL]) · [**Report a Bug**]([REPO_URL]/issues)

![RecoverIQ hero](./docs/screenshots/hero.png)

</div>

---

## Table of Contents

1. [The Problem](#the-problem)
2. [The Solution](#the-solution)
3. [Feature Highlights](#feature-highlights)
4. [Problem Statement Coverage](#problem-statement-coverage)
5. [Screenshots](#screenshots)
6. [Live Demo Guide](#live-demo-guide)
7. [Architecture](#architecture)
8. [Business Rules Engine](#business-rules-engine)
9. [Tech Stack](#tech-stack)
10. [Project Structure](#project-structure)
11. [Getting Started](#getting-started)
12. [Design System](#design-system)
13. [Security, Privacy & Compliance](#security-privacy--compliance)
14. [Scaling Path](#scaling-path)
15. [Roadmap](#roadmap)
16. [Team](#team)
17. [Disclaimer](#disclaimer)
18. [License](#license)

---

## The Problem

Lenders still chase overdue accounts with:

- Spreadsheet-based allocation and delayed updates
- Little visibility into what field agents are actually doing
- Poorly maintained data and duplicated accounts
- Compliance that is hard to prove after the fact
- Every delinquent account treated the same, whether it needs a visit or a gentle SMS

The result is slow recovery, high cost-to-collect and audit risk.

## The Solution

RecoverIQ keeps **one shared case record per delinquent account**. The case belongs to the portfolio, not to a device or an agent. Agents, call centres, digital nudges, managers and executives all act on the same record, and every action leaves a trail.

| Pillar | What it does |
|---|---|
| **Risk-Based Prioritisation and Channel Decision** | Scores every overdue account with visible reasons, ranks the queue, sends high-risk cases to field agents and low-risk cases to digital self-cure |
| **Field Enablement and Digital Self-Cure** | Gives agents a prioritised, offline-safe mobile worklist. SMS, WhatsApp and email nudges with secure payment links resolve low-risk cases without a visit |
| **Manager and Executive Visibility** | Live dashboards, promise-to-pay tracking, escalation, sentiment maps and a complete audit trail |

---

## Feature Highlights

### Case Intelligence
- **Exactly one case per account.** Import is idempotent, and duplicates are reported rather than created
- **Explainable risk score (0–100).** The Score Strip shows signed factor contributions, e.g. `+18 DPD 92 days`, `+12 two broken promises`, `−7 last EMI paid on time`
- **Automatic channel routing.** High-risk goes to Field and low-risk to Digital, with a configurable threshold and logged manager overrides
- **Smart allocation** by pin-code cluster and DPD bucket, weighted by agent performance and workload, with a *Balance workload* before/after preview
- **Configurable default classification.** The default rule is missed EMIs ≥ 3 or DPD ≥ 90, with a live "n cases would change" preview

### Field and Digital Engagement
- **Agent mobile app** with a prioritised worklist, full case history, and call and visit logs
- **GPS and time-stamped check-ins,** with a flag when the agent is more than 200 m from the registered address
- **Offline-safe sync.** Actions queue visibly and sync when the signal returns (server wins on status, append-only for notes and visits)
- **Borrower note capture** by typing or voice, with speech-to-text in multiple Indian languages and a time stamp
- **Digital nudges** (SMS, WhatsApp, email) in English, Hindi and Marathi with frequency caps and quiet hours. Blocked sends are shown with the reason

### Payments You Can Trust
- State machine: `INITIATED → PENDING_GATEWAY → CONFIRMED | FAILED`
- A case is marked **Paid only after gateway confirmation**
- Idempotency keys, plus a *Fire duplicate webhook* demo control that proves there is no double posting
- Instant digital receipt on confirmation

### Promise-to-Pay and Escalation
- Every promise tracked with a date and amount
- Broken promises are auto-flagged with a next-best-action or manager escalation
- Disputes route to a dispute owner

### Visibility, Motivation and Learning
- **Role-restricted dashboards:** collection rate, ageing, cost per recovery, agent performance, live field activity
- **India sentiment map** (state → city → borrower) driven by borrower notes and outcomes
- **Agent leaderboard** computed only from real seeded outcomes, with a visible methodology note and no fabricated ranks
- **Explainable learning loop.** Outcomes generate *suggested* weight changes, managers approve or reject them in **Model Review**, and nothing changes silently

### Compliance, Security and Audit
- **Hash-chained, append-only audit log** with a working *Verify integrity* button
- **Contact-time and fair-practice rules enforced** in code
- **Least-privilege roles:** Agent, Level-2 Manager, Level-1 Manager, Executive
- **Masked PII by default.** Revealing it needs a reason, is time-limited and is logged

---

## Problem Statement Coverage

| PS Requirement | Where to see it |
|---|---|
| Case Intake, one case per account, no duplicates | Console → Intake (import wizard with duplicate report) |
| Risk Scoring with reasons, ranked queue | Score Strip on every case, Case Explorer |
| Channel Decision (Field vs Digital) | Case sheet, Rules and Model |
| Case Allocation by pin code and DPD, reassignment, workload balance | Manager Command Centre |
| Agent Mobile App (worklist, history, call and visit log) | `/app/agent` |
| Visit and Location Tracking (time and GPS stamp) | Agent → Check-in, Manager live map |
| Digital Nudges with frequency caps and quiet hours | Case Trail, Rules and Model |
| Payment Collection and Confirmation, no double posting | Agent → Collect, duplicate-webhook demo |
| Promise-to-Pay and Escalation | Manager → PTP board |
| Manager and Executive Dashboards | Console → Executive Overview |
| Offline Capability | Agent → Offline toggle and Sync Pill |
| Simple Permissions with masked data | Role switcher and Reveal flow |
| Audit and Compliance | Console → Compliance and Audit |
| Default Classification (configurable) | Console → Rules and Model |
| City and State Sentiment View | Executive Overview → India map |
| Borrower Note Capture (typed or voice, multilingual) | Agent → Borrower Note |
| Agent Motivation (leaderboard, no fabricated ranks) | Agent → Leaderboard |
| Learning Loop (explainable, manager-reviewed) | Console → Model Review |

---

## Screenshots

| Marketing Site | Executive Overview |
|---|---|
| ![Landing](./docs/screenshots/landing.png) | ![Executive](./docs/screenshots/executive.png) |

| Agent App | Case Trail |
|---|---|
| ![Agent](./docs/screenshots/agent.png) | ![Trail](./docs/screenshots/case-trail.png) |

| Manager Command Centre | Compliance and Audit |
|---|---|
| ![Manager](./docs/screenshots/manager.png) | ![Audit](./docs/screenshots/audit.png) |

> Add 1440px desktop and 390px mobile screenshots to `/docs/screenshots`.

---

## Live Demo Guide

Open the [live demo]([LIVE_DEMO_URL]) and use the **role switcher** in the top bar. Press `?` for the in-app guide.

**Golden path (about 90 seconds):**

1. **Executive** spots a sentiment dip in one state and drills down to the city
2. **Manager** opens the PTP board, finds a broken promise and reassigns the case
3. **Agent** opens the case offline, checks in, records a Hindi voice note, then goes online and syncs
4. **Agent** sends a payment link, and the status shows *Pending confirmation*
5. **Gateway confirms** (simulated), the case flips to *Paid* and a receipt is generated
6. **Duplicate webhook** is fired and there is no double posting
7. **Auditor** clicks *Verify audit chain* and it passes

---

## Architecture

```mermaid
flowchart LR
    subgraph Shells
        A[Agent PWA<br/>mobile-first]
        C[Console<br/>Manager / Executive]
        M[Marketing Site]
    end

    subgraph Core["Domain Engine (pure TypeScript)"]
        I[Intake and Dedupe]
        S[Risk Scoring]
        CH[Channel Decision]
        AL[Allocation]
        N[Nudge Rules]
        P[Payment State Machine]
        PT[Promise-to-Pay]
        L[Learning Loop]
        SE[Sentiment]
        AU[Hash-chained Audit]
    end

    ST[(Shared Case Store<br/>Zustand + seeded data)]

    A --> ST
    C --> ST
    ST --> Core
    Core --> AU
```

**Key principles**

- **Logic lives in `/src/domain`,** not in components. It is pure, deterministic and unit-testable
- **Single source of truth.** Agent, Manager and Executive views read the same case store, so numbers always agree
- **Append-only history.** Every state change writes an audit entry that stores the previous entry's hash
- **Server-wins conflict policy** on status, append-only for notes and visits

---

## Business Rules Engine

| Rule | Default | Configurable |
|---|---|---|
| Field vs Digital threshold | Score ≥ 60 → Field | Yes |
| Default classification | Missed EMIs ≥ 3 **or** DPD ≥ 90 | Yes (with live preview) |
| Nudge frequency cap | 3 per week per case | Yes |
| Quiet hours | No contact before 08:00 or after 19:00 IST | Yes |
| Check-in geofence | 200 m from registered address | Yes |
| PII reveal | Reason required, time-limited, logged | Yes |
| Score weights | Config file | Yes, changes only via Model Review approval |

> Contact-hour defaults reflect general fair-practice guidance. Configure them to your institution's policy and local regulation.

**Payment state machine**

```
INITIATED → PENDING_GATEWAY → CONFIRMED
                           ↘ FAILED
```

Balance and status change **only** on a gateway-confirmed event. Duplicate events are ignored via idempotency keys.

---

## Tech Stack

| Layer | Choice |
|---|---|
| Framework | React 18 + Vite + TypeScript (strict) |
| Styling | Tailwind CSS with CSS-variable design tokens |
| State | Zustand |
| Routing | React Router |
| Motion | Framer Motion (`motion`), reduced-motion aware |
| Charts | Recharts, heavily restyled |
| Icons | Lucide (1.5px stroke) |
| Voice | Web Speech API (en-IN, hi-IN, mr-IN) with a typed fallback |
| Data | Deterministic seeded generator (fixed PRNG seed), no backend |
| Fonts | Newsreader, Instrument Sans, JetBrains Mono |

---

## Project Structure

```
recoveriq/
├── public/
├── docs/
│   └── screenshots/
├── src/
│   ├── domain/          # Pure business logic (scoring, routing, payments, audit)
│   ├── data/            # Seed generator and fixtures
│   ├── ui/              # Design system and signature components
│   │   ├── CaseTrail/
│   │   ├── ScoreStrip/
│   │   ├── AgeingRibbon/
│   │   ├── ChannelGlyph/
│   │   └── SyncPill/
│   ├── site/            # Marketing site (/)
│   ├── app/
│   │   ├── agent/       # Agent mobile app (/app/agent)
│   │   └── console/     # Manager and Executive console (/app/console)
│   ├── store/           # Zustand stores
│   └── main.tsx
├── tailwind.config.ts
└── package.json
```

---

## Getting Started

**Prerequisites:** Node.js 18+ and npm (or pnpm/yarn).

```bash
# 1. Clone
git clone [REPO_URL]
cd recoveriq

# 2. Install
npm install

# 3. Run the dev server
npm run dev

# 4. Open
# http://localhost:5173
```

**Other scripts**

```bash
npm run build      # Production build
npm run preview    # Preview the production build
npm run test       # Unit tests for the domain engine
npm run lint       # Lint
```

> No environment variables or backend are required. All data is seeded in the browser.

---

## Design System

**Direction: "Ledger & Signal".** A premium financial ledger crossed with an operations control room: calm, dense, typographic and trustworthy.

**Colour has one job each**

| Token | Hex | Meaning |
|---|---|---|
| Vermilion | `#E5482D` | High risk, broken promise, overdue |
| Teal | `#0F766E` | Confirmed recovery |
| Amber | `#C98A1B` | Medium risk, pending |
| Ink-blue | `#2B4C7E` | Digital channel, info |
| Paper / Ink | `#F4F1EA` / `#14181A` | Light theme base |

**Signature components:** Case Trail · Score Strip · Ageing Ribbon · Channel Glyph · Sync Pill · Hex-tile India Map

**Rules we hold ourselves to:** no gradients on text, no glassmorphism, no emoji, 1px hairline borders, small radii, direct-labelled charts and motion only where it explains state.

**Typography:** Newsreader for display figures, Instrument Sans for UI, JetBrains Mono for IDs, amounts and timestamps (tabular numerals). Currency uses Indian grouping (`₹12,45,300`).

---

## Security, Privacy and Compliance

- **Least-privilege RBAC** on routes and on data queries (Agent, L2 Manager, L1 Manager, Executive)
- **Masked customer data by default:** name `R●●●● P●●●●`, phone `98●●●●●●21`, account `●●●●4821`
- **Logged reveals** with a reason and an expiry
- **Hash-chained audit log** for tamper evidence, with in-app verification
- **Contact rules enforced in code,** with blocked attempts recorded
- **Data-retention policy** defined in the rules config

> This is a prototype. Production use would add real encryption at rest and in transit, a managed identity provider, a certified payment gateway, and a formal compliance review.

---

## Scaling Path

| Stage | Scope | What changes |
|---|---|---|
| **1. Branch pilot** | One branch, one portfolio, about 20 agents | Seeded import, rule-based scoring, simulated gateway |
| **2. Region** | Multiple branches under Level-1 managers | Real identity provider, API backend, live gateway, push notifications |
| **3. Multi-region, multi-portfolio** | Several loan products and states | Multi-tenant data model, event streaming, ML scoring with Model Review governance, data warehouse |

The domain engine is framework-independent, so it moves into a backend service without a rewrite.

---

## Roadmap

- [x] Marketing site with scroll-driven "Follow one case" story
- [x] Agent mobile app with offline queue and voice notes
- [x] Manager and Executive console
- [x] Hash-chained audit log and verification
- [ ] Real backend (Node/Postgres) and authentication
- [ ] Live payment gateway integration (sandbox)
- [ ] Real SMS / WhatsApp provider integration
- [ ] ML-based scoring behind the Model Review gate
- [ ] More regional languages for voice notes

---

## Team

**[TEAM NAME]**, built for **Quasar 5.0** at Vasantdada Patil Pratishthan's College of Engineering & Visual Arts.

| Name | Role | Links |
|---|---|---|
| [Your Name] | [Role] | [GitHub](https://github.com/[handle]) · [LinkedIn]([url]) |
| [Teammate] | [Role] | [GitHub](https://github.com/[handle]) |

---

## Disclaimer

All borrower names, accounts, amounts and results in this repository are **synthetic and generated for demonstration**. Impact figures are **illustrative pilot projections**, not real client data. Payment and messaging flows are **simulated**.

---

## License

Released under the [MIT License](./LICENSE).

<div align="center">

**One case. One trail. Full visibility.**

</div>
