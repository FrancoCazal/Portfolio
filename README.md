# Franco Cazal

**AI Engineer · applied AI: agentic systems & RAG in production**

I take applied AI from prototype to production: agents and RAG measured with evals, ML models measured against baselines, and the Python backends and AWS infrastructure they run on. 3 years of professional experience, and 4+ years programming, since 2022.

Lambaré, Paraguay · GMT-3 · remote · [francocazal.com](https://francocazal.com) · [LinkedIn](https://www.linkedin.com/in/francocazal) · [GitHub](https://github.com/FrancoCazal) · contact@francocazal.com

---

## Stack by domain

| | What | Proof |
|---|---|---|
| **ai** | LangGraph and tool-calling agents, hybrid RAG (pgvector + Postgres full-text search), golden-set evals, cost-aware model routing (Bedrock and Vertex AI in WhisperDocs) | [Focal Point](https://github.com/FrancoCazal/focalpoint-case-study) · [WhisperDocs](https://github.com/FrancoCazal/WhisperDocs) · [SilentOps](https://github.com/FrancoCazal/SilentOps) · [writegate](https://github.com/FrancoCazal/writegate) |
| **ml** | scikit-learn, gradient boosting (LightGBM), conformal prediction, rolling-origin backtests with leakage tests | [Blindside](https://github.com/FrancoCazal/Blindside) · [AgroBuy](https://github.com/FrancoCazal/AgroBuy) |
| **backend** | Python (FastAPI, Django, Celery), PostgreSQL, Redis, schema-per-tenant isolation | [Focal Point](https://github.com/FrancoCazal/focalpoint-case-study) · [WhisperDocs](https://github.com/FrancoCazal/WhisperDocs) · [Urban Attic](https://github.com/FrancoCazal/UrbanAttic) |
| **cloud** | AWS (EC2, RDS, S3, SES) provisioned with Terraform, Docker, GitHub Actions | [Focal Point](https://github.com/FrancoCazal/focalpoint-case-study) · [WhisperDocs](https://github.com/FrancoCazal/WhisperDocs) · [Urban Attic](https://github.com/FrancoCazal/UrbanAttic) |
| **front** | React + TypeScript, when the product needs a front | [Blindside](https://github.com/FrancoCazal/Blindside) · [Urban Attic](https://github.com/FrancoCazal/UrbanAttic) |

---

## Experience

**Founding Engineer · Backend & AI · Focal Point** · Dec 2023 – Sep 2026
Multi-tenant ERP SaaS for paying SMBs. I built its LangGraph WhatsApp agent, which handles over 60% of incoming conversations, answers in under a minute 24/7 and turns over 85% of its checkouts into real orders, plus the staff copilot, the per-tenant RAG knowledge base and the AWS backend. The company continues; my role ended in September 2026.

**Freelance · Software Development & IT Consulting** · Client projects · Remote · Dec 2023 – Nov 2026
RAG assistants over client documents, built on WhisperDocs, my agentic RAG engine (LangGraph, pgvector). Custom software platforms for public and private institutions, built end to end: scoping and architecture, data model, backend, working frontends, ETL pipelines and deploys. Plus websites and landing pages for businesses.

---

## Featured projects

### Focal Point · multi-tenant ERP SaaS with WhatsApp AI agents

*Founding Engineer · Backend & AI · Dec 2023 – Sep 2026 · production.* Schema-per-tenant ERP with inventory, sales, CRM, finance, reports, SIFEN-compliant electronic invoicing, online payments and a per-tenant ecommerce storefront, plus a LangGraph agent that answers customers and places real orders over WhatsApp. As Focal Point's founding engineer, I built its backend and AI.

**Stack** · Django 5 · DRF · Channels · Next.js · PostgreSQL 17 (`django-tenants`) · Valkey/Redis · LangGraph + LangChain · Meta WhatsApp Cloud API · PagoPar · AWS (EC2, RDS, ElastiCache, S3, CloudFront, SES) · Terraform · GitHub Actions · Sentry + structlog + Prometheus + Grafana

**Result** · Live with paying businesses. Its WhatsApp agent handles over 60% of incoming conversations, answers in under a minute and turns over 85% of its checkouts into real ERP orders, at ~25% lower LLM cost per resolved interaction.

**Why it's interesting** · Real multi-tenant isolation (PostgreSQL schemas instead of `tenant_id` columns). SIFEN integration as a bounded context. Per-tenant AI cost tracking. EC2 + Terraform sized to the actual problem.

[Read the case study →](https://github.com/FrancoCazal/focalpoint-case-study) (the source code is private)

---

### WhisperDocs · agentic RAG over your documents

*Solo · April–November 2026 · 164 commits · runs locally with Docker Compose.* Document Q&A from a chat UI or WhatsApp, with an explicit LangGraph state machine, hybrid retrieval, per-node model routing and token-level SSE streaming. It cites every claim to a retrieved chunk and refuses when the documents do not hold the answer. An MCP server opens the same knowledge base to Claude Code, Claude Desktop and Cursor.

**Stack** · FastAPI · PostgreSQL + pgvector · LangGraph · AWS Bedrock (Claude, Nova) + Gemini (Vertex AI) · OpenAI embeddings · Twilio (WhatsApp) · React + TanStack Router · structlog · Prometheus + Grafana · OpenTelemetry + Langfuse · MCP

**Result** · Over a series of five runs on the 50-question golden set, an LLM judge scored 97.6% mean answer accuracy (96–98% per run) and 2% unsupported claims over all items (1/50; 0% in scope). Retrieval precision@5 and recall@5 were 91.7% and 93.5%, the 9 out-of-scope questions were refused in every run, p95 latency was 6.6–7.1 s (18.1 s in the first run), and generation cost $0.51 per run. The reports are in [`eval/reports/2026-11-12_series/`](https://github.com/FrancoCazal/WhisperDocs/tree/main/eval/reports/2026-11-12_series). 878 tests run in CI on every push.

**Why it's interesting** · Hybrid retrieval: pgvector (HNSW) and Postgres full-text search (`ts_rank_cd`) fused with RRF, with cross-encoder rerank and MMR optional and off by default. Models run on Bedrock by default: Claude Haiku 4.5 on the hot path, Claude Sonnet 4.6 for grounded answers and Amazon Nova 2 Lite as the eval judge; any node can move to Gemini on Vertex AI. Each search turn's generation cost is persisted at request time, and its OpenTelemetry trace prices every model and embedding call. The design decisions are recorded in 8 ADRs.

[Repo →](https://github.com/FrancoCazal/WhisperDocs)

---

### Blindside · perishable demand forecasting that recovers censored demand

*Capstone · FIUNA Diploma in Applied Machine Learning & Deep Learning · 2026 · solo.* Forecasts demand per store and product for perishables. It first recovers the demand hidden by stockouts (sales read zero, demand was not), then turns the forecast into an order quantity at the critical fractile `q* = Cu / (Cu + Co)`, inside a calibrated conformal band.

**Stack** · Python · LightGBM (one global quantile model over 3,066 series) · conformalized quantile regression · FastAPI · Streamlit · React · Docker

**Result** · MASE 0.8217 over 8 rolling origins and 3,066 series: 25.3% better than seasonal naive against a declared 20% goal, worst origin 0.8790. The 90% CQR interval covers 88.0% with a band 53% narrower than residual conformal. Training on recovered demand cuts the re-censored bias from −18.19% to −6.61%.

**Why it's interesting** · 320 tests, including leakage tests that caught real bugs in this code. Negative results (a hyperparameter search that changed nothing, clustering) are published, not hidden.

[Repo →](https://github.com/FrancoCazal/Blindside)

---

### writegate · a safety layer for AI agent writes

*Solo · open source (MIT) · November 26–30, 2026 · on npm as `writegate` (0.5.1).* Sits between an AI agent and the tools that change things. Each write is checked (schema, `authorize`, `validate`), shown to a person as a frozen proposal, checked again when the approval arrives, and executed exactly once with the arguments the person saw. Three ways in: a library with a Vercel AI SDK adapter, an MCP proxy in front of other MCP servers, and an HTTP gateway for a team, with per-user keys, rate limits, a cache and an approval page.

**Stack** · TypeScript (strict, ESM, Node 22) · Zod · Vercel AI SDK · MCP TypeScript SDK (stdio and Streamable HTTP) · PostgreSQL (advisory locks; PGlite in tests) · Vitest · GitHub Actions with a Postgres 16 service

**Result** · With two real models (Qwen 3.8 27B on Cerebras and Mistral Large 4 on NVIDIA, five runs per task), writegate passed 135 of 135 finished runs, against 80 of 135 for the Vercel AI SDK's own approval; 12 runs ended in NVIDIA timeouts and are counted apart. The scripted benchmark stops 22 of 22 adversarial scenarios, against 7 for raw tool calls and 8 for a naive approval. 163 tests in CI.

**Why it's interesting** · Exactly once by construction: a compare-and-set from `pending` to `executing`, one idempotency key per proposal, reused on retry and passed upstream, and a SHA-256 digest of tool, input and actor that binds the approval to what the person saw. 14 decision notes in the repo.

[Repo →](https://github.com/FrancoCazal/writegate) · [npm →](https://www.npmjs.com/package/writegate)

---

### SilentOps · shift-handover agent for cold-chain operations

*AI Tinkerers Agents, Everywhere global hackathon · Sep 2026 · team of four. My part (R1): the detector, the agent loop, prompts, read tools, provider fallback and the eval harness, plus the spec and the frozen contracts.* Lives in the operations Slack of a refrigerated logistics hub. A deterministic detector finds the shift handover that was never written and records the evidence of that absence; an agent proposes a sourced handover document, work-order reassignments and the Slack notice. Nothing is written until a supervisor approves.

**Stack** · TypeScript · Node.js · CopilotKit (Channels, BuiltInAgent) · Slack · MCP (Ambiguous workspace) · Auth0 M2M · Gemini 2.5 Flash with provider fallback · Next.js

**Result** · The full loop ran end to end against the live workspace with Gemini 2.5 Flash, and replaying an approval executed nothing twice. The 15-case golden set passes 15/15 against a scripted model and 5/15 against Gemini 2.5 Flash, reported separately.

**Why it's interesting** · The model cannot write: its only action tool is `propose_action`, and every write crosses one boundary with an Auth0 scope per action and an idempotency key. 305 offline tests, CI on every push.

[Repo →](https://github.com/FrancoCazal/SilentOps)

---

### AgroBuy · AI procurement copilot for agricultural cooperatives

*🏆 1st place · AI Tinkerers San Lorenzo x FIUNA Deep Dive 2026 · team of five. My part: backend, AI orchestration and the ML and scoring layer.* AgroBuy reads supplier quotations, scores each one against weather, exchange-rate and supplier-reliability signals, recommends one with its full breakdown, and drafts the negotiation email. It runs on AgroPredict AI, a multi-agent platform by Cristian Paniagua; I built the procurement backend on top of it, including the four LLM agents and the plain Python orchestrator that runs them.

**Stack** · Python · FastAPI · 4 LLM agents with deterministic fallbacks · scikit-learn (`GradientBoostingClassifier`) · PostgreSQL · React 19 · Oracle APEX (build guide) · Docker

**Result** · 1st place. 67 tests run without a database. The supplier on-time classifier scores AUC 0.748 on a held-out split of a synthetic delivery history (the demo has no real supplier records), so it shows the pipeline works end to end and says nothing about real suppliers; a rules-based fallback takes over when no model is loaded.

**Why it's interesting** · Every agent has a deterministic fallback, so it produces valid outputs with no LLM available. The urgency and offer scores expose their full breakdown. One API designed for two clients: the React app and Oracle APEX, whose build guide is in the repo.

[Repo →](https://github.com/FrancoCazal/AgroBuy)

---

### Urban Attic · ecommerce platform

*Solo · April 2026.* Full-stack store on Django REST Framework and React: JWT in HttpOnly cookies, a Redis cart, stock locked when the order is created, Stripe's hosted Checkout confirmed by a signed webhook, and transactional email sent from Celery.

**Stack** · Django 5 · DRF · PostgreSQL · Redis · Celery · Stripe · SendGrid · AWS S3 · React 18 + TypeScript · Vite · TanStack Query · Tailwind · Radix UI · Docker · Vercel

**Result** · 93 tests. CI runs them against Postgres 16 on every push and pull request and fails under 80% coverage (84% in a local run); a second job type-checks and builds the storefront.

**Why it's interesting** · Atomic order creation with `select_for_update()` prevents overselling. `TimestampSigner`-based email verification and password reset: no token table, no cleanup job.

[Repo →](https://github.com/FrancoCazal/UrbanAttic) · live demo offline while the backend moves to a new host

---

## Open-source tools · November 2026

Built solo between November 26 and 30, around one idea: the model proposes, a person approves. writegate (above) is that layer: mailroom and tino-voice use it, switchboard routes the models they call, and unitdeck asks before every action it runs.

- [mailroom](https://github.com/FrancoCazal/mailroom) · Gmail and Slack requests to Linear issues: a model proposes the issue, a person approves, writegate files it once. Ran end to end on a real inbox (0.2).
- [switchboard](https://github.com/FrancoCazal/switchboard) · one URL for free OpenAI-compatible model endpoints, in Go with the standard library only: quotas, failover and profiles ordered by eval scores. 75 tests run with `-race` in CI (0.2).
- [tino-voice](https://github.com/FrancoCazal/tino-voice) · voice over MCP knowledge bases on the Gemini Live API, with writes approved by voice through writegate. It has not run against the real Gemini Live yet (0.3).
- [unitdeck](https://github.com/FrancoCazal/unitdeck) · a Rust terminal UI for systemd over SSH: units failed first, logs that follow, and actions that ask first. One host (0.2).

---

## Now

- writegate is on npm since December 2026, after the five open-source tools of November.
- AWS Certified Solutions Architect – Associate (October 2026), after Cloud Practitioner and AI Practitioner earlier in the year.
- Finished the FIUNA Diploma in Applied Machine Learning & Deep Learning. Capstone: [Blindside](https://github.com/FrancoCazal/Blindside).
- Two AI Tinkerers hackathons in 2026: [AgroBuy](https://github.com/FrancoCazal/AgroBuy), 1st place at San Lorenzo x FIUNA Deep Dive (April), and [SilentOps](https://github.com/FrancoCazal/SilentOps) at the Agents, Everywhere global hackathon (September).
- Community: member of AI Tinkerers San Lorenzo and the FIUNA Programming Club, volunteer at AWS Community Day Paraguay 2026, attendee at AI Tinkerers Asunción and GDG Asunción.
- Open to remote AI engineering, AI backend and cloud roles.

---

## Education & certifications

**Certifications** · AWS Certified Solutions Architect – Associate (2026) · AWS Certified AI Practitioner (2026) · AWS Certified Cloud Practitioner (2026)

**Degrees & diplomas**
- Diploma in Applied Machine Learning & Deep Learning · FIUNA · completed 2026 · capstone: [Blindside](https://github.com/FrancoCazal/Blindside)
- Industrial Engineering · FIUNA · since 2021 · expected 2027 · coursework: [C++ (2022)](https://github.com/FrancoCazal/cpp-fundamentals) · [statistics with Excel and pandas (2023)](https://github.com/FrancoCazal/eda-fundamentals)

**Courses**
- Anthropic Academy · Claude API, Claude Code, MCP, agent design · 2025
- Python and Cloud Computing (AWS) · CoderHouse · 2024
- Basic Python Programming · MITIC · 2022

**Self-taught** · Django REST Framework · FastAPI · LangGraph · GraphQL, from the docs and shipped projects

---

## Contact

- Email · [contact@francocazal.com](mailto:contact@francocazal.com)
- Book a call · [cal.com/francocazal](https://cal.com/francocazal)
- LinkedIn · [linkedin.com/in/francocazal](https://www.linkedin.com/in/francocazal)
- GitHub · [@FrancoCazal](https://github.com/FrancoCazal)
- Portfolio site · [francocazal.com](https://francocazal.com) (English, with every page in Spanish under `/es`)
- Languages · English (C2, [EF SET 73/100](https://cert.efset.org/en/FkZ5Lo)) · Spanish (native)

---

<sub>This is my portfolio repo: depth on featured work. For the quick view see <a href="https://github.com/FrancoCazal">my profile</a>. For the full experience see <a href="https://francocazal.com">francocazal.com</a>. Every featured project links to its public repo, except Focal Point: its code is private and it has a public case study.</sub>
