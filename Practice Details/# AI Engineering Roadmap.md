# AI Engineering Roadmap

### For an experienced backend / integration / infra engineer moving into AI

> **Who this is built for:** someone with real software engineering depth (Java, Python, SQL, REST/SOAP, Kafka, Camel, Kubernetes/OpenShift, event-driven systems, enterprise/banking integration) who is deliberately moving into the **AI application layer and infrastructure layer** — *not* a beginner, and *not* aiming to become an ML researcher.
>
> **Guiding thesis:** foundation models are commoditizing. The durable, well-paid, and ethically meaningful work lives in the layers *around* the model — orchestration, retrieval, evaluation, reliability, serving, and governance. Your existing integration and infra skills are a genuine head start on exactly these layers.
>
> **Realistic timeline:** 6–12 months studying alongside a full-time job. This is a marathon, not a sprint. Consistency over intensity.
>
> **The golden rule:** *the projects are the product, not the courses.* Nobody hires AI engineers off certificates. They hire off "show me what you built and explain the hard decisions you made." Everything below exists to serve the portfolio.

---

## Table of Contents

1. [Orienting Principles](#orienting-principles)
2. [Prerequisites Audit](#prerequisites-audit)
3. [Phase 0 — Foundations & Mental Models](#phase-0--foundations--mental-models)
4. [Phase 1 — The App Layer I: Retrieval (RAG)](#phase-1--the-app-layer-i-retrieval-rag)
5. [Phase 2 — The App Layer II: Orchestration, Agents & Tool-Use](#phase-2--the-app-layer-ii-orchestration-agents--tool-use)
6. [Phase 3 — Evaluation & Reliability](#phase-3--evaluation--reliability)
7. [Phase 4 — The Infra Layer](#phase-4--the-infra-layer)
8. [Phase 5 — Specialization & Positioning](#phase-5--specialization--positioning)
9. [The Portfolio Strategy](#the-portfolio-strategy)
10. [Build-in-Public & Career Conversion](#build-in-public--career-conversion)
11. [Anti-Patterns to Avoid](#anti-patterns-to-avoid)
12. [Sustainability & Rhythm](#sustainability--rhythm)

---

## Orienting Principles

Before any phase, internalize these. They shape *how* you learn, which matters more than *what* you learn.

- **Learn patterns, not frameworks.** Frameworks (LangChain, LlamaIndex, etc.) churn every few months. The underlying patterns — retrieval, chaining, tool-use, evaluation — endure. Learn a framework to *build*, but always ask "what is the pattern underneath this API?"
- **Build to learn, don't learn to build.** Don't complete a course then look for a project. Start a project, and let the gaps you hit drive what you learn next. You retain almost nothing you don't apply.
- **Your edge is engineering rigor, not novelty.** You're competing against people who can prompt a model. You win by being the person who makes AI *reliable, integrated, and production-grade* — which is exactly what your years of integration/infra work trained you for.
- **Depth in the unglamorous layers = the moat.** Everyone crowds the flashy app demos. Far fewer people do evaluation, reliability, serving, and governance well. Those are harder, stickier, and better paid. Lean there.
- **Domain knowledge is a multiplier.** Your banking/finance background makes you rare in *regulated, high-stakes AI* — a niche that pays a premium precisely because it can't be done carelessly. Keep it in your back pocket and deploy it deliberately.

---

## Prerequisites Audit

You likely already have most of this. Check honestly and only fill real gaps — don't re-study what you know.

| Skill | Have it? | If not, address in |
|---|---|---|
| Python (intermediate+) | ✅ likely | Phase 0 |
| Python `async`/`await` | ⚠️ verify | Phase 0 (critical for LLM apps — heavy I/O) |
| Type hints, clean API code | ⚠️ verify | Phase 0 |
| REST API design & consumption | ✅ (you build these) | — |
| SQL & databases | ✅ | — |
| Git / version control | ✅ | — |
| Docker | ⚠️ verify depth | Phase 4 |
| Kubernetes concepts | ✅ (OpenShift/K8s) | deepen in Phase 4 |
| Linux / CLI comfort | ✅ | — |
| Basic statistics intuition | ⚠️ nice-to-have | not blocking for *applied* AI |
| Linear algebra / calculus | ❌ not required | **skip** — you're an AI *engineer*, not a researcher |

> **Key reassurance:** you do **not** need the heavy maths (linear algebra, calculus, backprop derivations). That's for people *training* models from scratch. You are *building systems around* models. The maths you need is intuition, not derivation.

---

## Phase 0 — Foundations & Mental Models
**Duration:** ~3–4 weeks · **Goal:** a correct engineering mental model of LLMs + the ability to call one robustly.

Because you already code, this is fast. Do **not** linger here.

### 0.1 — Python gaps for AI work
- `async`/`await` and concurrency — LLM apps spend most of their time waiting on I/O (API calls, retrieval); async is how you make that efficient.
- Type hints, Pydantic (data validation — ubiquitous in AI tooling), clean project structure.
- Working with `.env`, secrets, config hygiene (you know this from enterprise work — just map it over).

### 0.2 — LLM mental model (engineering-relevant only)
Understand these *conceptually*, enough to reason about failure and cost:
- **Tokens** — how text is chunked; why it affects cost and context limits.
- **Context window** — the model's working memory; its size, and what happens when you exceed it.
- **Embeddings** — text as vectors; the basis of all retrieval. (You'll use these heavily in Phase 1.)
- **Temperature / sampling** — determinism vs creativity, and when each matters.
- **Why models hallucinate** — the single most important concept for building *reliable* systems. Everything in Phase 1 and 3 is, in part, a response to this.
- **What LLMs can and cannot reliably do** — knowing the boundary is a mark of a serious engineer.

### 0.3 — First hands-on
- Pick **one** model API (Anthropic Claude, OpenAI, or an open-weight model via a serving layer).
- Make calls, manage context, handle responses, handle errors and rate limits (again — your integration instincts transfer directly).

> **✅ Milestone:** a small script that calls a model with injected context, handles failures gracefully, and returns clean structured output. Commit it to GitHub with a README.

---

## Phase 1 — The App Layer I: Retrieval (RAG)
**Duration:** ~5–6 weeks · **Goal:** build a genuinely good Retrieval-Augmented Generation system — not a toy.

**Why this is your natural entry point:** RAG is fundamentally *data ingestion + transformation + retrieval*. That is what you already do (Outbox events, Kafka streaming, JOLT transforms, ingestion pipelines). You are not starting cold — you're applying existing muscles to a new target.

### 1.1 — Core concepts
- **Embeddings & semantic search** — turning documents and queries into vectors and finding similarity.
- **Vector databases** — start with a lightweight local one (**Chroma**), then a production-grade one (**pgvector** — bonus: it's Postgres, which you already know — or **Qdrant** / **Pinecone**).
- **Chunking strategies** — how you split documents dramatically affects quality. This is craft, not config.

### 1.2 — Why naive RAG fails (and how to fix it)
This is where you move beyond tutorials into real skill:
- **Re-ranking** — retrieve broadly, then re-rank for precision.
- **Hybrid search** — combining keyword (BM25) and semantic retrieval.
- **Metadata filtering** — scoping retrieval by source, date, permissions.
- **Query transformation** — rewriting/expanding user queries before retrieval.
- **Handling retrieval failure** — what the system does when nothing relevant is found (grounding vs hallucinating).

### 1.3 — Framework
- Learn **LlamaIndex** *or* **LangChain** — but focus on the retrieval *patterns* underneath, not just the API surface.

### 1.4 — 🛠️ PROJECT 1 (non-banking, personal)
**"Chat with a knowledge base."** Build a RAG system over a corpus *you* care about — e.g. a set of public-domain psychology/philosophy texts (Jung, etc.), or a technical-docs assistant for an open-source tool you use.

- **Why personal:** you'll push it to actually be good because you'd use it.
- **What it proves:** ingestion, chunking, retrieval quality, grounding.
- **Stretch:** add source citations so every answer points to where it came from (this is both a quality feature *and* an ethics feature — traceability).

> **✅ Milestone:** a working RAG app where you can *articulate why* you chose your chunking and retrieval strategy, and *show* the difference between your naive v1 and improved v2.

---

## Phase 2 — The App Layer II: Orchestration, Agents & Tool-Use
**Duration:** ~7–8 weeks · **Goal:** build systems where the model *does things*, not just answers.

This is higher-value and harder engineering — and it's squarely in your wheelhouse, because tool-use is *integration*.

### 2.1 — Multi-step workflows
- Chaining model calls; passing state between steps.
- **Structured outputs** — forcing the model to return reliable JSON/typed data (Pydantic, function-calling schemas). Essential for wiring AI into real systems.
- Prompt engineering as an *engineering discipline* — versioning prompts, testing them, treating them as code.

### 2.2 — Tool-use / function calling
- Letting the model call real functions, APIs, and databases. **This is pure integration engineering** — you connect the model to the world. Your entire career is preparation for this.
- Designing tools the model can use reliably; handling tool errors; bounding what the model is allowed to do.

### 2.3 — Agentic patterns *and their limits*
- What an "agent" actually is: a loop of model → decide → act → observe → repeat.
- **Reliability patterns:** bounding steps, guarding against loops, human-in-the-loop checkpoints, failure recovery.
- **Crucially — when *not* to use agents.** Knowing that a deterministic pipeline beats an agent for many tasks is a mark of real judgment, not a gap in knowledge. Over-agentifying is a common, expensive mistake.

### 2.4 — 🛠️ PROJECT 2 (a different domain — practical)
An agent that performs a real **multi-step task with tool-use**, in a domain unlike banking. Pick one:
- A **research assistant** that searches, reads multiple sources, and synthesizes with citations.
- A **"notes → structured action items → task/calendar integration"** agent.
- A **data-analysis agent** that takes a CSV, runs queries, and explains findings in plain language.

- **What it proves:** orchestration, tool-use, structured outputs, bounded/reliable agent design.

> **✅ Milestone:** an agent that calls at least 2–3 real tools, handles a tool failure gracefully, and that you can explain the *reliability boundaries* of ("here's what it does when X fails").

---

## Phase 3 — Evaluation & Reliability
**Duration:** ~5–6 weeks · **Goal:** prove your AI systems are correct, safe, and non-regressing. **DO NOT SKIP THIS.**

> This is the phase almost everyone skips — which is *exactly why it is your moat and your ethical center.* The market pays a rising premium for reliability/safety skills, and every serious organization desperately needs people who do this. It's also where "ethical AI" stops being a slogan and becomes demonstrable engineering.

### 3.1 — Evaluating LLM systems
- Building **eval sets** — curated question/answer pairs to test against.
- Measuring **retrieval quality** (is the right context being fetched?) and **answer quality** (groundedness, relevance, correctness).
- **Regression testing** — catching when a prompt or model change silently breaks things.
- **LLM-as-judge** — using a model to evaluate outputs, *and its pitfalls* (bias, unreliability — know the limits).
- Metrics frameworks (e.g. **ragas** for RAG-specific evaluation).

### 3.2 — Guardrails
- Input validation (rejecting adversarial or out-of-scope requests).
- Output validation (catching harmful, wrong, or off-policy responses before they reach a user).
- Handling prompt injection and adversarial inputs — a real security discipline that pairs with your enterprise-security instincts.

### 3.3 — Observability
- Logging and **tracing** every model call (tools like Langfuse, LangSmith).
- Monitoring for **drift** and degradation in production.
- **Cost observability** — tracking and controlling spend (AI is expensive; governing cost is a genuinely valued skill).

### 3.4 — 🛠️ PROJECT 3 (the differentiator)
Take Project 1 or 2 and **build a real evaluation + monitoring layer around it.** Show you can:
- Prove the system is correct with an eval suite.
- Catch regressions automatically.
- Guard against misuse and observe behavior in production.

> **✅ Milestone:** this single project will set you apart from ~90% of people entering AI, because almost nobody does it and everyone needs it. Write about it publicly (see below) — it's your strongest signal.

---

## Phase 4 — The Infra Layer
**Duration:** ~10–12 weeks · **Goal:** run AI systems reliably, cheaply, and safely at scale — leaning hard on your existing K8s/infra strength.

**This is where your background becomes a decisive edge.** Most app-layer AI people can't do infra. You can.

### 4.1 — Model serving & deployment
- Serving **open-weight models** in production: **vLLM** (high-performance inference), **Ollama** (local/dev), containerized serving.
- Running inference on **Kubernetes / OpenShift** — *you already know this platform.* Now you apply it to model workloads (GPU scheduling, autoscaling, batching).
- **Inference optimization** — latency, throughput, batching, quantization basics (for cost/speed, not model training).

### 4.2 — Deployment architecture
- Containerizing AI apps end-to-end.
- Scaling patterns, load handling, resilience (your enterprise instincts apply directly).
- **Cost governance at the infra level** — a real, differentiating, well-paid skill.

### 4.3 — The production AI stack, end to end
- Tying it all together: serving + retrieval + orchestration + guardrails + observability into one deployable system.
- The emerging **LLMOps / AI-ops** stack — the AI equivalent of DevOps, and nascent enough that early depth is valuable.

### 4.4 — 🛠️ PROJECT 4 (capstone)
Take your best app-layer project and **deploy it *properly*** — self-hosted or cloud, on Kubernetes, with model serving, monitoring, guardrails, and cost controls.

- **What it proves:** the *full* stack — not just building an AI app, but making it production-grade infrastructure. This is the scarce **AI infra + app engineer** profile that commands the highest premiums.

> **✅ Milestone:** a deployed, observable, cost-controlled AI system with a public write-up of the architecture and the hard trade-offs you made.

---

## Phase 5 — Specialization & Positioning
**Duration:** ongoing · **Goal:** convert general capability into a defensible, well-paid niche.

By now you can build and deploy AI systems. Specialization is what makes you *hard to replace and expensive to hire.*

### Directions to consider (pick one to lean into):
- **AI in regulated/enterprise domains (your natural moat)** — finance, compliance-sensitive AI, auditable systems. Your banking depth makes this yours. Highest defensibility.
- **Reliability / evaluation / AI-ops specialist** — the "make AI trustworthy in production" expert. Sticky, underbuilt, ethically central.
- **AI infrastructure / inference engineering** — the "make models run fast and cheap at scale" expert. Deep infra premium.

### Positioning moves:
- Frame yourself as **"the engineer who makes AI actually work, safely, inside serious organizations"** — not a generalist, not a prompt tinkerer.
- Deploy your domain knowledge deliberately: in interviews and writing, "I understand how to do this in regulated, high-stakes environments" is a rare, valued sentence.
- Keep your portfolio domain-*varied* (to show range) while your *positioning* emphasizes depth where it counts.

---

## The Portfolio Strategy

Your portfolio is the single lever that determines your market rate — especially for **remote** work, where location matters far less than demonstrated ability. Treat it as your most important asset.

| Project | Layer | Domain (deliberately varied) | Proves |
|---|---|---|---|
| **P1** — Chat with a knowledge base | Retrieval / RAG | Personal (psychology / docs) | Ingestion, chunking, grounding, citations |
| **P2** — Multi-step tool-using agent | Orchestration / agents | Productivity / research / data | Tool-use, structured output, bounded agents |
| **P3** — Eval + monitoring layer | Reliability | (extends P1 or P2) | **Correctness, regression-catching, guardrails — the rare skill** |
| **P4** — Full production deployment | Infra | (extends best project) | End-to-end serving, observability, cost control |

**Portfolio principles:**
- **Depth over count.** Four *excellent, explained* projects beat twelve half-built ones.
- **Every project gets a README that explains the hard decisions** — why this chunking, why this retrieval strategy, what failed, what you'd do differently. The *thinking* is what employers buy.
- **Vary the domains** so you show range; let your banking depth be the differentiator you *mention*, not a cage your portfolio sits inside.
- **Each project should visibly build on the last** — a coherent arc from "can build" to "can build reliably" to "can deploy at scale."

---

## Build-in-Public & Career Conversion

The market data is blunt: for remote AI roles, **your portfolio and demonstrated ability — not your passport — determine whether you get a global-band or a localized rate.** Visibility is how you convert skill into offers.

- **GitHub:** every project public, clean, with a serious README. This *is* your résumé in this field.
- **Write 4–6 short technical posts** as you go — "what I learned building X," "why naive RAG fails," "how I evaluated my agent," "deploying an LLM on Kubernetes." Publish on a blog, LinkedIn, dev.to, wherever.
  - This does more for hiring than any certificate, because it demonstrates *thinking*, not just doing.
  - It doubles as the LinkedIn content you need anyway.
- **Engage in the AI engineering community** — forums, discussions, contributing to open-source AI tooling. Reputation compounds.
- **Update your CV/LinkedIn** to claim the title accurately: once you've shipped a RAG system and an agent, you are — by current market definition — an **AI Engineer**. Position accordingly.
- **Deploy your dual identity:** "experienced integration/infra engineer + AI engineer + finance domain depth" is a rare, premium combination. Say it clearly.

---

## Anti-Patterns to Avoid

- ❌ **Tutorial hell.** Endlessly consuming courses without building. If you're not stuck on a real project, you're not learning fast enough.
- ❌ **Framework-chasing.** Learning every new library instead of the durable patterns. Frameworks are disposable; patterns are permanent.
- ❌ **Skipping evaluation** because it's less glamorous. This is the exact skill that differentiates you and pays a premium. Skipping it is skipping your moat.
- ❌ **Trying to learn the heavy maths / model training.** You're an AI *engineer*. Training foundation models is a different, largely irrelevant job for your goals.
- ❌ **Over-agentifying.** Reaching for autonomous agents when a simple deterministic pipeline is more reliable. Restraint is skill.
- ❌ **Scattering across too many projects.** Depth and explanation beat breadth and volume.
- ❌ **Sprinting then burning out.** The 2-month heroic push that collapses. Lose the race by starting too fast.
- ❌ **Chasing hype corners over durable ones.** The frothy demo layer commoditizes fastest. Infra, reliability, and domain-grounded AI resist compression.

---

## Sustainability & Rhythm

This runs alongside a demanding job, a family you support, your fitness, your faith, and your inner life. Protect against turning it into another all-consuming, anxious project.

- **A few focused hours, several times a week, consistently** beats heroic weekend bursts that collapse. Durable capability is built slowly.
- **Learn from curiosity, not fear.** The same actions fueled by "this is fascinating and I get to explore it" go far better — and are far more sustainable — than "I must do this to escape my situation." Approach it as play, not grind.
- **Effort without attachment to outcome.** Do the work with full honesty and excellence; hold the result loosely. The striving is your part; the rhythm is what keeps it from becoming grasping.
- **Rest is part of the process.** Presence, the gym, prayer, time with people — these aren't distractions from the work; they're what let you sustain it and think clearly.
- **It's a process, not a switch.** You won't "arrive" on a date. Falling and getting back up *is* the walk. Be gentle with yourself in the falling parts.

---

### The one-line summary

> You are not competing with people who can prompt an LLM. You are becoming **the engineer who makes AI reliable, integrated, and production-grade inside serious organizations** — which requires exactly the integration rigor, infra skill, and domain depth you already have. That is the sticky moat, the ethical center, and the best-paid corner of the field. The gap between here and there is consistent, curious, unattached execution over the next 6–12 months.

*Tie the camel — and tie it like a child building something, absorbed and delighted, not like an anxious man grinding out of fear.*