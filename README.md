# econ3916-lab22-clustering
# Clustering Economies with K-Means

**Objective:** I grouped 209 economies by ten World Bank development indicators with K-Means and compared the groups with the World Bank's income groups.

## Methodology
- Loaded a saved copy of 10 World Development Indicators, removed 47 World Bank aggregates and the economies missing more than four indicators, which left 209.
- Filled missing values with each column's median and recorded which ones I filled; 18.2% of the Gini values were filled.
- Standardized the ten indicators with StandardScaler so GDP's scale did not decide the distances.
- Fitted K-Means with K=4 (k-means++, one start, random_state=42).
- Compared K from 2 to 10 with the elbow (WCSS) and the silhouette score.
- Drew the clusters on two principal components.
- Cross-tabulated the clusters against the World Bank's income groups.
- Wrote my own prompt asking an AI for a function that chooses K by silhouette, and checked its numbers against mine.

## Key Findings
- K=4 gave clusters of 53, 11, 51 and 94 countries. Average GDP per capita ran from 5,685.9 to 76,565.5. The 11-country cluster stood out on unemployment (22.4%) and the Gini index (47.7).
- The silhouette was highest at K=2 (0.2729), against 0.2065 at K=4. A best score of 0.27 means the groups overlap: development looks more like a continuum than separate types.
- The two principal components keep 54.8% of the variance.
- Clusters and income groups agree at the top: 50 of the 51 countries in cluster 2 are High income. The 94-country cluster mixes 50 Upper-Middle, 27 High and 16 Lower-Middle economies, and 15 of those 27 High-income economies had at least one value filled with the median.
- My AI prompt took 2 rounds. In round 1 the function returned only the chosen K, with no table of scores, and used its own K-Means settings (n_init=10, random_state=0). After round 2 it chose K=2 for K from 2 to 10 and K=4 for K from 3 to 10, and all 17 silhouettes matched mine (0% apart).
