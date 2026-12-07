# Minnesota (MN): data quality report

Generated from the published files in this folder. Overall result: **all checks passed**.

## Summary

- State FIPS code: 27
- Emergency-department regions (CDC health service areas): 26
- Wastewater sampling sites: 40 (with COVID-19 data: 40; influenza A: 27; RSV: 25)
- Source releases cited by the latest values (each row cites the release that first published its current value): hospital admissions 2025-04-04 to 2026-12-04 (97 releases); ED visits 2025-08-15 to 2026-12-02 (56 releases); wastewater 2026-08-07 to 2026-12-04 (18 releases)

## Files

| File | Rows | Columns | Size (MB) |
|---|---|---|---|
| `mn_long_latest_2020.csv` | 189 | 15 | 0.0 |
| `mn_long_latest_2021.csv` | 468 | 15 | 0.1 |
| `mn_long_latest_2022.csv` | 9,016 | 15 | 2.1 |
| `mn_long_latest_2023.csv` | 23,318 | 15 | 5.6 |
| `mn_long_latest_2024.csv` | 23,519 | 15 | 5.6 |
| `mn_long_latest_2025.csv` | 25,688 | 15 | 6.1 |
| `mn_long_latest_2026.csv` | 26,634 | 15 | 6.3 |
| `mn_nhsn_wide.csv` | 330 | 24 | 0.1 |
| `mn_nssp_wide.csv` | 5,886 | 30 | 2.3 |
| `mn_nwss_wide.csv` | 7,353 | 24 | 1.5 |
| `mn_all_sources_wide.csv` | 330 | 1,241 | 2.9 |
| `mn_census_context.csv` | 24 | 6 | 0.0 |

## Coverage

A week counts as "with data" when the primary measure (weekly admissions, ED visit percent, or wastewater activity level) has a value, including values flagged low-coverage or anomalous.

| Source | Pathogen | Regions or sites with data | First week with data | Last week with data |
|---|---|---|---|---|
| Hospital admissions (NHSN) | covid | 1 | 2020-08-08 | 2026-11-28 |
| Hospital admissions (NHSN) | influenza | 1 | 2020-10-24 | 2026-11-28 |
| Hospital admissions (NHSN) | rsv | 1 | 2024-09-07 | 2026-11-28 |
| Emergency department visits (NSSP) | covid | 22 | 2022-10-01 | 2026-11-28 |
| Emergency department visits (NSSP) | influenza | 22 | 2022-10-01 | 2026-11-28 |
| Emergency department visits (NSSP) | rsv | 22 | 2022-10-01 | 2026-11-28 |
| Emergency department visits (NSSP) | combined | 22 | 2022-10-01 | 2024-09-28 |
| Wastewater (NWSS) | covid | 40 | 2022-04-16 | 2026-11-28 |
| Wastewater (NWSS) | influenza | 27 | 2022-09-03 | 2026-11-28 |
| Wastewater (NWSS) | rsv | 25 | 2022-09-03 | 2026-11-28 |

## Reliability flags

Number of rows in `mn_long_latest_<year>.csv` (all years) by source, measure, and `observation_state` (see `DATA_DICTIONARY.md`).

| Source | Measure | observed_valid | observed_zero | observed_low_coverage | flagged_anomalous | incidental_missing | structural_absent |
|---|---|---|---|---|---|---|---|
| NHSN | coverage_status | 709 | 0 | 72 | 0 | 0 | 209 |
| NHSN | hospital_admission_count | 620 | 65 | 0 | 50 | 46 | 209 |
| NHSN | hospital_reporting_count | 735 | 46 | 0 | 0 | 0 | 209 |
| NSSP | ed_trend_category | 12,342 | 0 | 5,316 | 0 | 0 | 0 |
| NSSP | ed_visit_percent | 10,075 | 6,623 | 0 | 0 | 6,846 | 0 |
| NSSP | ed_visit_percent_smoothed | 11,622 | 449 | 0 | 1,470 | 10,003 | 0 |
| NSSP | participation_status | 4,360 | 0 | 1,308 | 0 | 0 | 0 |
| NWSS | participation_status | 10,193 | 0 | 1,623 | 0 | 0 | 0 |
| NWSS | wastewater_activity_category | 9,961 | 0 | 0 | 1,855 | 0 | 0 |
| NWSS | wastewater_activity_level | 9,961 | 0 | 0 | 1,855 | 0 | 0 |

Thresholds behind `observed_low_coverage` and `flagged_anomalous` for this state (method in `METHODS.md`):

| Rule | Value used for MN |
|---|---|
| Hospital admissions: `coverage_status = reduced_participation` when fewer reporting hospitals than | 52 |
| Hospital admissions: `flagged_anomalous` when week-over-week change is at least | 100% |
| ED visits: smoothed percent `flagged_anomalous` when week-over-week change is at least | 35% |
| Wastewater: `reduced_participation` when a site's reporting coverage ratio is below (COVID-19) | 0.70 |
| Wastewater: same, influenza A | 0.98 |
| Wastewater: same, RSV | 0.98 |

Census margin-of-error variables carrying the Census Bureau's negative placeholder code instead of a real value: `total_population_moe`.

## Revision history (`mn_long_all_versions*.csv.gz`)

Location: GitHub Release assets, not stored in the repository. `metadata/release_assets.csv` lists this state's files in order, with download links and checksums: one `full` file, then one `increment` per later release holding only the source snapshots first published in it. Concatenating them in that order, keeping only the first header line, gives the complete table described here.

Every published version of every value, one row per (source, week, region, pathogen, measure, source snapshot): 4,624,575 rows covering 108,832 distinct values. Of those, 30,972 (28.5%) took more than one distinct value across snapshots, i.e. were revised after first publication.

| Source | Snapshots | Earliest snapshot | Latest snapshot | Rows |
|---|---|---|---|---|
| NHSN | 132 | 2025-04-04 | 2026-12-04 | 349,920 |
| NSSP | 61 | 2025-08-15 | 2026-12-02 | 3,675,740 |
| NWSS | 18 | 2026-08-07 | 2026-12-04 | 598,915 |

## Consistency checks

| Check | Result | Detail |
|---|---|---|
| `mn_long_latest_<year>.csv`: each file holds only weeks ending in its year | PASS | 7 files (2020, 2021, 2022, 2023, 2024, 2025, 2026); 0 rows in the wrong file |
| Long table: one row per (source, week, region type, region, pathogen, measure) | PASS | 0 duplicate keys |
| `mn_nhsn_wide.csv` matches the long table | PASS | 2,970 cells; missing 0, unexpected 0, differing 0 |
| `mn_nssp_wide.csv` matches the long table | PASS | 70,414 cells; missing 0, unexpected 0, differing 0 |
| `mn_nwss_wide.csv` matches the long table | PASS | 35,448 cells; missing 0, unexpected 0, differing 0 |
| `mn_all_sources_wide.csv` matches the long table | PASS | 108,832 cells; missing 0, unexpected 0, differing 0 |
| `mn_all_sources_wide.csv` census columns match `mn_census_context.csv` | PASS | 24 columns, constant across all weeks |
| All-sources table has one row per week, weekly with no gaps, covering every week in the long table | PASS | 330 weeks, 2020-08-08 to 2026-11-28 |
| Revision history: one row per (key, source snapshot) | PASS | 0 duplicates |
| Every latest-table row appears, with the same value, in the revision history | PASS | 0 missing, 0 differing |
