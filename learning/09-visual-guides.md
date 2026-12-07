# 09 · Visual Guides — Flowcharts You Can Memorize

> **Read time:** ~10 minutes · **Level:** All levels
>
> These diagrams render on GitHub. The goal isn't to memorize the boxes — it's to internalize the **decision logic**, so in a real meeting your hand reaches for the right move automatically.

---

## 1 · The Project Heartbeat

Every project, healthy or sick, runs this loop. If yours feels chaotic, find which beat is missing.

```mermaid
flowchart LR
    A[🎯 Align<br/>goal + scope] --> B[🗺️ Plan<br/>waves + owners]
    B --> C[🔨 Build<br/>in small loops]
    C --> D[👀 Check<br/>reality vs plan]
    D -->|drift| E[🔧 Adjust<br/>re-plan, re-trade]
    E --> B
    D -->|on track| F[🚀 Ship<br/>demo + accept]
    F --> G[🧠 Learn<br/>retro]
    G --> A
```

**PM life:** Case A (the green project) died because **Check** was measuring activity, not truth. A heartbeat with a lying ECG is worse than no monitor.

---

## 2 · "Something's Wrong" — The Triage Tree

When you smell trouble, don't panic-plan. Walk the tree:

```mermaid
flowchart TD
    A[⚠️ Problem detected] --> B{Is it a RISK<br/>or an ISSUE?}
    B -->|might happen| C[Update risk register<br/>score + mitigation + trigger]
    B -->|already happened| D{Can the team<br/>fix it in-sprint?}
    D -->|yes, small| E[Fix it.<br/>Log in decision log.<br/>No ceremony needed]
    D -->|no / big| F[🛑 STABILISE<br/>freeze scope churn,<br/>tell truth in hours]
    F --> G[Diagnose root cause<br/>blameless: what did<br/>the SYSTEM miss?]
    G --> H{Trade-off needed?<br/>date vs scope vs cost}
    H -->|no| I[Re-plan internally<br/>re-cut sprints]
    H -->|yes| J[Bring OPTIONS to client/sponsor<br/>MoSCoW + numbers,<br/>they choose, you sign it]
    J --> K[Re-baseline<br/>new plan v2]
    I --> K
    K --> L[Re-mobilise<br/>visible win within 2 weeks]
```

**PM life:** this IS *Stabilise → Re-baseline → Re-mobilise*, drawn. Notice the tree never jumps straight to "make a new plan" — truth and diagnosis come first.

---

## 3 · The Change Request Gate

Every new ask, no matter how small, walks this path. (Tiny ones walk it fast — but they walk it.)

```mermaid
flowchart TD
    A[💬 New request arrives<br/>client / boss / team] --> B[Log it!<br/>what, why, who]
    B --> C{Size check}
    C -->|tiny, no impact| D[PM decides fast<br/>+ one line in decision log]
    C -->|impacts date/cost/scope| E[Assess impact<br/>days? rupiah? risk?]
    E --> F[Present: option A vs B<br/>with real numbers]
    F --> G{Who decides?}
    G -->|scope/date/cost| H[Client / sponsor<br/>decides + signs]
    G -->|technical how| I[PM + tech lead<br/>decide + log]
    H --> J[Update baseline<br/>plan v(n), backlog]
    I --> J
    D --> K[Done. Keep moving.]
    J --> K
```

**PM life:** the box everyone skips is **"Log it!"** — unlogged micro-changes are how week-15 happened. Ten harmless "yeses" = one late project.

---

## 4 · MoSCoW — Sorting One Item

Run every backlog item through this before it enters a sprint:

```mermaid
flowchart TD
    A[Feature X proposed] --> B{Release fails<br/>without it?}
    B -->|yes| C[🔴 MUST]
    B -->|no| D{There's a working<br/>workaround?}
    D -->|yes| E{Client says it's<br/>important anyway?}
    E -->|yes| F[🟡 SHOULD]
    E -->|no| G[🟢 COULD<br/>first to cut]
    D -->|no| H{Needed for<br/>MVP goal?}
    H -->|yes| C
    H -->|no| I[⚪ WON'T this time<br/>log for phase 2]
    C --> J{More than 70%<br/>of items are MUST?}
    J -->|yes| K[🚨 Client hasn't prioritised —<br/>show capacity maths,<br/>make them choose]
    J -->|no| L[Ship the Musts,<br/>bank the slack]
```

**PM life:** the bottom branch is the secret weapon. "Everything is a Must" is never a prioritization — it's fear. Your job is to convert fear into a chosen trade-off.

---

## 5 · Risk Response — What To Do With A Scary Box

Every risk in your register needs one of four verbs. Pick deliberately:

```mermaid
flowchart TD
    A[Risk identified] --> B{Can we remove<br/>the cause?}
    B -->|yes| C[🛡️ AVOID<br/>change the plan so risk<br/>can't happen]
    B -->|no| D{Can someone else<br/>own the impact?}
    D -->|yes| E[🤝 TRANSFER<br/>contract, insurance,<br/>vendor SLA]
    D -->|no| F{Can we make it<br/>less likely/smaller?}
    F -->|yes| G[🧯 MITIGATE<br/>the everyday move:<br/>checklist, buffer,<br/>early start]
    F -->|no| H[🧘 ACCEPT<br/>with a contingency:<br/>named reserve +<br/>trigger to act]
    C --> I[Log it: owner +<br/>trigger + review date]
    E --> I
    G --> I
    H --> I
```

**PM life:** the trap is "mitigate everything" — it looks responsible and is actually paralysis. **Accept** is a legitimate strategy *when you name the contingency out loud.* An unaccepted risk is worse than an accepted one.

---

## 6 · Your Week, If You Build It Right

What a governed project week looks like — the cadence that keeps everything above alive:

```mermaid
flowchart LR
    M[Mon<br/>🎯 week goal<br/>+ risk check 15m] --> T[Tue–Thu<br/>🔨 build +<br/>daily standup 15m]
    T --> F[Fri<br/>👀 review reality<br/>vs plan · 1-page<br/>status out]
    F --> W[Weekend<br/>😴 — the plan<br/>doesn't need you]
```

Plus, on the sprint rhythm: **Planning** (day 1) → standups daily → **Demo + Retro** (day 10) → repeat.

**PM life:** if your calendar has no fixed slots for *check* and *tell the truth*, those things won't happen. Cadence is not bureaucracy — it's how "no surprises" becomes automatic.

---

## Drill yourself

Cover the diagrams one at a time and redraw them from memory on paper. When you can draw **2 (Triage Tree)** and **3 (Change Gate)** without looking, you can handle 90% of real project surprises — those two are the whole job under pressure.

Back to [01 · Fundamentals](01-pm-fundamentals.md) · Next → [10 · Glossary](10-glossary.md)
