# 36-Week Curriculum v2 — Senior FDE / Staff AI Systems Engineer
Rebuilt after Day 2 gap analysis. Replaces the generic high-level plan with a
priority-ordered path based on your actual self-ratings × role importance.

---

## 1. Priority Ranking (your score × role weight)

| Tier | Skill | Your Score | FDE Weight | Staff Weight | Why it's prioritized here |
|---|---|---|---|---|---|
| **P0 — Critical gap** | Fine-tuning / model customization | 1 | Med | Med | Lowest raw score on the whole matrix |
| **P0 — Critical gap** | Evaluation frameworks | 2 | High | Med-High | Low score + highest FDE importance |
| **P0 — Critical gap** | Production observability | 2 | Med-High | High | Low score + core to both roles at scale |
| **P1 — High priority** | MLOps / CI-CD / Containerization | 2 | Med | High | Blocks everything from "shipping to prod" |
| **P1 — High priority** | Data engineering | 2 | High (Palantir-style) | Med | Big lever if targeting Palantir-adjacent FDE |
| **P1 — High priority** | Security & compliance | 2 | Med | Med | Rises sharply for enterprise/regulated clients |
| **P1 — High priority** | Safety / red-teaming | 2 | Med (High @ Anthropic) | Med | Directly relevant if Anthropic is a target |
| **P2 — Sharpen** | Prompt engineering | 3 | High | Med | Already functional, needs refinement not basics |
| **P2 — Sharpen** | Agent frameworks | 3 | High | High | Good foundation, needs production-grade depth |
| **P2 — Sharpen** | Cloud platforms | 3 | Med-High | High | Broaden beyond current comfort zone |
| **P2 — Sharpen** | System design / distributed systems | 3 | Med | High | Push from "SWE-good" to "AI-systems-at-scale-good" |
| **P2 — Sharpen** | Ambiguity navigation / scoping | 3 | Very High | Med | Needs deliberate practice, not just study |
| **P2 — Sharpen** | Architecture ownership | 3 | Low | High | Core Staff differentiator — needs artifacts, not just knowledge |
| **P3 — Maintain** | Client-facing communication | 5 | Very High | Low-Med | Your strongest asset — protect and leverage it |
| **P3 — Maintain** | Technical leadership / mentoring | 4 | Low | High | Already strong — needs public evidence, not more study |
| **P3 — Maintain** | Python, RAG pipelines, Vector DBs | 4 | High | High | Solid — will get exercised heavily in every project anyway |

**The read:** you don't need a "learn AI from scratch" curriculum. You need a
**"take working knowledge to production-grade, add the missing systems layer,
and generate senior-level proof"** curriculum. That's what's below.

---

## 2. Portfolio & Positioning Strategy (the backbone of this whole plan)

Every phase below produces one **flagship project** and one **case study**.
By Week 36 you'll have 4 flagship projects and 4 case studies — that's your
actual "6+ years of judgment" evidence, regardless of resume dates.

**Case study format (use this every time, it mirrors real FDE interview structure):**
1. Problem statement (as if a client brought it to you)
2. Discovery — what you'd ask, what constraints you assumed
3. Design tradeoffs — 2-3 real alternatives you considered and why you picked one
4. Implementation — architecture diagram + key decisions
5. Evaluation — real metrics (latency, accuracy, cost, hallucination rate)
6. What you'd change at 10x scale — this is the "staff-level" signal

**Resume/LinkedIn framing (Phase 6, but keep in mind now):**
- Lead with systems you *owned end-to-end*, not tools you used
- Quantify everything — even simulated production metrics are fine if labeled honestly as a personal/portfolio system
- Use the matrix vocabulary verbatim where true (RAG, agent orchestration, eval harness, observability, guardrails) — this is literally the language recruiters keyword-search for
- Be accurate about employment years; let scope and artifacts carry the "senior" signal, not a stretched number

---

## 3. Phase Map (Weeks 1–36)

| Phase | Weeks | Theme | Flagship Deliverable |
|---|---|---|---|
| 0 (done) | 1 | Orientation & audit | Role matrix + gap ratings |
| 1 | 2–8 | Core LLM-systems gap closure | RAG+agent system w/ evals, observability, guardrails, fine-tuning experiment |
| 2 | 9–15 | Production & deployment mastery | Phase 1 project, fully containerized/deployed/secured |
| 3 | 16–21 | Data engineering + fine-tuning depth | Domain fine-tuned model on real multi-source pipeline |
| 4 | 22–27 | Staff-level architecture & scale | Capstone: unified AI systems platform |
| 5 | 28–32 | Consulting & interview readiness | 4 polished case studies + mock interview reps |
| 6 | 33–36 | Market launch | Resume, portfolio site, applications, interviews |

---

## Phase 1 (Weeks 2–8): Close the Core LLM-Systems Gap

**Week 2 — Evaluation frameworks (P0, highest leverage gap)**
- Study: Ragas, DeepEval, promptfoo, LangSmith evals — pick one primary
- Build an eval harness for your Week 1 RAG project: golden Q&A dataset, faithfulness/groundedness/relevance metrics, automated regression run
- Deliverable: eval suite that fails a CI-style check when quality regresses

**Week 3 — Agent frameworks, production depth**
- LangGraph deep dive: state machines, tool calling, human-in-the-loop, multi-agent handoff
- Build a multi-step agent using at least 3 tools (search, DB query, calculator/API)
- Deliverable: agent repo + short comparison write-up vs CrewAI

**Week 4 — Advanced prompting + guardrails**
- Structured output/function calling, chain-of-thought optimization, self-consistency
- Add guardrails (Guardrails AI or NeMo Guardrails) to the Week 3 agent
- Deliverable: agent + evals (Week 2) + guardrails integrated

**Week 5 — Production observability**
- Instrument with LangSmith/Langfuse/Arize Phoenix: tracing, token/cost tracking, latency, drift alerts
- Deliverable: live observability dashboard wired to your agent

**Week 6 — Safety & red-teaming**
- Study prompt injection patterns, jailbreak taxonomy, red-teaming methodology
- Red-team your own agent, document findings, harden it
- Deliverable: red-team report + hardened version 2

**Week 7 — Fine-tuning & model customization (P0, lowest raw score)**
- Study: fine-tune vs RAG vs prompting decision framework, LoRA/QLoRA basics
- Fine-tune a small open model on a narrow task tied to your project domain
- Deliverable: fine-tuned model, evaluated against base model and RAG-only baseline

**Week 8 — Flagship Project 1 assembly + Case Study 1**
- Integrate everything: RAG + agent + evals + observability + guardrails + fine-tuning experiment
- Write Case Study 1 in the format from Section 2
- Deliverable: public repo + written case study

---

## Phase 2 (Weeks 9–15): Production & Deployment Mastery

**Week 9** — Docker for ML/LLM apps; docker-compose for multi-service (app + vector DB + monitoring stack)
**Week 10** — Kubernetes fundamentals + Helm; deploy to a local (kind/minikube) or low-cost cloud cluster
**Week 11** — Cloud platform depth on your primary target (AWS Bedrock/SageMaker or Azure AI Foundry) — IAM, networking, cost controls
**Week 12** — Security & compliance: PII handling, data governance, RBAC/OAuth, secrets management, on-prem/private deployment patterns
**Week 13** — Scalable system design for LLM apps: load balancing, semantic caching, rate limiting, multi-tenancy
**Week 14** — Cost optimization at scale: token cost modeling, model routing (cheap vs. expensive model selection), autoscaling
**Week 15 — Flagship Project 2 + Case Study 2**: fully productionize Project 1 — containerized, CI/CD-gated by your Week 2 evals, deployed, secured, monitored, cost-tracked. This case study is literally "prototype to production," the exact FDE narrative interviewers probe for.

---

## Phase 3 (Weeks 16–21): Data Engineering + Fine-Tuning Depth

**Weeks 16–17** — ETL/ELT pipelines (Airflow or Dagster); ingest multi-source data (docs, APIs, DBs) into a unified pipeline feeding retrieval
**Week 18** — Data quality & reliability: schema validation, data versioning (DVC), pipeline monitoring
**Weeks 19–20** — Advanced fine-tuning: full fine-tune vs. LoRA/QLoRA at larger scale, dataset curation, conceptual RLHF/DPO
**Week 21 — Flagship Project 3 + Case Study 3**: a domain-specific fine-tuned model backed by a real multi-source data pipeline, evaluated against RAG-only and base-model baselines

---

## Phase 4 (Weeks 22–27): Staff-Level Architecture & Scale

**Weeks 22–23** — Design a multi-agent platform: shared memory, agent registry, guardrail layer, plugin/SDK architecture (this mirrors real Staff AI job descriptions almost verbatim)
**Week 24** — Distributed systems patterns: event-driven architecture, async processing, queues (Kafka/SQS), idempotent agent workflows
**Week 25** — Write 3–4 Architecture Decision Records (ADRs) for major decisions across Projects 1–3 — this is a genuine staff-level artifact, put it in your portfolio
**Week 26** — Public leadership evidence: contribute to an open-source AI tool (LangChain/LangGraph/Ragas issues), publish a technical blog post on a hard tradeoff you hit
**Week 27 — Capstone Flagship Project + Case Study 4**: merge Projects 1–3 into one coherent AI systems platform — ingestion → hybrid retrieval/fine-tuned model → multi-agent orchestration → evals/observability → guardrails → deployed on K8s with CI/CD. This is your primary portfolio piece.

---

## Phase 5 (Weeks 28–32): Consulting & Interview Readiness

**Week 28** — Convert all 4 projects into polished FDE-style case studies (problem → discovery → tradeoffs → shipping under constraints → business impact, quantified)
**Week 29** — Decomposition drills: 8–10 timed ambiguous-problem prompts, narrate reasoning out loud, record and review yourself
**Week 30** — Staff-style system design practice: "design an AI support platform for 10M users," "design a fraud-detection agent system," etc.
**Week 31** — Business-translation practice: explain technical tradeoffs to a "non-technical VP," record and refine
**Week 32** — 3–4 full mock interviews combining decomposition + system design + behavioral

---

## Phase 6 (Weeks 33–36): Market Launch

**Week 33** — Resume + LinkedIn overhaul: lead with owned systems, matrix vocabulary, quantified bullets, honest experience framing
**Week 34** — Publish case studies (blog/personal site), polish GitHub READMEs
**Week 35** — Apply to 15–20 targeted roles (FDE + Staff AI at your target companies); reach out to 10–15 people in these roles for informational conversations
**Week 36** — Active interviews, comp/negotiation research, final polish

---

## Standing weekly ritual (unchanged from Phase 0)
Every Sunday: review what worked/slipped, scan for major model/market shifts that
should reprioritize next week, lock next week's focus. The plan flexes here —
not mid-week.

## What's next
Week 1 Days 3–7 (environment setup → LLM internals → prompting → RAG build → review)
stay as originally planned — that foundation still feeds directly into Week 2.
When you're ready, I'll break Week 2 down day-by-day the same way we did Week 1.
