# ingest/contracts/

Versioned bronze payload contracts and the Pub/Sub topic, schema and dead-letter setup.

**Built so far (Phase 1, local stack):** `bmrs_bronze_v1.avsc` (the Avro bronze contract, nullable optional fields) and `pubsub_setup.py` (creates the Avro schema, the main and dead-letter topics, and their subscriptions; the main one carries a dead-letter policy). Tested in `tests/contract/` and `tests/integration/`. The replay DAG that drains the dead-letter topic lives in `orchestrate/dags/`.

**Exam objectives:** §2.2, §2.3
