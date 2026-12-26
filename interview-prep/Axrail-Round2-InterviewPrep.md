# Axrail Round 2 — Interview Prep Pack

**IT Project Manager (AI-Driven Initiatives)** · Sun 27 Dec 2026 · **10:00 WIB (11:00 MYT)** · Hiring Manager **+ Co-Founder** (technical round)

---

## 0 · Day-of checklist

| Do | Detail |
|---|---|
| ✅ **Tonight: reply to Jhon & Retno** | Jhon asked you to confirm you received the invitation — confirm receipt + attendance to both |
| ⏰ Dial in **09:50 WIB** | 10 min early. Test camera, mic, internet beforehand. Phone hotspot as backup |
| 📹 Camera ON, laptop | Non-negotiable. Neat clothes, clean background, no gum, no vaping |
| 🚨 No one joined by 5 min past? | Message **Gaby (Glints)** immediately |
| 🗣 Attitude rules | Listen fully, don't interrupt, ask to repeat politely, **open-ended answers only**, thank them at the end |

---

## 1 · Your positioning — the honest strategy

You do NOT know AWS/GenAI deeply. **Do not bluff** — a Co-Founder smells bluffing instantly. Your winning frame is the one Axrail wrote in the JD themselves:

> **"Tech translator · Risk anticipator · AI curious"**

You deliver projects, you learn fast, and you already use GenAI in real work.

### The sentence that handles every "have you done X?"

> "I haven't run that hands-on yet — I'm being honest about where I am. What I DO have is [your years] of delivering complex tech projects, and here's exactly how I'd approach it…"

Then give the framework. **Honest + structured beats fake-expert every time.**

### Your authentic GenAI proof (use this story — it's true)

> "In my application process I used GenAI seriously: I built my recovery plan with an AI drafting model, then had a **second model run an independent review** — and I **disclosed both**, including which suggestions I accepted and which were my own decisions. That's how I work with GenAI: it drafts, I decide. That's exactly the discipline I'd bring to automating status reports and documentation at Axrail."

Why this lands: proves **AI curious** (real usage), **integrity** (disclosure), **judgment** (you review AI output, never trust it blindly).

---

## 2 · GenAI crash course

### What is Generative AI? (Q7 — memorize this answer)

> "Traditional AI is trained to do **one specific job** — classify spam, predict churn, score credit. Generative AI is built on **foundation models** — usually large language models — trained on huge amounts of data to **generate new content**: text, code, images, summaries. You talk to it in natural language instead of retraining it per task. The trade-off: it's flexible, but **probabilistic** — it can be confidently wrong, which is why production GenAI needs guardrails and evaluation, not just a demo."

### Vocabulary you must own

| Term | Say it like this |
|---|---|
| **LLM** | The engine behind ChatGPT-style tools — predicts the next word, trillions of times, until it forms an answer |
| **Prompt** | The instruction you give the model. Good prompts = context + task + format + examples |
| **Token** | The model's billing & memory unit (~¾ of a word). Costs and context limits count tokens |
| **Hallucination** | Model states something false with total confidence. THE risk to manage in any GenAI project |
| **RAG** | Retrieval-Augmented Generation: model looks up YOUR knowledge base before answering → cuts hallucination, keeps data private. **Default choice for business chatbots** |
| **Fine-tuning** | Further training on your examples to change behavior/style. Costlier, more rigid than RAG — usually wrong first choice |
| **Guardrails** | Safety layers: input filters, output checks, human-in-the-loop for high-stakes answers |
| **Eval** | Testing the AI against real questions with expected answers BEFORE and AFTER launch. No eval = can't ship |
| **Copilot vs Agentic** | Copilot = AI assists a human. Agentic = AI takes multi-step actions alone. More power, more risk — start as copilot |

### RAG vs fine-tuning (the one comparison to memorize)

> "RAG gives the model a **library card** — it reads your documents at question time. Fine-tuning teaches the model **new habits** permanently. For a chatbot over internal documents, RAG is almost always right: cheaper, updateable, auditable. Fine-tuning is for style, not knowledge."

### Risks in a GenAI project (Co-Founder bait — have these ready)

1. **Wrong answers (hallucination)** → RAG grounding + eval set + human-in-the-loop for high-stakes replies + graceful "I don't know"
2. **Data privacy** → never send customer data to public APIs; Indonesia **PDP Law (UU 27/2022)**; enterprise/private deployment or redaction
3. **Cost blowout** → token costs scale with usage; set budgets, cache frequent queries, smaller models for simple tasks
4. **Hard to measure quality** → define metrics BEFORE building (accuracy, containment rate, satisfaction)
5. **Adoption** → involve end users in the pilot; people ignore tools they don't trust

### How you'd manage a GenAI implementation (Q8 skeleton)

> "**Discovery first**: which use case has real value AND is feasible with current model quality? Then a **PoC with hard success metrics** — we don't proceed on vibes. Then a **pilot** with real users and human-in-the-loop, measuring accuracy and satisfaction. Then **production** with guardrails, monitoring, and a cost budget. I run it like any project: staged gates, risk register from day one — the risks are just AI-shaped: hallucination, privacy, cost, adoption."

### AWS AI services (name-drop level is enough)

| Service | One-liner |
|---|---|
| **Bedrock** | Managed API access to many foundation models (Claude, Llama…) — the "safe way" to use LLMs on AWS |
| **SageMaker** | Full platform to build/train/deploy your own ML models |
| **Textract** | Extracts text from documents/invoices/KYC forms — huge in financial services |
| **Comprehend / Rekognition** | Text analysis (sentiment, entities) / image analysis |

**Deep technical question? Escape hatch:** "That's architect territory — I'd partner with our solutions architect on service choice; my job is making sure the choice fits the budget, timeline and risk profile." (Honest AND correct.)

---

## 3 · Cloud crash course

### What "the cloud" is

> "Renting computers, storage and databases from a provider instead of owning servers. You pay for what you use, scale up/down in minutes, and stop spending on idle hardware."

**IaaS** = rent raw machines (EC2) · **PaaS** = rent a running platform (RDS, Bedrock) · **SaaS** = rent finished software (Gmail).

### AWS vs Azure — one line each

- **AWS** — market leader, biggest service catalog, born-in-cloud. Axrail uses AWS.
- **Azure** — Microsoft's cloud; strongest where the client already runs Windows/Active Directory/Office 365.
- PM-relevant difference for YOU: barely any. Same concepts (compute/storage/database/network/identity), different names. "If I know the AWS concept, I can map Azure in a day."

### Must-know AWS services (the big 8)

| Service | What it is | Analogy |
|---|---|---|
| **EC2** | Virtual servers | Renting a computer in someone else's building |
| **S3** | Object storage (files, backups, data lakes) | Unlimited filing cabinet |
| **RDS** | Managed databases (MySQL, PostgreSQL…) | A database that auto-backs-up and patches itself |
| **Lambda** | Run code without managing servers, pay per execution | Pay-per-use for tiny jobs |
| **VPC** | Your private network inside AWS | Your own fenced compound |
| **IAM** | Who can access what (permissions) | The keycard system — most security breaches are IAM mistakes |
| **CloudWatch** | Monitoring, logs, alerts | The smoke detector |
| **Route 53** | DNS (domain → server) | The phonebook of the internet |

### The 6 Rs of migration (they WILL ask — Q4/Q5 territory)

| R | Meaning | Example |
|---|---|---|
| **Rehost** | "Lift & shift" — move as-is | Copy an old app server to EC2, no changes |
| **Replatform** | Move with small optimizations | Same app, but database moves to RDS |
| **Refactor** | Rebuild for the cloud | Rewrite a monolith into microservices/serverless |
| **Repurchase** | Switch to SaaS | Drop the old email server → Google Workspace |
| **Retire** | Turn it off | That 2011 reporting tool nobody uses |
| **Retain** | Keep on-premise for now | System with hardware dependencies / heavy compliance |

> **PM answer for Q4:** "We don't move everything the same way. First **assess**: map every workload and its dependencies, then classify each into one of the 6 Rs based on complexity, cost and business criticality. Simple apps rehost first for quick wins; we refactor only where the business case justifies it."

### Migration phases (your Q4 roadmap)

1. **Assess & plan** — inventory apps, dependencies, licenses, data volume; choose 6R per workload
2. **Landing zone** — set up the secure foundation (accounts, VPC network, IAM permissions, logging, cost alerts) BEFORE anything moves
3. **Pilot wave** — migrate 1–2 low-risk apps first; learn; fix the playbook
4. **Migrate in waves** — grouped by dependency; each wave has a cutover plan **with rollback**
5. **Optimize** — right-size, cut idle spend, monitor (this is where cost savings are proven)

### Q5: Biggest risks in cloud migration

1. **Hidden dependencies** — apps talk to servers nobody documented → map dependencies in assessment
2. **Security misconfiguration** — the #1 cloud breach cause (open storage, wrong IAM) → landing-zone guardrails + review
3. **Cutover failure / downtime** → pilot waves, rollback plans, parallel running
4. **Cost overrun** — "lift & shift everything" reproduces the old waste → right-sizing + budgets from day 1
5. **Skills gap** → training/parthers early
6. **Data transfer problems** — volume, egress fees, consistency during cut-over

### Q6: Controlling AWS costs (FinOps — know these 7)

1. **Tagging from day one** — every resource labeled by project/team → you know who spends what
2. **Budgets + alerts** — AWS Budgets warns you at 80/100% before the bill hurts
3. **Cost Explorer** — review monthly, chase the top 3 spenders
4. **Right-sizing** — most companies over-provision; downsize idle instances
5. **Savings Plans / Reserved Instances** — discount for steady 24/7 workloads (like a contract)
6. **Spot instances / auto-scaling** — cheap for flexible workloads; scale down when idle
7. **Turn off non-prod at night** — dev/test environments sleep 12h+ daily = ~65% savings on them

> Closer: "My rule: **cost visibility before cost cutting** — you can't optimize what you can't see. Tagging and budgets in week one."

---

## 4 · Financial services crash course (it's on their checklist!)

Axrail serves financial services — know the flavor:

### Typical projects in this industry

- **e-KYC / onboarding** — OCR of KTP/passport + face match (this is where **Textract/Rekognition** shines)
- **Customer-service chatbots** — banking FAQ, product info (RAG over policy documents)
- **Document processing** — loans, claims, invoices
- **Fraud/anomaly detection, credit scoring** — classic "traditional AI"
- **Dashboards/reporting** — regulatory and management reporting

### Why FS projects are different (say these)

1. **Regulation** — in Indonesia: **OJK rules** + **PDP Law UU 27/2022** (personal data protection). Data handling, consent, residency all matter
2. **Audit trails** — every decision/access must be traceable; "the AI said so" is never an acceptable answer in a bank
3. **Change discipline** — UAT with business sign-off, formal release windows, no Friday deployments
4. **Risk appetite is low** — pilot → parallel run → rollout, never big-bang
5. **Vocabulary to drop naturally:** SLA, RTO/RPO (recovery time/objective — "how fast and how much data can we lose"), DR (disaster recovery), TAT (turnaround time)

---

## 5 · The 9 practice questions — your model answers

**Q1 · Manage an IT project initiation → completion?**
> "Five beats. **Initiation:** charter, stakeholders, OKRs and success metrics — what does 'done and valuable' mean, in writing. **Planning:** scope with MoSCoW, rolling-wave detail near / visible horizon far, risk register with owners. **Execution:** 2-week sprints, standups, demos — small honest loops. **Monitoring:** one honest status page weekly, drift measured not felt. **Close:** acceptance, retro, handover. Hybrid: predictive outside when the contract demands fixed dates, agile inside for delivery."

**Q2 · Project behind schedule?**
> This is YOUR recovery plan — tell it: "First I **stabilise** — freeze scope churn, tell stakeholders the truth within hours, get real remaining effort. Then **diagnose** blamelessly: what did the system miss? Then I bring **options** to the client with numbers — descoped fixed date, phased go-live, extended date — they choose, we sign it. Then **re-mobilise** with visible wins every two weeks. The rule I never break: bad news travels fast from me, and every bad-news message comes with options."

**Q3 · Scope creep?**
> "Not with a 'no' — with a gate. Every new ask gets logged, impact-assessed (days? cost? risk?), then decided by whoever owns the trade-off — usually the client. I say: 'Yes, we can add that — it's a 5-day change, so either go-live moves a week or we drop something equal in size. Which matters more to you?' Unlogged micro-changes are how projects die quietly."

**Q4 · On-prem → AWS migration?**
> Use the 6 Rs + phases from section 3. Closer: "Quick wins first to build confidence, rollback plan for every cut-over, and cost monitoring from day one — because a migration that costs more than it saves is just a different data center."

**Q5 · Biggest cloud migration risks?**
> Top 3 from section 3: hidden dependencies, security misconfiguration, cost overrun — plus the mitigation for each. Closer: "All three are caught in the **assessment phase**, which is why I refuse to skip discovery to save two weeks."

**Q6 · Control AWS costs?**
> The 7 FinOps moves, condensed: "Tagging and budgets in week one, right-sizing, Savings Plans for steady loads, Spot for flexible ones, non-prod sleeps at night. And monthly cost reviews per team — visibility changes behavior."

**Q7 · What is GenAI vs traditional AI?**
> Memorized answer from section 2.

**Q8 · Manage a GenAI implementation project?**
> Discovery → PoC with hard metrics → pilot with human-in-the-loop → production with guardrails/monitoring/cost budget. "The project management is standard; the AI-specific risks — hallucination, privacy, cost, adoption — go in the risk register from day one."

**Q9 · Technical dependencies between dev teams?**
> "I make dependencies **explicit and owned**: a dependency register with interface contracts (API specs agreed early, in writing), a cross-team sync cadence, integration checkpoints in the plan — not 'hope it works at the end'. Every dependency gets a name on both sides and a date. When one slips, the other team hears from me within hours, with options."

---

## 6 · The 3 case studies

### Case 1 · AWS cloud migration (their likely framing)

**Setup:** bank/financial client wants to move on-prem systems to AWS.

**Your answer structure:**
1. **Discover:** inventory workloads, dependencies, licenses, data volumes, compliance constraints (OJK/PDP)
2. **Classify:** each workload → one of 6 Rs (with the business, not just tech)
3. **Foundation:** landing zone — network, IAM, logging, **budget alerts** before anything moves
4. **Pilot:** 1–2 low-risk apps → learn → refine playbook → get exec confidence
5. **Waves:** migrate in dependency order; every cut-over has rollback + parallel run where critical
6. **Optimize:** right-size, prove savings, hand over to ops with runbooks

**Risks you'll name:** hidden dependencies, misconfiguration, downtime, cost overrun, skills gap.
**Success metrics:** apps migrated per wave, downtime per cutover (target: near zero), monthly run-cost vs on-prem baseline, zero critical security findings.

### Case 2 · GenAI chatbot implementation

**Setup:** financial-services client wants a customer-service chatbot.

**Your answer structure:**
1. **Use case discovery:** what questions? what's the containment target today? what does success mean (deflected tickets, CSAT)?
2. **Data readiness:** the knowledge base — policies, product docs. Is it clean? current? Who owns it? (Garbage in, confident garbage out.)
3. **Architecture choice:** RAG over the knowledge base, on a managed platform (e.g., Bedrock) — NOT fine-tuning, NOT feeding data to public APIs (PDP Law)
4. **PoC with eval set:** 100+ real questions with expected answers; measure accuracy before showing anyone
5. **Pilot:** limited users/channel, human-in-the-loop on high-stakes answers (complaints, account changes), weekly review of wrong answers
6. **Production:** guardrails, monitoring dashboard (accuracy, fallback rate, cost per conversation), escalation path to humans, feedback loop
7. **Change management:** train the human agents — the bot deflects routine, humans handle the rest; that's the story that keeps agents supportive

**Metrics:** containment rate, answer accuracy vs eval set, CSAT, cost per conversation, escalation rate.

### Case 3 · Project delayed due to technical blockers

**This is your strongest card — it's the recovery plan you already built.**

> "I have a concrete example: a project at week 15 of 26, requirements closed with gaps, team building on an architecture with known holes — the Gantt said 'on-track' but rework was accumulating. I ran **Stabilise → Re-baseline → Re-mobilise**: stood up the risk register, froze scope churn, diagnosed blamelessly, ran MoSCoW triage with the client, re-baselined with signed change requests, and restarted with demos every two weeks. Prevention: a Definition-of-Ready gate, elicitation checklist with second reviewer — and I coached the BA rather than replacing them, because the system failed the person as much as vice versa."

If they push on **technical blockers** specifically: "Technical blockers go to the risk register the day they appear, not the day they bite. I ask three questions: what's the workaround, what's the real fix effort, and what does the critical path care? Then I decide with the tech lead whether to route around it or through it — and I keep stakeholders updated with the plan, not the panic."

---

## 7 · Questions YOU ask them (prepare 4–5, ask 2–3)

**About the role & success (they explicitly invite these):**
1. "What does success look like in the **first 90 days** — and how is performance evaluated during probation?" *(they said they encourage this — asking shows seniority)*
2. "What's the biggest delivery challenge the PM team is facing right now?"

**About the work:**
3. "Are there cloud migrations or GenAI projects in flight now? What stage are they at?"
4. "How does the PM work with architects — who owns technical service choices?" *(tests their tech-translator culture)*
5. "How mature is the PMO — how much process freedom does the PM have to shape it?" *(the JD mentions contributing to PMO best practices)*

**Logistics they told you to ask:**
6. "Is there a spec for the laptop/device, and what's the procedure for device emergencies?" *(they literally suggested asking this)*

**Culture/growth:**
7. "What does the career path look like — the JD mentions Program Management / Technical PM growth. What does the first step usually look like?"

---

## 8 · Night before + morning of

**Tonight:**
- [ ] Reply to **Jhon** (confirm invitation received) and **Retno** (thanks)
- [ ] Read this doc once fully; read sections 2, 3, 5 twice
- [ ] Say the Q7 and Q8 answers **out loud** — once each
- [ ] Say your positioning line (section 1) out loud
- [ ] Charge laptop + phone; test camera/mic; prep neat clothes; clean background
- [ ] Sleep. Seriously — delivery is 50% energy.

**Tomorrow (all WIB):**
- [ ] 09:30 — final room check, water, notes handy (this doc open in another tab is fine)
- [ ] 09:50 — dial in, camera ON
- [ ] 10:00 — interview. Listen fully. Open-ended answers. Breathe.
- [ ] After — thank both, express interest, follow up with Retno same day

---

## The 3 sentences to remember if everything else fades

1. **"I haven't done that hands-on — here's how I'd approach it…"** (honest + structured beats bluffing)
2. **"Bad news travels fast from me, and it always comes with options."** (your brand)
3. **"The AI drafts, I decide."** (your GenAI philosophy — proven by your own disclosed workflow)

You've already done the hard part: you passed round 1 by being *you*. Round 2 is the same person, with better homework. 🍀
