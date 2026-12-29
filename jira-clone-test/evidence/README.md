# Evidence Index

> **Provenance statement:** every file in this folder is a **verbatim export or original artifact** from the build session (OpenCode, Sun 27 Dec 2026), exported Tue 29 Dec 2026. Nothing here is reconstructed after the fact. Raw session logs also exist in the private workspace; they are not committed because the same session contains unrelated personal segments.

| File | What it is | Type |
|---|---|---|
| `QA_REPORT_wave1.md` | QA sub-agent's wave-1 verification report — verdict, MUST-by-MUST table, findings (3 minors, 1 major), risk assessment | Original agent output, unmodified |
| `agent-brief-dev-a.md` | Delegation prompt to Dev A (board trio + dnd-kit), incl. frozen contracts, file ownership, hard constraints | Verbatim orchestrator → agent prompt |
| `agent-brief-dev-b.md` | Delegation prompt to Dev B (TicketModal + NewTicketModal, comments MUST) | Verbatim orchestrator → agent prompt |
| `agent-brief-qa.md` | Delegation prompt to the QA agent (verification steps, MUST review, output format) | Verbatim orchestrator → agent prompt |

## Reading notes

- The briefs reference the project's **pre-rename path** (`ticketbox_nextjs_v1.0`) and **pre-amendment contracts** — scope decisions D5–D7 (projects, entity management, attachments) landed *after* these waves; see the [BRD change log](../BRD.md).
- The QA report's verdict (**PASS-WITH-FINDINGS**, 8/8 tests at the time) is a historical snapshot: the 3 minors it found were fixed the same day (commit `83b80ed`), its MAJOR E2E gap was closed on 29 Dec (`e2e/core-workflow.spec.ts`, green in CI), and the suite has since grown to 36.
- The human prompt log in [AI_PROCESS.md §3](../AI_PROCESS.md) is labelled there as **reconstructed**; the briefs in this folder are the **originals** for the agent-delegation side of the process.
