# AI Process Document — How This Was Built

> Companion to [BRD](BRD.md) · [PLAN](PLAN.md) · [ERD](ERD.md) · [TRD](TRD.md).
> This is the **"how you utilize AI"** deliverable: the team, the prompts, the decisions, the failures, and honest metrics.
> Written to the same disclosure standard as my application: nothing here claims a human wrote what a model wrote — the story is **who decided what**.

---

## 1 · The team — 1 human directing 4 agents

| Role | Who | Tools / model | Responsibilities |
|---|---|---|---|
| **Product owner & director** | **Pungki (human)** | — | All scope decisions & priorities (D5–D7), acceptance testing in browser, deploy targets, repo/folder structure, the "at least 5 states" spec |
| **Orchestrator / PM** | OpenCode session | MiMo-V2.6-Pro (drafting & building) + Qwen4-35B-A3B (independent review) | BRD/PLAN/ERD/TRD, frozen contracts, integration, wave gates, commits, fixes, doc sync |
| **Dev A** | sub-agent | same stack | `Board` / `BoardColumn` / `TicketCard` + dnd-kit drag & drop |
| **Dev B** | sub-agent | same stack | `TicketModal` (comments MUST) + `NewTicketModal` |
| **QA** | sub-agent | read + run only | Verification gate: tests, tsc, build, smoke test, BRD-compliance review → report |

**Operating constraints (human-set):**
- Laptop spec → **max 2 sub-agents running at a time**; QA launches only after integration (never competing for CPU with builds)
- Dev agents get **frozen file ownership** — they cannot touch each other's files or the shared contracts → parallel work without merge conflicts

```mermaid
flowchart TD
    H[🧑 Pungki — scope, priorities, acceptance] --> O[🤖 Orchestrator/PM — plans, contracts, integration, gates]
    O -->|wave spec + frozen contracts| A[🤖 Dev A — board trio]
    O -->|wave spec + frozen contracts| B[🤖 Dev B — modals]
    A --> O
    B --> O
    O -->|integrated build| Q[🤖 QA — tests/tsc/build/smoke/BRD review]
    Q -->|report: findings| O
    O -->|gates green + commits| H
```

## 2 · How a wave works (the loop)

```
I specify intent → agent proposes plan → I review/challenge the plan
→ agent builds increment → gates run (npm test + tsc + build)
→ findings triaged (BLOCKER/MAJOR/MINOR) → fixes → commit → next wave
```

**Review happens at gates between waves, not per commit** — the reviewer role (second model + QA agent + human spot-checks) catches drift without hand-cuffing speed. Honest note on evidence: commit granularity reflects *orchestration batches*, not one commit per agent — git alone can't show the parallel work. The primary-source artifacts can: original agent briefs and the QA report are committed in [`docs/evidence/`](evidence/).

---

## 3 · Prompt log (condensed — **reconstructed from the session record, labelled as such; not a raw export**. Raw session logs live in the private workspace.)

The real human prompts that shaped this build — summarized, not raw-dumped:

| # | Prompt (condensed) | What it produced |
|---|---|---|
| 1 | Test brief context + "create me plan for achieved this… in md file and push it to the github repo" | `PLAN.md` v1 (later rebuilt as v2/v3 from the interview transcript) |
| 2 | "ok then lets start it with the p1" | **BRD v1.0** — MoSCoW scope, WON'T list, agent wave plan, risks, decision log |
| 3 | "lets proceed it accordingly and put it in this folder: D:\…\Next JS" (per-tech-stack grouping) | Repo scaffolded in my project folder convention |
| 4 | "generate 2 sub agents at a time, cz my laptop spec limitation… 4 sub agents: 1 orchestrator, 2 dev, 1 qa" | **The team structure** — parallel dev waves under a hardware constraint |
| 5 | "update the plan accordingly" | PLAN v3 — real team structure, frozen contracts, file ownership per wave |
| 6 | "you can push to this repo: github.com/pungkiilham/jira-clone-for-axrail-test" | Code repo live; W1+W2 integration pushed |
| 7 | "put all the documentation: plan, brd, erd, trd inside docs folder" | `docs/` canonical + **ERD & TRD written from scratch** |
| 8 | "can you add the light/dark mode support? cz it not readed in dark mode" | Class-based dark variant, persisted toggle, anti-flash script |
| 9 | Vercel build log (ERESOLVE) + "i got this error in vercel when i deploy it" | `.npmrc` workaround first; later root-fixed (see §5 F1–F2) |
| 10 | "what left now? can you give me the checklist of accuracy this clone compared to jira?" + "give the checklist of todo in the plan" | Jira-parity gap analysis + **TODO checklist in PLAN** |
| 11 | "oy also can you make grouping by project as well in it" | **D5** — Project entity, filter, card chips, create/edit selects |
| 12 | "where i can add new person + role, project, progress state as well?" | **D6** — Manage panel; states became data (no longer a hardcoded enum) |
| 13 | "cz at least we need 5, there is 3 left: blocker, paused, backlog" | 6 seeded states: Backlog → To Do → In Progress → Done → **Paused**, **Blocker** |
| 14 | "where is the delete button in Manage? so make it can be CRUD in it" | Delete CRUD with referential-integrity guards + reasons |
| 15 | "and also in ticketing, user can be attach file for the proof" | **D7** — Attachments (proof files), 1 MB cap, thumbnails, download, cascade delete |
| 16 | "after you done, you need to put the documentation and this jira clone can preview in browser as well" | Docs sync + dev-server preview on localhost:3000 |
| 17 | Second Vercel log (same ERESOLVE, stale commit) + "i got the same error in vercel" | Diagnosed stale-commit redeploy + **@types/node@22 root fix**, `.npmrc` removed |

---

## 4 · Decision log — what was mine vs the AI's

| Decision | AI proposed | Human decided | Why it matters |
|---|---|---|---|
| Stack (Next.js/TS/Tailwind/dnd-kit/Vitest) | ✅ full proposal | Approved by proceeding | "Boring tools" rationale documented in PLAN §4 |
| Scope amendments **D5, D6, D7** | Designed the implementation | **Requested the features** — including the exact spec "at least 5 states: blocker, paused, backlog" | The PM's job is the *what & why*; agents built the *how* |
| Delete semantics (unassign vs block vs cascade) | ✅ guard design + reasons | Asked for CRUD; accepted the guard model | Referential integrity was a deliberate choice, not an accident |
| Vercel fix strategy | First proposed `.npmrc` workaround | Pushed back with the repeat error → demanded the real fix | **Root cause (@types/node@22) beat the symptom patch** — workaround deleted |
| Sub-agent concurrency | — | **Capped at 2** (laptop spec) | Hardware reality shaped the delivery process |
| Storage reset vs migrate (v1→v4) | ✅ versioned keys, intentional reset | Accepted (documented in ERD) | Prototype resets rather than writes a migration — logged, not hidden |
| Repo, folder placement, deploy target | — | ✅ all human | Ownership of infrastructure choices |
| Acceptance | Agents self-reported gates green | **Human click-through in browser** ("ok it works now") | The last mile is always human |

---

## 5 · Failure log — what broke, who caught it, what it taught

| # | Failure | Caught by | Fix | Lesson |
|---|---|---|---|---|
| F1 | `npm install` ERESOLVE on Vercel — vitest@5 peerOptional wants `@types/node ≥22`, scaffold pins `^20` | Vercel build log (human pasted it) | First `.npmrc legacy-peer-deps`; **later removed** after root-fixing with `@types/node@22` | Workarounds hide conflicts; fix the dependency graph, then delete the workaround |
| F2 | Second Vercel failure looked identical — but log showed **stale commit `f5cc427`** | Human: "i got the same error" → commit hash in log compared vs `git log` | Redeploying an old deployment pins its commit; fresh push (`b271457`) + F1 fix | **Always read which commit CI actually built** — "same error" ≠ "same cause" |
| F3 | `TicketFilters` type used but not imported in `store.ts` | **Gate: `tsc --noEmit`** (tests passed!) | Added import | Green tests ≠ green types; the type gate is a separate reviewer |
| F4 | Fallback user object missing new `role` field after schema change | Gate: `tsc` | Added role | Schema changes ripple — the compiler finds every consumer |
| F5 | QA wave-1: 3 minors — persist side-effect inside state updater, shallow localStorage validation, blank title not reverting | **QA sub-agent report** (PASS-WITH-FINDINGS) | All three fixed same day | Independent review catches what the author can't see |
| F6 | Old browser data incompatible with new schema | Design decision, pre-empted | Versioned storage keys (v1→v4), documented reset behavior | Prototype: version + reset > silent corruption |
| F7 | Dev-server port conflict when starting preview | Next.js detected existing server (PID 8064) | Reused the running server | Fail loudly, don't double-bind |

**Meta-lesson:** every failure was caught by a *gate or a human*, never by luck — and the two most instructive (F1/F2) came from the deployment environment, which no local gate can fully simulate.

---

## 6 · Wave timeline (Sun 27 Dec build sprint · Tue 29 Dec hardening)

| Wave | What | Outcome |
|---|---|---|
| W0 | Scaffold, types, store, seed, first tests | 8/8 green |
| W0.5 | Frozen contracts (`useAppData`, primitives) | tsc clean — unblocked parallel work |
| W1 ∥ W2 | **Dev A** (board + dnd) and **Dev B** (modals + comments) **in parallel** | Contracts held; zero file conflicts |
| W2.5 | Integration (`page.tsx`, header, modals wiring) | Build green |
| QA gate | QA agent: tests + tsc + build + smoke + BRD review | PASS-WITH-FINDINGS → 3 minors fixed (F5) |
| Amendments | Dark mode → S2 search/filter → D5 projects → D6 entity mgmt (6 states) → delete CRUD → D7 attachments | Each amendment re-ran the full gate; tests grew 8 → **35** |
| Deploy | Vercel ×2 failures (F1, F2) → root fix → **green** | Live preview + localhost:3000 |

## 7 · Metrics (honest)

- **Commits**: 18 total — build sprint Sun 27 Dec 12:14–13:05 WIB (13) + hardening Tue 29 Dec (5); messages describe *why*; batch granularity disclosed above
- **36 unit tests** (store logic, filters, entity guards, attachments, author snapshots) + **1 Playwright E2E** (core workflow, green in CI) — unit tests all pure-function, no mocks needed
- **21 source files, ~2,440 lines** TypeScript/TSX + 44-line E2E spec + 5 docs (BRD/PLAN/ERD/TRD/this) + `docs/evidence/` + README
- Code authorship: **agents wrote ~100% of the code; the human wrote 100% of the requirements, decisions, and acceptance** — see §4
- Brief → first green build: same day; full scope (7 feature amendments incl. deploy fixes): same day

## 8 · What's next / what I'd change

1. **E2E (Playwright)** — ✅ landed 29 Dec: `e2e/core-workflow.spec.ts` (create → assign → move → comment → reload persistence), green locally + in GitHub Actions CI
2. **Prompt capture in real time** — §3 was reconstructed from the session; a `PROMPTS.md` appended per wave would make the log primary-source
3. **The scale answer** (for the Axrail conversation): at 30k commits/day, human review becomes **sampling + automated gates** — exactly the structure used here, scaled: gates catch correctness, humans catch *intent*

---

*Built 27 Dec 2026 · Pungki Ilham · directed by human, executed by agents, verified by gates.*
