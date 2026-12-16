# Dates, Not Only Laws: An Enforcement Clock Theory of Responses to Privacy Regulation in Europe

**Research software · version 1.2.2-code** · [Download the software ZIP](https://github.com/svflowerday/dates-not-only-laws/raw/refs/heads/main/dates-not-only-laws-1.2.2-code.zip) · [Analysis guide](CODE_README.md)

When regulators set a date for meeting an existing obligation, when do organizations act? The paper compares the first recorded appearance of consent-management tools in Ireland, Spain, France and Italy with 18 other countries. It measures when a tool first appears on a hostname in a country. That observation alone cannot establish whether visitors gave lawful consent.

## Run the software without the source data

Download and extract `dates-not-only-laws-1.2.2-code.zip`. Keep all 31 Python scripts in their original folders. Open a terminal in the folder containing `requirements.txt` and `reproduction/`. Use a fresh 64-bit Python 3.11 or later environment. The account analysis requires pandas 3.

```text
python -m pip install -r requirements.txt
python -B -X utf8 reproduction/run_reproduction.py synthetic --report planted.md
python -B -X utf8 reproduction/run_reproduction.py synthetic --null --report null.md
```

The first test plants an increase in adoption around four deadlines. The second plants no increase. The scripts generate invented sites, accounts and installation histories, build a local database and test the earlier site-record and account analyses, including the joint reassignment of countries to dates. The default runs take a few minutes. Each should finish with **0 failed** and exit status 0. The reports name local folders, so keep them private.

These runs test the implementation. They do not recover the paper’s estimates. For the hostname analysis, see [CODE_README.md](CODE_README.md).

## What is available

- `code_analysis/` and `code_exploratory/`: database construction, the initial French analysis, the four-country comparison, diagnostics and joint reassignment.
- `later_analyses/`: hostname construction, timing and trend tests, robustness checks and the scripts for the article figures.
- `reproduction/`: synthetic data generator and test harness.
- `prespecification/`, `later_analyses/prespecified_trend_test_2026-12-11.md` and `docs/authority_coding_notes.md`: the analysis plans, trend declaration and evidence used to classify regulators’ dates. The product lookup referred to in the first plan is omitted.
- `MANIFEST.sha256`: checksums for the files in the extracted edition.

The 31 research scripts match the anonymous review edition. This revision updates the description of data access and leaves the calculations unchanged. This public edition omits empirical tables, site records, logs, images and the review-only launchers and manuscript checks. Some scripts compare calculated statistics with expected values from the paper. The historical harness options `aggregates`, `all` and `licensed` require the full comparison files and are unavailable in this edition. Use only the two commands above for the self-tests.

## Research record

Read the [original plan](prespec_v1.txt), [amendment](prespec_amendment_1.txt), [trend test](prespecified_trend_test_2026-12-11.md) and [authority coding notes](authority_coding_notes.md) directly on GitHub.

**Archive integrity** · SHA-256 of the software ZIP:

`e15372ad36c7f2b4e7fcfce83e0e6a6c6ca50edcdda963205c04acf97e5940fb`

## Data availability

The study draws on the 2022 release of the Spiceworks Ziff Davis CI Technology Historical Data (1996–2022), downloaded from Harvard Dataverse in September 2025, when the files used in this study were publicly accessible (https://doi.org/10.7910/DVN/MSNFCT). Access to these files was subsequently restricted in July 2026. The authors do not redistribute the underlying data. The analysis code and supporting documentation are provided separately.

The DOI identifies the dataset. To reproduce the estimates, researchers need independent authorization to use the 2022 source data. The synthetic tests require no access to those records.

## Software citation and licensing

Software: Stephen Flowerday and Erin Flowerday. See `CITATION.cff` for the full citation and ORCIDs. The article authors are Stephen Flowerday, Karl van der Schyff, Erin Flowerday and Jake Mead.

The software is licensed under the MIT licence (`LICENSE`). Original documentation, plans and coding notes use CC BY 4.0 (`LICENSE-CC-BY-4.0.txt`). Neither licence extends to third-party material or the Spiceworks data.
