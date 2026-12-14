# transform/beam/

Beam event-time windowing pipelines, allowed-lateness tuning, the bitemporal restatement engine.

**Built so far (Phase 1, local stack):** `bmrs_windowing_pipeline.py` reads the BMRS stream, windows it by settlement period in event time and lands bronze files in MinIO (the local GCS twin); tested in `tests/integration/`. The bitemporal restatement engine is Phase 2 and not built yet.

**Exam objectives:** §1.2, §2.2
