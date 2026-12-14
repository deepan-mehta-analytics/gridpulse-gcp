# ⚡ GridPulse

## ⚡ Quick Summary

In Great Britain's electricity market, a settlement price isn't final the
day it's published — it gets **re-published through reconciliation runs for
up to four months afterward**, and each run can move the price. Most
portfolio data projects sidestep this: pull a CSV, load it once, done.
**GridPulse treats the re-publishing itself as the engineering problem.**
Every settlement figure keeps three timestamps as separate, first-class
fields, tracked all the way from ingestion to the gold layer:

- **`event_time`** — when the settlement period actually occurred
- **`published_at`** — when this specific version of the number was published
- **`settlement_run`** — which reconciliation pass produced it

Nothing is ever overwritten. **"Current state" is just a view over the full
history**, and any past belief about the numbers can be reconstructed with a
simple as-of query.

The second design constraint is **exam alignment**: the build is planned
so every objective in the Google Cloud Professional Data Engineer exam
guide v4.2 ends up with a runnable artifact in this repo — not a bullet
point in a notes file — and `docs/exam-guide-map.md` tracks honestly which
ones are already shown (6 of 19 so far, on the local stack). The
platform runs entirely on **free-tier services and local emulators by
default**, with real GCP reserved for short, budget-capped demo windows —
so the whole thing is buildable and rebuildable without a standing cloud
bill.

> *A GCP data platform that treats "the numbers changed after publication"
> as the interesting problem, not an edge case to paper over.*

---

## 🏷️ Project Badges

[![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)](https://cloud.google.com/)
[![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white)](https://cloud.google.com/bigquery)
[![Dataflow](https://img.shields.io/badge/Dataflow-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)](https://cloud.google.com/dataflow)
[![Apache Beam](https://img.shields.io/badge/Apache_Beam-FF6F00?style=for-the-badge&logo=apache&logoColor=white)](https://beam.apache.org/)
[![Pub/Sub](https://img.shields.io/badge/Pub%2FSub-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)](https://cloud.google.com/pubsub)
[![Dataform](https://img.shields.io/badge/Dataform-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)](https://cloud.google.com/dataform)
[![Dataplex](https://img.shields.io/badge/Dataplex-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)](https://cloud.google.com/dataplex)
[![BigLake](https://img.shields.io/badge/BigLake-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)](https://cloud.google.com/biglake)
[![Vertex AI](https://img.shields.io/badge/Vertex_AI-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)](https://cloud.google.com/vertex-ai)
[![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)](https://airflow.apache.org/)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![Google PDE v4.2 Mapped](https://img.shields.io/badge/Google_PDE_v4.2-6%2F19_shown-4285F4?style=for-the-badge&logo=googlecloud)](docs/exam-guide-map.md)
[![Status](https://img.shields.io/badge/Status-Phase_1_In_Progress-yellow?style=for-the-badge)](#-known-limitations--roadmap)

---

## 📌 Project Overview

- **Bitemporal by design** — every settlement figure keeps `event_time`,
  `published_at`, and `settlement_run` as separate dimensions; nothing is
  overwritten, current-state is a view, any past belief state is
  reconstructable via as-of queries.
- **Runs on a laptop** — every managed GCP service has a local emulator
  twin under `docker compose`; the same Terraform and pipeline code target
  both runtimes. Real GCP is used only in short, budget-capped demo windows.
- **All open data, zero paid APIs** — Elexon BMRS/IRIS, NESO Carbon
  Intensity, Open-Meteo, EIA, ENTSO-E, and the London smart-meter dataset;
  no market-data subscriptions, no scraping.
- **Exam-guide mapped** — every sub-objective in the Google Cloud PDE
  exam guide v4.2 maps to a specific module in this repo, with an evidence
  status (✅ shown / 🟡 designed / ⬜ not started); see
  `docs/exam-guide-map.md`.
- **Governance grounded in a real privacy risk** — household smart-meter
  load curves are genuinely re-identifiable; DLP profiling, policy tags,
  and k-anonymity thresholds defend that risk, not a checkbox.
- **Agents that watch their own platform** — the ops agent tier streams
  its own token/latency/outcome telemetry back into the same medallion
  pipeline it operates on.

---

## ⚙️ Tech Stack

| Layer | Tool | Purpose |
|---|---|---|
| Ingestion | Cloud Run, Elexon IRIS/BMRS REST | Push + poll collectors, versioned bronze contract |
| Messaging | Pub/Sub (+ emulator) | Decoupled ingestion, DLQ for poison messages |
| Stream processing | Apache Beam (DirectRunner / Dataflow) | Event-time windowing keyed on settlement period |
| Batch processing | Apache Spark (Docker / Dataproc Serverless) | Bulk historical reprocessing |
| Object storage | MinIO (local) / Google Cloud Storage | Raw landing, lifecycle-tiered |
| Lakehouse | Apache Iceberg on MinIO / BigLake | Open table format over object storage |
| Warehouse | BigQuery (sandbox / on-demand) | Bronze/silver/gold medallion marts |
| Transformation | Dataform SQLX | Reviewed, tested silver→gold transforms |
| Governance | Dataplex, Cloud DLP, policy tags | Catalog, DQ scans, PII masking |
| ML | BigQuery ML, embeddings + vector index | Demand forecast, spike classifier, RAG |
| Agents | ADK, Agent Engine, Conversational Analytics API | Analyst/ops/eval agent tiers |
| Orchestration | Cloud Composer / Airflow (docker-compose) | DAG scheduling, retries, backfill |
| IaC | Terraform 1.6+ | Every resource, local-twin and cloud parameterised |
| Serving | FastAPI on Cloud Run | Gold-mart API |
| CI/CD | GitHub Actions | Today: `terraform fmt`/`validate`, compose config check, runner-pin guard. Planned: lint, unit tests, Dataform compile |

---

## 🎯 Business Problem

### The problem, in plain English

Every 30 minutes, Great Britain's electricity grid has to balance exactly —
the amount generated has to match the amount used, to the megawatt. When it
doesn't (it never does, perfectly), the system operator buys or sells the
difference at the last minute, and that trade sets an **imbalance price**
for the period. Every generator and supplier in the country gets billed or
paid against that price.

Here's the part that trips up most data projects: **that price isn't
final on the day it's calculated.** Over the following four months, the
market recalculates it — repeatedly — as better meter readings and
corrected data come in:

```
Settlement period 2026-08-14, 18:00–18:30 — the same half-hour, four prices:

  Day of         "initial"  run   →  £82.40 /MWh
  Next day       "interim"  run   →  £79.10 /MWh   (already 4% different)
  1 month later  "recon 1"  run   →  £80.60 /MWh
  4 months later "recon 2"  run   →  £80.90 /MWh   (the figure everyone now bills against)
```

It's the electricity-market equivalent of a restaurant bill that keeps
getting quietly revised for months after you paid it — a supplier invoice
lands late, an ingredient gets recosted — except this happens to **every
half-hour, for every generator and supplier, every single day.**

### Why that breaks most data pipelines

| A typical "load once and forget" pipeline | What actually happens |
|---|---|
| Loads the price the day after settlement | It's already stale — the very next revision lands one day later |
| Overwrites the old price when a new one arrives | The old number — and everything calculated from it — is gone for good |
| Answers "what's the imbalance price?" | Can't answer "what price did we *believe* on the day we built that forecast?" |
| Looks correct in every dashboard | Is quietly wrong from the moment the next reconciliation run publishes |

That last row is the expensive one. A forecast, an invoice, or a cost
report that was correct against the number available *at the time* becomes
silently indefensible the moment the number changes underneath it — and
by the time anyone notices, the original version is long gone.

### What GridPulse does about it

- **Never overwrites a price** — every version, from every settlement run,
  is kept as its own permanent record, tagged with *when* it was published
  and *which* reconciliation run produced it.
- **Answers "as of" questions directly** — "what did this warehouse believe
  about 14 August at 6pm, as of 1 September?" is a normal query here, not
  an archaeology project through backup files.
- **Makes the drift measurable** — instead of a silent, invisible risk,
  how far a price moves between its first and final version becomes a
  number you can actually report on.

> **How much does trusting a single version of a "final" number actually
> cost you — and how do you build a data platform that tells the truth
> about what it believed at every point in time, not just what it
> believes right now?**

---

## 🎓 PDE Exam Alignment

**Shown so far: 6 of 19 sub-objectives** (✅ on the local emulator stack),
10 designed, 3 not started — per-row evidence in
[`docs/exam-guide-map.md`](docs/exam-guide-map.md). The table below is the
**planned** coverage per section, not a claim that all of it exists yet.

| § | Section | Weight | Planned coverage |
|---|---|---|---|
| 1 | Designing data processing systems | ~22% | IAM least-privilege SAs in Terraform, CMEK, DLP-led PII strategy, dev/prod separation, DR runbook, restatement idempotency as explicit ACID decision, migration planning (Datastream, DMS, BQ DTS) |
| 2 | Ingesting and processing the data | ~25% | Pub/Sub + DLQ + replay, Beam windowing with tuned lateness, Dataproc Serverless, AI data enrichment inside the pipeline, Composer + Workflows, CI/CD |
| 3 | Storing the data | ~20% | Partitioning/clustering benchmarked, BigLake over Iceberg, Bigtable-vs-BigQuery ADR, GCS lifecycle tiering, Dataplex zones/federated governance |
| 4 | Preparing and using data | ~15% | Materialized views + BI Engine, policy-tag masking + DLP, BigQuery ML, embeddings + vector index for RAG, Analytics Hub |
| 5 | Maintaining and automating | ~18% | BigQuery Editions/reservations vs on-demand, Airflow DAGs with retries/backfill, `INFORMATION_SCHEMA` cost dashboards, Cloud Monitoring alert policies, multi-region failover drill |

Topics most pre-2024 study material misses, targeted deliberately here:

- AI data enrichment as an **ingestion** concern, not a bolt-on afterthought
- Prompting LLMs for query generation, framed as a reliability problem
- Unstructured data prep for **embeddings/RAG**, not just structured ELT
- **Dataplex Catalog** (the current product), not the deprecated Data Catalog
- **BigQuery Editions/reservations** (current pricing model), not flat-rate slots
- **BigLake** as a distinct storage choice, not a footnote under BigQuery

---

## 🏗️ Architecture

```mermaid
flowchart LR
    classDef source fill:#4285F4,color:#fff,stroke:#1a56c4
    classDef ingest fill:#34A853,color:#fff,stroke:#1e7e37
    classDef process fill:#FBBC05,color:#000,stroke:#c99a00
    classDef warehouse fill:#EA4335,color:#fff,stroke:#b32b1f
    classDef govern fill:#9334E6,color:#fff,stroke:#6a1fa8
    classDef agent fill:#00897B,color:#fff,stroke:#00584d

    subgraph SRC["Sources"]
        A["Elexon BMRS / IRIS"]:::source
        B["NESO Carbon Intensity"]:::source
        C["Open-Meteo"]:::source
    end

    subgraph ING["Ingestion"]
        D["Cloud Run<br/>collectors"]:::ingest
        E["Pub/Sub"]:::ingest
        F["Dead-letter topic"]:::ingest
    end

    subgraph PROC["Processing"]
        G["Beam / Dataflow<br/>(event-time windows)"]:::process
        H["Dataproc Serverless<br/>(batch backfill)"]:::process
        R["Replay DAG"]:::process
    end

    subgraph WH["Warehouse"]
        I["GCS raw landing"]:::warehouse
        J["BigQuery bronze<br/>(every version kept)"]:::warehouse
        K["BigQuery silver<br/>(bitemporal MERGE)"]:::warehouse
        L["BigQuery gold<br/>(curated marts)"]:::warehouse
    end

    subgraph GOV["Governance"]
        M["Dataplex<br/>(catalog + DQ scans)"]:::govern
        N["Cloud DLP +<br/>policy tags"]:::govern
    end

    subgraph AG["Agents"]
        O["Analyst / Ops / RAG<br/>agent tiers"]:::agent
    end

    A --> D
    B --> D
    C --> D
    D --> E
    E -->|"stream"| G
    E -.->|"poison message"| F
    F -.->|"replay"| R
    R -.-> E
    G --> J
    I --> H
    H --> J
    J -->|"MERGE on natural key + settlement_run"| K
    K -->|"Dataform SQLX + assertions"| L
    L --> M
    M --> N
    L --> O
    O -.->|"agent telemetry"| J
```

Restatement in practice — one settlement period, four publications:

```
Settlement Period 2026-08-14 18:00-18:30, imbalance price:

  T+0    run II   82.4    initial estimate
  T+1d   run SF   79.1    interim settlement  <- event-time window long closed
  T+1m   run R1   80.6    reconciliation 1
  T+4m   run R2   80.9    reconciliation 2 (final for most purposes)
```

Key decisions this architecture rests on:

| Decision | Choice | Why |
|---|---|---|
| Overwrite vs. append vs. bitemporal | Bitemporal | Only model that keeps every version *and* answers "what did we believe on date X" — see [ADR 0001](docs/adr/0001-bitemporal-restatement-model.md) |
| Bigtable vs. BigQuery for hot lookups | BigQuery (with a documented Bigtable comparison) | Query patterns are analytical, not single-row-latency-bound — see [ADR 0002](docs/adr/0002-bigtable-vs-bigquery-hot-lookups.md) |
| Masking approach for household data | DLP profiling + policy tags + k-anonymity thresholds | Load curves are re-identifiable; the risk is real, not theoretical — see [ADR 0003](docs/adr/0003-masking-policy-household-data.md) |

---

## 🧱 Core Layers

1. **Ingestion** — Cloud Run sinks and pollers write against a versioned
   bronze contract, with backoff, retry, and dead-letter handling built in
   from the first collector, not bolted on later.
2. **Processing** — Apache Beam windows events by settlement period in
   event time, with allowed lateness tuned to *measured* publication lag
   rather than a guessed constant; the dead-letter queue and replay DAG
   mean nothing is ever silently dropped. Dataproc Serverless handles bulk
   historical reprocessing.
3. **Warehouse** — Bronze retains every version of every record. Silver
   applies a bitemporal MERGE keyed on natural key plus settlement run.
   Gold marts are partitioned by settlement date and clustered by BMU or
   fuel type, with every transform written and reviewed as Dataform SQLX.
4. **Governance** — Dataplex zones and data-quality scans, Cloud DLP
   profiling, and policy-tag masking sit in front of anything shared
   through BigQuery sharing (formerly Analytics Hub).
5. **Analytics/ML** — An ARIMA_PLUS demand forecast is benchmarked against
   the published day-ahead forecast baseline — beating or losing to it is
   reported honestly either way. A boosted-tree classifier flags imbalance
   spikes, k-means clusters household load shapes, and an embedding index
   sits over market notices for retrieval.
6. **Agents** — Three tiers (analyst, ops, observability) read from and
   write telemetry back into the same medallion pipeline the rest of the
   platform runs on; the design rationale lives in internal planning
   notes, not included in this repo.

---

## 📁 Repository Structure

```
gridpulse-gcp/
├── README.md                  ← you are here
├── PROJECT-STATUS.md          ← ecosystem-wide status snapshot
├── Makefile                   ← up/down/seed/pipeline/test-*/cloud-* targets
├── docker-compose.yml         ← local emulator stack (Pub/Sub, Bigtable, Postgres, MinIO, Spark, Airflow…)
├── docker/postgres-init/      ← creates the Airflow metadata database on first Postgres start
├── pyproject.toml             ← Python package and dependency pins
├── .github/workflows/ci.yml   ← Terraform fmt/validate, compose config check, runner-pin guard
├── .env.example                ← placeholder config, no real identifiers
├── docs/                       ← exam-guide map, ADRs, data-source + cost docs
│   ├── exam-guide-map.md      ← every v4.2 sub-objective → file → evidence status
│   ├── exam-guide-delta.md    ← tracks changes to the published exam guide
│   ├── data-sources.md        ← source, licence, cadence, attribution per feed
│   ├── cost-model.md          ← what each cloud demo window actually costs
│   └── adr/                   ← architecture decision records
│       ├── 0001-bitemporal-restatement-model.md
│       ├── 0002-bigtable-vs-bigquery-hot-lookups.md
│       └── 0003-masking-policy-household-data.md
├── infra/                      ← Terraform IaC + IAM baseline, local-twin + cloud parameterised
│   ├── terraform/              ← IaC, one module per service, local-twin + cloud parameterised
│   └── iam/                    ← least-privilege service-account definitions
├── ingest/                      ← Cloud Run collectors, bronze contracts, CDC
│   ├── collectors/              ← Cloud Run push/poll collectors
│   ├── contracts/                ← versioned bronze schema contracts
│   └── cdc/                      ← Datastream/Debezium change-data-capture config
├── transform/                   ← Beam windowing, Dataform SQLX marts, Spark backfill
│   ├── beam/                    ← event-time windowing pipeline
│   ├── dataform/                ← silver/gold SQLX transforms + assertions
│   └── spark/                   ← batch backfill jobs
├── govern/                       ← Dataplex zones/DQ scans, DLP profiling, policy-tag masking
│   ├── dataplex/                ← zones, catalog config, DQ scans
│   ├── dlp/                     ← PII profiling jobs
│   └── policy_tags/              ← column-level masking policies
├── ml/                            ← BQML forecasting/classification, embeddings + vector index
│   ├── forecasting/              ← BQML ARIMA_PLUS demand forecast
│   ├── classification/           ← boosted-tree imbalance-spike classifier
│   └── embeddings/                ← vector index over market notices
├── agents/                        ← Analyst/Ops/RAG agent tiers + eval harness
│   ├── analyst/                  ← Conversational Analytics API tier
│   ├── ops/                      ← Restatement Sentinel, DQ Steward, Market Context agents
│   ├── rag/                       ← retrieval layer over embeddings
│   └── eval/                      ← golden-question CI eval harness
├── serving/                        ← FastAPI gold-mart API + Cloud Run deployment config
│   ├── fastapi/                  ← gold-mart API
│   └── cloud_run/                ← deployment config
├── orchestrate/                     ← Airflow/Composer DAGs, Cloud Workflows
│   ├── dags/                       ← Airflow/Composer DAGs
│   └── workflows/                  ← Cloud Workflows definitions
├── ops/                              ← Monitoring, DR runbook, Editions/reservations cost study
│   ├── monitoring/                 ← alert policies, dashboards
│   ├── dr/                          ← disaster-recovery runbook
│   └── cost/                        ← Editions/reservations study
└── tests/                            ← contract, unit, data-quality and integration tests (18 today)
    ├── contract/                    ← Avro bronze contract tests (4)
    ├── unit/                        ← pipeline logic unit tests (10)
    ├── integration/                  ← end-to-end emulator-backed tests (4)
    ├── data/                         ← data-quality tests (planned)
    └── fixtures/                     ← sample BMRS API responses used by the tests
```

Every module directory gets its own `README.md` stating its purpose and which exam
objectives it serves. Empty directories carry a `.gitkeep`. **Phase 0
shipped the directory scaffolding, per-directory READMEs, and config
(Terraform skeleton, docker-compose, Makefile, CI) shown in the tree above.
Phase 1 is in progress: the Avro bronze contract, Pub/Sub topic/schema/DLQ
setup, the Elexon Insights BMRS REST client, response normalization, the
collector's publish/DLQ entrypoint (containerized and wired into
docker-compose), the Beam windowing pipeline landing bronze to MinIO, and
the DLQ replay DAG are all built and tested
(`ingest/contracts/`, `ingest/collectors/bmrs/`, `transform/beam/`,
`orchestrate/dags/`) — only Makefile wiring, CI lint/test steps, and doc
corrections remain.** See
[Known Limitations & Roadmap](#-known-limitations--roadmap).

---

## 🗂️ Module Backlog

| Module | Directory | Exam Objective(s) |
|---|---|---|
| IAM & security baseline | `infra/iam/` | §1.1 |
| Multi-env Terraform | `infra/terraform/` | §1.1, §1.3 |
| DR runbook | `ops/dr/` | §1.2, §5.5 |
| Bitemporal restatement engine | `transform/beam/` | §1.2, §2.2 |
| Data migration plan (Datastream/DMS) | `infra/terraform/modules/datastream/` | §1.4 |
| Cloud Run collectors (IRIS + REST pollers) | `ingest/collectors/` | §2.1, §2.2 |
| Pub/Sub DLQ + replay DAG | `ingest/contracts/`, `orchestrate/dags/` | §2.2, §2.3 |
| Beam windowing pipeline | `transform/beam/` | §2.2 |
| Dataproc Serverless backfill | `transform/spark/` | §2.2, §5.1 |
| Composer/Workflows orchestration | `orchestrate/dags/`, `orchestrate/workflows/` | §2.3, §5.2 |
| CI/CD pipeline | `.github/workflows/` | §2.3 |
| BigLake/Iceberg lakehouse | `transform/spark/`, `infra/terraform/modules/biglake/` | §3.1, §3.3 |
| Bitemporal silver/gold Dataform marts | `transform/dataform/` | §3.2, §3.4 |
| Dataplex zones & DQ scans | `govern/dataplex/` | §3.4, §5.4 |
| DLP + policy-tag masking | `govern/dlp/`, `govern/policy_tags/` | §4.1, §1.1 |
| BQML forecasting & classification | `ml/forecasting/`, `ml/classification/` | §4.2 |
| Embeddings + vector-search RAG | `ml/embeddings/`, `agents/rag/` | §4.2 |
| BigQuery sharing (formerly Analytics Hub) | `serving/` | §4.3 |
| BigQuery Editions/reservations study | `ops/cost/` | §5.3 |
| Monitoring & alerting | `ops/monitoring/` | §5.4 |
| Agent tiers (Analyst/Ops) + eval harness | `agents/analyst/`, `agents/ops/`, `agents/eval/` | §2.2, §4.2 |

---

## ▶️ How to Run

**The end-to-end pipeline code is built and tested, but not yet wired
into `make` targets.** `make up` is implemented today — it runs
`docker compose up -d` and brings up real local emulator containers,
including a now-fully-bootstrapped Airflow. The collector
(`docker compose run --rm bmrs-collector`), the Beam windowing pipeline
(`python -m transform.beam.bmrs_windowing_pipeline ...`), and the DLQ
replay DAG (triggerable via the Airflow UI or CLI) all run and have been
verified end-to-end against the live local stack — `make seed` and
`make pipeline` just haven't been pointed at them yet (Makefile wiring is
the next Phase 1 task).

> **Caveat:** `make up` starts all 8 always-on emulator containers.
> `airflow` now reaches a fully healthy state on its own (DB creation,
> migration, admin user, and webserver/scheduler are wired via
> `airflow standalone`). `debezium` still won't be functional — its
> Kafka broker doesn't exist in this compose file yet (`BOOTSTRAP_SERVERS`
> is a placeholder), deferred to CDC becoming its own phase. The other 7
> services (Pub/Sub, Bigtable, Spanner, Postgres, MinIO, Spark, Airflow)
> come up clean.

### 📌 Local (target — no GCP account needed)

```bash
# 1. Clone the repository
git clone https://github.com/deepan-mehta-analytics/gridpulse-gcp.git
cd gridpulse-gcp

# 2. Copy the environment template and fill in local values
cp .env.example .env

# 3. Start the local emulator stack (Pub/Sub, Bigtable, Postgres, MinIO, Spark, Airflow)
make up

# 4. Seed sample/synthetic data into the emulators
make seed

# 5. Run the pipeline end-to-end against local emulators
make pipeline

# 6. Run the unit test suite
make test-unit
```

### ☁️ Cloud demo window (target — explicitly budget-gated)

```bash
# Refuses to run without a configured budget alert — see docs/cost-model.md
make cloud-up

# Runs the same pipeline against real GCP services, short window only
make cloud-demo

# Tears everything down and returns spend to zero
make cloud-down
```

---

## 🧪 Tests

**Phase 1 tests exist and pass across the whole ingestion→bronze pipeline
built so far** — 18 tests across contract, integration, and unit suites
(Avro bronze schema validation including nullable-field coverage, Pub/Sub
topic/schema/DLQ setup, response normalization, the BMRS REST client's
retry/backoff behavior, the collector's publish/DLQ routing against a live
emulator, the Beam windowing pipeline's write to MinIO, and DLQ replay
logic), runnable directly via `pytest`. The `make test-*` targets below
are still stub `echo` commands — wiring them to the real `pytest`
invocations is a later Phase 1 task (`make test-unit`/`test-contract`/
`test-integration` today just print a placeholder line).

| Target | Runnable today via | Will cover |
|---|---|---|
| `pytest tests/contract -v` | direct pytest (4 tests passing) | Bronze Avro schema validation, incl. nullable fields |
| `pytest tests/unit -v` | direct pytest (10 tests passing) | BMRS client retry/backoff, response normalization, DLQ replay logic |
| `pytest tests/integration -v` | direct pytest, emulator required (4 tests passing) | Pub/Sub topic/schema/DLQ setup, collector publish/DLQ routing, Beam pipeline → MinIO — all against real local emulators |
| `make test-data` | not yet — stub | Data-quality assertions — schema, null thresholds, referential checks |
| `make test-agents` | not yet — stub | Golden-question CI eval set — SQL correctness, retrieval precision, out-of-scope refusal |

---

## 📊 Results / Performance

Nothing is measured yet (Phase 1 has verified correctness, not
performance). Metrics that will land here as later phases complete:

- Restatement drift — how far T+0 estimates move by T+4m reconciliation
- Forecast MAPE vs. the published day-ahead forecast baseline
- Bytes scanned before/after partitioning and clustering tuning
- End-to-end throughput and latency (ingest → gold mart)
- Agent eval pass rate on the golden-question CI set

No numbers are reported until they're real. See Roadmap below.

---

## ⚠️ Known Limitations & 🔜 Roadmap

### Known Limitations

- **Dataplex and Datastream have no local emulator twin** — both modules
  are evidenced by Terraform plus a recorded walkthrough, never exercised
  end-to-end locally.
- **ENTSO-E token not yet requested** (registration has a ~3 business-day
  lead time) — EU sources are out of scope until it lands.
- **Phase 1 pipeline code is complete but not yet wired into `make`** —
  every ingestion→bronze component (normalization, the collector, the
  Beam windowing pipeline, DLQ replay) is built, tested, and independently
  verified against the live local stack; only `make seed`/`make pipeline`
  wiring, CI lint/test steps, and doc corrections remain.
- **Conversational Analytics API is preview-era** — its pricing must be
  re-verified before any demo window enables it.

### Roadmap

- `Phase 0` — Scaffolding (this README, ADRs, exam-guide map, Terraform
  skeleton, CI skeleton, docker-compose skeleton) — done
- `Phase 1` — Stream ingest → bronze on local emulators — **current phase,
  in progress** (8 of 11 tasks + 2 ad hoc fixes complete: Avro bronze
  contract, Pub/Sub topic/schema/DLQ setup, BMRS REST client,
  normalization, the collector entrypoint, the Beam pipeline, and the DLQ
  replay DAG are all built and tested; Makefile wiring, CI lint/test
  steps, and doc corrections remain)
- `Phase 2` — Bitemporal restatement engine + reconciliation test suite
- `Phase 3` — Batch backfill, BigLake/Iceberg, SCD2 dims, gold marts
- `Phase 4` — Governance: Dataplex, DLP, policy tags, Analytics Hub
- `Phase 5` — BQML forecasting/classification, embeddings + vector index
- `Phase 6` — Agent tiers + eval harness
- `Phase 7` — Cloud demo window: Composer, Dataflow, Dataproc, reservations study, recorded walkthrough

---

## 📂 Dataset

| Source | Content | Access | Licence |
|---|---|---|---|
| Elexon Insights (BMRS) | GB generation, demand, imbalance prices, half-hourly, incl. settlement runs | Public REST, no key | BMRS Data Licence — attribution required |
| Elexon IRIS | Near-real-time push of the same datasets | Free, account registration | as above |
| NESO Carbon Intensity API | GB carbon intensity, actual + forecast | Public REST, no key | Open |
| Open-Meteo | Weather actuals + forecast | Public REST, no key | Free non-commercial |
| EIA API v2 | US hourly demand/interchange by balancing authority | Free key, instant | US Gov open data |
| ENTSO-E Transparency | EU load, generation, prices | Free token, email `transparency@entsoe.eu`, ~3 business days | ENTSO-E terms |
| OSUKED Power Station Dictionary | BMU ↔ plant ↔ owner mapping | GitHub, open | MIT |
| London smart-meter dataset | Half-hourly consumption, ~5,500 households | London Datastore, open | Dataset-specific |
| Elexon circulars/market notices | Unstructured operational text | Public | Attribution required |

> Contains BMRS data © Elexon Limited, copyright and database right.

**Synthetic data — exactly one place:** a small operational Postgres schema
(fleet/asset/maintenance reference data) exists solely to exercise CDC/PII
patterns. It is labelled as synthetic everywhere it appears, including here
— it is not derived from or representative of any real fleet or asset data.

---

## 📚 Study Guide

`docs/exam-guide-map.md` is the master index from exam sub-objective to file
path to evidence status. Use it to study by building, not by reading notes —
every row marked 🟡 Designed or ⬜ Not started is a specific thing in this
repo to go implement, not a topic to re-read.

---

## 💬 Feedback

Found a gap, a bug, or a place the exam-alignment claim doesn't hold up?
Open an issue on this repo's [GitHub Issues](https://github.com/deepan-mehta-analytics/gridpulse-gcp/issues)
page — suggestions and corrections are welcome.

---

## 📜 License

Released under the [MIT License](LICENSE) — Copyright (c) 2026
deepan-mehta-analytics.

---

## 👤 Author

**Deepan Mehta**

- **Data Analytics → Data Engineering → AI/ML Engineering** — GridPulse is
  the current focus: a GCP-native data platform being built to cover the
  Google Cloud Professional Data Engineer exam guide v4.2 end-to-end with
  runnable artifacts, not notes.
- **Prior background** in ETL pipelines, predictive modelling, and
  analytical databases — the analytics grounding this platform's warehouse
  and marts design builds on.
- Other portfolio work spans applied ML systems and end-to-end data
  pipelines; see the repos linked below.

🔗 GitHub: [deepan-mehta-analytics](https://github.com/deepan-mehta-analytics)
🔗 Other portfolio repos: [sales-data-pipeline](https://github.com/deepan-mehta-analytics/sales-data-pipeline) · [bike-demand-ml-system](https://github.com/deepan-mehta-analytics/bike-demand-ml-system)
