# GridPulse — Project Status

Ecosystem snapshot for this repo. Updated after every meaningful session.

## Current phase
Phase 1 — Stream ingest → bronze (local) is in progress: 8 of 11 planned
tasks complete, plus 2 ad hoc fixes for real bugs surfaced by live
testing (Python scaffolding + Avro bronze contract, Pub/Sub topic/schema/
DLQ setup, BMRS REST client, response normalization, the collector's
publish/DLQ entrypoint + containerization, the Beam windowing pipeline,
the DLQ replay logic + Airflow DAG, a bronze-schema nullability fix, and
an Airflow service bootstrap fix). Makefile wiring, CI lint/test steps,
and doc corrections remain — see
`docs/superpowers/plans/2026-08-16-gridpulse-phase1-stream-ingest.md`.

## Phase status

| Phase | Status | Notes |
|---|---|---|
| 0 — Scaffolding | ✅ Done | 2026-08-16 |
| 1 — Stream ingest → bronze (local) | 🔄 In Progress | 8/11 tasks + 2 ad hoc fixes — 2026-08-20 |
| 2 — Bitemporal restatement engine + tests | ⏳ Pending | |
| 3 — Batch backfill, BigLake/Iceberg, gold marts | ⏳ Pending | |
| 4 — Governance (Dataplex, DLP, policy tags) | ⏳ Pending | |
| 5 — BQML forecasting/classification, embeddings | ⏳ Pending | |
| 6 — Agent tiers + eval harness | ⏳ Pending | |
| 7 — Cloud demo window | ⏳ Pending | |

## Last commit
See `git log` on `main` (a hard-coded hash here goes stale with every
commit, including the one that updates it).

## CI
GitHub Actions on `ubuntu-26.04` (trial run passed 2026-12-14): Terraform
fmt/validate, compose config check, and a runner-pin guard.

## Metrics
No results yet — the pipeline isn't wired end-to-end via `make` (individual
components are built, tested, and verified against the live local stack).
See README Results section for the five metrics that will populate here.

## Exam coverage
PDE v4.2: 6 of 19 sub-objectives ✅ shown (local stack), 10 🟡 designed,
3 ⬜ not started — see `docs/exam-guide-map.md`. Guide re-checked
2026-12-14 (full PDF text): still v4.2 and unchanged, except Analytics Hub is now
named BigQuery sharing; a separate renewal-exam guide now exists.

## Known gaps
Dataplex and Datastream have no local emulator twin (cloud-only, evidenced
via Terraform + recorded walkthrough). ENTSO-E token not yet requested.
Conversational Analytics API pricing not yet re-verified (preview-era).
