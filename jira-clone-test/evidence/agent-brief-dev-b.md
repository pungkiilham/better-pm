# Agent Brief — Dev B (verbatim export)

> **Provenance:** verbatim copy of the delegation prompt sent to the Dev B sub-agent in the OpenCode session of Sun 27 Dec 2026. Exported Tue 29 Dec 2026. Project folder was `ticketbox_nextjs_v1.0` at delegation time (later renamed `jira-clone-for-axrail-test`). Contracts later amended by scope decisions D5–D7 (BRD change log).

---

You are Dev B on the "TicketBox" project — a Jira-style ticketing system built with agentic AI. You are one of 2 parallel dev agents; another agent is building the board at the same time. File ownership is STRICT — violating it breaks integration.

## Project
- Path: `D:\Project lain-lain\Project MVP-Demo\Next JS\ticketbox_nextjs_v1.0` (note: spaces in path — quote it in shell commands)
- Stack: Next.js 16.5.3 (App Router, src/ dir, `@/*` path alias), React 19.3.1, TypeScript strict, Tailwind CSS 4.3.3 (utility classes only, no config file), Vitest for tests.

## READ FIRST (frozen contracts — never modify these files)
- `src/lib/types.ts` — Ticket, User, Comment, Status ("todo"|"in_progress"|"done"), Priority ("low"|"medium"|"high"), NewTicket, TicketUpdate, STATUS_ORDER, STATUS_LABELS, PRIORITY_LABELS
- `src/lib/store.ts` — pure functions incl. `commentsForTicket(data, ticketId)` (sorted oldest→newest), `userById(data, userId)`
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

- `src/components/Modal.tsx` — shell primitive: `<Modal title={string} onClose={() => void}>{children}</Modal>` (fixed overlay, Esc + backdrop click close, scrollable body). USE IT for both of your modals.
- `src/components/UserChip.tsx` — `<UserChip user={User|null} size?="sm"|"md" />`
- `src/components/PriorityBadge.tsx` — `<PriorityBadge priority={Priority} />`

## YOUR JOB — create EXACTLY these 2 files (and only these)
1. `src/components/TicketModal.tsx`
2. `src/components/NewTicketModal.tsx`

### Component contracts (the page will render exactly these — do not change the signatures):
```tsx
<TicketModal api={api} ticketId={string} currentUser={User} onClose={() => void} />
<NewTicketModal api={api} onClose={() => void} />
```

### TicketModal.tsx requirements (this covers the stakeholder's hard MUST: comments on the ticket itself)
- `"use client"`. Look up the ticket from `api.data?.tickets`; if `api.data` is null or ticket not found (e.g. deleted elsewhere), render `null`.
- Use `<Modal title={ticket.key}>` (e.g. "TICKET-4").
- **Title**: editable text input, initialized from ticket; on blur or Enter → `api.updateTicket(id, { title })` if changed & non-empty (trim).
- **Description**: editable textarea, same save-on-blur pattern → `api.updateTicket(id, { description })`.
- **Meta row of 3 selects** (labels: Status / Priority / Assignee):
  - Status: options from STATUS_ORDER with STATUS_LABELS → onChange `api.updateTicket(id, { status })`
  - Priority: low/medium/high with PRIORITY_LABELS → onChange `api.updateTicket(id, { priority })`
  - Assignee: "Unassigned" (value "") + all `api.data.users` → onChange `api.updateTicket(id, { assigneeId: value || null })`
- **Delete**: red-outlined button bottom; `window.confirm("Delete TICKET-x? This cannot be undone.")` → `api.deleteTicket(id)` then `onClose()`.
- **Comments section** (the MUST):
  - List `commentsForTicket(api.data, ticket.id)` — each comment: `UserChip` (author via `userById`), relative-ish timestamp (`new Date(createdAt).toLocaleString()`), body text. Empty state: "No comments yet."
  - Composer at the bottom: textarea + "Comment" button (primary, teal `#1F4E5F` bg, white text, disabled when body is empty/whitespace). Submit → `api.addComment(ticket.id, currentUser.id, body)` then clear the textarea. Also submit on Ctrl+Enter.
  - New comments appear appended at the bottom (store sorts oldest→newest).
- Show ticket createdAt/updatedAt subtly (small gray text) if easy.

### NewTicketModal.tsx requirements
- `"use client"`. Use `<Modal title="New Ticket">`.
- Fields: **Title** (required — trim; submit disabled + red hint if empty), **Description** (textarea), **Priority** select (default "medium"), **Assignee** select (default "Unassigned"/null; options from `api.data.users`; if `api.data` is null disable the form with a loading note).
- Status is always "todo" for new tickets (do not show a status field).
- Submit button "Create ticket" (primary teal). On submit → `api.createTicket({ title, description, status: "todo", priority, assigneeId })` → `onClose()`.
- Close via Esc/backdrop/X comes free from the Modal primitive.

## Design language
Clean modern SaaS look. Primary/accent teal `#1F4E5F`. Inputs: `w-full rounded-lg border border-gray-300 px-3 py-2 text-sm focus:border-[#1F4E5F] focus:outline-none focus:ring-1 focus:ring-[#1F4E5F]`. Section labels: `text-xs font-medium uppercase tracking-wide text-gray-500`. Tailwind utility classes only. No dark mode. No external UI libs.

## HARD CONSTRAINTS
- Create ONLY the 2 files listed. Do NOT touch/modify/create ANY other file (not page.tsx, not lib/, not the other agent's Board/BoardColumn/TicketCard, not package.json, not configs).
- Do NOT run: npm install, npm run dev, npm run build, git commands, or any long process. Writing files is your only job — the orchestrator will typecheck, build, and test during integration.
- TypeScript strict: no `any`, no unused vars. React 19 function components.
- Import paths via `@/lib/...` and `@/components/...` aliases.
- Uncontrolled-vs-controlled: title/description/comment inputs may be local `useState` synced from props; selects read straight from the ticket/store (single source of truth).

## REPORT BACK
When done, report: (1) list of files created, (2) exact exported prop interfaces, (3) any contract deviation or assumption, (4) integration notes for the orchestrator (e.g. how currentUser is used, any edge cases handled).
