# Growth Memo: Simplified Onboarding Experiment

**To:** Head of Growth, PesaPap  **Re:** Roll out the simplified sign-up screen?  **Data:** 3,000 users, Jan to Jun 2026

## Result
Group B (simplified sign-up) converted **13.81%** of users (215 of 1,557) versus **10.46%** for group A (151 of 1,443). That is **+3.34 percentage points, a 32% relative lift**. A chi-square test rejects "no difference" (**p = 0.0052**, α = 0.05). The 95% confidence interval for the gap is **+1.01 to +5.67 pp**, so the effect is positive even in the pessimistic case. Group mix by county and channel is balanced (p = 0.70 and 0.58).

## Impact
- **Per 10,000 new sign-ups: about 334 extra conversions** (plausible range 101 to 567).
- At the observed KES 4,034 of valid GMV per transacting user, that is roughly **KES 1.35M of extra GMV per 10,000 sign-ups** (range KES 0.41M to 2.29M) over a window like the one observed. This is gross value before PesaPap's fees; net revenue is this figure multiplied by the take rate.
- Context from the scorecard: valid GMV is **KES 10.96M**, 90.5% of users have transacted, 30-day activation is 54.6% and last-full-month GMV (May) grew **+19.8%** on April. Raising conversion adds to a base that is already growing.

## Recommendation
**Roll out screen B**, staged rather than all at once:
1. Move to 100% of new sign-ups in steps (for example 50% → 100%), keeping a **10% holdout on screen A** for four weeks to confirm the lift.
2. Track **30-day activation, month-1 retention and GMV per new user**, not just conversion, so a sign-up gain that brings in low-quality users is caught early.
3. Set a stop rule: pause if conversion in B falls below A for two consecutive weeks.

## Caveats
- **Data quality:** 3,737 of 12,000 transactions (31.1%, KES 5.02M) are dated before the user's signup and were excluded; raw GMV would overstate valid GMV by about 46%. The root cause (timestamp bug, back-filled records or duplicate accounts) should be fixed at source. The experiment table has no dates, so the A/B result is unaffected, but every GMV figure above depends on this exclusion.
- **"Converted" is undefined and unlinked to transactions.** The KES sizing assumes a conversion becomes an average transacting user; actual value per converted user may differ.
- **Sample ratio:** group sizes (1,443 vs 1,557) differ more than a perfect 50/50 split would give (p = 0.037). This is below the usual 0.001 alarm level, but randomisation should be checked in the rollout.
- **Uncertainty is wide:** the true lift could be as low as about 10% or as high as about 54% in relative terms. One experiment, no recorded test duration, and possible novelty effects mean the result should be confirmed by the holdout.
- **Partial months:** January and June are incomplete, so their GMV and retention cells are flagged and not used for trend conclusions.
- **Segments not tested:** we did not test whether B works equally across counties and channels; the sample is too small to split reliably.
