# Running the analysis with the original data

To reproduce the estimates, you need independent authorization to use the 2022 Spiceworks records. Work on a private, disposable copy on an authorized computer. The scripts produce local files, including intermediate product lookups, cache files and logs. Do not commit the working copy or its outputs to a public repository. The dataset DOI in the README identifies the source and does not grant permission to use it.

The first analysis followed site records. The paper’s principal analysis instead groups site records by hostname within each country. Historical script and hypothesis labels reflect the sequence of the research. The two synthetic tests in README.md exercise the earlier analysis. Work from the root of the extracted software ZIP, the folder containing requirements.txt.

## Runtime and configuration

Use Python 3.11 or later with `pandas` (3.0 or later; see `requirements.txt`), `numpy`, `scipy` (used in the original
single-clock script for statistical tests and the synthetic control) and `matplotlib` (figures). SQLite,
pathlib and urllib.parse are part of Python's standard library. See `requirements.txt` for the software dependencies.

```bash
python -m pip install -r requirements.txt
```

The scripts default to `Path.home() / "SpiceworksData"`. Set `WORK` consistently in the
historical scripts if the database is elsewhere. Use an authorized local folder that is not
synchronized to a cloud service. The build script also uses `DOWNLOADS` and `DELIVERIES` to
find the supplied archive layout. Its default source pattern is `dataverse*.zip`, containing
`CI Technology Historical Data/Europe and EMEA/EMEA_aod_2022.zip`. Adapt those paths to the
archive you are authorized to use; do not change the outcome or observation dates to fit results.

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

Run from the root of the private working copy. Use 64-bit Python and run without optimization so that all assertions remain active. Start with fresh output folders. Historical scripts may pause for Enter when complete.

| Stage | Command | Main output under `WORK / EMEA_aod_2022` |
|---|---|---|
| Build the local database | `python -B -X utf8 code_analysis/spiceworks_build_db.py` | Database at `WORK / EMEA_aod_2022.sqlite`; delivery summaries |
| Screen | `python -B -X utf8 code_analysis/spiceworks_event_screen.py` | the `EMEA_aod_2022/` folder itself (`event_screen_summary.csv`, `event_screen_monthly.csv`, `event_screen_products.csv`, `event_screen_log.txt`); source of event-screen aggregates |
| Original deadline specification | `python -B -X utf8 code_exploratory/spiceworks_cnil_confirmatory.py` | `confirmatory/`; source of the original failed test and its placebos |
| Four-clock specification | `python -B -X utf8 code_analysis/spiceworks_clocks_confirmatory.py` | `confirmatory_v2/`; main estimates, ranks, dates, historical product benchmark, descriptive quarters, strata |
| Robustness and corrected engagement | `python -B -X utf8 code_analysis/spiceworks_clocks_robustness.py` | `confirmatory_v3/`; corrected engagement, robustness, cumulative first detections |
| Account analysis | `python -B -X utf8 code_analysis/spiceworks_clocks_accounts.py` | `confirmatory_v4/`; account-country estimates, concentration and capped variant |
| count export and Norway check | `python -B -X utf8 code_analysis/joint_permutation.py --skip-joint` | `joint_permutation/`; country/month counts, country/schedule counts, H1 with/without Norway |
| joint reassignment | `python -B -X utf8 code_analysis/joint_permutation.py` | `joint_permutation/`; 22-country assignments and summary |
| Norway-excluded reassignment | `python -B -X utf8 code_analysis/joint_permutation.py --exclude-norway` | `joint_permutation/`; 21-country assignments and summary |
| site/address diagnostic | `python -B -X utf8 code_analysis/site_url_check.py` | `site_url_check/`; aggregate diagnostic and log |

Check `WORK/build_log.txt` for a completed delivery and verify that the SQLite file exists before moving on. The builder records some errors in that log rather than returning a failure code.

## Prepare the inputs for the later analyses

Create the following destination folders and **copy** the files from the completed runs. Retain the dated folder name: the scripts use it as a path.

| Source under WORK/EMEA_aod_2022/ | Destination in the working copy | Files |
|---|---|---|
| `joint_permutation/` | `licensed_run_2026-12-10/joint_permutation/` | `country_month_counts.csv` (site records) |
| `confirmatory_v2/` | `aggregates/confirmatory/` | `clocks_H1.csv`, `clocks_event_time.csv`, `placebo_countries.csv`, **`strata_pooled.csv`** |

The first three confirmatory files support the figures; the fourth supplies employment bands. Keep the site and hostname counts separate.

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

Run these commands in order.

```text
python -B -X utf8 code_analysis/joint_permutation.py --counts-csv later_analyses/hostname_unit/hostname_country_schedule_counts.csv --output-dir later_analyses/hostname_unit/joint --exclude-norway
python -B -X utf8 later_analyses/level_analysis.py licensed_run_2026-12-10/joint_permutation/country_month_counts.csv site_level later_analyses/stress_tests
python -B -X utf8 later_analyses/level_analysis.py later_analyses/hostname_unit/hostname_single_country_month_counts.csv hostname_single_country later_analyses/stress_tests
python -B -X utf8 later_analyses/hostname_outcome_variants.py
python -B -X utf8 later_analyses/hostname_product_variants.py
python -B -X utf8 later_analyses/second_pass_checks.py
python -B -X utf8 later_analyses/trend_checks.py
python -B -X utf8 later_analyses/prespecified_trend_test.py --run
python -B -X utf8 later_analyses/timing_contrast.py
python -B -X utf8 later_analyses/intervals_and_bands.py
```

The two variant scripts use the database. The product script supplies the monthly subset series for the product check below. Under `later_analyses/stress_tests/`, check for `joint_reassignment_variants.csv`, `joint_means_22_countries.npz`, `trend_adjusted.csv`, `trend_adjusted_joint.csv`, `prespecified_trend_test_clocks.csv`, `prespecified_trend_test_joint.csv` and `timing_summary.csv`. The declared test checks the preceding trend results and refuses to overwrite a completed run. The declaration describes the full reporting plan. The code distribution excludes those empirical tables. The three files beginning with prespecified_trend_test_ and ending in .csv contain the country estimates, placebo values and joint comparisons when generated locally.

## Additional tests and figures

The following commands use the default `dec12_rerun/` output directory. The bands and monthly product scripts read the local database; both accept `--db FILE` if needed. The bands script takes a private cache directory via `--local DIR` **outside** the package and the output directory. Its default is beside the database. Use `--rebuild` for a fresh pass.

```text
python -B -X utf8 later_analyses/december_12/bands_hostname/bands_hostname.py --rebuild
python -B -X utf8 later_analyses/december_12/products_monthly/products_monthly.py
python -B -X utf8 later_analyses/december_12/leads_slopes/leads.py
python -B -X utf8 later_analyses/december_12/recomputed_intervals/numbers_audit.py
```

The France scripts read inputs beside their own source files, while writing new results to a separate folder. Complete both copy steps in the private working copy:

1. Copy `hostname_H2_country_schedule_counts.csv` from `dec12_rerun/france_held_out/` into `later_analyses/december_12/france_held_out/`. Then run:

   ```text
   python -B -X utf8 later_analyses/december_12/france_held_out/france_held_out.py
   ```

2. Copy the new `france_held_out_H2.csv` and `france_held_out_log.txt` between those same two folders in that direction. Then run:

   ```text
   python -B -X utf8 later_analyses/december_12/france_held_out/h2_placebo_estimates.py
   python -B -X utf8 later_analyses/make_figures_v3.py
   ```

Check `dec12_rerun/france_held_out/h2_placebo_estimates.csv` and the four PNGs in `figures_as_printed/`. These PNGs reproduce the analytic plots and conceptual model. The submission uses separate vector PDF figures with revised labels and typography. The two older scripts at the root, `figure1_model.py` and `make_figures.py`, refer to historical figures.

## Reading the original scripts

The mode name `licensed` and the directory name `licensed_run_2026-12-10` distinguish runs on the original data from synthetic tests. They do not describe how access was obtained.

The archived source retains working titles, earlier hypothesis and table numbers, and statements about which tests had run when each script was written. The joint reassignment was subsequently completed. In the article, Table 3 reports hostname results and Table A.3 reports site records. Historical labels A1 through A4 in the scripts and their outputs correspond to Tables A.1 through A.4 in the paper. Supplementary Note S2 explains the sequence. The references to run_reviewer.py, tools/numbers_audit.py and matched_products.csv describe the earlier full archive or local outputs. Those files are not part of this software edition. Use the commands in the current README for synthetic tests. The `aggregates`, `all` and `licensed` modes of `reproduction/run_reproduction.py` require files from the earlier archive.
