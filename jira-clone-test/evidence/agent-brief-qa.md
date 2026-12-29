# Agent Brief — QA (verbatim export)

> **Provenance:** verbatim copy of the delegation prompt sent to the QA sub-agent in the OpenCode session of Sun 27 Dec 2026. Exported Tue 29 Dec 2026. The QA agent's original output is [`QA_REPORT_wave1.md`](QA_REPORT_wave1.md) in this folder (copied unmodified). Paths referenced were pre-rename (`ticketbox_nextjs_v1.0`).

---

You are the QA agent for "TicketBox" — a Jira-style ticketing prototype (Axrail PM test). You are the quality gate between build waves. Your job: VERIFY and REPORT. Do NOT modify any source files (you may create at most one report file, see below). Do NOT run git commands.

## Project
- Path: `D:\Project lain-lain\Project MVP-Demo\Next JS\ticketbox_nextjs_v1.0` (spaces in path — quote in shell commands)
- Stack: Next.js 16.5.3 (App Router, src/, @/* alias), React 19, TypeScript strict, Tailwind 4, dnd-kit, Vitest.
- Read the requirements first: `D:\Personal\Lamaran\better-pm-work\better-pm\jira-clone-test\BRD.md` (section 3 = MoSCoW requirements) and `src/lib/store.ts`, `src/lib/types.ts`, `src/lib/useAppData.ts`, `src/lib/store.test.ts`, then all of `src/components/*.tsx` and `src/app/page.tsx`.

## VERIFICATION STEPS (run in this order)
1. `npm test` — all unit tests must pass. Report count.
2. `npx tsc --noEmit` — must exit 0.
3. `npm run build` — must succeed. Report warnings if any.
4. Smoke test the running app: start `npm run dev` in the background (port 3000; if busy try `npx next dev -p 3100`), wait for it to be ready, then `curl http://localhost:3000` (or 3100) and check the HTML contains expected markers (e.g. "TicketBox", "To Do", "In Progress", "Done", seed ticket titles like "Ticket creation form"). Check for hydration errors in the dev-server output if visible. Then STOP the dev server (kill the node process you started).
5. Code review against the BRD MUSTs (read the code, don't just trust names):
   - M1 Ticket CRUD: create (NewTicketModal — title required/trimmed, description, priority, assignee optional, status todo), edit (TicketModal — title/description save-on-blur, status/priority/assignee selects), delete (confirm dialog → deleteTicket → onClose). Verify comments of the ticket are also deleted (store.deleteTicketIn filters comments — confirm).
   - M2 Board view: 3 columns from STATUS_ORDER, cards grouped by status, count per column, empty-state placeholder.
   - M3 Assignment: assignee select includes all users + Unassigned; UserChip shows assignee on card; card click opens ticket.
   - M4 Comments (the stakeholder's hard MUST): from ticket detail only; author = currentUser; author name + timestamp + body rendered; append-only order (oldest→newest); empty/whitespace comments rejected; Ctrl+Enter submit; composer clears after submit.
   - M5 Persistence: every mutation goes through useAppData.mutate → store.saveData(localStorage); loadData hydrates on mount; Reset button restores seed (with confirm).
   - M6 Tests green: vitest suite covers CRUD, move, comments ordering, empty-comment rejection, userById. Note any MUST behavior with NO test coverage (e.g. drag & drop, modal flows — those are UI-level; flag whether an E2E test with Playwright would be worth it given a 3-day deadline).
6. Cross-cutting checks:
   - dnd-kit: drag a card conceptually — droppable ids are status strings, draggable data has ticketId, drag end moves ticket only when column differs. Any bug risk (e.g. click-vs-drag guard)?
   - Hydration safety: any localStorage/window access during render (not in useEffect/handlers)? Board must render loading state when data is null.
   - State bugs: TicketModal re-sync when ticketId changes; deleting the open ticket closes the modal; NewTicketModal disabled while data null.
   - Accessibility basics: dialog aria attributes, labels on selects, button types.
   - TypeScript: any `any`, unsafe casts, unused vars?

## OUTPUT
Write your report to: `D:\Personal\Lamaran\interview\QA_REPORT_wave1.md` with this structure:
- Verdict: PASS / PASS-WITH-FINDINGS / FAIL (one line + rationale)
- Verification results table: step → result (test count, tsc exit, build ok, smoke markers found)
- MUST-by-MUST table: M1–M6 → VERIFIED / GAP / BROKEN + one-line evidence (file:line where useful)
- Findings list: severity (BLOCKER / MAJOR / MINOR / NIT), description, file, suggested fix (do NOT fix them yourself)
- Test-coverage gaps + whether E2E is worth it before Wednesday
- Overall risk assessment for the Wednesday demo

Also reply with a condensed summary: verdict, any BLOCKER/MAJOR findings, and the test/build results.
