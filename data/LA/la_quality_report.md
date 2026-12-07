# Louisiana (LA): data quality report

Generated from the published files in this folder. Overall result: **all checks passed**.

## Summary

- State FIPS code: 22
- Emergency-department regions (CDC health service areas): 17
- Wastewater sampling sites: 59 (with COVID-19 data: 59; influenza A: 28; RSV: 8)
- Source releases cited by the latest values (each row cites the release that first published its current value): hospital admissions 2025-04-04 to 2026-12-04 (102 releases); ED visits 2025-08-15 to 2026-12-02 (56 releases); wastewater 2026-08-07 to 2026-12-04 (18 releases)

## Files

| File | Rows | Columns | Size (MB) |
|---|---|---|---|
| `la_long_latest_2020.csv` | 189 | 15 | 0.0 |
| `la_long_latest_2021.csv` | 468 | 15 | 0.1 |
| `la_long_latest_2022.csv` | 4,678 | 15 | 1.1 |
| `la_long_latest_2023.csv` | 14,666 | 15 | 3.7 |
| `la_long_latest_2024.csv` | 21,404 | 15 | 5.2 |
| `la_long_latest_2025.csv` | 15,275 | 15 | 3.8 |
| `la_long_latest_2026.csv` | 11,589 | 15 | 3.0 |
| `la_nhsn_wide.csv` | 330 | 24 | 0.1 |
| `la_nssp_wide.csv` | 3,924 | 30 | 1.6 |
| `la_nwss_wide.csv` | 4,252 | 24 | 0.8 |
| `la_all_sources_wide.csv` | 330 | 1,043 | 1.9 |
| `la_census_context.csv` | 24 | 6 | 0.0 |

## Coverage

A week counts as "with data" when the primary measure (weekly admissions, ED visit percent, or wastewater activity level) has a value, including values flagged low-coverage or anomalous.

| Source | Pathogen | Regions or sites with data | First week with data | Last week with data |
|---|---|---|---|---|
| Hospital admissions (NHSN) | covid | 1 | 2020-08-08 | 2026-11-28 |
| Hospital admissions (NHSN) | influenza | 1 | 2020-10-17 | 2026-11-28 |
| Hospital admissions (NHSN) | rsv | 1 | 2024-08-10 | 2026-11-28 |
| Emergency department visits (NSSP) | covid | 17 | 2022-10-01 | 2026-11-28 |
| Emergency department visits (NSSP) | influenza | 17 | 2022-10-01 | 2026-11-28 |
| Emergency department visits (NSSP) | rsv | 17 | 2022-10-01 | 2026-11-28 |
| Emergency department visits (NSSP) | combined | 17 | 2022-10-01 | 2024-09-28 |
| Wastewater (NWSS) | covid | 59 | 2022-05-14 | 2026-11-28 |
| Wastewater (NWSS) | influenza | 28 | 2023-12-02 | 2026-11-28 |
| Wastewater (NWSS) | rsv | 8 | 2023-12-02 | 2026-11-28 |

## Reliability flags

Number of rows in `la_long_latest_<year>.csv` (all years) by source, measure, and `observation_state` (see `DATA_DICTIONARY.md`).

| Source | Measure | observed_valid | observed_zero | observed_low_coverage | flagged_anomalous | incidental_missing | structural_absent |
|---|---|---|---|---|---|---|---|
| NHSN | coverage_status | 709 | 0 | 72 | 0 | 0 | 209 |
| NHSN | hospital_admission_count | 713 | 12 | 0 | 46 | 10 | 209 |
| NHSN | hospital_reporting_count | 771 | 10 | 0 | 0 | 0 | 209 |
| NSSP | ed_trend_category | 10,148 | 0 | 1,624 | 0 | 0 | 0 |
| NSSP | ed_visit_percent | 10,594 | 2,309 | 0 | 0 | 2,793 | 0 |
| NSSP | ed_visit_percent_smoothed | 10,487 | 222 | 0 | 1,540 | 3,447 | 0 |
| NSSP | participation_status | 2,398 | 0 | 1,308 | 0 | 0 | 0 |
| NWSS | participation_status | 4,424 | 0 | 1,719 | 0 | 0 | 0 |
| NWSS | wastewater_activity_category | 5,433 | 0 | 0 | 710 | 0 | 0 |
| NWSS | wastewater_activity_level | 5,433 | 0 | 0 | 710 | 0 | 0 |

Thresholds behind `observed_low_coverage` and `flagged_anomalous` for this state (method in `METHODS.md`):

| Rule | Value used for LA |
|---|---|
| Hospital admissions: `coverage_status = reduced_participation` when fewer reporting hospitals than | 98 |
| Hospital admissions: `flagged_anomalous` when week-over-week change is at least | 89% |
| ED visits: smoothed percent `flagged_anomalous` when week-over-week change is at least | 33% |
| Wastewater: `reduced_participation` when a site's reporting coverage ratio is below (COVID-19) | 0.31 |
| Wastewater: same, influenza A | 0.22 |
| Wastewater: same, RSV | 0.39 |

Census margin-of-error variables carrying the Census Bureau's negative placeholder code instead of a real value: `total_population_moe`.

## Revision history (`la_long_all_versions*.csv.gz`)

Location: GitHub Release assets, not stored in the repository. `metadata/release_assets.csv` lists this state's files in order, with download links and checksums: one `full` file, then one `increment` per later release holding only the source snapshots first published in it. Concatenating them in that order, keeping only the first header line, gives the complete table described here.

Every published version of every value, one row per (source, week, region, pathogen, measure, source snapshot): 3,123,356 rows covering 68,269 distinct values. Of those, 22,625 (33.1%) took more than one distinct value across snapshots, i.e. were revised after first publication.

| Source | Snapshots | Earliest snapshot | Latest snapshot | Rows |
|---|---|---|---|---|
| NHSN | 132 | 2025-04-04 | 2026-12-04 | 349,920 |
| NSSP | 61 | 2025-08-15 | 2026-12-02 | 2,446,700 |
| NWSS | 18 | 2026-08-07 | 2026-12-04 | 326,736 |

## Consistency checks

| Check | Result | Detail |
|---|---|---|
| `la_long_latest_<year>.csv`: each file holds only weeks ending in its year | PASS | 7 files (2020, 2021, 2022, 2023, 2024, 2025, 2026); 0 rows in the wrong file |
| Long table: one row per (source, week, region type, region, pathogen, measure) | PASS | 0 duplicate keys |
| `la_nhsn_wide.csv` matches the long table | PASS | 2,970 cells; missing 0, unexpected 0, differing 0 |
| `la_nssp_wide.csv` matches the long table | PASS | 46,870 cells; missing 0, unexpected 0, differing 0 |
| `la_nwss_wide.csv` matches the long table | PASS | 18,429 cells; missing 0, unexpected 0, differing 0 |
| `la_all_sources_wide.csv` matches the long table | PASS | 68,269 cells; missing 0, unexpected 0, differing 0 |
| `la_all_sources_wide.csv` census columns match `la_census_context.csv` | PASS | 24 columns, constant across all weeks |
| All-sources table has one row per week, weekly with no gaps, covering every week in the long table | PASS | 330 weeks, 2020-08-08 to 2026-11-28 |
| Revision history: one row per (key, source snapshot) | PASS | 0 duplicates |
| Every latest-table row appears, with the same value, in the revision history | PASS | 0 missing, 0 differing |
