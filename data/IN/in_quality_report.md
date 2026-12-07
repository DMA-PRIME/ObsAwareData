# Indiana (IN): data quality report

Generated from the published files in this folder. Overall result: **all checks passed**.

## Summary

- State FIPS code: 18
- Emergency-department regions (CDC health service areas): 29
- Wastewater sampling sites: 36 (with COVID-19 data: 36; influenza A: 31; RSV: 31)
- Source releases cited by the latest values (each row cites the release that first published its current value): hospital admissions 2025-04-04 to 2026-12-04 (106 releases); ED visits 2025-08-15 to 2026-12-02 (56 releases); wastewater 2026-08-07 to 2026-12-04 (18 releases)

## Files

| File | Rows | Columns | Size (MB) |
|---|---|---|---|
| `in_long_latest_2020.csv` | 189 | 15 | 0.0 |
| `in_long_latest_2021.csv` | 468 | 15 | 0.1 |
| `in_long_latest_2022.csv` | 7,768 | 15 | 1.8 |
| `in_long_latest_2023.csv` | 24,056 | 15 | 5.8 |
| `in_long_latest_2024.csv` | 25,802 | 15 | 6.2 |
| `in_long_latest_2025.csv` | 31,688 | 15 | 7.4 |
| `in_long_latest_2026.csv` | 29,175 | 15 | 6.8 |
| `in_nhsn_wide.csv` | 330 | 24 | 0.1 |
| `in_nssp_wide.csv` | 6,540 | 30 | 2.5 |
| `in_nwss_wide.csv` | 5,663 | 24 | 1.4 |
| `in_all_sources_wide.csv` | 330 | 1,349 | 3.2 |
| `in_census_context.csv` | 24 | 6 | 0.0 |

## Coverage

A week counts as "with data" when the primary measure (weekly admissions, ED visit percent, or wastewater activity level) has a value, including values flagged low-coverage or anomalous.

| Source | Pathogen | Regions or sites with data | First week with data | Last week with data |
|---|---|---|---|---|
| Hospital admissions (NHSN) | covid | 1 | 2020-08-08 | 2026-11-28 |
| Hospital admissions (NHSN) | influenza | 1 | 2020-10-24 | 2026-11-28 |
| Hospital admissions (NHSN) | rsv | 1 | 2024-08-10 | 2026-11-28 |
| Emergency department visits (NSSP) | covid | 29 | 2022-10-01 | 2026-11-28 |
| Emergency department visits (NSSP) | influenza | 29 | 2022-10-01 | 2026-11-28 |
| Emergency department visits (NSSP) | rsv | 29 | 2022-10-01 | 2026-11-28 |
| Emergency department visits (NSSP) | combined | 29 | 2022-10-01 | 2024-09-28 |
| Wastewater (NWSS) | covid | 36 | 2022-05-07 | 2026-11-28 |
| Wastewater (NWSS) | influenza | 31 | 2022-08-20 | 2026-11-28 |
| Wastewater (NWSS) | rsv | 31 | 2022-08-20 | 2026-11-28 |

## Reliability flags

Number of rows in `in_long_latest_<year>.csv` (all years) by source, measure, and `observation_state` (see `DATA_DICTIONARY.md`).

| Source | Measure | observed_valid | observed_zero | observed_low_coverage | flagged_anomalous | incidental_missing | structural_absent |
|---|---|---|---|---|---|---|---|
| NHSN | coverage_status | 708 | 0 | 73 | 0 | 0 | 209 |
| NHSN | hospital_admission_count | 700 | 18 | 0 | 52 | 11 | 209 |
| NHSN | hospital_reporting_count | 770 | 11 | 0 | 0 | 0 | 209 |
| NSSP | ed_trend_category | 16,132 | 0 | 3,488 | 0 | 0 | 0 |
| NSSP | ed_visit_percent | 15,500 | 6,511 | 0 | 0 | 4,149 | 0 |
| NSSP | ed_visit_percent_smoothed | 17,483 | 514 | 0 | 2,165 | 5,998 | 0 |
| NSSP | participation_status | 1,744 | 0 | 4,578 | 0 | 0 | 0 |
| NWSS | participation_status | 11,107 | 0 | 1,531 | 0 | 0 | 0 |
| NWSS | wastewater_activity_category | 10,641 | 0 | 0 | 1,997 | 0 | 0 |
| NWSS | wastewater_activity_level | 10,641 | 0 | 0 | 1,997 | 0 | 0 |

Thresholds behind `observed_low_coverage` and `flagged_anomalous` for this state (method in `METHODS.md`):

| Rule | Value used for IN |
|---|---|
| Hospital admissions: `coverage_status = reduced_participation` when fewer reporting hospitals than | 100 |
| Hospital admissions: `flagged_anomalous` when week-over-week change is at least | 87% |
| ED visits: smoothed percent `flagged_anomalous` when week-over-week change is at least | 40% |
| Wastewater: `reduced_participation` when a site's reporting coverage ratio is below (COVID-19) | 0.74 |
| Wastewater: same, influenza A | 0.92 |
| Wastewater: same, RSV | 0.88 |

Census margin-of-error variables carrying the Census Bureau's negative placeholder code instead of a real value: `total_population_moe`.

## Revision history (`in_long_all_versions*.csv.gz`)

Location: GitHub Release assets, not stored in the repository. `metadata/release_assets.csv` lists this state's files in order, with download links and checksums: one `full` file, then one `increment` per later release holding only the source snapshots first published in it. Concatenating them in that order, keeping only the first header line, gives the complete table described here.

Every published version of every value, one row per (source, week, region, pathogen, measure, source snapshot): 5,081,088 rows covering 119,146 distinct values. Of those, 32,978 (27.7%) took more than one distinct value across snapshots, i.e. were revised after first publication.

| Source | Snapshots | Earliest snapshot | Latest snapshot | Rows |
|---|---|---|---|---|
| NHSN | 132 | 2025-04-04 | 2026-12-04 | 349,920 |
| NSSP | 61 | 2025-08-15 | 2026-12-02 | 4,085,420 |
| NWSS | 18 | 2026-08-07 | 2026-12-04 | 645,748 |

## Consistency checks

| Check | Result | Detail |
|---|---|---|
| `in_long_latest_<year>.csv`: each file holds only weeks ending in its year | PASS | 7 files (2020, 2021, 2022, 2023, 2024, 2025, 2026); 0 rows in the wrong file |
| Long table: one row per (source, week, region type, region, pathogen, measure) | PASS | 0 duplicate keys |
| `in_nhsn_wide.csv` matches the long table | PASS | 2,970 cells; missing 0, unexpected 0, differing 0 |
| `in_nssp_wide.csv` matches the long table | PASS | 78,262 cells; missing 0, unexpected 0, differing 0 |
| `in_nwss_wide.csv` matches the long table | PASS | 37,914 cells; missing 0, unexpected 0, differing 0 |
| `in_all_sources_wide.csv` matches the long table | PASS | 119,146 cells; missing 0, unexpected 0, differing 0 |
| `in_all_sources_wide.csv` census columns match `in_census_context.csv` | PASS | 24 columns, constant across all weeks |
| All-sources table has one row per week, weekly with no gaps, covering every week in the long table | PASS | 330 weeks, 2020-08-08 to 2026-11-28 |
| Revision history: one row per (key, source snapshot) | PASS | 0 duplicates |
| Every latest-table row appears, with the same value, in the revision history | PASS | 0 missing, 0 differing |
