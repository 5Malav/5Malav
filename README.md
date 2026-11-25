# Malav Joshi
**I build ML systems that don't die.**

ML Infrastructure & Reliability — statistician by training (B.Sc. + two data Master's), operations engineer by experience (3 years at TD Insurance: 45→90% automation completion, $60K saved annually), ML infrastructure builder by choice. I ship production ML systems in public, and back every claim with a number.

> **How I work:** ship small · tag everything · automate the boring checks · write the runbook before the incident · test the alarm by setting it off.

---

## Work

### [llm-reliability-platform](https://github.com/5Malav/llm-reliability-platform) · `v1.6` · [**live →**](https://rag-api-215271667398.asia-south1.run.app)
**A RAG system where the monitoring is the product.** It answers Supabase documentation questions with citations and refuses when it shouldn't answer. Every answer is traced, scored and costed, so a wrong answer can't hide behind a confident tone. It runs live on Cloud Run, and a code change that makes search worse cannot be merged.

![Grafana dashboard: errors, grounding score, fallback-model share, fake citations](https://raw.githubusercontent.com/5Malav/llm-reliability-platform/main/docs/images/dashboard-quality.png)

**Measured against 120 hand-written questions:**

| | |
|---|---|
| Unanswerable questions correctly declined | **35 / 35 — zero hallucinated answers** |
| Retrieval: right document in the top 5 | **70 / 85** · bare error codes & function names **20 / 20** |
| Answers with sources on their claims | **58%** of claim sentences, scored on every answer |
| Cost per question | **$0.0040** average · refused questions cost **$0** |
| Quality gate | every pull request re-runs the retrieval eval — below **68 / 85**, the merge is blocked |

**What's inside**
- **Reproducible corpus** — 811 source docs → 2,654 chunks, pinned to a commit SHA (not scraped) · Postgres + pgvector
- **Hybrid retrieval** — vector + BM25 fused with weighted RRF. Keyword weight chosen by a measured sweep, not a guess: +7 correct documents over vector search alone
- **Calibrated refusal** — a distance gate refuses out-of-scope questions **before** the LLM is called: $0.00 and sub-second
- **Multi-provider failover** — Claude → OpenAI via LiteLLM
- **Golden eval set** — 120 questions written by hand, 29% deliberately unanswerable
- **Tracing** — every query is a Langfuse trace (OpenTelemetry underneath): retrieval, LLM call, tokens, cost, outcome
- **Metrics + dashboard as code** — Prometheus + a 10-panel Grafana dashboard; deleted and rebuilt from the repo to prove it
- **Grounding score on every answer** — free, instant, runs on 100% of traffic; flags citations to sources that don't exist
- **Production on Cloud Run** — Docker (non-root, allow-list build), Neon Postgres + pgvector, keys in Secret Manager, its own least-privilege service account, scale-to-zero
- **Cost guard** — 100 questions a day, counted atomically in Postgres: over the limit returns HTTP 429 *before* any LLM spend · plus a spend cap on hosting
- **Eval-gated CI** — unit tests + a retrieval eval gate are required on every pull request, read through a read-only database user, with no bypass. Fire-drilled: a change that switched off keyword search scored 63 / 85, and the merge button locked

**Two incidents worth reading**

1. **Failover protected uptime, not quality.** My primary model's API key expired. The fallback took over: every request succeeded, latency normal, zero errors. But the grounding score on the same question fell from **62% to 25%**, because the backup model cited far less. Only the quality score showed it.
2. **Traces that vanished without an error.** After the first cloud deploy, **6 of 11** production traces never reached Langfuse. Cloud Run attaches a *sampled* trace header to every request; my root span inherited it, so most traces were silently dropped. This can't happen on a laptop. Reproduced locally by faking the header, fixed by starting each request from a clean trace context: **5 of 5** arrived.

**14 incidents and 12 observations logged** — [almost every one caught by cross-checking numbers, not by an error message](https://github.com/5Malav/llm-reliability-platform/blob/main/INCIDENTS.md). Several were bugs in my own measurement: in the eval, in the dashboard, and in production tracing.

### [churn-mlops](https://github.com/5Malav/churn-mlops) · `v2.0` · [**live →**](https://churn-api-215271667398.asia-south1.run.app/docs)
An end-to-end churn classifier treated like software, not a notebook. **Ten tagged releases (v1.0 → v2.0)** — each documented, reproducible, and rollback-able. Deployed, monitored, and load-tested.

- **LightGBM + Optuna** — tuned model, ROC AUC 0.91, ~500× faster training than the baseline
- **Pandera** schemas + **Pydantic** validation — data contracts on every batch and every request
- **MLflow** experiment tracking · **DVC** data & model versioning (remote on **GCS**)
- **Dockerized** serving (lean 816MB image, no train/serve dependency drift)
- **CI on every push** — pytest · ruff · black via GitHub Actions
- **Prefect** orchestration with automatic task retries (self-healing pipeline)
- **Live on GCP Cloud Run** — serverless, scale-to-zero, public HTTPS endpoint
- **Terraform** — the bucket, the Cloud Run service, and IAM defined as code
- **Prometheus + Grafana** — request-rate, latency and error dashboards (RED method)
- **Evidently** drift detection — catches when incoming data diverges from training
- **Locust** load tested — ~80 req/s single-instance ceiling, graceful degradation, zero failures

### [Local-RAG](https://github.com/5Malav/Local-RAG) — retrieval that never phones home
A fully local RAG system — no cloud, no API keys, total privacy. Ingests PDF, DOCX and TXT documents, chunks and embeds them with sentence-transformers, stores vectors in **FAISS**, and answers questions with **Mistral 7B via Ollama**, wrapped in a Gradio UI. Built for documents that can't leave the machine.

### SQL systems — [Enterprise SQL Analytics](https://github.com/5Malav/Enterprise-SQL-Analytics-Project) · [Business Reporting](https://github.com/5Malav/Relational-Business-Reporting-System)
Two normalized schemas designed from scratch and 88 production-style queries across them — window functions, recursive CTEs, cohort analysis, revenue trends, query optimization. The boring fundamentals every reliable data system stands on.

---

## The path: ops → ML infra

For three years I was the person developers called before shipping an automation — and the person operations called when it broke. The vocabulary changes; the job doesn't.

| What I did at TD Insurance | What it's called in ML infra |
| --- | --- |
| Owned SLA compliance across underwriting operations | SLOs & error budgets |
| UAT + post-deployment validation on every release | CI gates, smoke tests, tagged releases |
| Monitored production bots, triaged failures, root-caused errors | Observability, incident response, runbooks |
| Escalation paths for failures I couldn't resolve alone | Graceful degradation & human-in-the-loop |

---

## Stack

- **Daily:** Python · SQL / PostgreSQL · pgvector · scikit-learn · PyTorch · Pandas · Pandera · Docker · MLflow · DVC · Prefect · FastAPI · Git / GitHub Actions · FAISS · Sentence Transformers · Ollama
- **LLM reliability:** Langfuse · OpenTelemetry · LiteLLM · hybrid retrieval (BM25 + vector, RRF) · golden-set evaluation · grounding checks · eval-gated CI
- **Production:** GCP (Cloud Run, Secret Manager, Cloud Scheduler, GCS, Artifact Registry) · Neon · Terraform · Prometheus · Grafana · Evidently · Locust

---

## Find me

**[Portfolio](https://5malav.github.io)** · **[LinkedIn](https://linkedin.com/in/malavjoshi5)** · **malavmjoshi@gmail.com**

Ahmedabad, India (IST) · open to remote & relocation · **open to ML Infrastructure / MLOps / Platform roles**

Always happy to talk production ML, observability, and why every deploy needs an undo.
