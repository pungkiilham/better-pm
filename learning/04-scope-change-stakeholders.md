# 04 · Scope, Change & Stakeholders — The Politics of Getting Things Built

> **Read time:** ~12 minutes · **Level:** Beginner–Intermediate

## Scope: the thing that eats projects alive

**Scope creep** is the silent killer: not one dramatic decision, but a hundred tiny "can you also…" requests that each seem harmless.

Two weapons against it:

### 1. MoSCoW — decide what matters

| Bucket | Meaning | Rule |
|--------|---------|------|
| **Must** | Release fails without it | Client must name what breaks — else it's not a Must |
| **Should** | Important, but workaround exists | ~10–15% of scope, so there's slack |
| **Could** | Nice if time allows | First to cut — decide *now*, not under pressure |
| **Won't (this time)** | Out of MVP, logged for later | "This time" = deferral, not refusal |

**Why it beats simple ranking:** a ranking (1, 2, 3…) is endless and everything feels important. MoSCoW forces the client to say *no out loud* — and a spoken "no" is a decision you can defend later.

**The 60–70% rule:** if more than ~70% of items are "Must," the client hasn't prioritised — they've panicked. Show them the capacity maths and let them choose which lever moves (date, cost, or scope).

### 2. Change control — the gate that prevents round two

The principle: **the baseline may change, but only through a documented decision with visible impact.**

```
New request arrives
      │
      ▼
Log it (Change Request) ── what, why, who asked
      │
      ▼
Assess impact ── scope? schedule? cost? risk?
      │
      ▼
Decide ── sponsor/client for scope, PM for small stuff
      │
      ▼
Record + update baseline ── plan v(n), decision log
```

**What it is NOT:** saying "no." It's saying *"yes, with eyes open — here's what this costs in days and rupiah."* Good clients love this, because they get to decide with information instead of surprises.

**The failure mode it fixes:** unlogged micro-changes. Ten "small" asks with zero impact assessment = the project that's 5 weeks late and nobody can say why.

## Stakeholders — manage the humans, not just the work

### The stakeholder map (2×2)

```
            High interest
                  │
   Manage        │      Manage
   closely       │      VERY closely
                 │      (your clients & sponsors)
Low power ───────┼─────────────── High power
                 │
   Monitor       │      Keep
   (keep informed)│     satisfied
                 │      (execs, legal)
            Low interest
```

| Quadrant | Who | How often | What |
|----------|-----|-----------|------|
| High power / high interest | Client sponsor, exec | Weekly | Decisions, options, truth |
| High power / low interest | Execs, finance | Monthly | Dashboards, no surprises |
| Low power / high interest | End users, team | Daily/weekly | Details, feedback, involvement |
| Low power / low interest | Wider org | As needed | Announcements |

### The one-page status rule

Never let a stakeholder be surprised by your project. One page, every week, same format:

1. **Traffic light** (green/amber/red) — with *honest* justification
2. **What changed** since last week
3. **Top 3 risks** and what you're doing
4. **Decisions needed** (with dates)
5. **Next milestone**

> 💡 "No surprises" is worth more than any framework. A client who expects bad news and gets it anyway still trusts you. A client surprised by bad news fires you.

## Difficult conversations — three scripts

### 1. Delivering bad news
> "I want to flag something early rather than late: [X is at risk]. Here's the impact, here are two options, here's what I recommend. Which way do you want to go?"

**Formula:** own it → impact → options → recommendation. Never just "it's delayed."

### 2. Saying no to scope
> "We can absolutely add that — it's a 5-day change. That either moves go-live by a week or we drop something of equal size. Which matters more to you?"

**Formula:** not "no" — "yes, and here's the trade." The client owns the decision.

### 3. Handling a frustrated client
> "You're right to be frustrated — this slipped, and that's on us. Here's exactly what happened, here's the plan to fix it, and here's how you'll see proof every two weeks."

**Formula:** acknowledge → own → plan → proof. Never defend, never blame a teammate in front of the client.

## The BA/analyst situation (a real leadership lesson)

When requirements fail, the instinct is to blame the analyst. Better questions:

1. Was there a **process** that should have caught this? (Definition of Ready, second reviewer, elicitation checklist)
2. Was the person **trained and supported** for this?
3. Can we **fix the system** and keep the person? (They know the domain — replacing them loses that.)

> Fixing people is expensive and slow. Fixing systems is cheap and permanent. Do both: coach the person, gate the process.

---

**Check yourself:** Client says "everything is a Must." What do you do? (Answer: don't argue — show the maths. "With our velocity, all-Musts means the date slips X weeks. Which lever do you want to move?")

Next → [05 · Risk & Problem Solving](05-risk-and-problem-solving.md)
