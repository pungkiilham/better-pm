# TicketBox — Execution Plan

> Public execution plan for the Jira-clone test project. Personal presentation/demo preparation is intentionally kept **outside** this repository.
> Requirements rationale: [BRD](BRD.md) · data model: [ERD](ERD.md) · technical design: [TRD](TRD.md) · AI delivery process: [AI_PROCESS.md](AI_PROCESS.md)

## 1 · Requirements (from the test brief)

| # | Requirement | Class |
|---|---|---|
| R1 | A ticketing system similar to Jira (core scope) | MUST baseline |
| R2 | Board showing all tasks by status; route/assign to people | MUST |
| R3 | Comment on a ticket from the ticket itself | MUST (explicit) |
| R4 | Everything beyond R1–R3 | Good-to-have, not required |
| R5 | Show end-to-end: requirements → BRD → prototype, "as if running the project yourself" | Deliverable format |
| R6 | Final session is a live screen-share demo, not a slide deck | Deliverable format |

Scope amendments made during the build (D5 project grouping, D6 entity management, D7 attachments, plus views) are recorded in the [BRD decision log](BRD.md) as **product-owner decisions with rationale**. Each amendment re-ran the full quality gate before commit.

## 2 · Deliverables

1. **BRD (v1.1)** — scope, MoSCoW, WON'T list, decision log, change log
2. **The app** — ticketing system: board + list views, CRUD, assignment, comments, attachments, entity management, light/dark
3. **Process evidence + live demo** — BRD → agent briefs → QA report → tests/CI → live walkthrough

## 3 · Team & operating constraints

| Role | Who | Responsibility |
|---|---|---|
| Product owner / director | **Pungki (human)** | Scope decisions & priorities, acceptance testing, deploy targets |
| Orchestrator / PM | OpenCode session (MiMo-V2.6-Pro drafting + Qwen4-35B-A3B independent review) | Plans, contracts, integration, gates, commits |
| Dev A | sub-agent | Board trio + drag & drop |
| Dev B | sub-agent | Ticket & modals (comments MUST) |
| QA | sub-agent | Verification gate: tests, typecheck, build, smoke, BRD review |

**Constraints (hardware & process):** max **2 sub-agents running concurrently**; QA launches only after integration; **frozen file ownership per wave** so parallel agents cannot conflict; contracts frozen before dev agents launch.

## 4 · Repositories

- **Code:** `github.com/pungkiilham/jira-clone-for-axrail-test` (branch `main`) — commit history is process evidence
- **Docs:** this `docs/` folder is canonical
- **Evidence:** `docs/evidence/` — original agent briefs, QA report
- **Presentation prep:** private workspace, deliberately not part of this repository

## 5 · Stack (as built)

| Layer | Choice | Notes |
|---|---|---|
| Framework | Next.js 16.5.3 (App Router, `src/`, `@/*`) + React 19.3.1 | Mainstream = best agent performance; one-command run |
| Language | TypeScript **strict** | Compiler is the first reviewer |
| Styling | Tailwind CSS 4.3.3 | Class-based dark variant; accent `#1F4E5F` |
| Drag & drop | dnd-kit | Pointer sensor + click-vs-drag guard |
| Tests | Vitest (unit) + Playwright (E2E, landing in CI) | "Tester is a tool" |
| Data | localStorage behind `store.ts` | Abstracted; SQLite/Postgres swap = one file |
| Hosting | Vercel | Live demo backup link |

## 6 · Architecture & frozen contracts

```
page.tsx ── useAppData() ── single data contract (AppDataApi)
   ├── Board / ListView (view toggle) ── BoardToolbar (search · project · assignee · priority)
   ├── TicketModal (detail · edit · assign · comments · attachments · delete)
   ├── NewTicketModal (create)
   └── ManageModal (people+roles · projects · states — add & delete)
            │  props: api + callbacks only; store is never forked
      store.ts (pure mutation functions — no React, no DOM)
            │
      localStorage adapter (versioned keys; corrupt-data guard; quota-safe)
```

Rule: **every mutation flows UI → api method → pure store function → state → persist → re-render.** One path, no side channels.

## 7 · Waves & file ownership

| Wave | Owner | Scope | Gate |
|---|---|---|---|
| W0 | Orchestrator | Scaffold, types, store, seed, first tests | tests green |
| W0.5 | Orchestrator | Frozen contracts: `useAppData` + UI primitives | tsc clean |
| W1 ∥ W2 | Dev A ∥ Dev B (parallel) | Board trio ∥ Modals — disjoint file ownership | tsc clean per agent |
| W2.5 | Orchestrator | `page.tsx` integration | build green |
| QA gate | QA agent | Tests + tsc + build + smoke + BRD review | report → findings triaged |
| Amendments | Orchestrator (+ fixes) | Dark mode · S2 search/filter · D5 projects · D6 entity mgmt · deletes · D7 attachments | full gate each time (tests 8 → 35) |
| Hardening (29 Dec) | Orchestrator | Doc hygiene & attribution · E2E + CI · bug fixes (author snapshot, persistence feedback, layout) · List view | CI green from clean checkout |
| Post-feedback (30 Dec) | PO + orchestrator | Consolidated control bar · ticket detail → dedicated page `/tickets/[id]` · shared-store hardening (stale-overwrite bug found by E2E) | full gate green (36/36 · E2E · build ◐ PPR) |

## 8 · TODO checklist

### Done ✅
- [x] BRD v1.0 → **v1.1** (attribution corrected, change log added)
- [x] W0–W2.5 build + QA wave-1 gate (PASS-WITH-FINDINGS → 3 minors fixed)
- [x] 36/36 unit tests · tsc · build green
- [x] Dark mode · search/filter · project grouping · entity management · delete CRUD · attachments
- [x] Process doc (`AI_PROCESS.md`) + private prep notes moved out of public repo
- [x] Vercel deploy (root-fixed dependency conflict)
- [x] **30 Dec stakeholder feedback** — ticket detail as dedicated page `/tickets/[id]` + shared-store hardening (E2E caught the stale-overwrite; BRD v1.2)

### Remaining — priority order
- [x] **Public history decision** — RESOLVED (owner, 29 Dec): **keep the unfiltered history.** The commit record intentionally shows the real working process (build sprint → QA gate → hardening batches). Early commits contain pre-sanitization planning notes; the current docs are the cleaned public version, and the original artifacts live in `docs/evidence/`
- [x] **Final regression (automated part)** — CI green from clean checkout: run `52432011120`, 29 Dec 2026 (lint → tsc → 36/36 unit → build → E2E)
- [ ] **Manual click-through** — during demo rehearsal (light & dark, Board ⇄ List, Manage)
- [ ] **Demo rehearsal** — 15-min run-through ×2 + backup recording (talk-track: private workspace)
- [ ] **Wed 30 Dec, 09:50 WIB** — live demo

### Hardening batch 2 (29 Dec) ✅
- [x] **E2E (Playwright)** — `e2e/core-workflow.spec.ts`: create → assign → move → comment → reload persistence; **green locally (1 passed)**
- [x] **GitHub Actions CI** — `.github/workflows/ci.yml`: lint → typecheck → unit → build → E2E on every push (runs automatically on the push that lands this commit — check the Actions tab for the green check)
- [x] **List view** — Board ⇄ List toggle; flat or grouped by **project / person**; shares the board filters; rows open ticket detail
- [x] Docs synced: TRD (contracts, 36/36, E2E row, runbook), AI_PROCESS (§8 E2E landed), README (badge, features, run-it), BRD changelog

### Hardening batch 1 (29 Dec) ✅
- [x] **Lint/tsc clean-clone fixes** — `set-state-in-effect` ×3 resolved (1 restructured to derived state, 2 documented exemptions for client-only hydration); `LayoutProps` → `ReactNode` so bare `tsc --noEmit` passes on a fresh clone
- [x] **Bug fixes** — comment/attachment **author snapshot** (MUST-level: deleting a user no longer rewrites history; +1 test → 36/36), **persistence-failure banner** (SaveResult, no more silent quota failures), board **single-row horizontal scroll**, mobile header wrap
- [x] **Docs sync** — stale numbers fixed everywhere (test counts, storage key v5, columns, projects), "full CRUD" → add & delete, honest build-time figures, BRD v1.1 change log, prompt log labelled reconstructed
- [x] **Evidence artifacts** — QA report + verbatim agent briefs in `docs/evidence/` with provenance index
- [x] **Public docs sanitized** — interview-prep notes moved to a private workspace (PLAN v4 neutral)

**Buffer rule:** if time runs short, cut P2 items (mobile polish, Calendar/Gantt) first — never the MUSTs, gates, evidence, or rehearsal.

## 9 · Delivery risks

| Risk | Mitigation |
|---|---|
| Demo-day internet / screen-share failure | Vercel live link + recorded backup video |
| Scope creep after amendments | WON'T list public in BRD; every addition trades or gets deferred explicitly |
| Schema churn in prototype | Versioned storage keys; resets documented, never silent |
| Clean-clone regressions (lint/tsc types) | CI runs the full sequence on every push; runbook order fixed |
| Time overrun before demo | Buffer rule (§8); P0s before features |

## 10 · Acceptance checklist

- [x] BRD with MoSCoW, WON'T list, decision log + change log
- [x] Unit gate green (36/36) · typecheck · build
- [x] Comments MUST working (author + timestamp, append-only)
- [ ] E2E spec + CI green from clean checkout
- [ ] Docs consistent with as-built reality (single source of truth)
- [ ] Evidence artifacts committed (briefs, QA report)
- [ ] Demo rehearsed ≤15 min + backup recording
- [ ] Delivered Wed 30 Dec ✅

---

*Plan v4 (29 Dec 2026) — sanitized for public consumption; prep material lives in a private workspace by design.*
