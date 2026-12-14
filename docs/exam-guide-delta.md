# Exam Guide Delta Tracker

Tracks changes Google makes to the published PDE v4.2 guide over the life
of this repo, so `exam-guide-map.md` doesn't silently drift out of date.

| Date checked | Change observed | Action taken |
|---|---|---|
| 2026-08-16 | Baseline capture of v4.2 guide (full text fetched; sub-objectives mapped in `exam-guide-map.md`) | Initial `exam-guide-map.md` written |
| 2026-09-24 | Old guide URL (`/certification/guides/data-engineer`) now returns 404; the guide is a PDF linked from `/learn/certification/data-engineer`. PDF is still titled v4.2, with the same 5 sections, weights and sub-objective numbering. The certification page now says the exam "will soon be updated to reflect recent branding changes" (product renames). | Map source link updated. Sub-objective text rewritten as own-words shorthand (the official wording stays at the source). Added ✅/🟡/⬜ evidence statuses. Watch for the branding update and re-check product names when it lands. |
| 2026-12-14 | Certification page no longer shows the "will soon be updated to reflect recent branding changes" notice. Full text of the standard guide PDF (same URL, still v4.2) re-read and compared line by line with the 2026-08-16 baseline: same 5 sections, same weights (~22 / ~25 / ~20 / ~15 / ~18 %), same 19 sub-objectives, same product lists (Datastream in §1.4, Kafka in §2.2, Dataplex Catalog in §3.4). §4.3 reads "BigQuery sharing (Analytics Hub)": Google renamed the product (its docs say "BigQuery sharing (formerly Analytics Hub)"); the baseline only noted "Analytics Hub", so whether the guide wording changed is unknown. New: a separate **renewal** exam guide, a subset of the same objectives (1.1–1.3, 2.1–2.3, 3.1, 3.3, 3.4, 4.1–4.3, 5.2–5.4) weighted ~25 / ~10 / ~25 / ~25 / ~15 %. | Map §4.3 and README now say "BigQuery sharing (formerly Analytics Hub)". No coverage change: the renewal exam only matters when the owner renews, and every objective in it is already in the map. |

Re-check the guide URL periodically (recommended: at the start of any
session doing exam-alignment work); append a row on any structural change
(new sub-objective, reworded objective, changed weighting, renamed
product — e.g. "Data Catalog" → "Dataplex Catalog" already reflected in
this guide's §3.4).
