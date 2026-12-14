# Wyoming (WY): data quality report

Generated from the published files in this folder. Overall result: **all checks passed**.

## Summary

- State FIPS code: 56
- Emergency-department regions (CDC health service areas): 13
- Wastewater sampling sites: 8 (with COVID-19 data: 8; influenza A: 8; RSV: 5)
- Source releases cited by the latest values (each row cites the release that first published its current value): hospital admissions 2025-04-04 to 2026-12-09 (98 releases); ED visits 2025-08-15 to 2026-12-09 (57 releases); wastewater 2026-08-07 to 2026-12-11 (19 releases)

## Files

| File | Rows | Columns | Size (MB) |
|---|---|---|---|
| `wy_long_latest_2020.csv` | 189 | 15 | 0.0 |
| `wy_long_latest_2021.csv` | 468 | 15 | 0.1 |
| `wy_long_latest_2022.csv` | 3,010 | 15 | 0.7 |
| `wy_long_latest_2023.csv` | 9,824 | 15 | 2.2 |
| `wy_long_latest_2024.csv` | 11,483 | 15 | 2.6 |
| `wy_long_latest_2025.csv` | 11,720 | 15 | 2.6 |
| `wy_long_latest_2026.csv` | 11,042 | 15 | 2.5 |
| `wy_nhsn_wide.csv` | 331 | 24 | 0.1 |
| `wy_nssp_wide.csv` | 3,066 | 30 | 1.1 |
| `wy_nwss_wide.csv` | 1,349 | 24 | 0.3 |
| `wy_all_sources_wide.csv` | 331 | 503 | 1.3 |
| `wy_census_context.csv` | 24 | 6 | 0.0 |

## Coverage

A week counts as "with data" when the primary measure (weekly admissions, ED visit percent, or wastewater activity level) has a value, including values flagged low-coverage or anomalous.

| Source | Pathogen | Regions or sites with data | First week with data | Last week with data |
|---|---|---|---|---|
| Hospital admissions (NHSN) | covid | 1 | 2020-08-08 | 2026-12-05 |
| Hospital admissions (NHSN) | influenza | 1 | 2020-10-17 | 2026-12-05 |
| Hospital admissions (NHSN) | rsv | 1 | 2024-08-10 | 2026-12-05 |
| Emergency department visits (NSSP) | covid | 14 | 2022-10-01 | 2026-12-05 |
| Emergency department visits (NSSP) | influenza | 14 | 2022-10-01 | 2026-12-05 |
| Emergency department visits (NSSP) | rsv | 14 | 2022-10-01 | 2026-12-05 |
| Emergency department visits (NSSP) | combined | 11 | 2022-10-01 | 2024-09-28 |
| Wastewater (NWSS) | covid | 8 | 2022-07-16 | 2026-12-05 |
| Wastewater (NWSS) | influenza | 8 | 2023-08-12 | 2026-12-05 |
| Wastewater (NWSS) | rsv | 5 | 2023-10-07 | 2026-12-05 |

## Reliability flags

Number of rows in `wy_long_latest_<year>.csv` (all years) by source, measure, and `observation_state` (see `DATA_DICTIONARY.md`).

| Source | Measure | observed_valid | observed_zero | observed_low_coverage | flagged_anomalous | incidental_missing | structural_absent |
|---|---|---|---|---|---|---|---|
| NHSN | coverage_status | 717 | 0 | 67 | 0 | 0 | 209 |
| NHSN | hospital_admission_count | 578 | 159 | 0 | 37 | 10 | 209 |
| NHSN | hospital_reporting_count | 774 | 10 | 0 | 0 | 0 | 209 |
| NSSP | ed_trend_category | 5,475 | 0 | 3,723 | 0 | 0 | 0 |
| NSSP | ed_visit_percent | 4,949 | 5,394 | 0 | 0 | 1,921 | 0 |
| NSSP | ed_visit_percent_smoothed | 5,649 | 170 | 0 | 800 | 5,645 | 0 |
| NSSP | participation_status | 2,628 | 0 | 219 | 0 | 0 | 0 |
| NWSS | participation_status | 1,756 | 0 | 972 | 0 | 0 | 0 |
| NWSS | wastewater_activity_category | 2,283 | 0 | 0 | 445 | 0 | 0 |
| NWSS | wastewater_activity_level | 2,283 | 0 | 0 | 445 | 0 | 0 |

Thresholds behind `observed_low_coverage` and `flagged_anomalous` for this state (method in `METHODS.md`):

| Rule | Value used for WY |
|---|---|
| Hospital admissions: `coverage_status = reduced_participation` when fewer reporting hospitals than | 21 |
| Hospital admissions: `flagged_anomalous` when week-over-week change is at least | 160% |
| ED visits: smoothed percent `flagged_anomalous` when week-over-week change is at least | 33% |
| Wastewater: `reduced_participation` when a site's reporting coverage ratio is below (COVID-19) | 0.93 |
| Wastewater: same, influenza A | 0.97 |
| Wastewater: same, RSV | 0.75 |

Census margin-of-error variables carrying the Census Bureau's negative placeholder code instead of a real value: `total_population_moe`.

## Revision history (`wy_long_all_versions*.csv.gz`)

Location: GitHub Release assets, not stored in the repository. `metadata/release_assets.csv` lists this state's files in order, with download links and checksums: one `full` file, then one `increment` per later release holding only the source snapshots first published in it. Concatenating them in that order, keeping only the first header line, gives the complete table described here.

Every published version of every value, one row per (source, week, region, pathogen, measure, source snapshot): 2,419,554 rows covering 47,736 distinct values. Of those, 17,935 (37.6%) took more than one distinct value across snapshots, i.e. were revised after first publication.

| Source | Snapshots | Earliest snapshot | Latest snapshot | Rows |
|---|---|---|---|---|
| NHSN | 134 | 2025-04-04 | 2026-12-11 | 355,878 |
| NSSP | 62 | 2025-08-15 | 2026-12-09 | 1,937,033 |
| NWSS | 19 | 2026-08-07 | 2026-12-11 | 126,643 |

## Consistency checks

| Check | Result | Detail |
|---|---|---|
| `wy_long_latest_<year>.csv`: each file holds only weeks ending in its year | PASS | 7 files (2020, 2021, 2022, 2023, 2024, 2025, 2026); 0 rows in the wrong file |
| Long table: one row per (source, week, region type, region, pathogen, measure) | PASS | 0 duplicate keys |
| `wy_nhsn_wide.csv` matches the long table | PASS | 2,979 cells; missing 0, unexpected 0, differing 0 |
| `wy_nssp_wide.csv` matches the long table | PASS | 36,573 cells; missing 0, unexpected 0, differing 0 |
| `wy_nwss_wide.csv` matches the long table | PASS | 8,184 cells; missing 0, unexpected 0, differing 0 |
| `wy_all_sources_wide.csv` matches the long table | PASS | 47,736 cells; missing 0, unexpected 0, differing 0 |
| `wy_all_sources_wide.csv` census columns match `wy_census_context.csv` | PASS | 24 columns, constant across all weeks |
| All-sources table has one row per week, weekly with no gaps, covering every week in the long table | PASS | 331 weeks, 2020-08-08 to 2026-12-05 |
| Revision history: one row per (key, source snapshot) | PASS | 0 duplicates |
| Every latest-table row appears, with the same value, in the revision history | PASS | 0 missing, 0 differing |
