# Running the analysis with an independently licensed delivery

Use a private, disposable working copy on an authorized computer. The scripts produce local files, including intermediate product lookups, cache files and logs. Do not commit the working copy or its outputs to a public repository. The source DOI in the README is a citation, not a distribution agreement.

The first analysis followed site records. The paper’s principal analysis instead groups site records by hostname within each country. Historical script and hypothesis labels reflect the sequence of the research. The two synthetic tests in the README exercise the earlier analysis.

## Runtime and configuration

Use Python 3.11 or later with `pandas` (3.0 or later; see `requirements.txt`), `numpy`, `scipy` (used only by the original
single-clock script for its synthetic-control display) and `matplotlib` (figures). SQLite,
pathlib and urllib.parse are part of Python's standard library. The installation requirements, including python-docx for Word checks, are in `requirements.txt`.

```bash
python -m pip install -r requirements.txt
```

The scripts default to `Path.home() / "SpiceworksData"`. Set `WORK` consistently in the
historical scripts if the database is elsewhere. Use an authorized local folder that is not
synchronized to a cloud service. The build script also uses `DOWNLOADS` and `DELIVERIES` to
find the supplied archive layout. Its default source pattern is `dataverse*.zip`, containing
`CI Technology Historical Data/Europe and EMEA/EMEA_aod_2022.zip`. Adapt those paths to the
actual licensed delivery; do not change the outcome or observation dates to fit results.

## Required source tables and fields

| Table | Fields needed by the build/analysis scripts |
|---|---|
| `ACCOUNTS` | `ACCOUNT_ID`, `ACCOUNT_COUNTRY_CODE` |
| `SITES` | `SITE_ID`, `ACCOUNT_ID`, `SITE_COUNTRY_CODE`, `SITE_COUNTRY`, `SITE_TYPE`, `SITE_URL`, `SITE_EMPLOYEES`, `SITE_PRI_NAICS6_CODE`, `SITE_NACE4_CODE`, `SITE_PRI_SIC4_CODE` |
| `TECHNOLOGY_LOOKUP` | `PRODUCT_ID`, `PRODUCT_SERIES`, `PRODUCT_CATEGORY`, `PRODUCT_VENDOR`, `PRODUCT` |
| `SITES_TECHNOLOGY` in delivery | `TECH_ID`, `SITE_ID`, `PRODUCT_ID`, `PRODUCT_VENDOR`, `PRODUCT`, `PRODUCT_FIRST_SEEN_DATE`, `PRODUCT_CONFIDENCE_RANKING` |

The builder creates the local SQLite table `sites_technology` with `tech_id`, `site_id`,
`product_id`, `category_id`, `first_seen`, and `confidence`, plus derived `categories` and
`site_category` tables. Required source columns should be validated against the actual
provider data dictionary. A business site, account, web address and hostname are different
units; the diagnostic does not assume that each site is a unique website.

## Execution and output provenance

Run from the root of the private working copy. Historical scripts may pause for Enter when complete.

| Stage | Command | Main output under `WORK / EMEA_aod_2022` |
|---|---|---|
| Build licensed delivery | `python code_analysis/spiceworks_build_db.py` | Database at `WORK / EMEA_aod_2022.sqlite`; delivery summaries |
| Screen | `python code_analysis/spiceworks_event_screen.py` | the `EMEA_aod_2022/` folder itself (`event_screen_summary.csv`, `event_screen_monthly.csv`, `event_screen_products.csv`, `event_screen_log.txt`); source of event-screen aggregates |
| Original deadline specification | `python code_exploratory/spiceworks_cnil_confirmatory.py` | `confirmatory/`; source of the original failed test and its placebos |
| Four-clock specification | `python code_analysis/spiceworks_clocks_confirmatory.py` | `confirmatory_v2/`; main estimates, ranks, dates, historical product benchmark, descriptive quarters, strata |
| Robustness and corrected engagement | `python code_analysis/spiceworks_clocks_robustness.py` | `confirmatory_v3/`; corrected engagement, robustness, cumulative first detections |
| Account analysis | `python code_analysis/spiceworks_clocks_accounts.py` | `confirmatory_v4/`; account-country estimates, concentration and capped variant |
| count export and Norway check | `python code_analysis/joint_permutation.py --skip-joint` | `joint_permutation/`; country/month counts, country/schedule counts, H1 with/without Norway |
| joint reassignment | `python code_analysis/joint_permutation.py` | `joint_permutation/`; 22-country assignments and summary |
| Norway-excluded reassignment | `python code_analysis/joint_permutation.py --exclude-norway` | `joint_permutation/`; 21-country assignments and summary |
| site/address diagnostic | `python code_analysis/site_url_check.py` | `site_url_check/`; aggregate diagnostic and log |

Check `WORK/build_log.txt` for a completed delivery and verify that the SQLite file exists before moving on. The builder records some errors in that log rather than returning a failure code.

## Hostnames and the country reassignment

Once the database is built, run the following from the root of the private copy. The default path for the first two scripts is `SpiceworksData/EMEA_aod_2022.sqlite` under the user’s home folder. The scripts write into `later_analyses/hostname_unit/`.

```text
python -B -X utf8 later_analyses/hostname_unit_export.py
python -B -X utf8 later_analyses/hostname_unit_check.py
python -B -X utf8 later_analyses/hostname_h2_export.py
python -B -X utf8 later_analyses/level_analysis.py later_analyses/hostname_unit/hostname_country_month_counts.csv hostname_level later_analyses/stress_tests
python -B -X utf8 code_analysis/joint_permutation.py --counts-csv later_analyses/hostname_unit/hostname_country_schedule_counts.csv --output-dir later_analyses/hostname_unit/joint
```

The monthly export supplies the relative changes, placebo countries and sensitivity comparisons. The schedule export supplies the joint test: assign the four schedules to four distinct countries in every possible order. The 22-country design has 175,560 assignments. The `--exclude-norway` variant uses 21 countries.

## Further analyses

Later scripts expect the directory layout of the full review archive. In the private working copy, create `licensed_run_2026-12-10/joint_permutation/` and copy the historical site-level `country_month_counts.csv` there from `WORK/EMEA_aod_2022/joint_permutation/`. The filename records the original run date. Do not substitute the hostname counts for the site counts.

- `hostname_outcome_variants.py` and `hostname_product_variants.py` combine the licensed database with the exports. The scripts are under `later_analyses/`.
- `second_pass_checks.py` and `trend_checks.py` use the monthly files. Run the latter before `prespecified_trend_test.py --run`, which also checks the earlier trend results. It refuses to overwrite a completed run.
- `timing_contrast.py` compares the announcement and deadline periods. It checks its computed statistics against reference results for the original study.
- `make_figures_v3.py` draws the paper’s figures. In addition to the hostname and trend outputs it requires `clocks_H1.csv`, `clocks_event_time.csv` and `placebo_countries.csv` from `confirmatory_v2/` under `aggregates/confirmatory/` in the private copy.
- `december_12/` contains additional product, band, interval and France-held-out analyses. These depend on earlier local outputs. See each script’s input paths before running it. The bands script also creates a private cache outside the code and output folders.

The full reviewer workflow compares calculations with archived results. This public edition provides the methods and the synthetic checks; it does not include the empirical reference files required for that workflow.
