# 08 · Case Studies — Learn From Fires (Not Your Own)

> **Read time:** ~15 minutes · **Level:** All levels
>
> **How to use:** read the story, then answer the *pause* questions **out loud before reading the analysis**. Struggling to answer is where the learning happens.

---

## Case A · The Green Project That Was Red

**The story.** Priya takes over a payments integration. The weekly report is green: 80% of tasks done, on schedule, budget fine. In week 3, QA finds that the core transaction API doesn't match the partner's spec — 6 weeks of work must be redone. Go-live slips. The sponsor is furious: *"The report said green!"*

### Pause & think
1. How was the report green when the project was in trouble?
2. What ONE habit of the previous PM created this?
3. What do you do in week 1 if you inherit this?

### The analysis
1. **The report measured activity, not truth.** 80% of *tasks* done ≠ 80% of *value* delivered. The tasks were real — they were just building the wrong thing. This is **rework hiding behind progress**.
2. **No feedback loop with the partner.** Nobody had validated the integration against the spec *while building*. The failure was discovered at QA — the most expensive possible moment.
3. **Priya's week 1:** stop new feature work, run a **gap audit** (what's built vs what's actually needed), re-baseline with 3-point estimates, tell the sponsor the truth with options — *fast*. Bad news sent on Tuesday is a management problem; bad news found in week 6 is a career problem.

**Lesson:** *A plan that can't turn red isn't a plan — it's a wish with colors.*

---

## Case B · The Yes Machine

**The story.** Dimas runs an e-commerce rebuild. The client loves him — he says yes to everything. "Can we add wishlist? Sure. Loyalty points? No problem." Six months in: 40% more scope than contracted, team exhausted, go-live quietly slipping, and the client is *still* asking for changes — because nothing ever ships.

### Pause & think
1. Why does saying "yes" to everything make the client *less* happy?
2. What conversation did Dimas avoid for 6 months?
3. Redesign his week-7 meeting using MoSCoW + change control.

### The analysis
1. **Every "yes" steals from the ship date — silently.** The client doesn't feel the trade until go-live slips, and then they blame Dimas for "missing dates" he never warned about. Unlimited yes = unlimited surprise.
2. **He avoided the capacity conversation.** The client never saw the maths: *this team, this date, this scope — pick two.*
3. **The fix, in one meeting:** freeze new asks into a change log → walk every feature through **MoSCoW** with the client → present the trade: *"All Musts ship on date X. Everything in Could moves to phase 2. Here's the list — your call."* The client now feels in control, AND the date becomes defensible. The signed change request makes it real.

**Lesson:** *A PM who says "yes, and here's the trade" is more trusted than a PM who says "yes."*

---

## Case C · The Blame Ping-Pong

**The story.** After a failed release, the dev lead says: *"Requirements were garbage."* The BA says: *"Devs never asked questions."* The QA lead says: *"I told everyone in week 2 that test cases were missing."* The sponsor wants to know who to fire.

### Pause & think
1. Who's "it"? Can you name one culprit?
2. Run a blameless post-mortem: what THREE process gaps does this story reveal?
3. What's your message to the sponsor?

### The analysis
1. **There is no culprit — there's a missing system.** Every person saw a gap and had no gate, no forum, or no authority to force a fix. When a *system* allows a failure three times in a row, firing the people guarantees the same failure with new hires.
2. **Three process gaps:** (a) no **Definition of Ready** — stories entered dev without acceptance criteria; (b) no **cross-functional checkpoint** — QA knew about missing test cases in week 2 and had no forum where that stopped anything; (c) no **architecture/spec validation gate** with the partner before build.
3. **To the sponsor:** *"Nobody needs to be fired — the process needed gates. Here are the three we're adding, and here's the checkpoint that would have caught this in week 2. I'll show you the evidence it's working in 3 sprints."* That answer turns a blamed-into-corners team into a team that reports problems early — because now, reporting is *safe and rewarded*.

**Lesson:** *People fail rarely; systems fail daily. Fix the system, coach the person.*

---

## Case D · The Invisible Dependency

**The story.** Rina's logistics project has 20 weeks of clean delivery. Then Deployment week arrives — and the client's hosting contract hasn't been signed. Procurement alone takes 6 weeks. Go-live is dead. Nobody "knew" about this… except the vendor's onboarding email from month 1, sitting in an inbox.

### Pause & think
1. Whose fault is this — the client's, procurement's, or Rina's?
2. Where should this risk have lived, and when?
3. What's the general category of this mistake?

### The analysis
1. **Rina's — lovingly.** The client and procurement dropped the ball, but a PM's job is to make *external* dependencies impossible to miss. An unread email is a symptom: the dependency was never in the plan.
2. **It belonged on the risk register AND the far horizon of the plan, from week 1** — flagged as: *"Hosting contract: 6-week lead time, must sign by week 14, owner: client, trigger: no signature by week 12."* That's **rolling-wave planning** doing its job: the far horizon stays *visible* even when it's not detailed.
3. **The category: external/long-lead dependencies.** They are the #1 silent killer because they're nobody's daily task. **Rule: anything with a lead time over 2 weeks goes on the horizon plan the day the project starts** — with an owner outside your team and a date in writing.

**Lesson:** *The risks that kill you are never the ones on your standup agenda. Put the boring ones there anyway.*

---

## Combine & level up

Try this: pick any module (01–06) and invent a 5-line story where a PM applies it *wrongly*. Then fix it. Teaching by breaking is the fastest way to own a concept.

When you're done here → [09 · Visual Guides](09-visual-guides.md) for the flowcharts that tie it all together.
