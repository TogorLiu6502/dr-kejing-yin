# Classification and clustering

## Decide what the output is

Ask for the target of one training row. Predicting the class of a new labelled-task case supports classification. Predicting a measured quantity supports regression. Discovering purchasing patterns from customers’ histories without class labels supports clustering. In k-NN, k counts labelled neighbours used to predict one new case. In k-means, k counts centres learned from unlabelled cases. (L6, pp. 18–24. L8, pp. 32–36. L9, pp. 3–9. Historical Paper B, Q7.)

## Perceptron and multilayer perceptron

For binary labels y ∈ {−1,+1}, augment the row with x₀ = 1 and put the bias in w₀. The score s = wᵀx gives a decision boundary at s = 0. In two dimensions, w₀+w₁x₁+w₂x₂ = 0 is a line. Use the given initialization and example order. With the course update rule, update w ← w + yx whenever ys ≤ 0. Carry the new weights to the next row. A complete pass with no update is the stopping condition on separable training data. XOR is a useful counterexample to linear separability. (Sixth class. L6, pp. 25–42, 49–52.)

**Original trace.** Start at w = (0,0). Show a positive case x = (1,2) followed by a negative case x = (1,−1). The first score is zero, so the update gives (1,2). The next score is −1 and ys = +1, so keep (1,2). On the next pass both labelled scores are positive after multiplication by y. The decision boundary in the unaugmented coordinate is x₁ = −0.5. The course perceptron loss Σ max(0,−ys) contributes zero for a boundary point even though the rule still updates there. This makes zero loss alone an insufficient stopping criterion under this convention. (2026/27 midterm solution, Q5.)

A multilayer perceptron (MLP) applies a weighted sum plus bias at each hidden node, then an activation. ReLU(z) = max(0,z), sigmoid(z) = 1/(1+e⁻ᶻ) and tanh ranges from −1 to 1. For a forward pass write hidden pre-activations, hidden outputs and then the output specified by the stem. In an original example, h₁ = ReLU(x₁+x₂−1), h₂ = ReLU(x₁−x₂), output score = 2h₁−h₂+0.1. At (0.5,1) the hidden outputs are 0.5 and 0 and the score is 1.1. With only affine layers, their composition is affine. Nonlinear activations make nonlinear class boundaries possible. Backpropagation uses the chain rule to compute gradients from output to earlier layers. A network may converge to different solutions from different initializations. High training and validation error suggests underfitting. Low training error and much higher validation error suggests overfitting. (L6, pp. 54–77. Historical Paper B, Q8.)

## Support vector machine (SVM)

The class first draws several lines that separate the same points, then asks which would tolerate a small movement in a point. Let f(x) = wᵀx+b. The sign predicts the label. The perpendicular distance to f(x) = 0 is |f(x)|/‖w‖. The signed geometric margin of a labelled point is y f(x)/‖w‖. Under the canonical hard-margin scaling yᵢf(xᵢ) ≥ 1, the distance from the boundary to the nearest training point is 1/‖w‖. The **full width** between f(x) = −1 and +1 is 2/‖w‖. Name which distance you report. Minimizing ½‖w‖² under those constraints maximizes the margin. The support vectors are the training points that determine the separator. In the hard-margin picture they lie on the bounding planes. (Seventh class. L8, pp. 4–12.)

**Original geometry check.** In one dimension, negatives are at 0 and 2, positives at 6 and 8. The maximum-margin boundary is halfway between 2 and 6 at x = 4. A canonical score is f(x) = 0.5x−2. The support vectors have x = 2 and 6. The distance to either is 2 and the full width is 4. The points at 0 and 8 sit farther away.

**Soft margin.** Give each training point slack ξᵢ ≥ 0 with yᵢf(xᵢ) ≥ 1−ξᵢ. The objective is ½‖w‖² + CΣξᵢ. For the minimum feasible slack, ξ = max(0,1−yf). When yf ≥ 1 the point satisfies the margin. For 0<yf<1 it is correctly classified inside the margin. At yf = 0 it is on the decision boundary with slack 1. At yf<0 it is on the wrong side with slack greater than 1. In the geometry example a positive point at x = 5 has f = 0.5 and needs slack 0.5 if the line is held fixed. Large C penalizes violations strongly. Small C tolerates more violations in exchange for a wider margin. (L8, pp. 13–17.)

**Kernels.** For a ring around a central cluster a straight line in the original plane fails. The feature x₁²+x₂² can separate by radius. A kernel K(x,z) = φ(x)ᵀφ(z) evaluates inner products in a transformed space. The separator can be linear there and curved in the original coordinates. A polynomial kernel and the radial basis function exp(−γ‖x−z‖²) are examples. Slack changes the penalty for violations. The kernel changes which boundaries can be represented. (L8, pp. 18–30.)

## k-nearest neighbours (k-NN)

Choose the distance and scale, calculate it from the query to **every training case**, sort, take k and count their labels. A class getting the most votes wins. Odd k prevents a two-class vote tie with unit weights, though it can still leave multiclass or equal-distance ambiguities. Follow a supplied tie rule or state the ambiguity. Small k responds to local structure and noise. Large k smooths the boundary and can hide minority classes. (Seventh class. L8, pp. 32–45.)

The L8 example queries (−1,4). The training rows (1,3) and (1,1) have label +1. The rows (−1,−1) and (−2,1) have label −1. Squared Euclidean distances, in that order, are 5, 13, 25, 10. For k = 3 the nearest labels are +1, −1, +1. Predict +1. Squared distances preserve the ranking. If asked for the distances themselves, report √5, √13, 5 and √10 in the original row order. (L8, pp. 35–36.)

Euclidean distance is √Σ(xⱼ−zⱼ)² and Manhattan distance is Σ|xⱼ−zⱼ|. The Minkowski family uses (Σ|xⱼ−zⱼ|ᵖ)¹⁄ᵖ, with p ≥ 1. Cosine distance is 1−(x·z)/(‖x‖‖z‖) for nonzero vectors. For nonempty set union, Jaccard distance is 1−|A∩B|/|A∪B|. Irrelevant dimensions can obscure useful neighbours. Evaluate candidate k values with cross-validation on the training data. In five-fold validation, each fifth is held out once, preprocessing is fitted inside each training fold, and the mean validation result guides k. Refit using all training data, then evaluate once on the separate test data. (L8, pp. 37–45.)

## k-means

Start with the given k centres. For one iteration, assign each point to its nearest **old** centre, then replace each centre by its assigned points’ coordinate-wise mean. Repeat until assignments or centres stabilize. Record the tie rule if needed. For Euclidean k-means the within-cluster objective is J = ΣₖΣᵢ∈Cₖ‖xᵢ−cₖ‖². Each assignment and mean-update step can only decrease or preserve J. Different initial centres can give different local solutions. (Eighth class. L9, pp. 15–37.)

**Original iteration.** For 1, 2, 4, 10, 11 with initial centres 1 and 4, the first assignment is {1,2} and {4,10,11}. New centres are 1.5 and 25/3. Now 4 is closer to 1.5, so the next assignment is {1,2,4} and {10,11}. New centres are 7/3 and 10.5. No point moves on the next assignment. The final J is 14/3 + 1/2 = 31/6. A centroid can fall between observations.

To choose k, plot the objective against k and look for the elbow where an extra cluster buys little further reduction. Choosing the smallest possible objective alone would eventually allow a centre per point. Multiple starts help with initialization. Ordinary k-means gives hard membership and favours compact groups. Different densities, sizes, outliers or curved shapes can give poor partitions. A Gaussian mixture can assign probabilities of membership and model different spreads. Kernel k-means can capture curved structure in the original space. (L9, pp. 36–45.)

## Hierarchical clustering

In agglomerative clustering start with one cluster per observation, merge the closest pair under the specified linkage, then recompute distances to the new cluster. Continue to one cluster. Divisive clustering starts with one group and splits it. A dendrogram records the order and height of the merges. A cut at a chosen height selects the groups. A flat partition comes from k-means at a specified k, while the tree can be read at several levels. (Eighth class, distance-matrix and dendrogram exercise. L9, pp. 47–60.)

| Linkage | Distance between clusters A and B |
| --- | --- |
| Single (MIN) | Smallest distance across all cross-cluster pairs. A chain of close neighbours can connect distant endpoints. |
| Complete (MAX) | Largest distance across cross-cluster pairs. A merge must accommodate the farthest endpoints. |
| Average | Mean of all cross-cluster pair distances. The number of pairs is the product of the two cluster sizes. |
| Centroid | Distance between the two vector means. |

For an original example, let the points be 0, 2, 5, 11. First merge 0 and 2 at distance 2. From {0,2} to {5}, single linkage gives 3, complete gives 5, average gives 4, and centroid gives |1−5| = 4. Under single linkage the subsequent merge heights are 3 and 6. Under complete linkage they are 5 and 11. A horizontal cut at height 4 therefore gives two single-link clusters but three complete-link clusters.
