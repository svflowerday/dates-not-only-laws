# A trend test declared before it was run (written December 11, 2026)

This file was written and saved before the script that implements it existed and before any of its results had been computed. The script records this file's SHA-256 and its time of last change when it runs.

## 1. Why

The manuscript adjusts each clock's estimate for an earlier trend by extending a line fitted to the before window. That window has five to eight months (four for Greece), so the fitted trend is noisy and one month can drive it. A referee asked whether the rise at the deadline survives a pre-trend specification fixed in advance. This is that specification.

## 2. What was known when this was written

Everything reported in manuscript v3 of December 11, 2026: the four estimates by both units, their placebo ranks, the joint reassignment, the trend-adjusted estimates based on the before window, the deadline-month excess over that trend, the same statistics for Greece, and the five-clock reassignment. The monthly relative shares of each clock country had been examined for its before window, its response window and the months after. The cumulative stock by hostname (Figure 4) had been seen. The month-by-month relative shares of the clock countries in the one to three years before their before windows had not been examined, and no trend had been fitted to them.

The test is therefore declared before it is run, with all earlier results known. It is not blind to the response months.

## 3. Data

The aggregate count tables already used (country, month, adoptions, all first sightings): hostnames counted once per country (primary), site records, and hostnames found in one country only. Months February 2016 to July 2022. No other data.

## 4. Definitions

Schedules, as (announcement month, deadline month): Ireland (2020-04, 2020-10), Spain (2020-07, 2020-10), France (2020-10, 2021-03), Italy (2021-07, 2022-01); and, for the secondary analysis, Greece (2020-02, 2020-04).

For a country T given a schedule:

- Response months R: the announcement month through the month after the deadline month (as in the manuscript).
- Baseline months B(k): the k months ending in the month before the announcement.
- Pool: the comparison countries. For a clock country, the 18 comparison countries; for a placebo country, the other 17; in a joint reassignment, every country of the 22 that has no schedule assigned to it.
- Monthly log relative share: y(m) = log((adoptions of T in m + 0.5) / first sightings of T in m) − log((adoptions of the pool in m + 0.5) / first sightings of the pool in m).
- Trend: the ordinary least-squares line of y(m) on the month index over B(k), extended through R.
- Excess: e(m) = y(m) − the extended line, for m in R.

Statistics:

- **P1, the deadline excess:** the mean of e(m) over the last two months of R (the deadline month and the month after).
- **P2, the window excess:** the mean of e(m) over all months of R.

Baselines:

- **Primary: k = 24.** Two years cover two annual cycles of the vendor's collection and give the slope 24 points instead of five to eight.
- Sensitivity: k = 12 and k = 36.
- Companion without a trend: L1 and L2, the same two means with the line replaced by the mean of y(m) over B(24).

If a country has no first sightings in a baseline month, that month is left out of its fit; if it has none in a response month, that month is left out of its mean. The number of such cases is reported. No month is left out for any other reason, October 2019 included.

## 5. Inference

- **Placebo ranks.** For each clock, the same statistic for each of the 18 comparison countries against the other 17. The clock's rank among the 19 values, ties counted against the clock.
- **Joint reassignment (primary).** All 175,560 ordered assignments of the four schedules to four distinct countries among the 22. Statistic: the mean of the four values. Share: the fraction of assignments, the real one included, with a mean at least as large as the real one.
- **Secondary: five clocks.** The same with Greece's schedule added (3,160,080 assignments), and Greece's own values ranked among the 18 comparison countries at its schedule. Secondary because Greece was added after results were known and its inclusion favors the result on the before-window trend.

Units: hostnames (primary); site records and single-country hostnames beside them.

## 6. What will be reported

Everything: P1 and P2 for each clock in log points, their ranks, and the joint shares, for k = 24, 12 and 36 and for the companion without a trend, for all three units, with four clocks and with five. Nothing computed under this declaration will be left out of the deposited output, whichever way it falls.

## 7. Wording fixed in advance

For the primary case (hostnames, k = 24, four clocks, joint reassignment), separately for P1 and P2:

- share at most 5%: the manuscript will say the rise **survives** the declared trend test;
- share above 10%: it will say the rise **does not survive** it;
- in between: it will say the result is **borderline**.

If k = 12, k = 36 or the site-record unit gives a different verdict from the primary case, the manuscript will say so in the same place. The five-clock result will be reported beside the four-clock result and will not replace it.

## 8. Checks before the run

With the baseline set to the manuscript's before window, the script must reproduce, to nine decimal places, the values M and D in `stress_tests\trend_adjusted.csv` for the four clocks in both units, and the joint counts for M and D in `stress_tests\trend_adjusted_joint.csv`. Only then are the declared baselines run. The declared run is made once; if a programming error is found afterwards, the correction and both sets of output are kept and disclosed.

## 9. What this test does not settle

The choice of the event, of the windows and of the clocks, made with results in view (manuscript, Appendix A.3). The test bears on one question only: whether the rise, and the rise at the deadline in particular, stands above each country's own two-year trend.
