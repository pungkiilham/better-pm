# Jira Clone with Agentic AI — Execution Plan (v2)

> **v2 change:** rebuilt from the actual interview transcript (27 Dec). Scope is NARROWER than v1 — the Co-Founder said exactly what he wants. v1 assumptions (sprints, burndown, multi-project) demoted to nice-to-have.
>
> **Deadline:** Wednesday 30 Dec 2026 — follow-up CALL, screen-share, "more showing than talking"
> **Audience:** Co-Founder (ex-AWS, AI company founder, ex-engineer, extremely direct, high-performance/sports-team culture)

---

## 1 · What was ACTUALLY asked (verbatim from transcript)

| His words [timestamp] | What it means |
|---|---|
| "basically we just need **a ticketing system that is similar to JIRA**" [74:22] | Core = tickets. Not a full Jira replica. |
| "you have a **board** to see all the tasks with **different status**, can **route to people**" [74:26] | Board view + status columns + assign users to tasks |
| "**must** be able to **add comment from the ticket itself**" [74:38] | The ONE hard MUST: comments on tickets |
| "best case... those are good to have, don't need to have" [74:34] | Everything else = bonus, not graded as required |
| "show me **end to end**... from nothing to a **BRD** and then the **prototype**... **as if you are running the project yourself**" [72:02] | Deliverables: BRD → prototype → live walkthrough of the PROCESS |
| "that session not so much on talking but more on **showing**... share screen, show me how you clone JIRA from 0 to something" [73:46] | Wednesday = live demo, not presentation deck |
| "you use maybe **open AI codex or maybe entropic cloud code**, either one" [71:01] | Tool choice is free — agentic coding tool is the point |

**Translation:** a focused ticketing app (board + status + assignment + comments) built with an agentic AI tool, and a recorded/live demo that shows the PM process: requirement → BRD → agentic build → prototype.

---

## 2 · Deliverables (3 things to show Wednesday)

### 📦 P1 — BRD (Business Requirements Document) — 1–2 pages
Created FIRST, before any code. This is the PM artifact he explicitly named.
- Problem statement, goal, users
- Functional requirements (MoSCoW-tagged — MUST/SHOULD/COULD/WON'T)
- Out of scope list (explicitly)
- Success criteria / Definition of Done
- Risk register (short)
- **AI execution plan:** which agentic tool, agent roles (orchestrator/dev/QA), wave plan

### 📦 P2 — The App (prototype)
Working ticketing system:
- 🔴 MUST: ticket CRUD (title, description, status, priority, assignee), **board view with status columns**, **assign/route to users**, **comments on ticket detail**
- 🟡 SHOULD: search/filter, drag & drop between statuses, activity trail
- 🟢 COULD: sprint-ish grouping, simple dashboard counts
- ⚪ WON'T (stated, not built): full Jira parity, real-time multi-user, custom workflow engine, auth beyond fake pick-user

### 📦 P3 — The Process Demo (the real grade)
Live walkthrough, ≤15 min, showing:
1. The BRD and why each decision was made
2. The agentic build: prompts → agent output → my review → fixes (commit history as evidence)
3. The running app: create ticket → assign → move status → comment
4. Automated testing ("tester is a tool" — his culture): show automated tests running, not manual clicking
5. What I'd do with 1 more week (and the honest failure log)

---

## 3 · His culture = my framing (READ BEFORE DEMO)

From the transcript, the Co-Founder's beliefs:
1. **"Tester is a tool, not a job"** → include automated tests (Playwright/Vitest), show them green. Manual-only testing = 2023 mindset.
2. **Agents at scale** → in the BRD's AI plan, describe agent roles (orchestrator, dev agents, QA agent) and waves. He pushed back when I said "humans must review everything" — frame review as *gates between waves*, not per-commit handcuffs.
3. **Speed is normal** → he cloned/rewrote systems in weeks with agents (my Pusmedia 3-week story landed well — reuse it).
4. **PM = source of truth** → BRD + decision log prove I own the outcome, not the tool.
5. **Profitability matters** → one line in BRD: cost of build (tokens/time) vs value. Shows business brain.

---

## 4 · Tech stack

| Layer | Choice | Why |
|---|---|---|
| Framework | Next.js + React + TypeScript | Mainstream = agents perform best; one command to run |
| Styling | Tailwind | Speed, clean UI without design work |
| Data | localStorage store (abstracted) | Zero infra; SQLite swap = one file |
| Drag & drop | dnd-kit | Proven, agent-friendly |
| Tests | Vitest (unit) + Playwright (E2E, headless) | "Tester is a tool" — automated, shown running |
| Hosting (optional) | Vercel free | Live link = demo insurance if home internet fails Wednesday |
| Agentic tool | OpenCode (what I use daily — MiMo + Qwen4 review loop) OR Codex/Claude Code | He said "either one"; using my real daily tool is more honest and I know its loops |

**Decision line for the demo:** "I chose the tool I already use daily and disclosed in my application — because the eval is about the process, and I can defend every step of THIS tool's workflow."

---

## 5 · Architecture

```
┌────────────────────────────────────────────┐
│                 Next.js App                 │
│  ┌─────────┐ ┌─────────┐ ┌─────────────┐  │
│  │  Board  │ │ Ticket  │ │  Comments   │  │
│  │ (status │ │ Detail  │ │  + assign   │  │
│  │ columns)│ │ + edit  │ │   (MUST)    │  │
│  └────┬────┘ └────┬────┘ └──────┬──────┘  │
│       └───────────┼──────────────┘         │
│             ┌─────▼─────┐                  │
│             │  Store    │ single source    │
│             │  (types:  │ of truth        │
│             │  Ticket,  │                  │
│             │  User,    │                  │
│             │  Comment) │                  │
│             └─────┬─────┘                  │
│             ┌─────▼──────────┐             │
│             │ localStorage   │ (swappable) │
│             └────────────────┘             │
│  Tests: Vitest (unit) + Playwright (E2E)   │
└────────────────────────────────────────────┘
```

Types first (`Ticket`, `User`, `Comment`, `Status`) — shared contract between me and the agents.

---

## 6 · Timeline (Sun 27 → Wed 30)

### 🌙 Today (Sun 27) — ~3h
- [x] Parse recording → plan v2 ✅
- [ ] Write BRD (1–2 pages, MoSCoW) — **do this first, it's a named deliverable**
- [ ] Scaffold repo: Next.js + TS + Tailwind + dnd-kit + Vitest/Playwright skeleton
- [ ] Define types + store skeleton
- [ ] Commit: `docs: BRD v1` then `chore: scaffold`

### 📅 Mon 28 — MUST features (~6h)
- [ ] Store + persistence
- [ ] Ticket CRUD with all fields
- [ ] Board view, status columns
- [ ] Assignment (route to users — simple user picker, seed 4–5 fake users)
- [ ] Comments on ticket detail ← the stated MUST
- [ ] Automated tests per feature (unit + a few E2E)
- **Checkpoint:** all MUSTs green? Tests pass?

### 📅 Tue 29 — SHOULD + polish + demo prep (~5h)
- [ ] Search/filter, drag & drop, activity trail (time permitting)
- [ ] Empty states, error handling, polish
- [ ] Deploy to Vercel (backup link)
- [ ] Write process doc: prompt log, decision log (AI vs me), failure log
- [ ] Rehearse demo OUT LOUD twice, time it ≤15 min
- [ ] Record backup demo video

### 📅 Wed 30 — CALL DAY (~1h before)
- [ ] Final test run: app + tests + live link
- [ ] 09:50 dial in, camera ON, screen-share ready
- [ ] Demo: BRD → process evidence → live app → tests running → what's next
- [ ] Answer style: short, direct, numbers. He hates circling.

**Buffer rule:** if Monday slips, cut SHOULD items. Never cut: MUSTs, BRD, automated tests, rehearsal.

---

## 7 · Demo script skeleton (≤15 min)

1. **BRD (2 min):** "Here's what I committed to build, here's what I explicitly will NOT build, here's why." (MoSCoW visible)
2. **Process (4 min):** show repo commits + prompt/decision log: "Agent proposed X, I rejected because Y. Here's a failure the AI made and how I caught it." (Judgment evidence — his pushback moment was about review gates, so show gates *between waves*, and show I review.)
3. **Live app (4 min):** create ticket → assign to user → drag status → open ticket → add comment. Fast, no narration fluff.
4. **Tests as a tool (2 min):** run Vitest + Playwright headless, show green. One line: "Tester is a tool — these run on every commit."
5. **Business lens + next (3 min):** build cost (time/tokens), what one more week buys, what I learned. Close: "This is how I'd run an AI-driven initiative: BRD first, agents in waves, tests as gates, me as source of truth."

---

## 8 · Risks

| Risk | Mitigation |
|---|---|
| Wednesday = live internet/share fails | Vercel deploy + recorded backup video |
| Scope creep back in ("just add sprint board...") | WON'T list is in the BRD, shown publicly |
| Demo runs long | Rehearse with timer; app tour is scripted (3 clicks per feature max) |
| "Why not Codex/Claude Code?" question | Answer: daily tool + full disclosure + can defend every step; tool-agnostic process is the point |
| He pushes "how do you SCALE this?" | Answer from his own frame: agent waves, agents review agents, humans as wave gates — and honestly: at 30k commits/day scale, review becomes sampling + automated gates |

---

## 9 · Acceptance checklist

- [ ] BRD exists, 1–2 pages, MoSCoW + WON'T list + AI execution plan
- [ ] Ticket CRUD + board + assignment + **comments** (the MUST) all work
- [ ] Automated tests exist and run green (unit + E2E)
- [ ] Repo commits tell the story (BRD → scaffold → features → tests)
- [ ] Process doc: prompts + decisions + failures
- [ ] Demo rehearsed ≤15 min, recorded backup exists
- [ ] I can answer "why this stack/tool/decision" for everything without notes
- [ ] Submitted/demoed Wednesday ✅

---

*v2 — rebuilt from actual interview transcript, 27 Dec 2026. Transcript: `2nd_Interview_Axrail_Transcript.txt`*
