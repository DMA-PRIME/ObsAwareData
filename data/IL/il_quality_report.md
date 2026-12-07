# Illinois (IL): data quality report

Generated from the published files in this folder. Overall result: **all checks passed**.

## Summary

- State FIPS code: 17
- Emergency-department regions (CDC health service areas): 35
- Wastewater sampling sites: 89 (with COVID-19 data: 89; influenza A: 87; RSV: 85)
- Source releases cited by the latest values (each row cites the release that first published its current value): hospital admissions 2025-04-04 to 2026-12-04 (101 releases); ED visits 2025-08-15 to 2026-12-02 (56 releases); wastewater 2026-08-07 to 2026-12-04 (18 releases)

## Files

| File | Rows | Columns | Size (MB) |
|---|---|---|---|
| `il_long_latest_2020.csv` | 189 | 15 | 0.0 |
| `il_long_latest_2021.csv` | 468 | 15 | 0.1 |
| `il_long_latest_2022.csv` | 19,096 | 15 | 4.3 |
| `il_long_latest_2023.csv` | 55,394 | 15 | 12.7 |
| `il_long_latest_2024.csv` | 57,248 | 15 | 13.1 |
| `il_long_latest_2025.csv` | 55,901 | 15 | 12.8 |
| `il_long_latest_2026.csv` | 50,883 | 15 | 11.6 |
| `il_nhsn_wide.csv` | 330 | 24 | 0.1 |
| `il_nssp_wide.csv` | 7,848 | 30 | 3.0 |
| `il_nwss_wide.csv` | 17,877 | 24 | 4.9 |
| `il_all_sources_wide.csv` | 330 | 2,471 | 6.5 |
| `il_census_context.csv` | 24 | 6 | 0.0 |

## Coverage

A week counts as "with data" when the primary measure (weekly admissions, ED visit percent, or wastewater activity level) has a value, including values flagged low-coverage or anomalous.

| Source | Pathogen | Regions or sites with data | First week with data | Last week with data |
|---|---|---|---|---|
| Hospital admissions (NHSN) | covid | 1 | 2020-08-08 | 2026-11-28 |
| Hospital admissions (NHSN) | influenza | 1 | 2020-10-17 | 2026-11-28 |
| Hospital admissions (NHSN) | rsv | 1 | 2024-08-10 | 2026-11-28 |
| Emergency department visits (NSSP) | covid | 34 | 2022-10-01 | 2026-11-28 |
| Emergency department visits (NSSP) | influenza | 34 | 2022-10-01 | 2026-11-28 |
| Emergency department visits (NSSP) | rsv | 34 | 2022-10-01 | 2026-11-28 |
| Emergency department visits (NSSP) | combined | 34 | 2022-10-01 | 2024-09-28 |
| Wastewater (NWSS) | covid | 89 | 2022-01-01 | 2026-11-28 |
| Wastewater (NWSS) | influenza | 87 | 2022-08-06 | 2026-11-28 |
| Wastewater (NWSS) | rsv | 85 | 2022-08-06 | 2026-11-28 |

## Reliability flags

Number of rows in `il_long_latest_<year>.csv` (all years) by source, measure, and `observation_state` (see `DATA_DICTIONARY.md`).

| Source | Measure | observed_valid | observed_zero | observed_low_coverage | flagged_anomalous | incidental_missing | structural_absent |
|---|---|---|---|---|---|---|---|
| NHSN | coverage_status | 710 | 0 | 71 | 0 | 0 | 209 |
| NHSN | hospital_admission_count | 709 | 14 | 0 | 48 | 10 | 209 |
| NHSN | hospital_reporting_count | 771 | 10 | 0 | 0 | 0 | 209 |
| NSSP | ed_trend_category | 20,916 | 0 | 2,628 | 0 | 0 | 0 |
| NSSP | ed_visit_percent | 18,892 | 6,914 | 0 | 0 | 5,586 | 0 |
| NSSP | ed_visit_percent_smoothed | 20,924 | 611 | 0 | 2,527 | 7,330 | 0 |
| NSSP | participation_status | 3,924 | 0 | 3,706 | 0 | 0 | 0 |
| NWSS | participation_status | 39,672 | 0 | 7,745 | 0 | 0 | 0 |
| NWSS | wastewater_activity_category | 43,901 | 0 | 0 | 3,516 | 0 | 0 |
| NWSS | wastewater_activity_level | 43,901 | 0 | 0 | 3,516 | 0 | 0 |

Thresholds behind `observed_low_coverage` and `flagged_anomalous` for this state (method in `METHODS.md`):

| Rule | Value used for IL |
|---|---|
| Hospital admissions: `coverage_status = reduced_participation` when fewer reporting hospitals than | 109 |
| Hospital admissions: `flagged_anomalous` when week-over-week change is at least | 103% |
| ED visits: smoothed percent `flagged_anomalous` when week-over-week change is at least | 40% |
| Wastewater: `reduced_participation` when a site's reporting coverage ratio is below (COVID-19) | 0.90 |
| Wastewater: same, influenza A | 0.89 |
| Wastewater: same, RSV | 0.88 |

Census margin-of-error variables carrying the Census Bureau's negative placeholder code instead of a real value: `total_population_moe`.

## Revision history (`il_long_all_versions*.csv.gz`)

Location: GitHub Release assets, not stored in the repository. `metadata/release_assets.csv` lists this state's files in order, with download links and checksums: one `full` file, then one `increment` per later release holding only the source snapshots first published in it. Concatenating them in that order, keeping only the first header line, gives the complete table described here.

Every published version of every value, one row per (source, week, region, pathogen, measure, source snapshot): 7,721,513 rows covering 239,179 distinct values. Of those, 71,624 (29.9%) took more than one distinct value across snapshots, i.e. were revised after first publication.

| Source | Snapshots | Earliest snapshot | Latest snapshot | Rows |
|---|---|---|---|---|
| NHSN | 132 | 2025-04-04 | 2026-12-04 | 349,920 |
| NSSP | 61 | 2025-08-15 | 2026-12-02 | 4,904,780 |
| NWSS | 18 | 2026-08-07 | 2026-12-04 | 2,466,813 |

## Consistency checks

| Check | Result | Detail |
|---|---|---|
| `il_long_latest_<year>.csv`: each file holds only weeks ending in its year | PASS | 7 files (2020, 2021, 2022, 2023, 2024, 2025, 2026); 0 rows in the wrong file |
| Long table: one row per (source, week, region type, region, pathogen, measure) | PASS | 0 duplicate keys |
| `il_nhsn_wide.csv` matches the long table | PASS | 2,970 cells; missing 0, unexpected 0, differing 0 |
| `il_nssp_wide.csv` matches the long table | PASS | 93,958 cells; missing 0, unexpected 0, differing 0 |
| `il_nwss_wide.csv` matches the long table | PASS | 142,251 cells; missing 0, unexpected 0, differing 0 |
| `il_all_sources_wide.csv` matches the long table | PASS | 239,179 cells; missing 0, unexpected 0, differing 0 |
| `il_all_sources_wide.csv` census columns match `il_census_context.csv` | PASS | 24 columns, constant across all weeks |
| All-sources table has one row per week, weekly with no gaps, covering every week in the long table | PASS | 330 weeks, 2020-08-08 to 2026-11-28 |
| Revision history: one row per (key, source snapshot) | PASS | 0 duplicates |
| Every latest-table row appears, with the same value, in the revision history | PASS | 0 missing, 0 differing |
