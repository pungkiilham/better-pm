# Jira Clone with Agentic AI — Execution Plan

> **Test:** Build a Jira clone using agentic AI — Axrail evaluates **the process** (how I utilize AI) **and the result** (the app).
> **Deadline:** Wednesday, 30 Dec 2026
> **Status:** Draft v1 — to be refined after parsing the meeting recording from Axrail.

---

## 1 · What the evaluators actually want

| They said | What it means for me |
|---|---|
| "Clone Jira using agentic AI" | A working Jira-like app, built with AI agents doing the heavy lifting |
| "How you utilize AI to achieve this" | The **process is a deliverable**: tools used, prompts, human decisions, review loops, failures & fixes |
| Co-Founder's style (from interview) | He'll probe: *why this stack? what did the AI get wrong? what was yours?* — so I must understand every line, not just paste |

**Golden rule:** everything I ship, I must be able to explain and defend. No black boxes.

---

## 2 · Deliverables (3 packages)

### 📦 P1 — The App
Working Jira clone, demo-able in browser:
- Kanban board with drag & drop (To Do → In Progress → Done)
- Issue CRUD: title, description, priority, type (story/bug/task), assignee, labels
- Backlog view + sprint management (create sprint, move issues in/out)
- Basic project structure (1 project minimum; multi-project is bonus)

### 📦 P2 — The AI Process Document
This is what makes the submission *Axrail-shaped* (they live this):
- **Tools & models used** (e.g., OpenCode + which models, roles of each)
- **Prompt log** — key prompts, condensed (like my GenAI disclosure format)
- **Human vs AI decision log** — what the AI proposed, what I accepted/rejected/redirected, and *why*
- **Failure log** — where the AI went wrong, how I caught it, how we fixed it (this is GOLD for "AI curious + judgment" eval points)
- **Time & cost** — rough hours and token/cost estimate if available

### 📦 P3 — Demo & Explanation
- 5–10 min walkthrough: live app tour → architecture in one diagram → AI process story → what I'd do next
- Recorded OR live (prepare for both)
- One-page README that a stranger can follow

---

## 3 · Scope — MoSCoW (eat my own dog food 😄)

### 🔴 MUST (the app ships without these = fail)
- Kanban board, drag & drop between columns
- Create / edit / delete issue; issue has title, description, priority, type
- Backlog list + assign to sprint
- Create sprint, start/end, see sprint board
- Data persists (refresh doesn't wipe)
- Runs locally with one command; deployable free tier if possible

### 🟡 SHOULD (differentiators — do these first if MUST is on track)
- **Agentic AI feature inside the app** (pick ONE):
  - **AI Issue Triage** — new issue gets auto-suggested priority + labels
  - **AI Story Generator** — rough description → user story + acceptance criteria
  - **AI Sprint Planner** — suggest sprint scope from backlog based on capacity
- Search & filter (by priority, type, assignee)
- Issue detail view with comments/activity
- Drag & drop re-ordering within a column

### 🟢 COULD (only if everything above is green by Tuesday night)
- Multi-project support
- burndown chart (ties to my EVM-lite learning 😉)
- Keyboard shortcuts
- Auth (single-user fake auth is enough)

### ⚪ WON'T (this time — explicitly out, logged for "phase 2")
- Real Jira import/clone of existing data
- Real-time multi-user collaboration
- Full Jira workflow engine (custom statuses, transitions rules)
- Mobile-native app

> **Rule I'll state in the demo:** scope was triaged with MoSCoW on Day 1, and Won't items are documented — that IS the PM skill they're testing, inside a coding test.

---

## 4 · Tech stack (proposal — confirm after recording)

| Layer | Choice | Why |
|---|---|---|
| Framework | **Next.js (App Router) + React + TypeScript** | One codebase, fast to scaffold, industry-standard, AI agents know it cold |
| Styling | **Tailwind CSS** | Speed + clean look without design work |
| Data (MVP) | **localStorage** via a small store layer | Zero infra, instant demo; abstracted so SQLite/Postgres is a swap later |
| Drag & drop | **dnd-kit** (or @hello-pangea/dnd) | Battle-tested, agent-friendly |
| AI feature | **Any LLM API** (or mock it behind an interface if no key/budget) | The *feature* matters more than the provider; abstraction = honest engineering |
| Hosting (optional) | **Vercel free tier** | Live link = huge demo win |
| Repo | **GitHub** — public repo, clean commits | The commit history IS part of the process evidence |

**Decision rationale I'll defend:** "I chose boring, well-known tools because agentic AI performs best on mainstream stacks, and because the evaluation is about process and product thinking — not framework exoticism."

---

## 5 · Architecture (one diagram to rule them all)

```
┌─────────────────────────────────────────────┐
│                Next.js App                   │
│                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Board   │  │ Backlog  │  │  Issue   │   │
│  │  (kanban │  │  + Sprint│  │  Detail  │   │
│  │  DnD)    │  │  views   │  │  modal   │   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘   │
│       └──────────────┼──────────────┘        │
│                ┌─────▼─────┐                 │
│                │  Store    │  ← single source │
│                │  (state + │    of truth      │
│                │ persistence)│                │
│                └─────┬─────┘                 │
│                      │                       │
│              ┌───────▼────────┐              │
│              │  Storage layer │              │
│              │ localStorage → │              │
│              │ (SQLite later) │              │
│              └────────────────┘              │
│                                              │
│  ┌────────────────────────────────────┐     │
│  │  AI Service (interface + adapter)  │     │
│  │  triage / story-gen / sprint-plan  │     │
│  └────────────────────────────────────┘     │
└─────────────────────────────────────────────┘
```

**Key design decisions (defend these):**
1. **Store abstraction** — UI never touches localStorage directly; one module owns data. Swapping to SQLite = one file change.
2. **AI behind an interface** — `AIService.suggestPriority(issue)` — so I can swap real LLM ↔ mock without touching UI. Honest engineering: if no API key, the mock still demonstrates the *product thinking*.
3. **Types first** — `Issue`, `Sprint`, `Board` types defined before features; agents and humans share the same contract.

---

## 6 · Timeline (Sun 27 → Wed 30)

### 🌙 Tonight (Sun 27) — ~2 hours
- [ ] Parse meeting recording (extract exact requirements, stack hints, scope hints)
- [ ] Refine this plan → v2 (fill the gaps from recording)
- [ ] Scaffold repo: Next.js + Tailwind + dnd-kit, empty board renders
- [ ] Define types (`Issue`, `Sprint`) + store skeleton
- [ ] Commit: `chore: scaffold next.js jira clone`

### 📅 Monday 28 — the MUST day (~6–8 h)
- [ ] Store + persistence (localStorage adapter)
- [ ] Issue CRUD (create/edit/delete, all fields)
- [ ] Kanban board with drag & drop
- [ ] Backlog view + sprint creation
- [ ] Move issues between backlog ↔ sprint ↔ board
- [ ] Commit per feature (commit history = process evidence)
- **Checkpoint EOD:** MUST features 100% working? If yes → Tuesday is bonus day.

### 📅 Tuesday 29 — the SHOULD day (~6 h)
- [ ] Pick + build ONE agentic AI feature (triage is easiest to demo)
- [ ] Search & filter
- [ ] Issue detail + comments
- [ ] Polish: empty states, loading, error handling
- [ ] Deploy to Vercel (get the live link)
- [ ] Start the AI Process Document (P2) — write as I go, not at the end
- **Checkpoint EOD:** app demo-ready? Process doc 50%?

### 📅 Wednesday 30 — package & submit (morning, ~3 h)
- [ ] Finish process doc: prompt log, decision log, failure log
- [ ] README: what it is, how to run, architecture diagram, AI process summary
- [ ] Rehearse demo (5–10 min): app tour → architecture → AI story → next steps
- [ ] Record demo video (backup for live)
- [ ] Final self-review: can I defend every line?
- [ ] **Submit before deadline** 🚀

**Buffer rule:** if Monday slips >2 hours, cut SHOULD items — MUST + process doc + demo is the minimum viable submission. Never sacrifice the process document; it's half the grade.

---

## 7 · How I document the AI process (P2 details)

Format follows my GenAI disclosure from the application (consistent brand 😄):

### 7.1 Tools & roles
| Tool/Model | Role | Why |
|---|---|---|
| OpenCode + [model] | Primary builder — scaffolding, features, refactors | Agentic: plans, writes, runs, fixes |
| [Second model / review pass] | Independent review of architecture & code | Two-model loop, same as my application process |
| Me (Pungki) | Director — scope, stack, UX decisions, acceptance of AI output | I own every decision |

### 7.2 The loop I run (and will show)
```
I specify intent → AI proposes plan → I review/challenge the plan
→ AI builds increment → I test & review → I request fixes → commit
→ repeat per feature
```

### 7.3 What goes in the doc
1. **Prompt log** — 8–12 key prompts, condensed (not raw dump)
2. **Decision log** — table: *decision | AI suggestion | my call | why*
   - Example: "Stack choice | AI proposed X | I chose Next.js because Y"
3. **Failure log** — the most valuable section:
   - What the AI got wrong → how I detected it → how we fixed it
   - Shows judgment + review skills (the exact eval points)
4. **Metrics** — total time, lines of AI vs human-authored (honest estimate), iterations per feature

---

## 8 · Demo script (P3 skeleton — 5–10 min)

1. **The product (2 min):** live tour — create issue → drag through board → sprint view → AI feature moment
2. **The architecture (2 min):** one diagram, three decisions (store abstraction, AI interface, types-first)
3. **The AI process (3 min):** tools & roles → the loop → one failure story end-to-end → what's mine vs AI's
4. **PM lens (1–2 min):** MoSCoW triage I ran on my own scope, Won't list, what I'd do with 2 more weeks
5. **Q&A**

**The closing line I'll aim for:**
> "I built a Jira clone with agentic AI — but the real deliverable is the process: I directed the AI like a team, reviewed its output like a tech lead, and triaged scope like a PM. That's exactly how I'd run AI-driven initiatives at Axrail."

---

## 9 · Risks & mitigations

| Risk | Likelihood | Mitigation |
|---|---|---|
| Recording reveals different requirements (stack/scope) | High | Plan is v1 draft — recording parsing happens TONIGHT before any build |
| Drag & drop eats more time than expected | Medium | dnd-kit is proven; fallback = click-to-move buttons if DnD fights back |
| No LLM API key/budget for AI feature | Medium | AI service interface + honest mock adapter; the product thinking still demos |
| Scope greed (COULD creeps in) | High | MoSCoW posted in repo; Won't list is public; Tuesday checkpoint enforces |
| Health/energy before deadline | Medium | Hard stop 23.00; buffer rule protects Wednesday morning |

---

## 10 · Acceptance checklist (final self-review)

- [ ] Board: drag & drop works, state persists after refresh
- [ ] Issues: all fields editable, types & priorities visible
- [ ] Sprints: create, start, board filters to sprint
- [ ] ONE AI feature demos end-to-end (or honest mock with clear explanation)
- [ ] Repo: clean commits, README runs with one command
- [ ] Process doc: prompt log + decision log + failure log complete
- [ ] Demo rehearsed ≤ 10 min, recorded as backup
- [ ] I can explain every architectural decision without notes
- [ ] Submitted before Wednesday deadline ✅

---

*Plan v1 — created Sun 27 Dec 2026. Next revision: after parsing the Axrail meeting recording.*
