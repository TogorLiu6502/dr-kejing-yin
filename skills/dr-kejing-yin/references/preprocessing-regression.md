# Data preprocessing and regression

## Inspect one row

The class moves from the Titanic table to questions about the meaning of each column. A passenger is one case. Passenger class gives an order, port of embarkation names categories, fare measures an amount, and survival can be a binary target. Start by asking what can be known when the prediction is made. In the course’s house example, size is an input and sale price is a numerical target. (Fifth class. L5, pp. 2–15, 45–53.)

Data analytics covers collection through reporting. Data mining is the step of finding patterns or building models. In the knowledge discovery in databases (KDD) process, select the relevant data, clean it, transform it, mine it and interpret the result. Distinguish an incomplete record, a noisy measurement and an inconsistent unit because they call for different fixes.

| Decision | Method and consequence |
| --- | --- |
| Handle a missing value | Removing a few rows can be practical, but can bias results when missingness is systematic. Removing a column sacrifices its information. A constant such as “Unknown” can keep an unrecorded category visible. A mean is sensitive to extremes, a median is resistant, and a mode can fill a categorical field. |
| Use another feature for imputation | In class, filling every missing weight with 57 creates a horizontal band on the height–weight plot. Predicting weight from height preserves some of the association if it is present. Predictions are estimates. To evaluate a predictive model, learn imputations and scales on the training set and apply them to held-out rows. |
| Handle noise or an unusual observation | Check units and collection errors first. Use binning for local smoothing, regression for a systematic relation, or clustering to flag isolated cases. A rare valid customer can be valuable. Explain what removal would change. |
| Choose an encoding | An ordinal encoding preserves an inherent order. One-hot encoding gives each nominal category an indicator, for example ferry = (1,0,0), bus = (0,1,0), rail = (0,0,1). Arbitrary codes 1,2,3 would give a distance method spurious order and distances. |

(L5, pp. 13–37. Fifth class, missing weights, binning and one-hot demonstrations.)

## Bin and scale by hand

**Equal-width** uses width (max−min)/k. Specify the boundary convention, for example intervals closed on the left and open on the right with the maximum included in the last bin. Extreme values can leave bins nearly empty. **Equal-depth** sorts the data and splits into groups of approximately equal counts. Equal counts can give unequal widths. State how boundary ties are assigned if a problem needs a deterministic split.

In the lecture’s equal-depth data, the three bins are [4,8,15], [21,21,24], [25,28,34]. Mean smoothing replaces each bin by three copies of 9, 22 or 29 respectively. Boundary smoothing replaces each observation by the nearest observed endpoint of its bin. The result is [4,4,15], [21,21,24], [25,25,34]. Median smoothing would give three copies of 8, 21 and 28. Ask which operation changes the bin membership and which changes only the recorded values. (L5, pp. 25–34.)

| Transformation | Calculation and interpretation |
| --- | --- |
| Min–max | For a target range [a,b], x′ = a + (x−min)(b−a)/(max−min). With training range [20,80], 50 maps to 0.5 on [0,1]. A future 95 maps to 1.25 under that same scale. A constant column has no range, so handle it explicitly. |
| Z-score | z = (x−mean)/SD. In the income example, (73,600−54,000)/16,000 = 1.225. The value is 1.225 standard deviations above the reference mean. |
| Decimal scaling | Divide by 10ʲ, where j is the smallest nonnegative integer that makes every absolute training value less than 1. If the largest absolute value is 986, divide by 1,000. |

Scale each feature separately. If distance combines income in dollars with age in years, changing dollars to cents can change the neighbours even though the people are the same. Normalize from consistent reference data. (L5, pp. 38–44. L8, p. 45.)

## Fit one straight line

For m labelled points, ŷ = θ₀ + θ₁x. The slope is the fitted change in the response per input unit. The intercept is the prediction at x = 0, which may lie outside the observed range. A **signed residual** y−ŷ gives direction. L5 and the Formula Sheet use **|y−ŷ|** for the vertical distance called residual. Use the convention the stem requests and label it if the sign matters. The course cost J = Σ(ŷ−y)²/(2m) aggregates all observations. A smaller J on the same data means a closer squared-error fit. (L5, pp. 51–59. Formula Sheet, p. 3. Paper A, Q2.)

The least-squares line has θ₁ = Σ(x−x̄)(y−ȳ)/Σ(x−x̄)² and θ₀ = ȳ−θ₁x̄. In the class test-score example x̄ = 100, ȳ = 80, θ₁ = 0.9, so ŷ = −10 + 0.9x. It passes through (100,80). (L5, pp. 76–80.)

**Original worked question.** *Fit a line to (0,1), (1,2), (2,5). Calculate its cost and interpret the slope.*

Here x̄ = 1 and ȳ = 8/3. The slope numerator is 4 and the denominator is 2. Thus θ₁ = 2, θ₀ = 2/3. The predictions are 2/3, 8/3 and 14/3. The signed residuals are 1/3, −2/3 and 1/3. They sum to zero as expected for this least-squares line with an intercept. SSE = 2/3 and J = (2/3)/6 = 1/9. “A one-unit increase in x is associated with a two-unit increase in the fitted response.”

## Learn the coefficients by updating them

Gradient descent moves against the slope of the cost. Compute both gradients with the same old parameters, then update them together. For feature j, gⱼ = Σ(ŷᵢ−yᵢ)xᵢⱼ/m and θⱼ(new) = θⱼ(old) − αgⱼ. Set xᵢ₀ = 1 for the intercept. A very small learning rate gives slow progress. A large one can overshoot. Squared-error linear regression has a convex cost. (Fifth class. L5, pp. 60–75.)

On the three points above, start at θ₀ = θ₁ = 0. The residuals in the gradient’s prediction-minus-observation order are −1, −2 and −5. Hence g₀ = −8/3 and g₁ = −4. With α = 0.1 the first update gives θ₀ = 4/15 and θ₁ = 0.4. This is one iteration. The closed-form solution above gives the target of convergence when the step size is suitable.

## Add predictors

A housing model can add bedrooms, floors and age. Write ŷ = θ₀ + Σⱼθⱼxⱼ. In an m × (d+1) design matrix X, each row is a house and the first column is ones. θ has d+1 entries, so Xθ gives one prediction per house. Interpret a coefficient with the remaining predictors held fixed. The normal equations are XᵀXθ = Xᵀy. If X has full column rank, θ = (XᵀX)⁻¹Xᵀy. Repeated or linearly dependent columns can make the inverse unavailable. Least squares can still be solved, for example with a pseudoinverse. Gradient descent avoids a matrix inverse and needs a learning rate. (Sixth class. L6, pp. 3–17. Supplementary Linear Algebra, matrix multiplication, transpose and inverse.)

A numerical target such as price calls for regression. A known category such as accepted/rejected calls for classification. A request to discover groups without a target calls for clustering. The type of the desired output decides this even when all three tasks start from the same features. (L5, pp. 45–50. L9, pp. 3–5.)
