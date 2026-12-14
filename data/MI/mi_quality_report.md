# Michigan (MI): data quality report

Generated from the published files in this folder. Overall result: **all checks passed**.

## Summary

- State FIPS code: 26
- Emergency-department regions (CDC health service areas): 25
- Wastewater sampling sites: 72 (with COVID-19 data: 63; influenza A: 55; RSV: 52)
- Source releases cited by the latest values (each row cites the release that first published its current value): hospital admissions 2025-04-04 to 2026-12-11 (94 releases); ED visits 2025-08-15 to 2026-12-09 (57 releases); wastewater 2026-08-07 to 2026-12-11 (19 releases)

## Files

| File | Rows | Columns | Size (MB) |
|---|---|---|---|
| `mi_long_latest_2020.csv` | 189 | 15 | 0.0 |
| `mi_long_latest_2021.csv` | 468 | 15 | 0.1 |
| `mi_long_latest_2022.csv` | 11,338 | 15 | 2.6 |
| `mi_long_latest_2023.csv` | 25,871 | 15 | 6.2 |
| `mi_long_latest_2024.csv` | 31,880 | 15 | 7.5 |
| `mi_long_latest_2025.csv` | 26,237 | 15 | 6.3 |
| `mi_long_latest_2026.csv` | 27,914 | 15 | 6.6 |
| `mi_nhsn_wide.csv` | 331 | 24 | 0.1 |
| `mi_nssp_wide.csv` | 5,694 | 30 | 2.2 |
| `mi_nwss_wide.csv` | 10,318 | 24 | 2.1 |
| `mi_all_sources_wide.csv` | 331 | 1,685 | 3.4 |
| `mi_census_context.csv` | 24 | 6 | 0.0 |

## Coverage

A week counts as "with data" when the primary measure (weekly admissions, ED visit percent, or wastewater activity level) has a value, including values flagged low-coverage or anomalous.

| Source | Pathogen | Regions or sites with data | First week with data | Last week with data |
|---|---|---|---|---|
| Hospital admissions (NHSN) | covid | 1 | 2020-08-08 | 2026-12-05 |
| Hospital admissions (NHSN) | influenza | 1 | 2020-08-08 | 2026-12-05 |
| Hospital admissions (NHSN) | rsv | 1 | 2024-08-10 | 2026-12-05 |
| Emergency department visits (NSSP) | covid | 24 | 2022-10-01 | 2026-12-05 |
| Emergency department visits (NSSP) | influenza | 24 | 2022-10-01 | 2026-12-05 |
| Emergency department visits (NSSP) | rsv | 24 | 2022-10-01 | 2026-12-05 |
| Emergency department visits (NSSP) | combined | 24 | 2022-10-01 | 2024-09-28 |
| Wastewater (NWSS) | covid | 63 | 2022-01-01 | 2026-12-05 |
| Wastewater (NWSS) | influenza | 55 | 2022-04-23 | 2026-12-05 |
| Wastewater (NWSS) | rsv | 52 | 2022-04-23 | 2026-12-05 |

## Reliability flags

Number of rows in `mi_long_latest_<year>.csv` (all years) by source, measure, and `observation_state` (see `DATA_DICTIONARY.md`).

| Source | Measure | observed_valid | observed_zero | observed_low_coverage | flagged_anomalous | incidental_missing | structural_absent |
|---|---|---|---|---|---|---|---|
| NHSN | coverage_status | 700 | 0 | 84 | 0 | 0 | 209 |
| NHSN | hospital_admission_count | 699 | 36 | 0 | 49 | 0 | 209 |
| NHSN | hospital_reporting_count | 784 | 0 | 0 | 0 | 0 | 209 |
| NSSP | ed_trend_category | 15,549 | 0 | 1,533 | 0 | 0 | 0 |
| NSSP | ed_visit_percent | 14,387 | 3,901 | 0 | 0 | 4,488 | 0 |
| NSSP | ed_visit_percent_smoothed | 14,990 | 856 | 0 | 2,004 | 4,926 | 0 |
| NSSP | participation_status | 3,504 | 0 | 1,971 | 0 | 0 | 0 |
| NWSS | participation_status | 15,385 | 0 | 2,218 | 0 | 0 | 0 |
| NWSS | wastewater_activity_category | 15,137 | 0 | 0 | 2,466 | 0 | 0 |
| NWSS | wastewater_activity_level | 15,137 | 0 | 0 | 2,466 | 0 | 0 |

Thresholds behind `observed_low_coverage` and `flagged_anomalous` for this state (method in `METHODS.md`):

| Rule | Value used for MI |
|---|---|
| Hospital admissions: `coverage_status = reduced_participation` when fewer reporting hospitals than | 121 |
| Hospital admissions: `flagged_anomalous` when week-over-week change is at least | 100% |
| ED visits: smoothed percent `flagged_anomalous` when week-over-week change is at least | 40% |
| Wastewater: `reduced_participation` when a site's reporting coverage ratio is below (COVID-19) | 0.57 |
| Wastewater: same, influenza A | 0.19 |
| Wastewater: same, RSV | 0.33 |

Census margin-of-error variables carrying the Census Bureau's negative placeholder code instead of a real value: `total_population_moe`.

## Revision history (`mi_long_all_versions*.csv.gz`)

Location: GitHub Release assets, not stored in the repository. `metadata/release_assets.csv` lists this state's files in order, with download links and checksums: one `full` file, then one `increment` per later release holding only the source snapshots first published in it. Concatenating them in that order, keeping only the first header line, gives the complete table described here.

Every published version of every value, one row per (source, week, region, pathogen, measure, source snapshot): 4,910,516 rows covering 123,897 distinct values. Of those, 44,170 (35.7%) took more than one distinct value across snapshots, i.e. were revised after first publication.

| Source | Snapshots | Earliest snapshot | Latest snapshot | Rows |
|---|---|---|---|---|
| NHSN | 134 | 2025-04-04 | 2026-12-11 | 355,878 |
| NSSP | 62 | 2025-08-15 | 2026-12-09 | 3,607,289 |
| NWSS | 19 | 2026-08-07 | 2026-12-11 | 947,349 |

## Consistency checks

| Check | Result | Detail |
|---|---|---|
| `mi_long_latest_<year>.csv`: each file holds only weeks ending in its year | PASS | 7 files (2020, 2021, 2022, 2023, 2024, 2025, 2026); 0 rows in the wrong file |
| Long table: one row per (source, week, region type, region, pathogen, measure) | PASS | 0 duplicate keys |
| `mi_nhsn_wide.csv` matches the long table | PASS | 2,979 cells; missing 0, unexpected 0, differing 0 |
| `mi_nssp_wide.csv` matches the long table | PASS | 68,109 cells; missing 0, unexpected 0, differing 0 |
| `mi_nwss_wide.csv` matches the long table | PASS | 52,809 cells; missing 0, unexpected 0, differing 0 |
| `mi_all_sources_wide.csv` matches the long table | PASS | 123,897 cells; missing 0, unexpected 0, differing 0 |
| `mi_all_sources_wide.csv` census columns match `mi_census_context.csv` | PASS | 24 columns, constant across all weeks |
| All-sources table has one row per week, weekly with no gaps, covering every week in the long table | PASS | 331 weeks, 2020-08-08 to 2026-12-05 |
| Revision history: one row per (key, source snapshot) | PASS | 0 duplicates |
| Every latest-table row appears, with the same value, in the revision history | PASS | 0 missing, 0 differing |
