# Wisconsin (WI): data quality report

Generated from the published files in this folder. Overall result: **all checks passed**.

## Summary

- State FIPS code: 55
- Emergency-department regions (CDC health service areas): 25
- Wastewater sampling sites: 54 (with COVID-19 data: 54; influenza A: 43; RSV: 43)
- Source releases cited by the latest values (each row cites the release that first published its current value): hospital admissions 2025-04-04 to 2026-12-18 (96 releases); ED visits 2025-08-15 to 2026-12-16 (58 releases); wastewater 2026-08-07 to 2026-12-18 (20 releases)

## Files

| File | Rows | Columns | Size (MB) |
|---|---|---|---|
| `wi_long_latest_2020.csv` | 189 | 15 | 0.0 |
| `wi_long_latest_2021.csv` | 468 | 15 | 0.1 |
| `wi_long_latest_2022.csv` | 13,003 | 15 | 3.0 |
| `wi_long_latest_2023.csv` | 26,879 | 15 | 6.3 |
| `wi_long_latest_2024.csv` | 29,840 | 15 | 7.0 |
| `wi_long_latest_2025.csv` | 29,888 | 15 | 7.0 |
| `wi_long_latest_2026.csv` | 30,460 | 15 | 7.1 |
| `wi_nhsn_wide.csv` | 332 | 24 | 0.1 |
| `wi_nssp_wide.csv` | 5,720 | 30 | 2.3 |
| `wi_nwss_wide.csv` | 10,743 | 24 | 2.3 |
| `wi_all_sources_wide.csv` | 332 | 1,505 | 3.7 |
| `wi_census_context.csv` | 24 | 6 | 0.0 |

## Coverage

A week counts as "with data" when the primary measure (weekly admissions, ED visit percent, or wastewater activity level) has a value, including values flagged low-coverage or anomalous.

| Source | Pathogen | Regions or sites with data | First week with data | Last week with data |
|---|---|---|---|---|
| Hospital admissions (NHSN) | covid | 1 | 2020-08-08 | 2026-12-12 |
| Hospital admissions (NHSN) | influenza | 1 | 2020-10-10 | 2026-12-12 |
| Hospital admissions (NHSN) | rsv | 1 | 2024-08-10 | 2026-12-12 |
| Emergency department visits (NSSP) | covid | 26 | 2022-10-01 | 2026-12-12 |
| Emergency department visits (NSSP) | influenza | 26 | 2022-10-01 | 2026-12-12 |
| Emergency department visits (NSSP) | rsv | 26 | 2022-10-01 | 2026-12-12 |
| Emergency department visits (NSSP) | combined | 26 | 2022-10-01 | 2024-09-28 |
| Wastewater (NWSS) | covid | 54 | 2022-01-01 | 2026-12-12 |
| Wastewater (NWSS) | influenza | 43 | 2022-08-06 | 2026-12-12 |
| Wastewater (NWSS) | rsv | 43 | 2022-08-06 | 2026-12-12 |

## Reliability flags

Number of rows in `wi_long_latest_<year>.csv` (all years) by source, measure, and `observation_state` (see `DATA_DICTIONARY.md`).

| Source | Measure | observed_valid | observed_zero | observed_low_coverage | flagged_anomalous | incidental_missing | structural_absent |
|---|---|---|---|---|---|---|---|
| NHSN | coverage_status | 711 | 0 | 76 | 0 | 0 | 209 |
| NHSN | hospital_admission_count | 677 | 47 | 0 | 48 | 15 | 209 |
| NHSN | hospital_reporting_count | 772 | 15 | 0 | 0 | 0 | 209 |
| NSSP | ed_trend_category | 660 | 0 | 16,500 | 0 | 0 | 0 |
| NSSP | ed_visit_percent | 14,596 | 5,294 | 0 | 0 | 2,990 | 0 |
| NSSP | ed_visit_percent_smoothed | 15,980 | 847 | 0 | 1,963 | 4,090 | 0 |
| NSSP | participation_status | 3,740 | 0 | 1,760 | 0 | 0 | 0 |
| NWSS | participation_status | 18,927 | 0 | 846 | 0 | 0 | 0 |
| NWSS | wastewater_activity_category | 17,559 | 0 | 0 | 2,214 | 0 | 0 |
| NWSS | wastewater_activity_level | 17,559 | 0 | 0 | 2,214 | 0 | 0 |

Thresholds behind `observed_low_coverage` and `flagged_anomalous` for this state (method in `METHODS.md`):

| Rule | Value used for WI |
|---|---|
| Hospital admissions: `coverage_status = reduced_participation` when fewer reporting hospitals than | 106 |
| Hospital admissions: `flagged_anomalous` when week-over-week change is at least | 117% |
| ED visits: smoothed percent `flagged_anomalous` when week-over-week change is at least | 40% |
| Wastewater: `reduced_participation` when a site's reporting coverage ratio is below (COVID-19) | 0.81 |
| Wastewater: same, influenza A | 0.72 |
| Wastewater: same, RSV | 0.35 |

Census margin-of-error variables carrying the Census Bureau's negative placeholder code instead of a real value: `total_population_moe`.

## Revision history (`wi_long_all_versions*.csv.gz`)

Location: GitHub Release assets, not stored in the repository. `metadata/release_assets.csv` lists this state's files in order, with download links and checksums: one `full` file, then one `increment` per later release holding only the source snapshots first published in it. Concatenating them in that order, keeping only the first header line, gives the complete table described here.

Every published version of every value, one row per (source, week, region, pathogen, measure, source snapshot): 5,138,574 rows covering 130,727 distinct values. Of those, 28,532 (21.8%) took more than one distinct value across snapshots, i.e. were revised after first publication.

| Source | Snapshots | Earliest snapshot | Latest snapshot | Rows |
|---|---|---|---|---|
| NHSN | 136 | 2025-04-04 | 2026-12-18 | 361,854 |
| NSSP | 63 | 2025-08-15 | 2026-12-16 | 3,675,709 |
| NWSS | 20 | 2026-08-07 | 2026-12-18 | 1,101,011 |

## Consistency checks

| Check | Result | Detail |
|---|---|---|
| `wi_long_latest_<year>.csv`: each file holds only weeks ending in its year | PASS | 7 files (2020, 2021, 2022, 2023, 2024, 2025, 2026); 0 rows in the wrong file |
| Long table: one row per (source, week, region type, region, pathogen, measure) | PASS | 0 duplicate keys |
| `wi_nhsn_wide.csv` matches the long table | PASS | 2,988 cells; missing 0, unexpected 0, differing 0 |
| `wi_nssp_wide.csv` matches the long table | PASS | 68,420 cells; missing 0, unexpected 0, differing 0 |
| `wi_nwss_wide.csv` matches the long table | PASS | 59,319 cells; missing 0, unexpected 0, differing 0 |
| `wi_all_sources_wide.csv` matches the long table | PASS | 130,727 cells; missing 0, unexpected 0, differing 0 |
| `wi_all_sources_wide.csv` census columns match `wi_census_context.csv` | PASS | 24 columns, constant across all weeks |
| All-sources table has one row per week, weekly with no gaps, covering every week in the long table | PASS | 332 weeks, 2020-08-08 to 2026-12-12 |
| Revision history: one row per (key, source snapshot) | PASS | 0 duplicates |
| Every latest-table row appears, with the same value, in the revision history | PASS | 0 missing, 0 differing |
