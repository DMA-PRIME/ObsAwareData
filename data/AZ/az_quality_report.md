# Arizona (AZ): data quality report

Generated from the published files in this folder. Overall result: **all checks passed**.

## Summary

- State FIPS code: 04
- Emergency-department regions (CDC health service areas): 6
- Wastewater sampling sites: 26 (with COVID-19 data: 26; influenza A: 25; RSV: 24)
- Source releases cited by the latest values (each row cites the release that first published its current value): hospital admissions 2025-04-04 to 2026-12-04 (101 releases); ED visits 2025-08-15 to 2026-12-02 (56 releases); wastewater 2026-08-07 to 2026-12-04 (18 releases)

## Files

| File | Rows | Columns | Size (MB) |
|---|---|---|---|
| `az_long_latest_2020.csv` | 189 | 15 | 0.0 |
| `az_long_latest_2021.csv` | 468 | 15 | 0.1 |
| `az_long_latest_2022.csv` | 2,728 | 15 | 0.6 |
| `az_long_latest_2023.csv` | 6,389 | 15 | 1.4 |
| `az_long_latest_2024.csv` | 9,386 | 15 | 2.1 |
| `az_long_latest_2025.csv` | 12,005 | 15 | 2.6 |
| `az_long_latest_2026.csv` | 11,121 | 15 | 2.5 |
| `az_nhsn_wide.csv` | 330 | 24 | 0.1 |
| `az_nssp_wide.csv` | 1,526 | 30 | 0.6 |
| `az_nwss_wide.csv` | 3,316 | 24 | 0.8 |
| `az_all_sources_wide.csv` | 330 | 659 | 1.3 |
| `az_census_context.csv` | 24 | 6 | 0.0 |

## Coverage

A week counts as "with data" when the primary measure (weekly admissions, ED visit percent, or wastewater activity level) has a value, including values flagged low-coverage or anomalous.

| Source | Pathogen | Regions or sites with data | First week with data | Last week with data |
|---|---|---|---|---|
| Hospital admissions (NHSN) | covid | 1 | 2020-08-08 | 2026-11-28 |
| Hospital admissions (NHSN) | influenza | 1 | 2020-10-03 | 2026-11-28 |
| Hospital admissions (NHSN) | rsv | 1 | 2024-08-10 | 2026-11-28 |
| Emergency department visits (NSSP) | covid | 1 | 2022-10-01 | 2026-11-28 |
| Emergency department visits (NSSP) | influenza | 1 | 2022-10-01 | 2026-11-28 |
| Emergency department visits (NSSP) | rsv | 1 | 2022-10-01 | 2026-11-28 |
| Emergency department visits (NSSP) | combined | 1 | 2022-10-01 | 2024-09-28 |
| Wastewater (NWSS) | covid | 26 | 2022-01-08 | 2026-11-28 |
| Wastewater (NWSS) | influenza | 25 | 2023-10-14 | 2026-11-28 |
| Wastewater (NWSS) | rsv | 24 | 2023-10-14 | 2026-11-28 |

## Reliability flags

Number of rows in `az_long_latest_<year>.csv` (all years) by source, measure, and `observation_state` (see `DATA_DICTIONARY.md`).

| Source | Measure | observed_valid | observed_zero | observed_low_coverage | flagged_anomalous | incidental_missing | structural_absent |
|---|---|---|---|---|---|---|---|
| NHSN | coverage_status | 707 | 0 | 74 | 0 | 0 | 209 |
| NHSN | hospital_admission_count | 703 | 17 | 0 | 53 | 8 | 209 |
| NHSN | hospital_reporting_count | 773 | 8 | 0 | 0 | 0 | 209 |
| NSSP | ed_trend_category | 654 | 0 | 3,924 | 0 | 0 | 0 |
| NSSP | ed_visit_percent | 742 | 17 | 0 | 0 | 5,345 | 0 |
| NSSP | ed_visit_percent_smoothed | 661 | 14 | 0 | 84 | 5,345 | 0 |
| NSSP | participation_status | 1,090 | 0 | 218 | 0 | 0 | 0 |
| NWSS | participation_status | 5,428 | 0 | 1,646 | 0 | 0 | 0 |
| NWSS | wastewater_activity_category | 6,601 | 0 | 0 | 473 | 0 | 0 |
| NWSS | wastewater_activity_level | 6,601 | 0 | 0 | 473 | 0 | 0 |

Thresholds behind `observed_low_coverage` and `flagged_anomalous` for this state (method in `METHODS.md`):

| Rule | Value used for AZ |
|---|---|
| Hospital admissions: `coverage_status = reduced_participation` when fewer reporting hospitals than | 61 |
| Hospital admissions: `flagged_anomalous` when week-over-week change is at least | 100% |
| ED visits: smoothed percent `flagged_anomalous` when week-over-week change is at least | 32% |
| Wastewater: `reduced_participation` when a site's reporting coverage ratio is below (COVID-19) | 0.92 |
| Wastewater: same, influenza A | 0.94 |
| Wastewater: same, RSV | 0.08 |

Census margin-of-error variables carrying the Census Bureau's negative placeholder code instead of a real value: `total_population_moe`.

## Revision history (`az_long_all_versions*.csv.gz`)

Location: GitHub Release assets, not stored in the repository. `metadata/release_assets.csv` lists this state's files in order, with download links and checksums: one `full` file, then one `increment` per later release holding only the source snapshots first published in it. Concatenating them in that order, keeping only the first header line, gives the complete table described here.

Every published version of every value, one row per (source, week, region, pathogen, measure, source snapshot): 1,652,029 rows covering 42,286 distinct values. Of those, 7,453 (17.6%) took more than one distinct value across snapshots, i.e. were revised after first publication.

| Source | Snapshots | Earliest snapshot | Latest snapshot | Rows |
|---|---|---|---|---|
| NHSN | 132 | 2025-04-04 | 2026-12-04 | 349,920 |
| NSSP | 61 | 2025-08-15 | 2026-12-02 | 944,540 |
| NWSS | 18 | 2026-08-07 | 2026-12-04 | 357,569 |

## Consistency checks

| Check | Result | Detail |
|---|---|---|
| `az_long_latest_<year>.csv`: each file holds only weeks ending in its year | PASS | 7 files (2020, 2021, 2022, 2023, 2024, 2025, 2026); 0 rows in the wrong file |
| Long table: one row per (source, week, region type, region, pathogen, measure) | PASS | 0 duplicate keys |
| `az_nhsn_wide.csv` matches the long table | PASS | 2,970 cells; missing 0, unexpected 0, differing 0 |
| `az_nssp_wide.csv` matches the long table | PASS | 18,094 cells; missing 0, unexpected 0, differing 0 |
| `az_nwss_wide.csv` matches the long table | PASS | 21,222 cells; missing 0, unexpected 0, differing 0 |
| `az_all_sources_wide.csv` matches the long table | PASS | 42,286 cells; missing 0, unexpected 0, differing 0 |
| `az_all_sources_wide.csv` census columns match `az_census_context.csv` | PASS | 24 columns, constant across all weeks |
| All-sources table has one row per week, weekly with no gaps, covering every week in the long table | PASS | 330 weeks, 2020-08-08 to 2026-11-28 |
| Revision history: one row per (key, source snapshot) | PASS | 0 duplicates |
| Every latest-table row appears, with the same value, in the revision history | PASS | 0 missing, 0 differing |
