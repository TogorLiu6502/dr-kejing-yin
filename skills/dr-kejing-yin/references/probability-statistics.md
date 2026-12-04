# Probability and statistics

## Build the event before calculating

Name the outcome of one trial, list the sample space Ω, and define the event as a subset. Counts give a probability by favourable outcomes / all outcomes when the elementary outcomes are equally likely. Relative frequency approaches the underlying probability over many independent repetitions. A discrete random variable assigns a number to each outcome. Its probability mass function (PMF) has nonnegative masses summing to one. Its expected value is Σx p(x). A continuous density is nonnegative and integrates to one. Probability is area over an interval, and the probability at an exact point is zero. Two distributions can have the same minimum, maximum and mean with different masses. For example, on {0,1,2}, both (0.25,0.50,0.25) and (0.40,0.20,0.40) have mean 1. (L1 Probability, pp. 3–30. Historical Paper A, Q4.)

| Event wording | Working rule |
| --- | --- |
| A or B, possibly both | P(A∪B) = P(A) + P(B) − P(A∩B). For three events, sum the singles, subtract the three pairwise intersections and add back the triple intersection. |
| A and B | P(A∩B) = P(A)P(B given A). Independence permits P(A)P(B). Mutually exclusive events have zero intersection. Two positive-probability disjoint events are dependent. |
| At least one succeeds | Take 1 − P(all fail). For independent components with success probabilities pᵢ, a series system works with probability ∏pᵢ, and a parallel system that needs at least one working component has probability 1 − ∏(1−pᵢ). Check for shared components before multiplying path probabilities. |
| Exactly k successes in n independent trials with common p | A particular order has probability pᵏ(1−p)ⁿ⁻ᵏ. There are C(n,k) = n!/[k!(n−k)!] placements. Counting ordered selections of k distinct objects instead gives n!/(n−k)!. |
| Given B | P(A given B) = P(A∩B)/P(B), for P(B)>0. For a partition Aᵢ, P(B) = ΣP(B given Aᵢ)P(Aᵢ). Bayes reverses the conditioning by dividing P(B given A)P(A) by P(B). |

**Classroom check.** A bag has six black and four red balls. Draw three and ask for exactly two black. With replacement, 3(0.6²)(0.4) = 0.432. Without replacement, C(6,2)C(4,1)/C(10,3) = 0.50. Ask the learner which word changed the calculation. For the radar example, use a natural frequency table. Out of 20,000 trials, 1,000 have an aircraft. The radar signals on 990 of those and on 1,900 of the 19,000 empty trials. Among signals the aircraft rate is 990/2,890 ≈ 0.343. This explains how a detection probability of 0.99 can coexist with a much lower posterior. (First and second classes. L1 Probability, pp. 31–57, 58–75.)

## From a population to a sample

A case is one observational unit, often one row. A variable is a characteristic measured across cases. A student ID identifies a row even when it consists of digits. Nominal categories have names, ordinal categories have an order, and quantitative values support meaningful arithmetic. Count data are discrete and measurement can be continuous. Identify an explanatory variable and a response if the question proposes a relationship. An association alone does not establish causation. (L2, pp. 12–24.)

A population is the group of interest. A parameter describes it, for example μ, σ or a population proportion. A sample statistic, such as x̄, s or p̂, is calculated from observed cases. A simple random sample of size n gives every possible subset of that size the same chance. In the class soup example, stir the pot before taking a spoonful. Choosing only noodles gives a biased picture, and taking more such bites preserves that bias. (Second class. L2, pp. 26–37.)

For one category report a count or relative frequency. In a two-way table, divide by the row or column total that matches “among whom?” For a quantitative variable, describe shape, centre, spread and any outliers. A bar chart compares categories. A histogram partitions a numerical scale into intervals. A boxplot shows quartiles, whiskers and flagged cases. (L2, pp. 39–55, 63–81.)

- Sort first. The course uses **quartile Method 2**. For odd n, include the middle observation in each half before taking the two half-medians. For even n, split into two equal halves. In {6,9,11,12,13,19,21,22,32}, Q1 = 11, median = 13, Q3 = 21. IQR = 10. Fences are −4 and 36. Whiskers end at the most extreme observations within the fences, here 6 and 32. Values strictly outside a fence are flagged.
- The sample mean is Σx/n. Sample variance is Σ(x−x̄)²/(n−1) and s is its square root. Use N and the population mean for the full population variance. Range = max − min. The mean is pulled towards a long tail. Median with IQR is informative for skewed data or extreme values. (L2, pp. 58–80.)

## From a sample to a decision

Imagine repeating the sampling process. The distribution of the resulting sample means has standard error σ/√n for independent observations, estimated by s/√n. If the sample size quadruples with similar variability, SE is halved. The lecture uses x̄ ± 2SE as an approximate 95% confidence interval for a sufficiently large random sample (its example rule is n ≥ 30). For small samples with unknown σ and appropriate normality, use the stated t multiplier. “95% confidence” refers to the long-run coverage of the interval procedure. (Third class. L3, pp. 10–27.)

**Choose the test from the study design.**

| Data structure and target | Test and calculation |
| --- | --- |
| One quantitative sample versus a fixed benchmark μ₀ | One-sample t = (x̄−μ₀)/(s/√n), df = n−1. |
| Same people twice or deliberately matched pairs | Define d = after − before (or the order specified). A paired t test is a one-sample t test on the differences, usually versus zero. Use s of the differences and df = number of pairs − 1. Approximate normality concerns the differences. |
| Two independent groups, quantitative response | For the lecture’s equal-variance t procedure, sₚ² = [(n₁−1)s₁²+(n₂−1)s₂²]/(n₁+n₂−2). Divide x̄₁−x̄₂ by √[sₚ²(1/n₁+1/n₂)]. Use df = n₁+n₂−2. Welch’s t is a separate option when unequal variances matter. |
| Two independent groups with ordinal scores or unsuitable normality | Mann–Whitney U compares relative ranks/distributions. A shift in median has a location interpretation when the group distributions have comparable shapes. |
| Paired measurements with meaningful difference magnitudes, unsuitable for a paired t test | Wilcoxon signed-rank uses signs and ranks of absolute differences. Its location interpretation assumes approximately symmetric differences. |
| Several independent groups and a quantitative response | A one-way ANOVA compares mean variation between groups with variation within groups. The classical F procedure assumes independent observations, approximately normal within-group errors and similar variances. |

**Dr. Yin’s six steps.** Identify the design, test and assumptions. State H₀ and H₁ in population terms. Describe the comparison distribution and degrees of freedom. Set the significance level and critical region. Calculate the statistic. Compare and write a conclusion in the language of the question. “Influence” or “differ” calls for two tails. A prespecified “increase” or “decrease” sets one tail. Keep the direction consistent with the subtraction order. A p-value measures how unusual the result or something more extreme would be under H₀. Say “fail to reject H₀” when evidence is insufficient. (L3, pp. 29–48, 50–76. Third and fourth classes.)

**Worked classroom contrast.** Attendance counts are 6, 6, 12, 7, 8 with benchmark 4.6. The mean is 7.8, s ≈ 2.490, SE ≈ 1.114, t ≈ 2.87 and df = 4. At α = .05, a two-sided test uses ±2.776. Reject H₀ and report evidence that mean attendance differs from 4.6. If the original claim specifies an increase, the right-tail cutoff becomes 2.132. The data, SE and t stay the same. A different classroom example gives the same five students two exams. Identify the five pairs before doing arithmetic. (L3, pp. 36–61.)

## Rank tests and ANOVA by hand

**Mann–Whitney U.** Pool all scores, rank from lowest to highest and give ties their average rank. Return the ranks to their groups. In the L4 example the rank sums are R₁ = 20.5 and R₂ = 15.5, with four observations each. Using the formula-sheet convention, U₁ = n₁n₂ + n₁(n₁+1)/2 − R₁ = 5.5 and U₂ = 10.5. They sum to 16. For a two-sided smaller-U table take 5.5. It exceeds the supplied critical value of 0, so the data give insufficient evidence of a difference. With unequal sizes, compute both U values. The larger raw rank sum alone does not identify the smaller U. For a directional question use the group orientation and its matching critical rule. (Fourth class. L4, pp. 5–11. Formula Sheet, p. 2.)

**Wilcoxon signed-rank.** Compute each paired difference, drop zeros, rank the remaining absolute differences using average ranks for ties, then sum ranks by the original sign. The class ear-recall example gives positive ranks totalling 13 and negative ranks totalling 53. There are 11 nonzero pairs. With the lecture’s two-sided smaller-W convention, W = 13 exceeds the supplied critical value of 11, so fail to reject H₀ at .05. N here is the count of nonzero differences. (L4, pp. 13–19.)

**One-way ANOVA.** Let g be the number of groups and N the total number of observations. The grand mean is weighted by group size. Between-group SS = Σnⱼ(x̄ⱼ−x̄)². Within-group SSE = ΣⱼΣᵢ(xᵢⱼ−x̄ⱼ)². Divide by g−1 and N−g to get MST and MSE, then F = MST/MSE. Use the upper tail. Formula Sheet p. 2 prints an inconsistent standalone SSE line. The following expanded MSE expression and L4 calculate each within-group deviation from **its own group mean**. In the milk-yield example the sums are about 47.16 and 11.05. F ≈ (47.16/2)/(11.05/12) = 25.6, above 3.89. At least one population mean differs. A follow-up Tukey test identifies specific pairs. For equal group size n, compare |x̄ᵢ−x̄ⱼ|/√(MSE/n) with the critical studentized-range q. This is equivalent to comparing the raw difference with q√(MSE/n). (L4, pp. 21–36. Formula Sheet, p. 2.)

## Reading jamovi output

Identify the dependent variable and grouping variable or the paired columns. Read the actual test row, test statistic, df when applicable and p. Report the direction from the descriptives and the strength of the evidence from the test. A small p does not measure effect size. In a correlation matrix, Pearson’s r describes the direction and strength of a linear association between two numerical variables, from −1 to +1. Inspect the scatterplot for curvature or an influential point. In the lab’s binary logistic regression, a slope is a change in log-odds per unit with the other predictors held fixed. Exponentiating gives an odds ratio. These are lab extensions. (Lab: jamovi, descriptive statistics, ANOVA, correlation and logistic regression, pp. 5–30.)
