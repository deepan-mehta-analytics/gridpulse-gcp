# tests/integration/

End-to-end pipeline tests against the local emulator stack.

**Today:** 4 tests covering Pub/Sub topic, schema and dead-letter setup, the collector's publish and dead-letter routing, and the Beam pipeline writing to MinIO. They need the emulators running (`make up`); run with `pytest tests/integration -v`.

**Exam objectives:** §2.2, §2.3
