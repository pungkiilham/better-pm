# Jira Clone with Agentic AI — Execution Plan (v3)

> **v3 change:** real agent team structure locked in (orchestrator + 2 parallel dev agents + QA gate), code repo location fixed, W0 complete. Scope unchanged from v2 (built from the actual interview transcript).
>
> **Deadline:** Wednesday 30 Dec 2026 — follow-up CALL, screen-share, "more showing than talking"
> **Audience:** Co-Founder (ex-AWS, direct, high-performance culture, "tester is a tool")

---

## 0 · Team & repos

| Role | Who | Responsibility |
|---|---|---|
| **Orchestrator / PM** | OpenCode (MiMo drafting + Qwen4 review) | BRD, shared contracts (types/store/hook/primitives), page.tsx integration, wave gates, commits, demo |
| **Dev A** | sub-agent | Board UI: `Board.tsx`, `BoardColumn.tsx`, `TicketCard.tsx` + dnd-kit drag & drop |
| **Dev B** | sub-agent | Modals: `TicketModal.tsx` (detail/edit/assign/comments), `NewTicketModal.tsx` |
| **QA** | sub-agent (after integration) | Run tests + build, review diff vs BRD MUSTs, report; orchestrator fixes |

**Constraint (laptop spec):** max **2 sub-agents running at a time**. QA launches only after Dev A + Dev B finish and orchestrator integrates.

**Repos:**
- **Code:** `D:\Project lain-lain\Project MVP-Demo\Next JS\jira-clone-for-axrail-test` (own git repo → `github.com/pungkiilham/jira-clone-for-axrail-test` — commit history is process evidence)
- **Docs:** this project's `docs/` folder — `BRD.md`, `PLAN.md`, `ERD.md`, `TRD.md` (canonical copies; working mirrors in `better-pm/jira-clone-test/`)

---

## 1 · What was ACTUALLY asked (verbatim from transcript)

| His words [timestamp] | What it means |
|---|---|
| "basically we just need **a ticketing system that is similar to JIRA**" [74:22] | Core = tickets. Not a full Jira replica. |
| "you have a **board** to see all the tasks with **different status**, can **route to people**" [74:26] | Board view + status columns + assign users to tasks |
| "**must** be able to **add comment from the ticket itself**" [74:38] | The ONE hard MUST: comments on tickets |
| "good to have, don't need" [74:34] | Everything else = bonus |
| "show me **end to end**... from nothing to a **BRD** and then the **prototype**... **as if you are running the project yourself**" [72:02] | BRD → prototype → live walkthrough of the PROCESS |
| "more on **showing**... share screen, show me how you clone JIRA from 0" [73:46] | Wednesday = live demo |

---

## 2 · Deliverables (3 things to show Wednesday)

1. **📦 BRD** — ✅ DONE (`BRD.md`, v1.0): MoSCoW, WON'T list, agent wave plan, risk register, decision log
2. **📦 The App** — ticketing system: ticket CRUD, board with status columns, assignment, **comments (MUST)**, automated tests
3. **📦 Process demo** — ≤15 min live: BRD → agent build evidence (commits, prompt/decision/failure logs) → running app → tests running green → what's next

---

## 3 · His culture = my framing (READ BEFORE DEMO)

1. **"Tester is a tool, not a job"** → automated tests (Vitest green + E2E), shown running
2. **Agents at scale** → review happens at **gates between waves**, not per-commit handcuffs
3. **Speed is normal** → lead with the Pusmedia 3-week story ("that's insane" — his reaction)
4. **PM = source of truth** → BRD + decision log + commit history prove ownership
5. **Profitability** → BRD business lens: ≤3 person-days + ~$20 tokens vs 2–3 weeks traditional

---

## 4 · Tech stack (as built)

| Layer | Choice | Status |
|---|---|---|
| Framework | Next.js **16.5.3** + React **19.3.1** + TypeScript (strict) + App Router + src/ | ✅ scaffolded |
| Styling | Tailwind **4.3.3** (`@import "tailwindcss"`, no config file) | ✅ |
| Drag & drop | `@dnd-kit/core` + `sortable` + `utilities` | ✅ installed |
| Tests | Vitest (+ vite peer) — `npm test` | ✅ 8 tests green |
| Data | localStorage store, abstracted (`src/lib/store.ts`) — SQLite swap = 1 file | ✅ |
| Hosting (optional) | Vercel free — backup link for demo day | ⏳ W3 |
| E2E (optional) | Playwright — only if time; Vitest covers logic gates | ⏳ nice-to-have |

---

## 5 · Architecture & shared contracts (orchestrator-owned, FROZEN)

Dev agents build ON these — they never modify them:

| File | Contract |
|---|---|
| `src/lib/types.ts` | `Ticket`, `User`, `Comment`, `Status` (todo/in_progress/done), `Priority`, `NewTicket`, `TicketUpdate`, `STATUS_ORDER`, `STATUS_LABELS`, `PRIORITY_LABELS` |
| `src/lib/store.ts` | Pure functions: `createTicketIn`, `updateTicketIn`, `deleteTicketIn`, `moveTicketToStatus`, `addCommentIn`, `commentsForTicket`, `ticketsByStatus`, `userById`, `freshData`, `loadData`, `saveData`, `resetData` |
| `src/lib/seed.ts` | 5 users (u1 Pungki … u5 Ken), 8 tickets (TICKET-1…8), 2 seed comments |
| `src/lib/useAppData.ts` | **`AppDataApi`** = `{ data: AppData \| null, createTicket, updateTicket, deleteTicket, moveTicket, addComment, reset }` — page calls the hook ONCE, passes `api` down |
| `src/components/UserChip.tsx` | `<UserChip user={User\|null} size? />` |
| `src/components/PriorityBadge.tsx` | `<PriorityBadge priority />` |
| `src/components/Modal.tsx` | `<Modal title onClose>` — overlay + Esc + backdrop close |

**Component contracts (fixed, integration-safe):**
- Dev A: `<Board api={api} onOpenTicket={(id) => …} />`
- Dev B: `<TicketModal api={api} ticketId={id} currentUser={user} onClose={…} />` and `<NewTicketModal api={api} onClose={…} />`
- Orchestrator: `page.tsx` — header (user picker, New Ticket, Reset), wires Board + modals, holds `selectedTicketId` / `showNew` / `currentUserId` state

---

## 6 · Waves & file ownership (no conflicts by design)

| Wave | Agent | Files (OWNED = only these may be created/edited) | Gate |
|---|---|---|---|
| W0 ✅ | Orchestrator | scaffold, types, store, seed, tests (8 green), commit `003f814` | tests green |
| W0.5 ✅ | Orchestrator | `useAppData.ts`, UserChip, PriorityBadge, Modal | tsc clean |
| W1 ‍🔄 | **Dev A** | `Board.tsx`, `BoardColumn.tsx`, `TicketCard.tsx` | tsc clean, no touch outside ownership |
| W2 ‍🔄 | **Dev B** | `TicketModal.tsx`, `NewTicketModal.tsx` | tsc clean, no touch outside ownership |
| W2.5 | Orchestrator | `page.tsx` integration + build + full test run | build green |
| QA | **QA agent** | none (read + run only) | report: MUSTs M1–M6 verified? bugs? |
| W3 | Orchestrator + fixes | polish, SHOULD items if green, process doc, demo rehearsal, Vercel | rehearsal ≤15 min |

**Parallelism rule:** Dev A + Dev B run simultaneously (2 agents max — laptop limit). QA only after W2.5.

---

## 7 · Timeline & TODO checklist (Sun 27 → Wed 30)

### Done ✅
- [x] BRD v1.0 (MoSCoW + WON'T list + agent plan + risks + decisions)
- [x] W0 scaffold + types + store + seed + unit tests
- [x] W0.5 frozen contracts (useAppData hook + UI primitives)
- [x] W1 Dev A: board + dnd-kit drag & drop (S1)
- [x] W2 Dev B: TicketModal (comments MUST) + NewTicketModal
- [x] W2.5 page integration (header, acting-as picker, reset, modals)
- [x] QA wave-1 gate → PASS-WITH-FINDINGS → 3 minors fixed
- [x] Dark mode (toggle, persisted, system default, anti-flash script)
- [x] Vercel build fix (.npmrc legacy-peer-deps — vitest@5 peer conflict)
- [x] README (project readme replaces scaffold default)
- [x] S2 search & filter (text / assignee / priority) + 5 unit tests
- [x] **Project grouping** (BRD D5 scope amendment): Project entity, toolbar filter, card chip, create/edit selects + 4 unit tests
- [x] **Entity management** (BRD D6 scope amendment): Manage panel (⚙) — add people + roles, projects (auto key/color), custom progress states; states are data-driven columns, 6 seeded (Backlog → To Do → In Progress → Done → Paused → Blocker)
- [x] **Entity CRUD deletes**: Manage panel ✕ per row — person delete unassigns tickets; project/state deletes guarded while in use (or last remaining), with user-facing reasons
- [x] **Attachments (proof files)** (BRD D7 scope amendment): ≤1 MB per file, image thumbnails, download, delete; cascade with ticket; quota-safe persistence; seeded sample on TICKET-4
- [x] **Vercel build root-fixed**: `@types/node@22` satisfies vitest peer range (`.npmrc` legacy-peer-deps workaround removed — dry-run resolution verified clean)
- [x] Gate: **35/35 tests**, tsc clean, build green → 35/35
- [x] Docs synced: ERD (STATE + ATTACHMENT entities, User.role, v4 storage), BRD (D5+D6+D7), TRD, README, PLAN

### Remaining — in priority order
- [x] **Process doc** — `docs/AI_PROCESS.md`: prompt log (17 real prompts), human-vs-AI decision log, failure log (F1–F7 incl. both Vercel failures), 4-agent team story, wave timeline, honest metrics (13 commits · 35 tests · ~2,200 LOC)
- [ ] **Demo rehearsal** ≤15 min out loud ×2 + backup recording
- [ ] **Vercel live link verified** — build green after root fix (`b271457`); capture the URL for the demo
- [ ] **Final regression** — npm test + tsc + build + manual click-through (light & dark)
- [ ] **E2E test** (Playwright: create → assign → move → comment → reload) — QA's only MAJOR; do if time allows after the above
- [ ] **S3 activity trail** per ticket — first cut if time runs short
- [ ] **Wed 30, 09:50 WIB** — dial in, camera ON, demo: BRD → process → app → tests → next

**Buffer rule:** if anything slips, cut S3 and E2E first. Never cut: MUSTs, BRD, green tests, process doc, rehearsal.

---

## 8 · Demo script skeleton (≤15 min)

1. **BRD (2 min):** what I committed to build + explicitly WON'T build + why
2. **Process (4 min):** commits + prompt/decision/failure log: "agent proposed X, I rejected because Y" + one failure caught at a gate. **Show the 4-agent team structure — this IS the agentic delivery he asked about**
3. **Live app (4 min):** create ticket → assign → drag status → open → comment (3 clicks max per feature)
4. **Tests as a tool (2 min):** `npm test` green live. One line: "Tester is a tool — these run on every wave."
5. **Business lens + next (3 min):** cost (time/tokens), what 1 more week buys, close: "BRD first, agents in waves, tests as gates, me as source of truth."

---

## 9 · Risks

| Risk | Mitigation |
|---|---|
| Laptop strain with parallel agents | Hard cap: 2 sub-agents at a time; QA only after integration; no simultaneous builds |
| Dev agents touch foreign files | Frozen file ownership per wave (§6); orchestrator reviews diff before commit |
| Contract drift between Dev A/B outputs | Contracts frozen in §5 before agents launch; integration fixes are orchestrator's job |
| Demo-day internet/share fails | Vercel deploy + recorded backup video (Tue) |
| "Why not Codex/Claude Code?" | Answer: disclosed daily tool, defensible line-by-line; process is the eval |
| "How do you SCALE this?" | His frame: agent waves, agents review agents, humans as wave gates; at 30k commits/day review = sampling + automated gates |

---

## 10 · Acceptance checklist

- [x] BRD v1.0 (MoSCoW + WON'T + agent plan + risks + decisions)
- [x] W0: types, store, seed, unit tests green (now 19/19 with S2 + projects)
- [x] W0.5: frozen contracts (hook + primitives)
- [x] Dev A board + Dev B modals integrated, build green
- [x] QA agent report: M1–M6 verified (PASS-WITH-FINDINGS → minors fixed)
- [ ] Comments MUST demonstrated live (rehearsal)
- [ ] Process doc: prompts + decisions + failures (+ 4-agent team story)
- [ ] Demo rehearsed ≤15 min + backup recording
- [ ] Vercel backup link
- [ ] Wednesday delivery ✅

---

*v3 — 27 Dec 2026. Team structure + progress locked. Transcript: `2nd_Interview_Axrail_Transcript.txt`*
