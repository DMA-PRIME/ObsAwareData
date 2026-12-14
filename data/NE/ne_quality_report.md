# Nebraska (NE): data quality report

Generated from the published files in this folder. Overall result: **all checks passed**.

## Summary

- State FIPS code: 31
- Emergency-department regions (CDC health service areas): 25
- Wastewater sampling sites: 22 (with COVID-19 data: 22; influenza A: 19; RSV: 19)
- Source releases cited by the latest values (each row cites the release that first published its current value): hospital admissions 2025-04-04 to 2026-12-11 (107 releases); ED visits 2025-08-15 to 2026-12-09 (57 releases); wastewater 2026-08-07 to 2026-12-11 (19 releases)

## Files

| File | Rows | Columns | Size (MB) |
|---|---|---|---|
| `ne_long_latest_2020.csv` | 189 | 15 | 0.0 |
| `ne_long_latest_2021.csv` | 468 | 15 | 0.1 |
| `ne_long_latest_2022.csv` | 6,856 | 15 | 1.6 |
| `ne_long_latest_2023.csv` | 20,762 | 15 | 5.0 |
| `ne_long_latest_2024.csv` | 23,786 | 15 | 5.6 |
| `ne_long_latest_2025.csv` | 24,155 | 15 | 5.7 |
| `ne_long_latest_2026.csv` | 23,030 | 15 | 5.4 |
| `ne_nhsn_wide.csv` | 331 | 24 | 0.1 |
| `ne_nssp_wide.csv` | 5,694 | 30 | 2.3 |
| `ne_nwss_wide.csv` | 3,933 | 24 | 1.0 |
| `ne_all_sources_wide.csv` | 331 | 1,025 | 2.7 |
| `ne_census_context.csv` | 24 | 6 | 0.0 |

## Coverage

A week counts as "with data" when the primary measure (weekly admissions, ED visit percent, or wastewater activity level) has a value, including values flagged low-coverage or anomalous.

| Source | Pathogen | Regions or sites with data | First week with data | Last week with data |
|---|---|---|---|---|
| Hospital admissions (NHSN) | covid | 1 | 2020-08-08 | 2026-12-05 |
| Hospital admissions (NHSN) | influenza | 1 | 2020-09-26 | 2026-12-05 |
| Hospital admissions (NHSN) | rsv | 1 | 2024-08-10 | 2026-12-05 |
| Emergency department visits (NSSP) | covid | 23 | 2022-10-01 | 2026-12-05 |
| Emergency department visits (NSSP) | influenza | 23 | 2022-10-01 | 2026-12-05 |
| Emergency department visits (NSSP) | rsv | 23 | 2022-10-01 | 2026-12-05 |
| Emergency department visits (NSSP) | combined | 23 | 2022-10-01 | 2024-09-28 |
| Wastewater (NWSS) | covid | 22 | 2022-01-01 | 2026-12-05 |
| Wastewater (NWSS) | influenza | 19 | 2023-08-05 | 2026-12-05 |
| Wastewater (NWSS) | rsv | 19 | 2023-08-05 | 2026-12-05 |

## Reliability flags

Number of rows in `ne_long_latest_<year>.csv` (all years) by source, measure, and `observation_state` (see `DATA_DICTIONARY.md`).

| Source | Measure | observed_valid | observed_zero | observed_low_coverage | flagged_anomalous | incidental_missing | structural_absent |
|---|---|---|---|---|---|---|---|
| NHSN | coverage_status | 707 | 0 | 77 | 0 | 0 | 209 |
| NHSN | hospital_admission_count | 643 | 87 | 0 | 45 | 9 | 209 |
| NHSN | hospital_reporting_count | 775 | 9 | 0 | 0 | 0 | 209 |
| NSSP | ed_trend_category | 6,670 | 0 | 10,412 | 0 | 0 | 0 |
| NSSP | ed_visit_percent | 7,455 | 10,071 | 0 | 0 | 5,250 | 0 |
| NSSP | ed_visit_percent_smoothed | 7,928 | 396 | 0 | 1,327 | 13,125 | 0 |
| NSSP | participation_status | 1,314 | 0 | 4,161 | 0 | 0 | 0 |
| NWSS | participation_status | 7,716 | 0 | 1,670 | 0 | 0 | 0 |
| NWSS | wastewater_activity_category | 7,924 | 0 | 0 | 1,462 | 0 | 0 |
| NWSS | wastewater_activity_level | 7,924 | 0 | 0 | 1,462 | 0 | 0 |

Thresholds behind `observed_low_coverage` and `flagged_anomalous` for this state (method in `METHODS.md`):

| Rule | Value used for NE |
|---|---|
| Hospital admissions: `coverage_status = reduced_participation` when fewer reporting hospitals than | 77 |
| Hospital admissions: `flagged_anomalous` when week-over-week change is at least | 107% |
| ED visits: smoothed percent `flagged_anomalous` when week-over-week change is at least | 33% |
| Wastewater: `reduced_participation` when a site's reporting coverage ratio is below (COVID-19) | 0.74 |
| Wastewater: same, influenza A | 0.96 |
| Wastewater: same, RSV | 0.94 |

Census margin-of-error variables carrying the Census Bureau's negative placeholder code instead of a real value: `total_population_moe`.

## Revision history (`ne_long_all_versions*.csv.gz`)

Location: GitHub Release assets, not stored in the repository. `metadata/release_assets.csv` lists this state's files in order, with download links and checksums: one `full` file, then one `increment` per later release holding only the source snapshots first published in it. Concatenating them in that order, keeping only the first header line, gives the complete table described here.

Every published version of every value, one row per (source, week, region, pathogen, measure, source snapshot): 4,470,902 rows covering 99,246 distinct values. Of those, 20,651 (20.8%) took more than one distinct value across snapshots, i.e. were revised after first publication.

| Source | Snapshots | Earliest snapshot | Latest snapshot | Rows |
|---|---|---|---|---|
| NHSN | 134 | 2025-04-04 | 2026-12-11 | 355,878 |
| NSSP | 62 | 2025-08-15 | 2026-12-09 | 3,607,289 |
| NWSS | 19 | 2026-08-07 | 2026-12-11 | 507,735 |

## Consistency checks

| Check | Result | Detail |
|---|---|---|
| `ne_long_latest_<year>.csv`: each file holds only weeks ending in its year | PASS | 7 files (2020, 2021, 2022, 2023, 2024, 2025, 2026); 0 rows in the wrong file |
| Long table: one row per (source, week, region type, region, pathogen, measure) | PASS | 0 duplicate keys |
| `ne_nhsn_wide.csv` matches the long table | PASS | 2,979 cells; missing 0, unexpected 0, differing 0 |
| `ne_nssp_wide.csv` matches the long table | PASS | 68,109 cells; missing 0, unexpected 0, differing 0 |
| `ne_nwss_wide.csv` matches the long table | PASS | 28,158 cells; missing 0, unexpected 0, differing 0 |
| `ne_all_sources_wide.csv` matches the long table | PASS | 99,246 cells; missing 0, unexpected 0, differing 0 |
| `ne_all_sources_wide.csv` census columns match `ne_census_context.csv` | PASS | 24 columns, constant across all weeks |
| All-sources table has one row per week, weekly with no gaps, covering every week in the long table | PASS | 331 weeks, 2020-08-08 to 2026-12-05 |
| Revision history: one row per (key, source snapshot) | PASS | 0 duplicates |
| Every latest-table row appears, with the same value, in the revision history | PASS | 0 missing, 0 differing |
