# North Carolina (NC): data quality report

Generated from the published files in this folder. Overall result: **all checks passed**.

## Summary

- State FIPS code: 37
- Emergency-department regions (CDC health service areas): 32
- Wastewater sampling sites: 53 (with COVID-19 data: 53; influenza A: 39; RSV: 39)
- Source releases cited by the latest values (each row cites the release that first published its current value): hospital admissions 2025-04-04 to 2026-12-11 (94 releases); ED visits 2025-08-15 to 2026-12-09 (57 releases); wastewater 2026-08-07 to 2026-12-11 (19 releases)

## Files

| File | Rows | Columns | Size (MB) |
|---|---|---|---|
| `nc_long_latest_2020.csv` | 189 | 15 | 0.0 |
| `nc_long_latest_2021.csv` | 468 | 15 | 0.1 |
| `nc_long_latest_2022.csv` | 11,617 | 15 | 2.7 |
| `nc_long_latest_2023.csv` | 30,041 | 15 | 7.2 |
| `nc_long_latest_2024.csv` | 35,195 | 15 | 8.3 |
| `nc_long_latest_2025.csv` | 37,385 | 15 | 8.8 |
| `nc_long_latest_2026.csv` | 35,609 | 15 | 8.4 |
| `nc_nhsn_wide.csv` | 331 | 24 | 0.1 |
| `nc_nssp_wide.csv` | 7,227 | 30 | 2.8 |
| `nc_nwss_wide.csv` | 9,951 | 24 | 2.4 |
| `nc_all_sources_wide.csv` | 331 | 1,619 | 4.0 |
| `nc_census_context.csv` | 24 | 6 | 0.0 |

## Coverage

A week counts as "with data" when the primary measure (weekly admissions, ED visit percent, or wastewater activity level) has a value, including values flagged low-coverage or anomalous.

| Source | Pathogen | Regions or sites with data | First week with data | Last week with data |
|---|---|---|---|---|
| Hospital admissions (NHSN) | covid | 1 | 2020-08-08 | 2026-12-05 |
| Hospital admissions (NHSN) | influenza | 1 | 2020-10-17 | 2026-12-05 |
| Hospital admissions (NHSN) | rsv | 1 | 2024-10-12 | 2026-12-05 |
| Emergency department visits (NSSP) | covid | 31 | 2022-10-01 | 2026-12-05 |
| Emergency department visits (NSSP) | influenza | 31 | 2022-10-01 | 2026-12-05 |
| Emergency department visits (NSSP) | rsv | 31 | 2022-10-01 | 2026-12-05 |
| Emergency department visits (NSSP) | combined | 31 | 2022-10-01 | 2024-09-28 |
| Wastewater (NWSS) | covid | 53 | 2022-01-01 | 2026-12-05 |
| Wastewater (NWSS) | influenza | 39 | 2022-08-27 | 2026-12-05 |
| Wastewater (NWSS) | rsv | 39 | 2022-08-27 | 2026-12-05 |

## Reliability flags

Number of rows in `nc_long_latest_<year>.csv` (all years) by source, measure, and `observation_state` (see `DATA_DICTIONARY.md`).

| Source | Measure | observed_valid | observed_zero | observed_low_coverage | flagged_anomalous | incidental_missing | structural_absent |
|---|---|---|---|---|---|---|---|
| NHSN | coverage_status | 710 | 0 | 74 | 0 | 0 | 209 |
| NHSN | hospital_admission_count | 696 | 22 | 0 | 47 | 19 | 209 |
| NHSN | hospital_reporting_count | 765 | 19 | 0 | 0 | 0 | 209 |
| NSSP | ed_trend_category | 19,710 | 0 | 1,971 | 0 | 0 | 0 |
| NSSP | ed_visit_percent | 20,408 | 3,214 | 0 | 0 | 5,286 | 0 |
| NSSP | ed_visit_percent_smoothed | 20,137 | 136 | 0 | 2,692 | 5,943 | 0 |
| NSSP | participation_status | 3,723 | 0 | 3,285 | 0 | 0 | 0 |
| NWSS | participation_status | 17,672 | 0 | 2,668 | 0 | 0 | 0 |
| NWSS | wastewater_activity_category | 18,743 | 0 | 0 | 1,597 | 0 | 0 |
| NWSS | wastewater_activity_level | 18,743 | 0 | 0 | 1,597 | 0 | 0 |

Thresholds behind `observed_low_coverage` and `flagged_anomalous` for this state (method in `METHODS.md`):

| Rule | Value used for NC |
|---|---|
| Hospital admissions: `coverage_status = reduced_participation` when fewer reporting hospitals than | 91 |
| Hospital admissions: `flagged_anomalous` when week-over-week change is at least | 100% |
| ED visits: smoothed percent `flagged_anomalous` when week-over-week change is at least | 33% |
| Wastewater: `reduced_participation` when a site's reporting coverage ratio is below (COVID-19) | 0.37 |
| Wastewater: same, influenza A | 0.93 |
| Wastewater: same, RSV | 0.88 |

Census margin-of-error variables carrying the Census Bureau's negative placeholder code instead of a real value: `total_population_moe`.

## Revision history (`nc_long_all_versions*.csv.gz`)

Location: GitHub Release assets, not stored in the repository. `metadata/release_assets.csv` lists this state's files in order, with download links and checksums: one `full` file, then one `increment` per later release holding only the source snapshots first published in it. Concatenating them in that order, keeping only the first header line, gives the complete table described here.

Every published version of every value, one row per (source, week, region, pathogen, measure, source snapshot): 6,012,605 rows covering 150,504 distinct values. Of those, 53,401 (35.5%) took more than one distinct value across snapshots, i.e. were revised after first publication.

| Source | Snapshots | Earliest snapshot | Latest snapshot | Rows |
|---|---|---|---|---|
| NHSN | 134 | 2025-04-04 | 2026-12-11 | 355,878 |
| NSSP | 62 | 2025-08-15 | 2026-12-09 | 4,581,605 |
| NWSS | 19 | 2026-08-07 | 2026-12-11 | 1,075,122 |

## Consistency checks

| Check | Result | Detail |
|---|---|---|
| `nc_long_latest_<year>.csv`: each file holds only weeks ending in its year | PASS | 7 files (2020, 2021, 2022, 2023, 2024, 2025, 2026); 0 rows in the wrong file |
| Long table: one row per (source, week, region type, region, pathogen, measure) | PASS | 0 duplicate keys |
| `nc_nhsn_wide.csv` matches the long table | PASS | 2,979 cells; missing 0, unexpected 0, differing 0 |
| `nc_nssp_wide.csv` matches the long table | PASS | 86,505 cells; missing 0, unexpected 0, differing 0 |
| `nc_nwss_wide.csv` matches the long table | PASS | 61,020 cells; missing 0, unexpected 0, differing 0 |
| `nc_all_sources_wide.csv` matches the long table | PASS | 150,504 cells; missing 0, unexpected 0, differing 0 |
| `nc_all_sources_wide.csv` census columns match `nc_census_context.csv` | PASS | 24 columns, constant across all weeks |
| All-sources table has one row per week, weekly with no gaps, covering every week in the long table | PASS | 331 weeks, 2020-08-08 to 2026-12-05 |
| Revision history: one row per (key, source snapshot) | PASS | 0 duplicates |
| Every latest-table row appears, with the same value, in the revision history | PASS | 0 missing, 0 differing |
