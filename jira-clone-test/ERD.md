# ERD — Data Model

> Prototype storage: browser `localStorage` under key `ticketbox_v5` (single JSON blob).
> The store module (`src/lib/store.ts`) is the only code that touches storage, so migrating to SQLite/Postgres later is a one-file change (BRD decision D2).

## Entity Relationship Diagram

```mermaid
erDiagram
    PROJECT ||--o{ TICKET : "contains"
    STATE ||--o{ TICKET : "classifies (status)"
    USER ||--o{ TICKET : "assigned to (0..1 per ticket)"
    USER ||--o{ COMMENT : "authors"
    USER ||--o{ ATTACHMENT : "uploads"
    TICKET ||--o{ COMMENT : "contains"
    TICKET ||--o{ ATTACHMENT : "holds proof files"

    PROJECT {
        string id PK "e.g. p1"
        string name "display name"
        string key "short code on cards, e.g. WEB (auto-derived, unique)"
        string color "hex, for the card dot indicator"
    }

    STATE {
        string id PK "slug, e.g. in-review (data-driven, addable at runtime)"
        string label "column header, e.g. In Review"
        int order "column order, 0 = first column"
    }

    USER {
        string id PK "e.g. u1"
        string name "display name"
        string role "e.g. Developer, QA (addable at runtime)"
        string avatarColor "hex, for UserChip"
    }

    TICKET {
        string id PK "generated t<timestamp>_<rand>"
        string key UK "human-readable, e.g. TICKET-4 (sequential)"
        string title "required, trimmed"
        string description "optional"
        string projectId FK "-> PROJECT.id (every ticket belongs to a project)"
        string status FK "-> STATE.id (not a fixed enum — states are data)"
        string priority "low | medium | high"
        string assigneeId FK "nullable -> USER.id"
        string createdAt ISO
        string updatedAt ISO "bumped on every update"
    }

    COMMENT {
        string id PK "generated c<timestamp>_<rand>"
        string ticketId FK "-> TICKET.id (cascade delete)"
        string authorId "-> USER.id (may dangle after user removal — display uses the snapshot)"
        string authorName "snapshot at write time — history keeps its author identity"
        string body "trimmed, non-empty enforced"
        string createdAt ISO "comments sorted oldest to newest"
    }

    ATTACHMENT {
        string id PK "generated a<timestamp>_<rand>"
        string ticketId FK "-> TICKET.id (cascade delete with ticket)"
        string authorId "-> USER.id (may dangle after user removal — display uses the snapshot)"
        string authorName "snapshot at write time"
        string fileName "trimmed; falls back to 'file'"
        int size "bytes (UI caps at 1 MB — MAX_ATTACHMENT_BYTES)"
        string dataUrl "base64 data URL (prototype persistence; phase 2 = object storage)"
        string createdAt ISO
    }
```

## Root object (`AppData`)

```ts
interface AppData {
  tickets: Ticket[];
  users: User[];
  projects: Project[];
  states: State[];
  comments: Comment[];
  attachments: Attachment[];
  nextTicketNum: number; // drives the sequential TICKET-n key
}
```

## Relationships & rules

| Rule | Where enforced |
|---|---|
| Every ticket **belongs to exactly one project**; new tickets default to the first project | `Ticket.projectId` + `createTicketIn()` default |
| Ticket **status references a State.id** — states are data (addable at runtime), not a fixed enum; column order = `State.order` | `statesSorted()` + board columns generated from data |
| New tickets default to the **first state** (Backlog) | `createTicketIn()` default |
| People, projects & states are **addable AND deletable** at runtime via the Manage panel; empty names/labels rejected | `addUserIn` / `addProjectIn` / `addStateIn` / `removeUserIn` / `removeProjectIn` / `removeStateIn` |
| Deleting a user **unassigns** their tickets; projects/states can't be deleted while tickets use them, or when they're the last one | `removeUserIn` / `removeProjectIn` / `removeStateIn` + UI reasons |
| Comments & attachments keep an **authorName snapshot** — deleting a user never rewrites history (author + timestamp is a MUST) | `addCommentIn` / `addAttachmentIn` snapshot + UI fallback |
| Attachments capped at **1 MB per file** (oversize rejected with a message); stored as base64 data URLs | `MAX_ATTACHMENT_BYTES` + TicketModal upload handler |
| Deleting a ticket **cascades to its comments & attachments** | `deleteTicketIn` |
| A ticket has **0 or 1** assignee; `null` = Unassigned | `Ticket.assigneeId: string \| null` |
| Deleting a ticket **deletes its comments** (cascade) | `deleteTicketIn()` filters comments by `ticketId` |
| Comments are **append-only**, ordered oldest → newest | `addCommentIn()` + `commentsForTicket()` sort |
| Empty/whitespace comments are **rejected** | `addCommentIn()` + composer disabled state |
| Titles are **never blank** — empty edit reverts to saved title | `TicketModal.saveTitle()` |
| `ticket.key` is **stable and sequential** (TICKET-1, 2, …) | `nextTicketNum` counter in `AppData` |
| Every mutation updates `updatedAt` | `updateTicketIn()` |

## Seed data (demo never shows an empty board)

- **3 projects:** Website Redesign (WEB), Mobile App (MOB), Internal Tools (INT) — tickets spread across all three so the project filter is demo-meaningful
- **6 progress states:** Backlog → To Do → In Progress → Done → Paused → Blocker (main flow left→right, special states after)
- **5 users with roles:** Pungki (Project Manager), Sarah (Developer), Budi (Developer), Ayu (Designer), Ken (QA)
- **8 tickets:** TICKET-1…8 spread across states, mapping 1:1 to BRD requirement IDs (M1–M6, S1–S3, C1) so the board itself documents the scope
- **2 comments** pre-seeded on TICKET-4 (the comments MUST)
- **1 sample attachment** on TICKET-4 (1×1 px PNG "evidence-screenshot.png") so the proof-file feature is visible out of the box
- Storage key `ticketbox_v5` — schema bumps (v1→v5) intentionally reset old data to seed rather than migrating a prototype

## Phase-2 migration path (WON'T list, logged)

| Now (prototype) | Phase 2 | Migration note |
|---|---|---|
| localStorage JSON blob | SQLite via better-sqlite3 or Postgres | Reimplement `loadData`/`saveData` as async repository calls; UI untouched |
| Client-generated IDs | DB autoincrement/UUID | `key` sequence becomes a DB counter |
| No auth | Real accounts | `currentUser` comes from session instead of picker |
| Single browser | Multi-user realtime | Add WebSocket/SSE layer; store events, not state |
