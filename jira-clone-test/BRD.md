# BRD — Jira-Style Ticketing System (Prototype: "TicketBox")

| | |
|---|---|
| **Author** | Pungki Ilham — Project Manager |
| **Version** | 1.2 · 30 Dec 2026 — see Change log |
| **Context** | Axrail pre-employment test: build a Jira-like ticketing system using agentic AI, demo live Wed 30 Dec |
| **Status** | Approved for build |

---

## 1 · Problem & Goal

**Problem.** Teams need a lightweight way to track work: create tickets, see them on a board by status, assign them to people, and discuss them in one place. Full Jira is powerful but heavy for small teams.

**Goal.** Deliver a working ticketing-system prototype in 3 days that demonstrates:
1. The core Jira loop — *ticket → board → assign → comment* — working end to end.
2. An agentic-AI delivery process I can defend: BRD → agent waves → automated test gates → human decision gates.

**Success looks like:** on Wed 30 Dec, a stakeholder can create a ticket, assign it, move it across the board, and comment on it — with automated tests proving it works, and a process log proving how it was built.

**Business lens.** Build cost target: ≤ 3 person-days of my time + one LLM subscription (~$20). Value: a reusable starting point for internal tools + evidence of AI-driven delivery speed (target: what would take a traditional team 2–3 weeks, delivered in 3 days).

---

## 2 · Users

| User | Needs |
|---|---|
| **PM / team lead** | See all work at a glance (board), know who owns what, track status |
| **Team member** | Pick up assigned tickets, understand what "done" means, discuss details |
| **Any collaborator** | Comment on a ticket without leaving it (the stated MUST) |

Seed data: 3 projects, 6 progress states, 5 users, 8 tickets, 2 comments, 1 sample attachment — the demo is never an empty board.

---

## 3 · Functional Requirements (MoSCoW)

### 🔴 MUST — the release fails without these
| ID | Requirement | Acceptance criteria |
|----|-------------|---------------------|
| M1 | **Ticket CRUD** | Create / edit / delete a ticket with: title, description, status, priority (Low/Med/High), assignee |
| M2 | **Board view** | All tickets visible as cards grouped by status columns (To Do / In Progress / Done) |
| M3 | **Assignment** | Every ticket can be routed to one of the seeded users; assignee shown on card & detail |
| M4 | **Comments (stated MUST)** | From the ticket detail, any user can add a comment; comments show author + timestamp, append in order |
| M5 | **Persistence** | Data survives page refresh (localStorage) |
| M6 | **Automated tests green** | Unit tests for store logic + E2E for the M1–M4 loop; run in CI-less local command; shown passing during demo |

### 🟡 SHOULD — in if time allows, cut first if not
| ID | Requirement |
|----|-------------|
| S1 | Drag & drop tickets between status columns (updates status) |
| S2 | Search & filter (by status / assignee / priority / text) |
| S3 | Activity trail on ticket (created, assigned, status changed, commented) |

### 🟢 COULD — only if everything above is green by Tue EOD
| ID | Requirement |
|----|-------------|
| C1 | Board counters per column + simple dashboard (tickets by status/priority) |
| C2 | Ticket ordering within a column |

### ⚪ WON'T — explicitly out of scope for this prototype (logged, deferred)
- Full Jira parity (epics, versions, custom fields, permissions)
- Real-time multi-user collaboration / accounts & auth (fake user picker only)
- Custom workflow engines, automations, webhooks
- Sprint/planning module (Jira Agile) — deferred to "phase 2"
- Cloud deployment of data (prototype uses browser storage)

> **Why this list exists:** scope triage on Day 1, before code. Every WON'T item was a "could be nice" that competes with the MUSTs for the same 3 days. Deferring them is the plan, not a gap.

---

## 4 · Non-Functional (lightweight)

- **Run:** one command (`npm run dev`), no infra, no API keys required to run the app
- **Speed:** board interaction < 100ms perceived (local state)
- **Browser:** latest Chrome/Edge/Firefox; desktop-first (demo context)
- **Quality bar:** TypeScript strict, no `any` in core types, tests gate every feature wave

---

## 5 · Definition of Done (project level)

1. All 🔴 MUST requirements met with acceptance criteria verified
2. Automated test suite green (unit + E2E covering the core loop)
3. Demo rehearsed ≤ 15 minutes, backup recording exists
4. Process documentation complete: prompt log, decision log, failure log
5. I can explain every architectural/tool decision without notes
6. Repo tells the story: BRD → scaffold → features → tests, in clean commits

---

## 6 · AI Execution Plan (agentic delivery)

**Tool:** OpenCode agentic CLI — model MiMo-V2.6-Pro for drafting/building, Qwen4-35B-A3B for independent review of each wave (the same two-model loop disclosed in my application). *Note for the demo: the Co-Founder suggested Codex or Claude Code — either works; I use the tool I can defend line-by-line and already disclosed. The process, not the brand, is the deliverable.*

**Agent roles (mirroring a real squad):**
| Role | Who | Responsibility |
|---|---|---|
| PM / BA | **Me (human)** | Requirements, scope triage, priority, acceptance — source of truth |
| Orchestrator | OpenCode agent | Plans each wave, writes code, runs tests |
| Reviewer | Qwen4 agent | Independent review of each wave's diff vs BRD + tests |
| QA | **Automated (tool, not job)** | Vitest unit + Playwright E2E gate every wave |

**Waves & gates (review happens between waves, not per commit):**
| Wave | Content | Gate to proceed |
|---|---|---|
| W0 | BRD + scaffold + types + store skeleton | BRD approved by me; types compile |
| W1 | Ticket CRUD + persistence (M1, M5) | Unit tests green; reviewer pass |
| W2 | Board + assignment + comments (M2–M4) | E2E core-loop test green; reviewer pass |
| W3 | Polish + SHOULD items (S1–S3 if green) + demo prep | Full suite green; rehearsal done |

**Failure protocol:** any agent output that fails a gate goes back with the failing test as the spec — no manual patching over red tests.

---

## 7 · Risks

| ID | Risk | L | I | Mitigation | Trigger |
|----|------|---|---|-----------|---------|
| R1 | Scope creep ("just add sprints…") | H | M | WON'T list is public in this BRD; any addition = trade a SHOULD out | New feature request |
| R2 | Demo-day internet/screen-share failure | M | H | Vercel deploy as live backup + recorded demo video | Wed 09:30 check fails |
| R3 | Agent writes code that passes tests but misses BRD intent | M | M | Wave gate includes reviewer agent + my 10-min diff read | Reviewer flags drift |
| R4 | Drag & drop (S1) eats the schedule | M | L | It's a SHOULD — cut without guilt; column dropdown for status change is the fallback | W2 gate slips > 2h |
| R5 | My time (job + this test) | M | M | Hard cap 3h/day; MUSTs first, always | Any day ends behind plan |

---

## 8 · Decision Log (seeded)

| # | Decision | Options | Chosen | Why |
|---|----------|---------|--------|-----|
| D1 | Build scope | Full Jira clone vs focused ticketing system | Focused ticketing system | The stakeholder's own words: "basically we just need a ticketing system" — clone parity is a 3-month project, not 3 days |
| D2 | Data layer | localStorage vs SQLite vs server DB | localStorage (abstracted) | Zero infra, instant demo, swappable later; abstraction keeps the upgrade path honest |
| D3 | Auth | Real accounts vs fake user picker | Fake user picker | Auth is explicitly not needed for a prototype; adds days, proves nothing |
| D4 | Agentic tool | Codex / Claude Code / OpenCode | OpenCode + two-model review | Disclosed tool, daily driver, defensible line-by-line; process is the eval |
| D5 | Project grouping | No projects (flat board) vs Project entity + filter | Project entity added (27 Dec, scope amendment) | **Product decision by the PO (me), not a stakeholder request** — the brief only asked for ticket/board/status/assign/comment. Rationale: Jira's core mental model is project-first, and per-project visibility was the obvious next need once grouping appeared in real tools. Implemented as filter + card chip + create/edit select; full per-project boards/settings stay on the WON'T list |
| D6 | Entity management | Seed-only entities vs runtime Manage panel | Manage panel + data-driven states (27 Dec, scope amendment) | **Product decision by the PO (me).** Rationale: a ticketing tool where the PM can't add their own team, projects, or workflow states is a demo, not a tool. My spec: at least 5 progress states (→ 6 seeded: Blocker, Paused, Backlog added). Statuses became a State entity (data, ordered) instead of a hardcoded enum; columns render from data. Edit/rename of entities = phase 2 (v1 ships add & delete) |
| D7 | Proof-file attachments | No attachments vs Attachment entity | Attachments with 1 MB cap (27 Dec, scope amendment) | **Product decision by the PO (me).** Rationale: tickets in real work carry evidence (screenshots, documents); without attachments the comments MUST loses half its value. Prototype persists files as base64 data URLs in localStorage (capped, quota-safe); image thumbnails + download + cascade delete. Phase 2 = real object storage (e.g. S3) |

---

## Change log

| Version | Date | Change |
|---|---|---|
| 1.0 | 27 Dec 2026 | Initial release — core scope from the test brief (M1–M6, S1–S3, C1, WON'T list) |
| 1.1 | 29 Dec 2026 | **Attribution corrected:** D5–D7 were product decisions by the PO during the build — not stakeholder requests (the brief asked only for ticket/board/status/assign/comment). **Seed facts updated** (3 projects, 6 states, attachments). **M6 honesty:** E2E clause tracked in PLAN — Playwright spec + CI landing in the hardening wave. **"Full CRUD" corrected** to add & delete (edit/rename = phase 2). **Views:** List view added 29 Dec (Board ⇄ List toggle; flat or grouped by project/person; shares filters) + Playwright E2E & GitHub Actions CI landed; Calendar/Gantt deferred — they require start/due date fields the model doesn't have yet (phase 2) |
| 1.2 | 30 Dec 2026 | **Post-demo stakeholder feedback:** ticket/task detail opens as a **dedicated page** (`/tickets/[id]` — deep-linkable, real browser history) instead of a popup modal; New Ticket & Manage stay modals. **Hardening (found by the E2E while shipping the page):** navigating back to the board could overwrite localStorage with a stale snapshot (Next.js instant navigation keeps the previous route mounted) — the data layer became a **shared module store** (`useSyncExternalStore`, single write path); E2E now asserts the page flow end-to-end |

---

*BRD v1.2 — revisions are logged above; scope changes are decided by the PO and recorded here.*
