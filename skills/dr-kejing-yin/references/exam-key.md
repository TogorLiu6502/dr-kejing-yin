# English model answers and marking notes

These answers and the suggested marks belong to the original practice paper. Use them after a learner attempts the item or asks for a solution. Equivalent SQL and algebra can earn the same credit.

## Q1. Choosing and carrying out a test

This is a one-tailed paired-samples t test because each operator supplies both times. Let d = before − after, so a positive difference means faster handling after the checklist. Test H₀: μd = 0 against H₁: μd > 0 (the boundary of the composite null μd ≤ 0 is zero).

The differences are 2, 1, 3, 2, 2 minutes. Their mean is 2, their sample SD is √(2/4) ≈ 0.7071 and SE = 0.7071/√5 ≈ 0.3162. Therefore t = (2−0)/0.3162 ≈ 6.32, df = 4. Since 6.32 > 2.132, reject H₀. The sample provides evidence that mean handling time was shorter after introduction of the checklist. The estimated reduction is two minutes. For “any change”, H₁ becomes μd ≠ 0 and requires the two-tailed cutoff. An answer defining d in the opposite direction gets the corresponding negative t and lower-tail decision.

Award 2 marks for the design and reason, 2 for the differences and hypotheses, 3 for SD, SE and t with df, 2 for the comparison and conclusion, and 1 for the changed alternative.

## Q2. Preparing the measurements

The bins are [4,6,10] and [14,16,22]. Their means are 20/3 ≈ 6.67 and 52/3 ≈ 17.33 minutes. The smoothed values are [6.67,6.67,6.67,17.33,17.33,17.33] to two decimals.

For 16, x′ = (16−4)/(22−4) = 2/3 ≈ 0.67. For 25, x′ = (25−4)/18 = 7/6 ≈ 1.17. The original maximum was 22. Applying the fitted scale to a higher value yields a value above 1.

In (walk,bus,rail) order use (1,0,0), (0,1,0), (0,0,1). The categories have no natural rank. One-hot encoding treats each distinct pair as equally far apart in these three coordinates.

Award 4 marks for the bins and smoothed values, 5 for scaling and its interpretation, and 3 for the encoding and reason.

## Q3. Fitting and evaluating a regression

The means are x̄ = 2 and ȳ = 3. The cross-product sum is (−1)(−1)+0·1+1·0 = 1. The x squared-deviation sum is 2. The slope is 0.5 and the intercept is 3−0.5(2) = 2. The fitted line is ŷ = 2+0.5x.

Predictions are 2.5, 3 and 3.5. At x = 2 the signed residual is 4−3 = +1 ten-booking unit. J = (0.25+1+0.25)/(2×3) = 0.25. One extra service hour is associated with five additional fitted bookings because y is measured in tens.

Award 4 marks for the centred sums and coefficients, 2 for the signed residual, 2 for the cost and 2 for interpreting the units.

## Q4. Reading an SVM boundary

Solving f(x) = 0 gives x₁ = 0.5. The two planes lie at x₁ = 0 and x₁ = 1. Hence the distance to either plane is 0.5 and the full width is 1. Equivalently, ‖w‖ = 2.

| Point | yf | Minimum slack max(0,1−yf) | Interpretation |
| --- | --- | --- | --- |
| A | 1 | 0 | On the negative margin plane and correctly classified |
| B | 0.5 | 0.5 | On the correct side, inside the margin |
| C | −0.5 | 1.5 | On the wrong side and misclassified |

Increasing C raises the training penalty for each unit of slack, so the fitted model gives greater weight to avoiding violations. An RBF kernel permits a curved separator in the original feature space.

Award 3 marks for the geometry, 5 for the labelled scores, slack and interpretations, and 2 for explaining C and the kernel.

## Q5. Predicting from neighbours

| Rank | Case | Distance to (2,2) | Outcome |
| --- | --- | --- | --- |
| 1 | A | 1 | Late |
| 2 | B | 2 | On time |
| 3 | C | √8 ≈ 2.83 | On time |
| 4 | D | 4 | Late |

For k = 1 the nearest case gives **Late**. For k = 3 the two On-time votes beat one Late vote, so predict **On time**. Evaluate candidate k values on the same cross-validation folds of the training data. Select k using mean validation performance, refit on all training cases, then evaluate once on the held-out test set.

Award 4 marks for the distances and ranking, 3 for the predictions and votes, and 3 for validation and separate test evaluation.

## Q6. Discovering groups

The classes are unknown and the task asks for groups of similar customers. Euclidean k-means can use the numerical counts directly. Starting at 0 and 9 gives {0,2,3} and {9,12}. Their means are 5/3 and 10.5. The midpoint is about 6.08, so every observation remains in its original group on reassignment. Stop.

The first group contributes 25/9+1/9+16/9 = 14/3. The second contributes 2.25+2.25 = 4.5. The final objective is 55/6 ≈ 9.17. The smallest cross-group distance is 9−3 = 6 (single linkage). The largest is 12−0 = 12 (complete linkage).

Award 2 marks for the method choice, 4 for assignments, centres and convergence, 2 for the objective and 2 for the linkages.

## Q7. Defining integrity rules

```sql
CREATE TABLE Booking (
    booking_id INTEGER PRIMARY KEY,
    workshop_id INTEGER NOT NULL,
    member_id INTEGER NOT NULL,
    status VARCHAR(12) NOT NULL,
    UNIQUE (workshop_id, member_id),
    FOREIGN KEY (workshop_id) REFERENCES Workshop(workshop_id)
        ON DELETE CASCADE,
    FOREIGN KEY (member_id) REFERENCES ClubMember(member_id)
);
```

The first insertion repeats (workshop_id, member_id) = (10,1). Its new booking ID meets the primary-key requirement but the pair violates UNIQUE. The second insertion refers to workshop 99, which has no parent row. Deleting workshop 10 removes bookings 101, 102 and 103 by cascade.

Award 3 marks for the PK and required columns, 3 for the foreign keys and cascade, 2 for the unique pair, 2 for explaining the rejections and 2 for the cascaded IDs.

## Q8. Retrieving grouped results

**1. All workshops.** Start from Workshop so every workshop has an output row. Put the status condition in the join and count matched booking IDs. The ordered rows are (10, SQL, 2), (20, Design, 0), (30, Maps, 0). Design has only a cancelled booking. Maps has no booking.

```sql
SELECT w.workshop_id, w.title, COUNT(b.booking_id) AS confirmed_count
FROM Workshop AS w
LEFT JOIN Booking AS b
    ON b.workshop_id = w.workshop_id AND b.status = 'confirmed'
GROUP BY w.workshop_id, w.title
ORDER BY w.workshop_id;
```

**2. Fewer than two.** The predicate on the count applies after grouping. The ordered rows are (20, Design, 0) and (30, Maps, 0).

```sql
SELECT w.workshop_id, w.title, COUNT(b.booking_id) AS confirmed_count
FROM Workshop AS w
LEFT JOIN Booking AS b
    ON b.workshop_id = w.workshop_id AND b.status = 'confirmed'
GROUP BY w.workshop_id, w.title
HAVING COUNT(b.booking_id) < 2
ORDER BY w.workshop_id;
```

**3. No confirmed booking anywhere.** Test for the absence of a confirmed child for each member. Chen has only a cancellation. Dev and Ena have no bookings. The ordered rows are (3, Chen), (4, Dev), (5, Ena).

```sql
SELECT m.member_id, m.member_name
FROM ClubMember AS m
WHERE NOT EXISTS (
    SELECT 1
    FROM Booking AS b
    WHERE b.member_id = m.member_id AND b.status = 'confirmed'
)
ORDER BY m.member_id;
```

Award 7 marks for the first query and its zero counts, 5 for the second query and its grouped filter, and 6 for the last query and its results, including the member with only a cancellation. An anti-join or conditional aggregation with equivalent results is valid.

For partial credit on part 1, award one for returning the requested ID and title, one for starting from Workshop and joining on its key, one for preserving workshops when filtering booking status, one for a count expression that returns zero on an unmatched workshop, one for grouping by workshop identity, one for the requested order and one for all three correct result rows. To score the count expression, evaluate it on a preserved workshop with no qualifying booking. COUNT(b.booking_id) earns that mark and COUNT(*) alone counts the placeholder as one. Evaluate the row-preservation mark separately. Apply equivalent criteria to subqueries and conditional aggregation.

## Q9. Explaining a visualization

“I would use a line chart with month on the horizontal axis and the percentage answered within a day on the vertical axis. A horizontal reference line marks the 90% target. The rates are 88%, 95% and 90%, so February exceeded the target by five percentage points and January missed it by two. A department filter would show which teams contributed to January’s shortfall if department-level counts are available.”

Bars on a common scale with the same target line are equally defensible. The denominator is all requests for the relevant month. Total answered counts alone would obscure the changing monthly workload.

Award 3 marks for the chart, axes and rate denominator, 1 for the benchmark, 2 for the evidence and percentage-point comparison, and 2 for the interaction tied to a decision.

## Where the question styles come from

The class sources for Q1–Q3 are L2–L6 and the 2026/27 midterm’s linked calculation-and-interpretation subparts. Q4–Q6 follow L8 and L9 demonstrations of margins, sorted distances, centre updates and linkage. Q7–Q8 follow L10/L11 class questions and the multi-table pattern in 2024/25 Paper A, Q5. Q9 follows L12 and the justification style in 2024/25 Paper B, Q10. The datasets and marking notes above were written for this practice paper.

When asked how the older final differs, Papers A and B are two parts of the **same 2024/25 examination**. Together they run from Q1 to Q10. The following describes those historical tasks.

| Historical items | What students had to do |
| --- | --- |
| A, Q1 | Choose and justify a test for two independent sets of university rankings, pool and rank scores, and report a Mann–Whitney result. A fresh question should specify whether a difference in either direction or a prespecified direction is being tested. |
| A, Q2–Q4 | Distinguish one residual from an overall regression cost, explain SQL keywords with valid statements, and decide whether shared endpoints and a shared expectation determine a discrete distribution. |
| A, Q5 | Work from the keys in a school-application schema, define and populate tables, retrieve offers, and count accepted applicants or offers under stated conditions. In a new case, ensure the query actually applies the acceptance condition. |
| B, Q6–Q7 | Trace a perceptron to convergence and classify a new case. Then distinguish k-means from k-NN in unlabelled and labelled datasets and show iterative clustering. |
| B, Q8–Q9 | Trace a ReLU network, explain its activation, contrast labelled and unlabelled learning, and compare a perceptron with a maximum-margin separator. |
| B, Q10 | Explain how a visualization supports a business decision, reveals a trend and lets the reader investigate through interaction. |

The **2026/27 midterm** followed a different progression. Q1 used a die game to test conditional probability and events. Q2 combined sample SD, bin-boundary smoothing and z-scores. Q3 required a paired comparison of changes with a stated alternative. Q4 fitted, predicted and evaluated a line. Q5 distinguished a perceptron update at zero score from its zero loss. The last lecture gives the separate nine-question description of this term’s final.
