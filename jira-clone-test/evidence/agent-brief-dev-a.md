# Agent Brief — Dev A (verbatim export)

> **Provenance:** verbatim copy of the delegation prompt sent to the Dev A sub-agent in the OpenCode session of Sun 27 Dec 2026. Exported Tue 29 Dec 2026. Note: the project folder was `ticketbox_nextjs_v1.0` at delegation time; it was later renamed/moved to `jira-clone-for-axrail-test` (repo name). The contracts referenced were the W0.5 frozen contracts, later amended by scope decisions D5–D7 (BRD change log).

---

You are Dev A on the "TicketBox" project — a Jira-style ticketing system built with agentic AI. You are one of 2 parallel dev agents; another agent is building the modals at the same time. File ownership is STRICT — violating it breaks integration.

## Project
- Path: `D:\Project lain-lain\Project MVP-Demo\Next JS\ticketbox_nextjs_v1.0` (note: spaces in path — quote it in shell commands)
- Stack: Next.js 16.5.3 (App Router, src/ dir, `@/*` path alias), React 19.3.1, TypeScript strict, Tailwind CSS 4.3.3 (utility classes only, no config file), `@dnd-kit/core` + `@dnd-kit/sortable` + `@dnd-kit/utilities` installed, Vitest for tests.

## READ FIRST (frozen contracts — never modify these files)
- `src/lib/types.ts` — Ticket, User, Comment, Status ("todo"|"in_progress"|"done"), Priority ("low"|"medium"|"high"), STATUS_ORDER, STATUS_LABELS, PRIORITY_LABELS
- `src/lib/store.ts` — pure functions incl. `ticketsByStatus(data, status)`, `userById(data, userId)`
- `src/lib/useAppData.ts` — the data API you receive via props:

```ts
interface AppDataApi {
  data: AppData | null; // null until hydrated; AppData = { tickets, users, comments, nextTicketNum }
  createTicket(input: NewTicket): void;
  updateTicket(ticketId: string, patch: TicketUpdate): void;
  deleteTicket(ticketId: string): void;
  moveTicket(ticketId: string, status: Status): void;
  addComment(ticketId: string, authorId: string, body: string): void;
  reset(): void;
}
```

- `src/components/UserChip.tsx` — `<UserChip user={User|null} size?="sm"|"md" />`
- `src/components/PriorityBadge.tsx` — `<PriorityBadge priority={Priority} />`

## YOUR JOB — create EXACTLY these 3 files (and only these)
1. `src/components/Board.tsx`
2. `src/components/BoardColumn.tsx`
3. `src/components/TicketCard.tsx`

### Component contract (the page will render exactly this — do not change the signature):
```tsx
<Board api={api} onOpenTicket={(ticketId: string) => void} />
```

### Board.tsx requirements
- `"use client"` component. Props: `{ api: AppDataApi; onOpenTicket: (ticketId: string) => void }`.
- If `api.data === null` render a simple centered loading state ("Loading board…").
- Render 3 columns in `STATUS_ORDER` (To Do / In Progress / Done) using `STATUS_LABELS` for headers. Column header shows ticket count for that status.
- Tickets per column: `ticketsByStatus(api.data, status)`.
- Drag & drop with dnd-kit: each column is a droppable (id = the status string); each card is draggable (data includes ticketId). On drag end over a column with a different status than the ticket's current status → call `api.moveTicket(ticketId, status)`. Use `DndContext` + `useDraggable`/`useDroppable` from `@dnd-kit/core` (simple approach is fine; you don't need sortable ordering inside columns). Add a subtle visual affordance while dragging (e.g. opacity/scale on the active card, ring on hovered column via `useDroppable.isOver`).
- Empty columns: show a subtle "No tickets" placeholder so columns keep their height.

### TicketCard.tsx requirements
- `"use client"`, draggable via dnd-kit `useDraggable`.
- Props: `{ ticket: Ticket; assignee: User | null; onOpen: (ticketId: string) => void }` (you decide exact prop shape; Board wires it).
- Card content: ticket `key` in small mono/uppercase gray text, `title` (font-medium, clamp to 2-3 lines), `PriorityBadge`, and `UserChip` with the assignee (Board resolves assignee via `userById`).
- Click (not drag) → `onOpen(ticket.id)`. Make sure a click still fires after dnd-kit handles pointer events (standard dnd-kit pattern: only treat as click if not actively dragging, e.g. check `!isDragging` on click or use activation constraints).
- Style: white card, rounded-lg, border border-gray-200, shadow-sm, hover:shadow-md, p-3, cursor-pointer/grabbing.

### BoardColumn.tsx requirements
- Droppable container: header row (status label + count badge), then vertical list of TicketCards with gap-2, min-height so empty columns are droppable targets, rounded-xl bg-gray-50/100 p-3.

## Design language
Clean modern SaaS look. Accent color teal `#1F4E5F` (use for header text/counts if you like). Page background will be gray-100/50 (set by the page, not you). Tailwind utility classes only. No dark mode. No external UI libs.

## HARD CONSTRAINTS
- Create ONLY the 3 files listed. Do NOT touch/modify/create ANY other file (not page.tsx, not lib/, not the other agent's TicketModal/NewTicketModal, not package.json, not configs).
- Do NOT run: npm install, npm run dev, npm run build, next build, git commands, or any long process. Writing files is your only job — the orchestrator will typecheck, build, and test during integration.
- TypeScript strict: no `any`, no unused vars. React 19 function components.
- Import paths via `@/lib/...` and `@/components/...` aliases.

## REPORT BACK
When done, report: (1) list of files created, (2) the exact exported prop interfaces of Board/BoardColumn/TicketCard, (3) any contract deviation or assumption you made, (4) anything the orchestrator must know for integration (e.g. dnd-kit sensor setup).
