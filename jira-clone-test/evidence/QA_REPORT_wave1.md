# QA Report — TicketBox Wave 1

**QA agent:** Qwen4 (independent reviewer) · **Date:** 27 Dec 2026 · **Scope:** W1 build (types, store, seed, CRUD modals, board, assignment, comments, persistence, unit tests)
**Project:** `D:\Project lain-lain\Project MVP-Demo\Next JS\ticketbox_nextjs_v1.0`

---

## Verdict

**PASS-WITH-FINDINGS** — All six MUST requirements are functionally implemented and verified in code; tests (8/8), typecheck, and production build are green; the app serves and is hydration-safe. One MAJOR gap: BRD M6 explicitly requires an **E2E test of the M1–M4 loop** and none exists (unit tests only) — this is an acceptance criterion, not a nice-to-have, and should be closed before Wednesday.

---

## Verification Results

| Step | Command | Result |
|------|---------|--------|
| 1. Unit tests | `npm test` (vitest run) | ✅ **8/8 passed** (1 file, `src/lib/store.test.ts`), 255 ms. Non-blocking warning: Vite flags `vitest.config.ts` ESM syntax loaded as CJS (future-compat warning). |
| 2. Typecheck | `npx tsc --noEmit` | ✅ **Exit 0**, no errors (strict mode). |
| 3. Production build | `npm run build` | ✅ **Succeeded** (Next.js 16.5.3 / Turbopack). Routes: `/` + `/_not-found`, both static. **No build warnings.** |
| 4. Smoke test | `npm run dev` + `curl http://localhost:3000` | ✅ **HTTP 200**. Markers in SSR HTML: `TicketBox`, `Loading board…`, `New Ticket`, `Reset`, `Acting as`. Column labels (`To Do`/`In Progress`/`Done`) and seed titles are **absent from raw HTML — expected**, the board is client-only and hydrates via `useEffect` (`data === null` → loading state on first paint); this is deliberate hydration safety, not a bug. **No hydration errors** in dev-server output. Only warnings: `next/font/google` failed to fetch Geist woff2 from fonts.gstatic.com (sandbox network block; cosmetic, font fallback applies). Dev server stopped after test; port 3000 confirmed free. |

---

## MUST-by-MUST

| ID | Requirement | Status | Evidence |
|----|-------------|--------|----------|
| M1 | Ticket CRUD | ✅ **VERIFIED** | Create: `NewTicketModal.tsx:34-48` (submit blocked unless trimmed title non-empty, `status: "todo"`, assignee optional) + `store.ts:54-72` (title/description trimmed, sequential `TICKET-n` key). Edit: `TicketModal.tsx:50-61` (save-on-blur, Enter blurs, empty title rejected), selects at `:120-172`. Delete: `TicketModal.tsx:69-74` (`window.confirm` → `api.deleteTicket` → `onClose`); **comments deleted too** — `store.ts:87` (`comments.filter(c => c.ticketId !== ticketId)`), covered by test `store.test.ts:39-46`. |
| M2 | Board view | ✅ **VERIFIED** | `Board.tsx:59-67` maps `STATUS_ORDER` (types.ts:40) → columns via `ticketsByStatus`; count badge `BoardColumn.tsx:36-38`; empty-state "No tickets" placeholder `BoardColumn.tsx:42-45`; loading state when data null `Board.tsx:49-55`. |
| M3 | Assignment | ✅ **VERIFIED** | Assignee select = "Unassigned" (`""` → `null`) + all users, `TicketModal.tsx:158-172`; new-ticket form same, `NewTicketModal.tsx:117-130`; `UserChip` on card `TicketCard.tsx:65` and on comment author `TicketModal.tsx:190`; card click opens ticket `TicketCard.tsx:38-41` → `page.tsx:93-101`. |
| M4 | Comments (hard MUST) | ✅ **VERIFIED** | Composer lives only in ticket detail (`TicketModal.tsx:204-230`); author = acting-as `currentUser` (`:65`, picker `page.tsx:45-56`, default u1); author chip + `<time>` + body rendered (`:187-200`); append-only oldest→newest via `commentsForTicket` sort by `createdAt` (`store.ts:113-117`); empty/whitespace rejected at both UI (`:64`, button disabled `:224`) and store (`store.ts:101-102`); Ctrl/Cmd+Enter submits (`:211-216`); composer cleared on submit (`:66`). |
| M5 | Persistence | ✅ **VERIFIED** | Every mutation routes through `mutate` → `store.saveData(localStorage)` (`useAppData.ts:29-36`); `loadData` hydrates in `useEffect` on mount (`:25-27`); corrupt/missing storage falls back to seed (`store.ts:28-39`); Reset button confirms then `resetData()` restores seed (`page.tsx:67-78`, `store.ts:46-50`). See MINOR findings on updater side-effect and shallow validation. |
| M6 | Automated tests green | ⚠️ **GAP** | 8/8 unit tests green covering: create (trim/key/defaults), update + immutability, delete-cascades-comments, move, group-by-status, comment ordering + author, empty-comment rejection, `userById` (incl. null + unknown id). **However:** BRD M6 acceptance says "Unit tests for store logic **+ E2E for the M1–M4 loop**; shown passing during demo" — **no Playwright/E2E suite exists** (only test file is `store.test.ts`). Also zero coverage of the persistence adapter (`saveData`/`loadData`/`resetData`) and zero UI-level coverage. |

---

## Findings

| # | Severity | Finding | File | Suggested fix (do not apply in QA) |
|---|----------|---------|------|-------------------------------------|
| 1 | **MAJOR** | No E2E test for the M1–M4 core loop. BRD M6 makes E2E an explicit acceptance criterion ("run in CI-less local command; shown passing during demo"), and every UI flow (modals, click-vs-drag, comment UX, refresh-persistence) is currently verified only by code reading. | project root (no `playwright` dep, no `*.spec.ts`) | Add one Playwright spec (~1–2 h): open app → create ticket via New Ticket modal → assign via select → drag (or status-select fallback) to another column → open ticket → add comment (incl. Ctrl+Enter) → reload → assert everything persisted. Wire as `npm run test:e2e`. |
| 2 | MINOR | `store.saveData(next)` is called **inside** the `setData` updater. React may invoke updaters twice (StrictMode dev / concurrent renders) → duplicate localStorage writes (idempotent, no visible bug today), but side-effects-in-updater is a known footgun and complicates any future batching. | `src/lib/useAppData.ts:29-36` | Persist in a `useEffect(() => { if (data) store.saveData(data) }, [data])`, or compute `next` outside the updater. |
| 3 | MINOR | `loadData` validates only that `tickets`/`users` are arrays. A hand-corrupted or older-schema payload missing `comments` or `nextTicketNum` passes validation → `commentsForTicket` crashes on `data.comments.filter` (store.ts:114) or new tickets get key `TICKET-undefined`. | `src/lib/store.ts:33-35` | Validate all four fields (three arrays + numeric `nextTicketNum`); fall back to `freshData()` otherwise. |
| 4 | MINOR | Clearing the title and blurring leaves the input visually empty with no save (early `return`) — field state and stored title silently diverge until modal reopen. | `src/components/TicketModal.tsx:50-55` | On empty trim, revert the field: `setTitle(ticket.title)`. |
| 5 | NIT | Non-null assertions `ticket!` in handlers rely on the earlier `if (!data \|\| !ticket) return null` guard; select `onChange` casts `e.target.value as Status` / `as Priority` unvalidated. No `any`, but a tiny `isStatus()`/`isPriority()` type guard would remove both smells. | `TicketModal.tsx:54,60,65,70-72,125,144`; `NewTicketModal.tsx:103` | Add `STATUS_ORDER.includes(v)`-style guards. |
| 6 | NIT | Modal close button has no `type="button"` (safe today — it sits outside the `<form>` — but would submit if `Modal` is ever reused inside a form). No focus trap / focus restore (basics are fine: `role="dialog"`, `aria-modal`, `aria-label`, Escape-to-close, overlay click). | `src/components/Modal.tsx:34-40` | Add `type="button"`; optionally trap focus in W3. |
| 7 | NIT | `vitest.config.ts` uses ESM syntax loaded as CJS → Vite emits a deprecation warning on every test run. | `vitest.config.ts:1` | Rename handling per warning (e.g., `"type": "module"` or `.mts`), or silence with the env flag. |
| 8 | NIT | `next/font/google` fetches Geist at dev/build time; failed in this QA sandbox (no network to fonts.gstatic.com). On an offline demo laptop (BRD risk R2) fonts fall back gracefully, but a production build on a flaky network could stall/slow. | `src/app/layout.tsx:2-13` | Consider self-hosted/local fonts, or pre-build with network available and ship `.next` (or deploy to Vercel per R2 mitigation). |

### Cross-cutting checks (no findings, recorded for the log)

- **dnd-kit (S1):** droppable id = `Status` (`BoardColumn.tsx:22`), draggable data `{ ticketId }` (`TicketCard.tsx:22`), `onDragEnd` validates `over.id` against `STATUS_ORDER` and skips same-status drops (`Board.tsx:40-44`). Click-vs-drag: `PointerSensor` 5px activation threshold + per-card 250 ms post-drag click suppression via refs (`TicketCard.tsx:27-41`). No bug risk identified; the only theoretical edge is a click landing >250 ms after drop on the *original* card position, which is harmless (just opens the ticket).
- **Hydration safety:** no `window`/`localStorage` access during render anywhere — `loadData`/`saveData` guard `typeof window` and are only called from `useEffect`/handlers; `Board` renders "Loading board…" while `data === null`; `NewTicketModal` disables inputs and submit while data is null (`NewTicketModal.tsx:35,53-57,69,88,104,122`). SSR HTML confirmed to contain the loading shell only.
- **State correctness:** `TicketModal` re-syncs drafts on ticket change via setState-during-render (`TicketModal.tsx:41-46`) *and* page remounts it with `key={selectedTicketId}` (`page.tsx:95`) — belt and braces, correct either way; deleting the open ticket calls `onClose()` (`TicketModal.tsx:72`); Reset also clears the selection (`page.tsx:71`).
- **TypeScript:** no `any`, no unused vars flagged by strict `tsc`; casts limited to the NIT in #5.

---

## Test-Coverage Gaps & E2E Recommendation

**Covered (unit):** create/update/delete+comment-cascade, move, group-by-status, comment order+author, empty-comment rejection, `userById`, immutability.

**Not covered:**
1. **E2E of the M1–M4 loop** — explicitly required by BRD M6. Nothing verifies the app actually *renders and works* in a browser (modals, dnd drag, click-vs-drag, comment composer, refresh persistence).
2. Persistence adapter (`saveData`/`loadData`/`resetData`) — easily unit-testable with a stubbed `window.localStorage`; would close the M5 verification hole cheaply (~30 min).
3. UI component rendering (Board columns/counts/empty state, UserChip, PriorityBadge) — would need jsdom/@testing-library; lower value than E2E.

**Is E2E worth it before Wednesday? YES — one spec, not a suite.** It is a stated MUST acceptance criterion that the stakeholder sees passing during the demo (M6 + DoD #2), and it is the only automated safety net for the flows most likely to break in a live demo (dnd click-vs-drag, modal state). Budget 1–2 h: `npm i -D @playwright/test`, one `core-loop.spec.ts` covering create → assign → move → comment → reload-asserts. If the schedule slips, fall back to: (a) the persistence unit tests, and (b) a scripted manual rehearsal + backup recording (already in DoD #3) — but label M6 honestly as partially met.

---

## Overall Risk Assessment for the Wednesday Demo

**Low-to-medium risk.** The functional core (M1–M5) is complete, unit-green, type-clean, builds statically, and is hydration-safe — the demo script (create → board → assign → comment → refresh) should work today. Residual risks, in order:

1. **M6 E2E gap (MAJOR-#1)** — the demo promises "automated tests proving it works"; unit tests alone don't cover the loop as written. Fix before Wed or reframe in the process narrative.
2. **Untested browser behavior** — dnd/modal flows have never run under automation; do one manual click-through and record the backup video (DoD #3) to derisk R2.
3. **Robustness edges (MINOR-#2/#3)** — corrupted localStorage or StrictMode double-writes; low probability in a controlled demo, cheap to fix.
4. **Font fetch on flaky network (NIT-#8)** — cosmetic only; pre-warm the build or deploy (Vercel) as planned.

No BLOCKERs. Recommend proceeding to W2 gate with findings #1 (E2E) scheduled first, then #2–#4 as small hardening commits.

---
*Report generated by QA agent (independent reviewer). No source files were modified; dev server started and stopped during verification.*
