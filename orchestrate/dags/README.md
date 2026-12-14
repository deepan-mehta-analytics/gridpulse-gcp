# orchestrate/dags/

Airflow/Composer DAGs — pipeline scheduling, retries, backfill, replay.

**Built so far (Phase 1, local stack):** `bmrs_dlq_replay_dag.py` with its logic in `bmrs_dlq_replay/replay_logic.py`, which replays messages that Pub/Sub dead-lettered back onto the main topic (the collector's own error envelopes are not unwrapped yet). Verified end to end in the local Airflow container (manual trigger); the logic is unit-tested in `tests/unit/`. Scheduled pipeline and backfill DAGs are not built yet.

**Exam objectives:** §2.3, §5.2
