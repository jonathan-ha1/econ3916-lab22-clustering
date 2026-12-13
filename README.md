# Clustering Economies with K-Means

## Objective
I grouped 209 economies by 10 World Bank development indicators with K-Means and checked how well those groups line up with the World Bank's own income groups.

## Methodology
- Loaded a saved copy of 10 World Bank development indicators, dropped the 47 regional and income-group aggregates, and kept the 209 countries with at least 6 of the 10 indicators.
- Filled each missing value with its column's median and recorded which values were filled. 18.2% of the Gini values had to be filled, the most of any indicator.
- Standardized all 10 indicators with StandardScaler so each one has mean 0 and standard deviation 1, since GDP per capita would otherwise control the distances.
- Fit K-Means with K=4, k-means++ starts, one start and random seed 42.
- Ran K-Means for every K from 2 to 10 and recorded the WCSS for an elbow plot and the silhouette score for each K.
- Used PCA to draw the clusters on the first two principal components.
- Cross-tabulated the clusters against the World Bank's income groups.
- Wrote my own prompt asking an AI for a function that chooses K by silhouette, then checked its output against my Step 4 numbers.

## Key Findings
- The K=4 clusters were very uneven, with 53, 11, 51 and 94 countries.
- The silhouette was highest at K=2 with 0.2729, compared to 0.2065 at K=4. Even the best score is far below 1, so the groups overlap a lot.
- The first two principal components keep 54.8% of the variance, so the picture leaves out almost half of the spread.
- The clusters only partly match the income groups. One cluster is 50 of 51 High-income countries, but the 94-country cluster mixes 27 High-income economies with 50 Upper-Middle and 16 Lower-Middle ones. Many of those high-income members are small islands and territories, and 9 of them had three or more values filled with the median.
- My AI function matched on the first round. Both chosen K values, 2 and 4, and all 17 silhouettes were 0% apart from my numbers. When I changed n_init from 'auto' to 10, the K=2 score stayed at 0.2729, but every score from K=3 on changed by -3% to +28%, and the pick for K from 3 to 10 moved from 4 to 5. This shows the choice of K=4 depends on one random start.
