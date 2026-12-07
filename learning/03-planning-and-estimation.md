# 03 · Planning & Estimation — Promises You Can Keep

> **Read time:** ~10 minutes · **Level:** Beginner

## The honest truth about plans

A plan is not a prediction of the future — it's a **shared agreement about the present**, refreshed as reality shows up.

The best plan ever written is wrong. The best PMs aren't the ones whose plans are right — they're the ones who **notice drift fastest**.

## Rolling-wave planning — detail follows knowledge

Think of waves on the sea: near waves are sharp, far ones are just shapes.

```
Near (0–2 weeks)     Medium (2–6 weeks)     Far (6+ weeks)
─────────────────    ──────────────────     ─────────────
Full detail:         Rough stories:         Milestones only:
tasks, owners,       epics with size        phases, go-live,
estimates             estimates              long-lead risks
```

**Why it works:**
- You never fake precision about week 20 when you don't know it yet
- You never go "we'll plan later" — the far horizon stays *visible*
- Each sprint boundary: wave 1 rolls forward, wave 2 gets sharper

**PM life example:** Hosting/licences for deployment took 4 weeks to procure in one project. In a rolling-wave plan you'd see it coming from 12 weeks out — because that's a milestone on the far horizon, not a task nobody scheduled.

## Estimation without lying to yourself

### The three flavors

| Method | How | When |
|--------|-----|------|
| **Analogy** | "Like that login feature? ~3 days" | Fast, rough, early |
| **Bottom-up** | Break into tasks, estimate each, sum | Accurate, slow, near-term |
| **3-point** | Optimistic + 4×Likely + Pessimistic, ÷6 | Accounts for "stuff happens" |

### The planning fallacy (everyone has it)

We all estimate as if everything goes right. Studies show teams that remember *past* projects estimate 30–50% better.

**Fix:** track your team's real velocity/burn-rate. After 2 sprints, you have data — use it, not optimism.

### PERT-style 3-point math (worth memorising)

```
Estimate = (Optimistic + 4 × Likely + Pessimistic) ÷ 6
```

Example: task is 2 days optimistic, 5 likely, 14 pessimistic (that one integration…)
→ (2 + 20 + 14) ÷ 6 = **6 days**, not 5. The pessimistic tail is what saves you.

## Buffers — place them wisely

- **Never hide buffer inside individual tasks** — Parkinson's law: work expands to fill time given. A "5-day" task with 2 days buffer takes 5.
- **Put buffer at the end** (project buffer) or between dependent phases — that's where uncertainty actually lands.
- **Call it what it is.** "We have a 10% schedule reserve for integration risk" is professional. Silent padding is discovered and destroys trust.

## The critical path — the tasks that decide your date

The **critical path** is the longest chain of dependent tasks through the project. Any delay on it = delay to go-live. Anything off it has "float" (slack).

**How to use it:**
1. Know your critical path → protect it fiercely (no vacations, no reassignments)
2. Non-critical tasks have float → they can absorb shocks
3. To pull the date in, you must shorten the critical path — nothing else works

**Interview gold:** "When asked to compress the schedule, I look at the critical path first — crashing non-critical tasks wastes effort and money."

## Dependencies — the silent project killers

| Type | Example | Trap |
|------|---------|------|
| Finish-to-start | Testing after build | Normal, plan it |
| Start-to-start | Design while requirements finalize | Needs tight communication |
| External | Client's expert availability, vendor delivery | **The dangerous ones** — they're outside your control |

**Rule:** every external dependency gets an owner *outside* your team and a date in writing. "Waiting for client" is not a status — it's a risk to manage.

---

**Check yourself:** Your team finished 60% of tasks but the date is at risk. What's wrong with the plan? (Answer: you're measuring *activity*, not *value on the critical path* — 60% of easy tasks means nothing if the hard dependency is late.)

Next → [04 · Scope, Change & Stakeholders](04-scope-change-stakeholders.md)
