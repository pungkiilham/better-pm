# 02 · Agile & Scrum — Delivering in Small, Honest Loops

> **Read time:** ~10 minutes · **Level:** Beginner

## The problem Scrum solves

In old-style projects, everyone works for months and *then* shows the client. If you got it wrong, you find out at the worst moment — after months of building the wrong thing.

**Scrum's bet:** show *something working* every 2 weeks. Wrong assumptions die young instead of compounding.

## Scrum in one picture

```
 Sprint 1 (2 weeks)      Sprint 2 (2 weeks)      Sprint 3 ...
┌──────────────────┐    ┌──────────────────┐
│ plan → build →   │───▶│ plan → build →   │───▶
│ demo → reflect   │    │ demo → reflect   │
└──────────────────┘    └──────────────────┘
        ▲                        ▲
        └──── backlog gets re-prioritised by Product Owner ────┘
```

## The 3-5-3 you must know

**3 roles**
- **Product Owner** — owns *what* to build and in what order (often the client)
- **Scrum Master** — owns *how the process runs*; removes blockers
- **Dev Team** — builds it; cross-functional (devs, QA, design)

**5 events**
1. **Sprint** — the fixed 2-week container
2. **Sprint Planning** — what do we commit to this sprint?
3. **Daily Standup** — 15 min, team-to-team: *done / next / blockers*
4. **Sprint Review (Demo)** — show working software, get feedback
5. **Retrospective** — what should the team improve next sprint?

**3 artifacts**
- **Product Backlog** — the wish list, ordered by value
- **Sprint Backlog** — this sprint's committed slice
- **Increment** — the working result of the sprint

## Two definitions that stop rework

| Gate | Question it answers |
|------|---------------------|
| **Definition of Ready (DoR)** | "Is this story clear enough to build? Acceptance criteria written? Dependencies known?" — if no, it does NOT enter a sprint |
| **Definition of Done (DoD)** | "Can we honestly call this finished? Tested? Reviewed? Accepted?" — no "mostly done" allowed |

> 💡 Most project disasters are DoR failures: people build things nobody fully specified.

## Velocity — your reality check

**Velocity** = how much work the team *actually* completes per sprint (measured in story points or story count).

- Week 1 estimate says 20 stories? If velocity is 12, **you now have real data** — plan for 12.
- This is how you make promises the team can keep, and explain dates to clients with numbers instead of hope.

## Standups done right (and wrong)

| ❌ Wrong | ✅ Right |
|---------|---------|
| Reporting to the boss | Team syncing with each other |
| 45-minute status meeting | 15 minutes, standing, focused |
| "Everything's fine" (always) | Blockers surface within 24h |
| Solving problems in the meeting | Note it, solve after with the right 2 people |

## Common Agile myths (don't say these in an interview)

1. **"Agile means no documentation."** No — it means *enough* documentation, at the right time.
2. **"Agile means the client can change anything anytime."** No — changes happen at sprint boundaries, through prioritisation.
3. **"Agile means no plan."** No — agile plans *more often*, in less detail, further out.

## How this connects to recovery

When a project is in trouble, the fastest confidence-builder is a **working demo on schedule**. That's why a recovery plan leans on: standups (blockers die fast), demos (client sees truth), retrospectives (process improves itself), and DoR/DoD (rework stops).

---

**Check yourself:** A client asks for a new feature mid-sprint. What do you do? (Answer: log it, show it to the Product Owner, it likely goes into the *next* sprint's backlog — unless it's an emergency, then it's a negotiated trade.)

Next → [03 · Planning & Estimation](03-planning-and-estimation.md)
