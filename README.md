<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,55:0f3d2e,100:22c55e&height=220&section=header&text=Malav%20Joshi&fontSize=64&fontColor=ffffff&fontAlignY=36&desc=I%20build%20ML%20systems%20that%20don%27t%20die.&descSize=20&descAlignY=58&animation=fadeIn" alt="Malav Joshi — I build ML systems that don't die." width="100%"/>
</p>

<p align="center">
  <a href="https://5malav.github.io">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=3000&pause=900&color=22C55E&center=true&vCenter=true&width=640&lines=ML+Infrastructure+%26+Reliability+Engineer;The+monitoring+is+the+product.;Every+deploy+needs+an+undo.;Every+claim+backed+by+a+number." alt="ML Infrastructure & Reliability Engineer" />
  </a>
</p>

<p align="center">
  <a href="https://5malav.github.io"><img src="https://img.shields.io/badge/Portfolio-5malav.github.io-0d1117?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"/></a>
  <a href="https://linkedin.com/in/malavjoshi5"><img src="https://img.shields.io/badge/LinkedIn-malavjoshi5-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:malavmjoshi@gmail.com"><img src="https://img.shields.io/badge/Email-malavmjoshi@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Open_to-ML_Infra_%2F_MLOps_%2F_Platform-22c55e?style=for-the-badge" alt="Open to ML Infra / MLOps / Platform roles"/>
</p>

---

Statistician by training (B.Sc. + two data Master's). Operations engineer by experience — **3 years at TD Insurance**, taking automation completion from **45% → 90%** and saving **$60K a year**. ML infrastructure builder by choice.

I ship production ML systems in public, and back every claim with a number.

## 🟢 System status

| Service | Status | Version | What it proves |
|---|---|---|---|
| [**llm-reliability-platform**](https://github.com/5Malav/llm-reliability-platform) | [![operational](https://img.shields.io/badge/●-operational-22c55e?style=flat-square)](https://rag-api-215271667398.asia-south1.run.app) | `v1.6` | A RAG system where the monitoring is the product |
| [**churn-mlops**](https://github.com/5Malav/churn-mlops) | [![operational](https://img.shields.io/badge/●-operational-22c55e?style=flat-square)](https://churn-api-215271667398.asia-south1.run.app/docs) | `v2.0` | An ML model treated like software — 10 tagged releases |
| [**Local-RAG**](https://github.com/5Malav/Local-RAG) | ![local](https://img.shields.io/badge/●-local_only-6b7280?style=flat-square) | — | Retrieval that never phones home |

```console
$ cat ~/runbook.md
→ ship small
→ tag everything
→ automate the boring checks
→ write the runbook before the incident
→ test the alarm by setting it off
```

---

## 🛰️ llm-reliability-platform

[![live](https://img.shields.io/badge/live-Cloud_Run-22c55e?style=flat-square&logo=googlecloud&logoColor=white)](https://rag-api-215271667398.asia-south1.run.app)
![version](https://img.shields.io/badge/version-v1.6-0d1117?style=flat-square)
![Langfuse](https://img.shields.io/badge/Langfuse-tracing-0d1117?style=flat-square)
![pgvector](https://img.shields.io/badge/pgvector-Postgres-336791?style=flat-square&logo=postgresql&logoColor=white)
![LiteLLM](https://img.shields.io/badge/LiteLLM-failover-0d1117?style=flat-square)
![Grafana](https://img.shields.io/badge/Grafana-dashboard_as_code-F46800?style=flat-square&logo=grafana&logoColor=white)

**A RAG system where the monitoring is the product.** It answers Supabase documentation questions with citations, and refuses when it shouldn't answer. Every answer is traced, scored and costed — so a wrong answer can't hide behind a confident tone. A code change that makes search worse **cannot be merged**.

![Grafana dashboard: errors, grounding score, fallback-model share, fake citations](https://raw.githubusercontent.com/5Malav/llm-reliability-platform/main/docs/images/dashboard-quality.png)

**Measured against 120 hand-written questions**

| Metric | Result |
|---|---|
| 🛑 Unanswerable questions correctly declined | **35 / 35 — zero hallucinated answers** |
| 🎯 Right document in the top 5 | **70 / 85** · bare error codes & function names **20 / 20** |
| 📎 Claim sentences backed by a source | **58%**, scored on every answer |
| 💸 Cost per question | **$0.0040** average · refused questions cost **$0** |
| 🚧 Quality gate | every PR re-runs the retrieval eval — below **68 / 85**, merge is blocked |

**How a question flows through it**

```mermaid
flowchart LR
    Q([Question]) --> C{Cost guard<br/>100 / day}
    C -- over limit --> E[HTTP 429<br/>no LLM spend]
    C --> R[Hybrid retrieval<br/>vector + BM25 → RRF]
    R --> D{Distance gate}
    D -- out of scope --> N[Refuse<br/>$0 · sub-second]
    D --> L[LLM<br/>Claude → OpenAI failover]
    L --> S[Grounding score<br/>flags fake citations]
    S --> A([Answer + sources])
```

<details>
<summary><b>What's inside</b> — click to expand</summary>
<br/>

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
- **Eval-gated CI** — unit tests + a retrieval eval gate are required on every pull request, read through a read-only database user, with no bypass. **Fire-drilled:** a change that switched off keyword search scored 63 / 85, and the merge button locked

</details>

### 🚨 Two incidents worth reading

> [!WARNING]
> **Failover protected uptime, not quality.**
> My primary model's API key expired. The fallback took over: every request succeeded, latency normal, zero errors.
> But the grounding score on the same question fell from **62% → 25%**, because the backup model cited far less.
> **Only the quality score showed it.**

> [!CAUTION]
> **Traces that vanished without an error.**
> After the first cloud deploy, **6 of 11** production traces never reached Langfuse. Cloud Run attaches a *sampled* trace header to every request; my root span inherited it, so most traces were silently dropped. This can't happen on a laptop.
> Reproduced locally by faking the header, fixed by starting each request from a clean trace context: **5 of 5** arrived.

📓 **14 incidents and 12 observations logged** — [almost every one caught by cross-checking numbers, not by an error message](https://github.com/5Malav/llm-reliability-platform/blob/main/INCIDENTS.md). Several were bugs in my own measurement: in the eval, in the dashboard, and in production tracing.

---

## 📉 churn-mlops

[![live](https://img.shields.io/badge/live-API_docs-22c55e?style=flat-square&logo=fastapi&logoColor=white)](https://churn-api-215271667398.asia-south1.run.app/docs)
![version](https://img.shields.io/badge/version-v2.0-0d1117?style=flat-square)
![releases](https://img.shields.io/badge/tagged_releases-10-0d1117?style=flat-square)
![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?style=flat-square&logo=terraform&logoColor=white)

**An end-to-end churn classifier treated like software, not a notebook.** Ten tagged releases (v1.0 → v2.0) — each documented, reproducible, and rollback-able. Deployed, monitored, and load-tested.

| ROC AUC | Training speed-up | Load ceiling | Serving image |
|:---:|:---:|:---:|:---:|
| **0.91** | **~500×** vs baseline | **~80 req/s** · zero failures | **816 MB** |

<details>
<summary><b>Full stack</b> — click to expand</summary>
<br/>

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

</details>

---

## 🔒 More builds

**[Local-RAG](https://github.com/5Malav/Local-RAG)** — retrieval that never phones home. Fully local: no cloud, no API keys. Ingests PDF, DOCX and TXT, embeds with sentence-transformers, stores vectors in **FAISS**, answers with **Mistral 7B via Ollama**, wrapped in a Gradio UI. Built for documents that can't leave the machine.

**SQL systems** — [Enterprise SQL Analytics](https://github.com/5Malav/Enterprise-SQL-Analytics-Project) · [Business Reporting](https://github.com/5Malav/Relational-Business-Reporting-System). Two normalized schemas designed from scratch and **88 production-style queries** — window functions, recursive CTEs, cohort analysis, query optimization. The boring fundamentals every reliable data system stands on.

---

## 🔁 The path: ops → ML infra

For three years I was the person developers called before shipping an automation — and the person operations called when it broke. The vocabulary changes; the job doesn't.

| What I did at TD Insurance | What it's called in ML infra |
| --- | --- |
| Owned SLA compliance across underwriting operations | SLOs & error budgets |
| UAT + post-deployment validation on every release | CI gates, smoke tests, tagged releases |
| Monitored production bots, triaged failures, root-caused errors | Observability, incident response, runbooks |
| Escalation paths for failures I couldn't resolve alone | Graceful degradation & human-in-the-loop |

---

## 🧰 Stack

**Daily**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![DVC](https://img.shields.io/badge/DVC-13ADC7?style=for-the-badge&logo=dvc&logoColor=white)
![Prefect](https://img.shields.io/badge/Prefect-070E10?style=for-the-badge&logo=prefect&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)

**LLM reliability**

![Langfuse](https://img.shields.io/badge/Langfuse-0d1117?style=for-the-badge)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=for-the-badge&logo=opentelemetry&logoColor=white)
![LiteLLM](https://img.shields.io/badge/LiteLLM-0d1117?style=for-the-badge)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Hybrid retrieval](https://img.shields.io/badge/BM25_+_vector_·_RRF-0d1117?style=for-the-badge)
![Eval-gated CI](https://img.shields.io/badge/eval--gated_CI-22c55e?style=for-the-badge)

**Production**

![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Neon](https://img.shields.io/badge/Neon-00E599?style=for-the-badge&logoColor=black)
![Evidently](https://img.shields.io/badge/Evidently-0d1117?style=for-the-badge)
![Locust](https://img.shields.io/badge/Locust-0d1117?style=for-the-badge)

---

<p align="center">
  📍 Ahmedabad, India (IST) · open to remote & relocation<br/>
  <b>Always happy to talk production ML, observability, and why every deploy needs an undo.</b>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:22c55e,45:0f3d2e,100:0d1117&height=120&section=footer" alt="" width="100%"/>
</p>
