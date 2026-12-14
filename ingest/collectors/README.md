# ingest/collectors/

Cloud Run services terminating the IRIS push feed and polling REST sources on their publication cadence.

**Built so far (Phase 1, local stack):** `bmrs/` holds the Elexon Insights BMRS REST client (retry with backoff), response normalisation into the bronze contract, and the collector that publishes to Pub/Sub and routes bad records to the dead-letter topic, plus its Dockerfile (run with `docker compose run --rm bmrs-collector`). Tested in `tests/unit/` and `tests/integration/`. The IRIS push collector and the other sources are not built yet.

**Exam objectives:** §2.1, §2.2
