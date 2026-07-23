# Cookie Cats: Paywall Gate Placement A/B Test

## Business Question
Should Cookie Cat move the paywall gate from level 30 to level 40, or keep it at level 30?

## TL;DR / Key Finding
Moving the gate to level 40 was associated with **lower** retention at both checkpoints, and the drop in **7-day retention was statistically significant** (p = 0.0016). **Recommendation: keep the paywall gate at level 30.**

## Data
- **Source:** [Cookie Cats A/B Testing dataset, Kaggle](https://www.kaggle.com/datasets/mursideyarkin/mobile-games-ab-testing-cookie-cats)
- **Size:** 90,189 rows, 5 columns
  - `userid` — unique player ID
  - `version` — which gate the player saw (`gate_30` or `gate_40`)
  - `sum_gamerounds` — total rounds played in the first 14 days
  - `retention_1` — whether the player returned 1 day after install (boolean)
  - `retention_7` — whether the player returned 7 days after install (boolean)

## Methodology
- **Test used:** Chi-square test of independence, since retention is a binary outcome and we're comparing proportions between two independent groups.
- **H0:** There is no difference in retention (1-day or 7-day) between players who saw the gate at level 30 and players who saw the gate at level 40.
- **H1:** Players who saw the gate at level 40 have *higher* retention than players who saw the gate at level 30 (directional).
- **Group sizes:** gate_30 = 44,700 players, gate_40 = 45,489 players — large and well-balanced, which supports the reliability of the comparison.
- **Limitation to note:** H1 was written as directional (predicting higher retention specifically) before looking at the data. This was a deliberate choice based on the reasoning that more free content before a paywall should increase buy-in. In hindsight, a non-directional hypothesis ("retention will differ, direction unknown") would have been the more cautious choice, since it wouldn't have committed to only detecting one direction of effect. This is a good practice to carry into future experiment design.

## Analysis / Process
1. Grouped players by `version` and calculated the mean of `retention_1` and `retention_7` for each group (since these are boolean columns, the mean directly gives the retention rate).
2. Built 2x2 contingency tables (version × retained/not retained) using `pd.crosstab()` for both retention metrics.
3. Ran a chi-square test (`scipy.stats.chi2_contingency`) on each table to test statistical significance.
4. Compared the relative size of each gap (gap ÷ baseline rate) to understand why one metric reached significance and the other didn't.

## Results

| Metric | gate_30 | gate_40 | Absolute gap | Relative change | p-value | Significant? (α = 0.05) |
|---|---|---|---|---|---|---|
| retention_1 | 44.82% | 44.23% | 0.6 pp | ~1.3% | 0.076 | No |
| retention_7 | 19.02% | 18.20% | 0.8 pp | ~4.2% | 0.0016 | Yes |

- Both metrics moved in the **opposite direction** from what H1 predicted — gate_40 had lower retention, not higher.
- retention_1's gap was small enough that it's plausibly due to random chance (p = 0.076 > 0.05) — we fail to reject H0 here.
- retention_7's gap was large enough, relative to its baseline, to be statistically significant (p = 0.0016 < 0.05) — we reject H0. This means we have good evidence gate_40 genuinely reduces 7-day retention, even though the absolute gap (0.8pp) looks similar in size to the non-significant retention_1 gap (0.6pp). The reason: 0.8pp represents a much larger *relative* shift (~4.2%) off a smaller baseline (19.0%) than 0.6pp does off a larger baseline (44.8%, ~1.3%).
- **H1 is not supported.** The data shows a real, statistically significant effect — just in the opposite direction from what was hypothesized. This is a valuable and common outcome in A/B testing, not a failed analysis.

## Recommendation
**Keep the paywall gate at level 30.** The 7-day retention data shows a statistically significant drop when the gate is moved to level 40, meaning the change is more likely to hurt long-term engagement than help it. The 1-day retention difference is small enough to be inconclusive, so there's no meaningful upside on the short-term metric to offset the downside risk seen at 7 days.

**Confidence level:** Moderate-to-high. The 7-day finding is statistically significant with a large, well-balanced sample. The main caveat is that this dataset only captures one snapshot in time — re-running this test periodically would help confirm the effect holds consistently rather than being specific to this particular player cohort.

**Suggested next step:** Rather than testing a level-40 gate, Cookie Cat could explore *why* players who reach level 30 disengage — e.g., testing in-game incentives or reward pacing around that point, rather than simply delaying the paywall.

## Tools Used
Python (pandas, scipy, numpy)

## How to Reproduce
1. Clone this repository.
2. Install dependencies: `pip install pandas numpy scipy`
3. Download `cookie_cats.csv` from the [Kaggle dataset page](https://www.kaggle.com/datasets/mursideyarkin/mobile-games-ab-testing-cookie-cats) and place it in the project folder.
4. Run the analysis notebook/script — it will output the group sizes, retention rates by group, and chi-square test results shown above.
