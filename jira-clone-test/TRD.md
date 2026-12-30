# TRD — Technical Design Document

> Companion to [BRD.md](BRD.md) (what & why) and [ERD.md](ERD.md) (data model). This document covers **how** it's built.

## 1 · Stack

| Layer | Choice | Version | Rationale |
|---|---|---|---|
| Framework | Next.js (App Router, `src/`, `@/*` alias) | 16.5.3 | Mainstream = agentic AI performs best; one-command run; static prerender for demo speed |
| UI | React function components | 19.3.1 | No class components, no external UI kit |
| Language | TypeScript **strict** | 5.x | `no any` in core types; compiler is the first reviewer |
| Styling | Tailwind CSS utilities | 4.3.3 | No config file, no design-system overhead; accent `#1F4E5F` |
| Drag & drop | dnd-kit (core) | latest | Accessible, pointer-sensor based; sortable not needed (no within-column ordering in scope) |
| Tests | Vitest (+ vite) | 5.x | Fast unit gate on store logic; `npm test` |
| Data | localStorage behind `store.ts` | — | Zero infra; abstracted for SQLite swap (BRD D2) |
| Hosting (optional) | Vercel free tier | — | Backup live link for demo day (risk R2) |

**Explicitly NOT used:** state libraries (Redux/Zustand), CSS frameworks with config, ORMs, backend server. Every exclusion is a scope decision, not an oversight — the app is a client-side prototype by design (BRD §3 WON'T list).

## 2 · Architecture

```
┌────────────────────── src/app/page.tsx (board) ──────────────────────┐
│  useAppData() ← shared-store view (same instance as every page)      │
│                                                                      │
│  ┌── Board (Dev A) ──────────────┐  ┌── Modals (Dev B) ────────────┐ │
│  │ DndContext                    │  │ NewTicketModal (create form) │ │
│  │  └ BoardColumn × N (droppable,│  │ ManageModal (people/projects/ │ │
│  │      └ TicketCard (draggable) │  │          states)             │ │
│  └───────────────────────────────┘  └─────────────────────────────┘ │
│  Card/row click → router.push("/tickets/[id]")  (was a modal until   │
│  30 Dec stakeholder feedback — detail is a page now)                 │
└──────────────────────────────────────────────────────────────────────┘
┌───────────────── src/app/tickets/[id]/page.tsx ──────────────────────┐
│  Header (back · acting-as · theme) · PersistBanner                   │
│  └─ <Suspense> TicketArea → TicketDetail                              │
│     (edit · assign · comments · attachments · delete)                 │
└──────────────────────────────────────────────────────────────────────┘
                    │ props: api (AppDataApi) + callbacks
                    ▼
   src/lib/useAppData.ts  ← THE contract: module-level SHARED store
                    │       (useSyncExternalStore; one state + one writer
                    │        per window) exposing { data, createTicket,
                    │        updateTicket, deleteTicket, moveTicket,
                    │        addComment, …, reset }
                    ▼  (pure functions — no React, no window)
   src/lib/store.ts        ← mutation logic + selectors (commentsForTicket,
                    │         ticketsByStatus, userById…)
                    ▼
   localStorage["ticketbox_vN"]  ← versioned key; only touched inside store.loadData/saveData
```

**Key decisions:**

1. **One shared store per window.** `useAppData` is a module-level singleton consumed via `useSyncExternalStore` — every page (`/` and `/tickets/[id]`) sees the same state. Components never instantiate their own copy; they receive `api` as props. (Superseded the original "page calls the hook once" contract on 30 Dec: Next.js instant navigation keeps the previous route mounted while a new one shows, so per-page hook instances forked the state — E2E caught a kept-alive board overwriting localStorage with a stale snapshot on Back.)
2. **Pure mutation functions.** Every change is `fn(data) → data` in `store.ts` — no React, no DOM. That's what makes 8 unit tests possible in ~300ms with zero mocking.
3. **Single write path.** `commit()` in `useAppData` is the only code that persists: it updates state, saves, records `persistError`, then notifies subscribers. No `saveData` inside state updaters, no side channels. (QA W1 minor #1 fix, kept through the 30 Dec store refactor.)
4. **Hydration safety.** `data === null` on first paint → pages render "Loading…"; no `window` access during render. SSR prerender stays clean; the ticket route is a Partial Prerender (static shell + streamed detail).
5. **File ownership per wave.** Dev A owns Board trio, Dev B owns modals, orchestrator owns page/lib/primitives — parallel agents cannot conflict (PLAN §6).

## 3 · Component contracts (frozen before dev agents launched)

```tsx
<Board api={AppDataApi} onOpenTicket={(ticketId: string) => void} />
<TicketDetail api={AppDataApi} ticketId={string} currentUser={User} onClose={() => void} />  // rendered by /tickets/[id] — dedicated page since 30 Dec stakeholder feedback (deep-linkable, real browser history)
<NewTicketModal api={AppDataApi} onClose={() => void} />
<ManageModal api={AppDataApi} onClose={() => void} />
<ListView data={AppData} tickets={Ticket[]} groupBy={GroupBy} onOpenTicket={(ticketId: string) => void} />  // grouping controlled by BoardToolbar — the single control bar (search+filters left, view toggle + group-by right)
```

Shared primitives (orchestrator-owned): `Modal` (overlay + Esc + backdrop), `UserChip` (avatar + name, unassigned state), `PriorityBadge` (color-coded).

## 4 · Data flow example — "add a comment" (the stakeholder MUST)

```
User types in composer → local useState (commentBody)
  → submit (button or Ctrl/Cmd+Enter)
  → api.addComment(ticketId, currentUser.id, body)
  → store.addCommentIn: trim, reject empty, append Comment{id, createdAt}
  → setData(next) → React re-render
  → useEffect → saveData(next) → localStorage
  → commentsForTicket() re-sorts oldest→newest; composer clears
```

Same shape for every mutation: **UI event → api method → pure store fn → state → persist → re-render.** One path, no side channels.

## 5 · Drag & drop design (dnd-kit)

- `DndContext` lives inside `Board` only (nesting contexts breaks dnd — Dev A integration note).
- **Droppables** = one per state column; ids are `State.id` values — data-driven, not a fixed enum (states are addable at runtime via Manage).
- **Draggables** = ticket cards, `data: { ticketId }`.
- Drop on a *different* status column → `api.moveTicket(ticketId, status)`; same-column drop = no-op.
- Click-vs-drag disambiguation: `PointerSensor` with `activationConstraint: { distance: 5 }` + 250ms post-drag click suppression in `TicketCard` — a drag never fires the open-ticket click.
- Affordances: active card `opacity-60` + teal ring; hovered column highlight via `useDroppable().isOver`.

## 6 · Testing strategy ("tester is a tool")

| Level | Tool | Coverage | Status |
|---|---|---|---|
| Unit | Vitest | Store logic: CRUD, key sequencing, cascade delete (comments + attachments), comment ordering, empty-comment rejection, immutability, user lookup, **filtering (S2), project membership & defaults, entity management (add/remove users/projects/states with guards), attachments, author snapshots** | ✅ 36/36 green |
| Static | `tsc --noEmit` strict | Type contracts across all components | ✅ exit 0 |
| Build | `next build` | Compile + prerender + route generation | ✅ green |
| Smoke | Dev server + HTTP check (QA agent) | App boots, header markers render, no hydration errors, port released after | ✅ passed |
| E2E | Playwright `e2e/core-workflow.spec.ts` — create → assign → move → comment → reload persistence | ✅ 1 spec green locally; runs in GitHub Actions CI on every push | ✅ |

**Gate rule:** a wave is not "done" until unit + tsc + build are green; CI enforces lint → typecheck → unit → build → E2E on every push.

## 7 · Known limitations (honest list, for the demo Q&A)

1. **Single-browser data.** localStorage is per-browser; two people don't share a board. Phase 2 = server DB + realtime (ERD migration table).
2. **No auth.** "Acting as" picker simulates identity — enough to demo comments-with-author, not enough for production.
3. **Single-project view is filter-based.** Projects group tickets (filter + card chip + create/edit select + **List view grouping by project/person**); full per-project boards/settings remain phase 2 (BRD D5). Within-column ordering (COULD C2), Calendar/Gantt views (need date fields), and entity edit/rename remain phase 2.
4. **Fonts:** Geist via `next/font/google` needs network at build; offline builds fall back (QA noted sandbox warning only).
5. **Corrupt-storage recovery:** `loadData` validates shape and falls back to seed (QA W1 minor #2 fix) — but there's no user-visible "data was reset" notice.

## 8 · Runbook

```bash
npm install          # once
npm run dev          # http://localhost:3000
npm test             # vitest run — expect 36/36
npm run test:e2e     # Playwright — expect 1 passed (auto-starts dev server on :3100)
npx tsc --noEmit     # typecheck — expect exit 0
npm run build        # production build — expect green
```

Demo-day checklist: `npm run build && npm start` (or Vercel link) → open board → Reset button restores seed if a previous demo left the board dirty.
