# Dates, Not Only Laws: An Enforcement Clock Theory of Responses to Privacy Regulation in Europe

**Research software · version 1.2.1-code** · [Download the software ZIP](https://github.com/svflowerday/dates-not-only-laws/raw/refs/heads/main/dates-not-only-laws-1.2.1-code.zip) · [Licensed workflow](CODE_README.md)

When regulators set a date for meeting an existing obligation, when do organizations act? The paper compares the first recorded appearance of consent-management tools in Ireland, Spain, France and Italy with 18 other countries. It measures when a tool first appears on a hostname in a country. That observation alone cannot establish whether visitors gave lawful consent.

## Run the software without the licensed data

Download and extract **[dates-not-only-laws-1.2.1-code.zip](dates-not-only-laws-1.2.1-code.zip)**. This archive contains all 31 Python scripts in their working folders. Open a terminal in the folder containing `requirements.txt` and `reproduction/`. Use a fresh 64-bit Python 3.11 or later environment. The account analysis requires pandas 3.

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

The analysis scripts are unchanged from the full v1.2.1 review package. This public edition omits empirical tables, site records, logs, images and the review-only launchers and manuscript checks. Some scripts compare calculated statistics with expected values from the paper. The historical harness options `aggregates`, `all` and `licensed` require the full comparison files and are unavailable in this edition. Use only the two commands above for the self-tests.

## Research record

Read the [original plan](prespec_v1.txt), [amendment](prespec_amendment_1.txt), [trend test](prespecified_trend_test_2026-12-11.md) and [authority coding notes](authority_coding_notes.md) directly on GitHub.

**Archive integrity** · SHA-256 of the software ZIP:  
`01f09590353c29f13430eb09674a0ea944f9be13778301bf76e32e9caa83ce04`

## Data access and citation

The source is Spiceworks Ziff Davis, *CI Technology Historical Data (1996–2022)*, Harvard Dataverse, [doi:10.7910/DVN/MSNFCT](https://doi.org/10.7910/DVN/MSNFCT). This DOI identifies the dataset, not the software. The record documents a restricted holding for UC Irvine affiliates and does not accept file-access requests. Researchers need independent authorization for the relevant delivery. The authors cannot distribute the source records or grant access.

Software: Stephen Flowerday and Erin Flowerday. See `CITATION.cff` for the full citation and ORCIDs. The article authors are Stephen Flowerday, Karl van der Schyff, Erin Flowerday and Jake Mead.

The software is licensed under the MIT licence (`LICENSE`). Original documentation, plans and coding notes use CC BY 4.0 (`LICENSE-CC-BY-4.0.txt`). Neither licence extends to third-party material or the Spiceworks data.
