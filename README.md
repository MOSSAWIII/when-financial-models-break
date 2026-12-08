# When Financial Models Break

**Status — study design.**

Can a change in how stocks and bonds move together help a risk manager identify days when a portfolio is more likely to breach its risk limit?

The proposed study follows a portfolio rebalanced to 60% SPY and 40% IEF at each close. Two models estimate the probability that the next session's loss will exceed the same one-day 95% Value at Risk. The baseline observes volatility, correlation and recent breaches. The second model also observes a dependence-change score available at the forecast origin. Their paired out-of-sample log losses measure the incremental predictive value of the score.

An isolated breach is compatible with a calibrated model. Evidence of systematic underestimation would also require checking observed breach rates against the nominal 5% in a prespecified state. Whether acting on a warning improves the risk limit is a separate question.

## Study documents

- [Research plan and worked forecast](docs/research-plan.txt)
- [Continuous analysis and reproducibility protocol](docs/reproducibility.md)

## Opening design decisions

1. **Freeze the forecast definition.** Agree on issue time, portfolio weights, return convention, horizon, risk limit and breach label. Verify the worked example by hand.
2. **Specify the frozen local dataset.** Choose the source, required fields, coverage, adjustment conventions, local paths and snapshot hash.
3. **Specify the primary comparison.** Agree on baseline inputs, dependence signal, chronological split, scoring rule and interpretation of an inconclusive result.
