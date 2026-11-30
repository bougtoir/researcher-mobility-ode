# Cohort data provenance

The files in this directory are derived from the OpenAlex snapshot (subfield `1702`, Artificial Intelligence, career-start years 2000–2023, extracted on 2026-08-09) using `src/cohort_extraction.py`.

- `raw_sampled_works.json` – a stratified random sample of works used to seed the author cohort.
- `cohort.csv` – author-level cohort (career dates, civilisation grouping, `origin_group`, and state flags used for rate estimation).
- `transition_rates.csv` – transition-rate point estimates computed from `cohort.csv`.

`raw_sampled_works.json` and `cohort.csv` (and the same files under `pi_proxy/`) are author-level derivatives of OpenAlex records and are not redistributed in the public repository; `reproduce.sh` re-extracts them from the OpenAlex API when they are absent. `transition_rates.csv` and `author_origin_overrides.csv` are included.

`cohort_summary.csv` and `cohort_globals.json` are committed per-macro-region aggregates (author counts, AI/ML work counts, active/hit/PI flags, mean career-start year, abroad counts, and the share of authors with affiliations in more than one macro-region). They contain no author-level rows and let `scripts/build_full_manuscript.py` regenerate the manuscript and Table 1 without `cohort.csv`.

## Manual correction in `cohort.csv`

One author (row 239, `Ignazio Stanganelli`, OpenAlex `A5061353810`) was assigned to `United States` by the automatic `classify_author` majority-vote rule. Inspection of the sampled works and the country-to-civilisation mapping showed that the author's earliest affiliation was in Italy (`IT`), which maps to `Continental Europe`. The `origin_group` cell was therefore corrected to `Continental Europe`.

The correction is also stored in `author_origin_overrides.csv` and applied automatically by `src/cohort_extraction.py`, so the same corrected cohort is produced when the extraction script is re-run.
