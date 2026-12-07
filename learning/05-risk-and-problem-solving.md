# 05 · Risk & Problem Solving — Seeing the Fire Before It Starts

> **Read time:** ~10 minutes · **Level:** Beginner–Intermediate

## Risk vs Issue — know the difference

| | Risk | Issue |
|---|------|-------|
| **What** | Something that *might* happen | Something that *already happened* |
| **Your job** | Prevent or reduce impact | Contain and recover |
| **Where it lives** | Risk register | Incident log / change request |

A PM who only fights issues is always tired. A PM who manages risks is rarely surprised.

## The risk register — 30 minutes a week, saves weeks

Every risk gets one row:

| ID | Risk | Likelihood | Impact | Owner | Mitigation | Trigger |
|----|------|-----------|--------|-------|------------|---------|
| R1 | Client expert unavailable | Medium | High | PM | Weekly calendar hold + backup contact | 2 misses in a row |
| R2 | Hosting licence delayed | High | High | Ops | Start procurement NOW, not at Deployment phase | Vendor slips 1 week |
| R3 | Requirements gap → rework | High | Critical | BA + Architect | Elicitation checklist + DoR gate + second reviewer | Any story rejected in review |

**The three columns people forget:**
- **Owner** — a risk with no owner is a wish
- **Mitigation** — what you do *before* it hits (not after)
- **Trigger** — the early signal that tells you "it's happening now"

### Review cadence
- **Weekly (15–30 min):** re-score likelihood/impact, check triggers, close dead risks
- **At every steering meeting:** top 3 risks only — sponsors don't read 40-row registers

## Risk scoring — keep it stupid simple

```
Score = Likelihood (1–3) × Impact (1–3)

1–2  → Low: monitor
3–4  → Medium: mitigate, review weekly
6–9  → High: act now, escalate to sponsor
```

Don't build 5×5 matrices with 25 cells. Three levels, decided fast, reviewed often. Precision theater is not risk management.

## When the fire starts — the 5-step recovery loop

This is the **Stabilise → Re-baseline → Re-mobilise** logic in action:

### 1. Stabilise (hours–days)
- **Stop the bleeding:** freeze scope churn, log everything, build nothing new
- **Tell the truth fast:** bad news travels faster when you send it
- **Get the facts:** what actually happened, what's the real remaining effort

### 2. Diagnose (days)
- Root cause, not symptom: *why* did requirements fail? (process gap? skill gap? pressure?)
- Blameless: "what did our **system** miss?" — people can't fix what they're afraid to admit

### 3. Re-plan (days)
- Negotiate trade-offs **with** the client (MoSCoW + options, not ultimatums)
- Re-baseline with real numbers — velocity, re-forecast effort, visible buffer
- Get the decision **signed** (change request) so nobody relitigates it later

### 4. Re-mobilise (weeks)
- Restart with visible wins — demos, quick fixes, small celebrations
- Cadence becomes the medicine: standups, weekly steering, fortnightly demos
- Confidence returns through **evidence**, not reassurance

### 5. Prevent (ongoing)
- Fix the system that allowed it: gates, checklists, reviews
- One page: "what happened, what we changed, why it won't repeat"

## Escalation — when to climb the ladder

Escalate when **any** of these is true:
1. The decision is above your authority (budget, contract, date)
2. You've mitigated twice and it's still growing
3. A stakeholder is bypassing you (going around the process)
4. The trigger fired and impact is Critical

**How to escalate like a professional:**
> "Here's the situation (2 sentences). Here's what I've already tried (1 sentence). Here are two options with costs. I recommend option A. I need your decision by Friday."

Never escalate a problem without options. That's not escalation — that's dumping.

## The EVM-lite idea (earned value, minus the math)

Full earned-value management is overkill for most teams. The useful 5%:

**Each sprint, ask one question:** *are we where the plan says we are?*

- Planned this sprint: 10 stories
- Actually done: 7 stories
- Trend: 8, 7, 7 → **drift is real, act now**

Two numbers per sprint, same question every time. Drift becomes visible in week 2 instead of week 12.

---

**Check yourself:** Your top risk's trigger just fired. First 3 actions? (Answer: 1) Contain — stop further damage, 2) Communicate — tell stakeholders within hours with facts, 3) Mobilise the owner + options — decide fast with data.)

Next → [06 · Leadership & Communication](06-leadership-and-communication.md)
