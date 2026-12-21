# A/B test: should the game move its first gate from level 30 to level 40?

Real A/B test with 90,189 players of a mobile game. Decision to launch or not, checked with a z-test, confidence interval, bootstrap and sample size, with the risk of deciding wrong explained in players.

![Result](images/hero.png)

## Problem
In the puzzle game Cookie Cats, players hit "gates" where they have to wait or pay to continue. The team tested moving the first gate from level 30 to level 40.

Question: **launch level 40 for everyone, or keep level 30?** And how big is the risk of getting it wrong?

## Data
- 90,189 real players randomly assigned to `gate_30` (current) or `gate_40` (new). Public dataset released by the game studio (Tactile Entertainment) for a DataCamp project; mirror used: `ryanschaub/Mobile-Games-A-B-Testing-with-Cookie-Cats`.
- `retention_1` and `retention_7`: did the player come back 1 and 7 days after installing. `sum_gamerounds`: rounds played in the first 14 days.

## Approach
1. **Sanity check before any result:** was the split really 50/50 (sample ratio mismatch)? Any duplicated players?
2. Two-proportion **z-test** and **95% confidence interval** for the difference in each retention metric, with a stricter bar (2.5%) because two metrics are tested.
3. **Bootstrap** (2,000 resamples) as a second opinion without formulas.
4. **Sample size and power:** the smallest drop this test could catch, and how many players would be needed for other effects.
5. Secondary metric (rounds played) with Mann-Whitney, because a few players play tens of thousands of rounds.
6. Decision, translated into players lost per 100 thousand installs.

## Results
| Metric | Level 30 | Level 40 | Difference | 95% interval | p-value |
|---|---|---|---|---|---|
| Came back on day 1 | 44.82% | 44.23% | −0.59 pt | −1.24 to +0.06 | 0.074 |
| Came back on day 7 | 19.02% | 18.20% | **−0.82 pt** | **−1.33 to −0.31** | **0.0016** |

- Split: 50.44% in level 40, p = 0.009. Below 5%, but above the usual 0.001 alarm for this check: a yellow light, not a red one.
- Bootstrap: level 40 is worse on day 7 in **99.9%** of resamples (97.0% on day 1).
- With ~45 thousand players per group, the test catches drops from **0.73 pt on day 7** and **0.94 pt on day 1**. The day-7 drop (0.82) is above that line; the day-1 drop is not, so "not significant" there means "too small to see", not "no effect".
- Rounds played: no clear difference (Mann-Whitney p = 0.050, medians 17 vs 16).

## Conclusion
**Keep the gate at level 30.** Level 40 loses about **820 players on day 7 for every 100 thousand installs** (between 312 and 1,328). If level 40 actually did no harm, a difference this big would show up by luck only 0.16% of the time. And keeping level 30 is the cheap mistake: it is what is already live, nothing has to change.

## Limitations
- No revenue data: an earlier gate may sell more, and this test cannot see that. Retention is a proxy.
- No timestamps, so I can't check if someone looked at the results early and stopped the test (peeking).
- The small imbalance in the split (p = 0.009) deserves a question to whoever ran the assignment before a real launch.
- Retention counts any return, not how engaged the player stays after day 7.

## Next steps
- Add purchases at the gate to weigh retention against revenue.
- Test other positions (level 20, 35) instead of only 30 vs 40.
- Sequential test design, so the team can look at results along the way without inflating false alarms.

## Tech stack
Python · pandas · SciPy · statsmodels (z-test, confidence interval, power analysis) · matplotlib

## How to run
Open `ab_test_analysis.ipynb` in Google Colab and click "Run all". The data is downloaded on the first run.

## Use of AI
Built with AI assistance (Claude) for code and writing; the business question, the decisions and the conclusions are mine.
