# Pennsylvania (PA): data quality report

Generated from the published files in this folder. Overall result: **all checks passed**.

## Summary

- State FIPS code: 42
- Emergency-department regions (CDC health service areas): 26
- Wastewater sampling sites: 50 (with COVID-19 data: 50; influenza A: 42; RSV: 35)
- Source releases cited by the latest values (each row cites the release that first published its current value): hospital admissions 2025-04-04 to 2026-12-04 (93 releases); ED visits 2025-08-15 to 2026-12-02 (56 releases); wastewater 2026-08-07 to 2026-12-04 (18 releases)

## Files

| File | Rows | Columns | Size (MB) |
|---|---|---|---|
| `pa_long_latest_2020.csv` | 189 | 15 | 0.0 |
| `pa_long_latest_2021.csv` | 468 | 15 | 0.1 |
| `pa_long_latest_2022.csv` | 7,636 | 15 | 1.8 |
| `pa_long_latest_2023.csv` | 24,122 | 15 | 5.7 |
| `pa_long_latest_2024.csv` | 26,771 | 15 | 6.3 |
| `pa_long_latest_2025.csv` | 31,076 | 15 | 7.3 |
| `pa_long_latest_2026.csv` | 30,306 | 15 | 7.1 |
| `pa_nhsn_wide.csv` | 330 | 24 | 0.1 |
| `pa_nssp_wide.csv` | 5,886 | 30 | 2.4 |
| `pa_nwss_wide.csv` | 8,219 | 24 | 1.9 |
| `pa_all_sources_wide.csv` | 330 | 1,451 | 3.5 |
| `pa_census_context.csv` | 24 | 6 | 0.0 |

## Coverage

A week counts as "with data" when the primary measure (weekly admissions, ED visit percent, or wastewater activity level) has a value, including values flagged low-coverage or anomalous.

| Source | Pathogen | Regions or sites with data | First week with data | Last week with data |
|---|---|---|---|---|
| Hospital admissions (NHSN) | covid | 1 | 2020-08-08 | 2026-11-28 |
| Hospital admissions (NHSN) | influenza | 1 | 2020-10-17 | 2026-11-28 |
| Hospital admissions (NHSN) | rsv | 1 | 2024-08-10 | 2026-11-28 |
| Emergency department visits (NSSP) | covid | 1 | 2022-10-01 | 2026-11-28 |
| Emergency department visits (NSSP) | influenza | 1 | 2022-10-01 | 2026-11-28 |
| Emergency department visits (NSSP) | rsv | 1 | 2022-10-01 | 2026-11-28 |
| Emergency department visits (NSSP) | combined | 25 | 2022-10-01 | 2024-09-28 |
| Wastewater (NWSS) | covid | 50 | 2022-02-05 | 2026-11-28 |
| Wastewater (NWSS) | influenza | 42 | 2022-08-06 | 2026-11-28 |
| Wastewater (NWSS) | rsv | 35 | 2022-08-06 | 2026-11-28 |

## Reliability flags

Number of rows in `pa_long_latest_<year>.csv` (all years) by source, measure, and `observation_state` (see `DATA_DICTIONARY.md`).

| Source | Measure | observed_valid | observed_zero | observed_low_coverage | flagged_anomalous | incidental_missing | structural_absent |
|---|---|---|---|---|---|---|---|
| NHSN | coverage_status | 708 | 0 | 73 | 0 | 0 | 209 |
| NHSN | hospital_admission_count | 713 | 8 | 0 | 50 | 10 | 209 |
| NHSN | hospital_reporting_count | 771 | 10 | 0 | 0 | 0 | 209 |
| NSSP | ed_trend_category | 654 | 0 | 17,004 | 0 | 0 | 0 |
| NSSP | ed_visit_percent | 3,322 | 62 | 0 | 0 | 20,160 | 0 |
| NSSP | ed_visit_percent_smoothed | 3,015 | 17 | 0 | 352 | 20,160 | 0 |
| NSSP | participation_status | 3,924 | 0 | 1,744 | 0 | 0 | 0 |
| NWSS | participation_status | 13,078 | 0 | 2,650 | 0 | 0 | 0 |
| NWSS | wastewater_activity_category | 14,695 | 0 | 0 | 1,033 | 0 | 0 |
| NWSS | wastewater_activity_level | 14,694 | 1 | 0 | 1,033 | 0 | 0 |

Thresholds behind `observed_low_coverage` and `flagged_anomalous` for this state (method in `METHODS.md`):

| Rule | Value used for PA |
|---|---|
| Hospital admissions: `coverage_status = reduced_participation` when fewer reporting hospitals than | 150 |
| Hospital admissions: `flagged_anomalous` when week-over-week change is at least | 60% |
| ED visits: smoothed percent `flagged_anomalous` when week-over-week change is at least | 29% |
| Wastewater: `reduced_participation` when a site's reporting coverage ratio is below (COVID-19) | 0.74 |
| Wastewater: same, influenza A | 0.78 |
| Wastewater: same, RSV | 0.94 |

Census margin-of-error variables carrying the Census Bureau's negative placeholder code instead of a real value: `total_population_moe`.

## Revision history (`pa_long_all_versions*.csv.gz`)

Location: GitHub Release assets, not stored in the repository. `metadata/release_assets.csv` lists this state's files in order, with download links and checksums: one `full` file, then one `increment` per later release holding only the source snapshots first published in it. Concatenating them in that order, keeping only the first header line, gives the complete table described here.

Every published version of every value, one row per (source, week, region, pathogen, measure, source snapshot): 4,826,534 rows covering 120,568 distinct values. Of those, 15,378 (12.8%) took more than one distinct value across snapshots, i.e. were revised after first publication.

| Source | Snapshots | Earliest snapshot | Latest snapshot | Rows |
|---|---|---|---|---|
| NHSN | 132 | 2025-04-04 | 2026-12-04 | 349,920 |
| NSSP | 61 | 2025-08-15 | 2026-12-02 | 3,675,740 |
| NWSS | 18 | 2026-08-07 | 2026-12-04 | 800,874 |

## Consistency checks

| Check | Result | Detail |
|---|---|---|
| `pa_long_latest_<year>.csv`: each file holds only weeks ending in its year | PASS | 7 files (2020, 2021, 2022, 2023, 2024, 2025, 2026); 0 rows in the wrong file |
| Long table: one row per (source, week, region type, region, pathogen, measure) | PASS | 0 duplicate keys |
| `pa_nhsn_wide.csv` matches the long table | PASS | 2,970 cells; missing 0, unexpected 0, differing 0 |
| `pa_nssp_wide.csv` matches the long table | PASS | 70,414 cells; missing 0, unexpected 0, differing 0 |
| `pa_nwss_wide.csv` matches the long table | PASS | 47,184 cells; missing 0, unexpected 0, differing 0 |
| `pa_all_sources_wide.csv` matches the long table | PASS | 120,568 cells; missing 0, unexpected 0, differing 0 |
| `pa_all_sources_wide.csv` census columns match `pa_census_context.csv` | PASS | 24 columns, constant across all weeks |
| All-sources table has one row per week, weekly with no gaps, covering every week in the long table | PASS | 330 weeks, 2020-08-08 to 2026-11-28 |
| Revision history: one row per (key, source snapshot) | PASS | 0 duplicates |
| Every latest-table row appears, with the same value, in the revision history | PASS | 0 missing, 0 differing |
