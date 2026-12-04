# COMP7105 English practice paper

Nine original questions. The 100 practice marks below are assigned for this mock. All data, critical values and schemas needed for the questions are given here. For a one-at-a-time quiz, show only the requested question and its data.

## Q1. Choosing and carrying out a test · 10 marks

A service centre measures the same five operators before and after a checklist is introduced. The manager specified in advance that a shorter handling time would count as improvement. Assume the paired differences are approximately normal and independent across operators.

| Operator | A | B | C | D | E |
| --- | --- | --- | --- | --- | --- |
| Before (minutes) | 11 | 9 | 14 | 12 | 10 |
| After (minutes) | 9 | 8 | 11 | 10 | 8 |

Choose a test and justify the choice. Define the differences, state the hypotheses, and test for improvement at the 5% level. The upper one-tailed critical t is 2.132 for 4 degrees of freedom. Report a conclusion in the manager’s terms. How would the alternative change if the manager had asked about *any change*?

## Q2. Preparing the measurements · 12 marks

Six recorded waiting times in minutes are 4, 6, 10, 14, 16 and 22.

1. Divide them into two equal-depth bins and smooth by the bin means.
2. Using the original six observations as the reference set, min–max scale 16 to [0,1]. What value would a subsequent observation of 25 receive under the same transformation? Explain the result.
3. A second column records how a customer arrived, with categories *walk*, *bus* and *rail*. Give a numerical encoding suitable for distance-based learning and explain your choice.

## Q3. Fitting and evaluating a regression · 10 marks

For three trial days the pairs (extra service hours x, bookings in tens y) are (1,2), (2,4) and (3,3). Fit the least-squares line with an intercept. For x = 2 give the signed residual y−ŷ. Calculate the course cost J = Σ(ŷ−y)²/(2m). Interpret the fitted slope in bookings per extra hour.

## Q4. Reading an SVM boundary · 10 marks

A binary SVM has score f(x) = 2x₁−1. Its canonical margin planes are at f = −1 and f = +1.

1. Give the decision boundary, its distance to either margin plane and the full margin width.
2. Consider the labelled points A = (0,1), y = −1, B = (0.75,0), y = +1, and C = (0.25,2), y = +1. For each, report yf, the minimum slack needed and its position relative to the boundary or margin.
3. Explain what increasing C changes in training, and what using an RBF kernel can change about the boundary.

## Q5. Predicting from neighbours · 10 marks

The features below are already on comparable scales. Use Euclidean distance.

| Training case | x₁ | x₂ | Outcome |
| --- | --- | --- | --- |
| A | 2 | 3 | Late |
| B | 4 | 2 | On time |
| C | 4 | 4 | On time |
| D | 2 | 6 | Late |

A new case is (2,2). Show the ranked distances and predict its outcome for k = 1 and k = 3. Explain how you would choose k using other labelled training data while preserving a separate test set.

## Q6. Discovering groups · 10 marks

Five customers have monthly visit counts 0, 2, 3, 9 and 12. The business has no segment labels.

1. Explain why k-means suits the question “Which customers have similar visit frequencies?”
2. With initial centres 0 and 9, show the first assignment, the updated centres and whether another assignment changes them. Compute the final within-cluster sum of squared distances.
3. Treat the two resulting groups as clusters in hierarchical clustering. Calculate their distance under single and complete linkage.

## Shared data for Q7 and Q8

Workshop and ClubMember already exist. Their primary keys are workshop_id and member_id. The following rows are the starting data for both questions.

| workshop_id | title | capacity |
| --- | --- | --- |
| 10 | SQL | 4 |
| 20 | Design | 2 |
| 30 | Maps | 3 |

| member_id | member_name |
| --- | --- |
| 1 | Ari |
| 2 | Bea |
| 3 | Chen |
| 4 | Dev |
| 5 | Ena |

| booking_id | workshop_id | member_id | status |
| --- | --- | --- | --- |
| 101 | 10 | 1 | confirmed |
| 102 | 10 | 2 | confirmed |
| 103 | 10 | 3 | cancelled |
| 104 | 20 | 1 | cancelled |

## Q7. Defining integrity rules · 12 marks

Use the shared data above. Write a SQL statement to create Booking. Require a unique booking ID, a valid workshop and member, a non-null status and at most one booking per member per workshop. Deleting a workshop should remove the bookings for it. Explain why inserting (105,10,1,'confirmed') and (106,99,5,'confirmed') would each fail with the data shown. Which booking IDs would be removed by deleting workshop 10?

## Q8. Retrieving grouped results · 18 marks

Use the original shared data, before the hypothetical deletion in Q7. Write complete SQL statements.

1. Return each workshop’s ID, title and count of confirmed bookings, including zero. Order by workshop ID and report the resulting rows.
2. Return only workshops with fewer than two confirmed bookings, again including workshops with zero. Report the resulting rows.
3. List the IDs and names of members who have no confirmed booking anywhere. Order by member ID and report the results.

## Q9. Explaining a visualization · 8 marks

A manager tracks whether requests are answered within a day. The monthly counts answered within a day are 88 out of 100 in January, 114 out of 120 in February, and 90 out of 100 in March. The target is 90%.

Recommend a chart to show performance over time against the target. Describe the axes, the target encoding and one specific finding. Name one interaction that would help the manager investigate the finding and say what it would reveal.
