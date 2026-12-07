# Virginia (VA): data quality report

Generated from the published files in this folder. Overall result: **all checks passed**.

## Summary

- State FIPS code: 51
- Emergency-department regions (CDC health service areas): 23
- Wastewater sampling sites: 48 (with COVID-19 data: 48; influenza A: 37; RSV: 37)
- Source releases cited by the latest values (each row cites the release that first published its current value): hospital admissions 2025-04-04 to 2026-12-04 (96 releases); ED visits 2025-08-15 to 2026-12-02 (56 releases); wastewater 2026-08-07 to 2026-12-04 (18 releases)

## Files

| File | Rows | Columns | Size (MB) |
|---|---|---|---|
| `va_long_latest_2020.csv` | 189 | 15 | 0.0 |
| `va_long_latest_2021.csv` | 468 | 15 | 0.1 |
| `va_long_latest_2022.csv` | 9,535 | 15 | 2.4 |
| `va_long_latest_2023.csv` | 26,621 | 15 | 7.0 |
| `va_long_latest_2024.csv` | 31,391 | 15 | 8.0 |
| `va_long_latest_2025.csv` | 26,000 | 15 | 6.8 |
| `va_long_latest_2026.csv` | 22,239 | 15 | 5.9 |
| `va_nhsn_wide.csv` | 330 | 24 | 0.1 |
| `va_nssp_wide.csv` | 5,232 | 30 | 2.3 |
| `va_nwss_wide.csv` | 8,601 | 24 | 2.0 |
| `va_all_sources_wide.csv` | 330 | 1,349 | 3.2 |
| `va_census_context.csv` | 24 | 6 | 0.0 |

## Coverage

A week counts as "with data" when the primary measure (weekly admissions, ED visit percent, or wastewater activity level) has a value, including values flagged low-coverage or anomalous.

| Source | Pathogen | Regions or sites with data | First week with data | Last week with data |
|---|---|---|---|---|
| Hospital admissions (NHSN) | covid | 1 | 2020-08-08 | 2026-11-28 |
| Hospital admissions (NHSN) | influenza | 1 | 2020-10-17 | 2026-11-28 |
| Hospital admissions (NHSN) | rsv | 1 | 2024-08-10 | 2026-11-28 |
| Emergency department visits (NSSP) | covid | 20 | 2022-10-01 | 2026-11-28 |
| Emergency department visits (NSSP) | influenza | 20 | 2022-10-01 | 2026-11-28 |
| Emergency department visits (NSSP) | rsv | 20 | 2022-10-01 | 2026-11-28 |
| Emergency department visits (NSSP) | combined | 20 | 2022-10-01 | 2024-09-28 |
| Wastewater (NWSS) | covid | 48 | 2022-01-01 | 2026-11-28 |
| Wastewater (NWSS) | influenza | 37 | 2022-12-17 | 2026-11-28 |
| Wastewater (NWSS) | rsv | 37 | 2022-12-17 | 2026-11-28 |

## Reliability flags

Number of rows in `va_long_latest_<year>.csv` (all years) by source, measure, and `observation_state` (see `DATA_DICTIONARY.md`).

| Source | Measure | observed_valid | observed_zero | observed_low_coverage | flagged_anomalous | incidental_missing | structural_absent |
|---|---|---|---|---|---|---|---|
| NHSN | coverage_status | 709 | 0 | 72 | 0 | 0 | 209 |
| NHSN | hospital_admission_count | 708 | 12 | 0 | 51 | 10 | 209 |
| NHSN | hospital_reporting_count | 771 | 10 | 0 | 0 | 0 | 209 |
| NSSP | ed_trend_category | 12,862 | 0 | 2,834 | 0 | 0 | 0 |
| NSSP | ed_visit_percent | 13,278 | 1,902 | 0 | 0 | 5,748 | 0 |
| NSSP | ed_visit_percent_smoothed | 13,279 | 186 | 0 | 1,715 | 5,748 | 0 |
| NSSP | participation_status | 0 | 0 | 5,014 | 0 | 0 | 0 |
| NWSS | participation_status | 12,885 | 0 | 4,084 | 0 | 0 | 0 |
| NWSS | wastewater_activity_category | 14,847 | 0 | 0 | 2,122 | 0 | 0 |
| NWSS | wastewater_activity_level | 14,847 | 0 | 0 | 2,122 | 0 | 0 |

Thresholds behind `observed_low_coverage` and `flagged_anomalous` for this state (method in `METHODS.md`):

| Rule | Value used for VA |
|---|---|
| Hospital admissions: `coverage_status = reduced_participation` when fewer reporting hospitals than | 72 |
| Hospital admissions: `flagged_anomalous` when week-over-week change is at least | 75% |
| ED visits: smoothed percent `flagged_anomalous` when week-over-week change is at least | 34% |
| Wastewater: `reduced_participation` when a site's reporting coverage ratio is below (COVID-19) | 0.32 |
| Wastewater: same, influenza A | 0.51 |
| Wastewater: same, RSV | 0.42 |

Census margin-of-error variables carrying the Census Bureau's negative placeholder code instead of a real value: `total_population_moe`.

## Revision history (`va_long_all_versions*.csv.gz`)

Location: GitHub Release assets, not stored in the repository. `metadata/release_assets.csv` lists this state's files in order, with download links and checksums: one `full` file, then one `increment` per later release holding only the source snapshots first published in it. Concatenating them in that order, keeping only the first header line, gives the complete table described here.

Every published version of every value, one row per (source, week, region, pathogen, measure, source snapshot): 4,491,743 rows covering 116,443 distinct values. Of those, 32,559 (28.0%) took more than one distinct value across snapshots, i.e. were revised after first publication.

| Source | Snapshots | Earliest snapshot | Latest snapshot | Rows |
|---|---|---|---|---|
| NHSN | 132 | 2025-04-04 | 2026-12-04 | 349,920 |
| NSSP | 61 | 2025-08-15 | 2026-12-02 | 3,266,060 |
| NWSS | 18 | 2026-08-07 | 2026-12-04 | 875,763 |

## Consistency checks

| Check | Result | Detail |
|---|---|---|
| `va_long_latest_<year>.csv`: each file holds only weeks ending in its year | PASS | 7 files (2020, 2021, 2022, 2023, 2024, 2025, 2026); 0 rows in the wrong file |
| Long table: one row per (source, week, region type, region, pathogen, measure) | PASS | 0 duplicate keys |
| `va_nhsn_wide.csv` matches the long table | PASS | 2,970 cells; missing 0, unexpected 0, differing 0 |
| `va_nssp_wide.csv` matches the long table | PASS | 62,566 cells; missing 0, unexpected 0, differing 0 |
| `va_nwss_wide.csv` matches the long table | PASS | 50,907 cells; missing 0, unexpected 0, differing 0 |
| `va_all_sources_wide.csv` matches the long table | PASS | 116,443 cells; missing 0, unexpected 0, differing 0 |
| `va_all_sources_wide.csv` census columns match `va_census_context.csv` | PASS | 24 columns, constant across all weeks |
| All-sources table has one row per week, weekly with no gaps, covering every week in the long table | PASS | 330 weeks, 2020-08-08 to 2026-11-28 |
| Revision history: one row per (key, source snapshot) | PASS | 0 duplicates |
| Every latest-table row appears, with the same value, in the revision history | PASS | 0 missing, 0 differing |
