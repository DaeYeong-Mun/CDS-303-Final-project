# Patterns of Urban Mobility: Explainable Clustering of Seoul’s Bike-Share Stations

**CDS 303 — Scientific Data Mining | Final Project 3 | Team 8**  
Dae Yeong Mun and Oscar Molina Romualdo

## 1. Research question and intended audience

What distinct usage profiles do Seoul's Ttareungi bike-share stations show from January to June 2026, and which behavioral characteristics best explain these differences?

Our intended audience is the Ttareungi operations team at Seoul Facilities Corporation and the Seoul Metropolitan Government. Knowing how stations are used, rather than only how many rentals occur, may help operators identify where and when to investigate different bicycle redistribution, availability and maintenance needs. We follow the explainable cluster analysis framework discussed in our [paper summary](Paper%20Summary.md): data preparation, dimensionality reduction, clustering, classification and interpretation using SHAP.

## 2. Data integration and PCA

Our primary dataset contains 18,511,943 individual rental records from January 1 to June 30, 2026. We aggregated rentals by station and date, joined daily weather observations from Seoul ASOS station 108 by date, and matched station metadata by station ID. The unit of the final analysis is the rental station, not the individual trip. Weather is descriptive context and is not an input to PCA or clustering.

| Validation and preparation | Result |
|---|---:|
| Trip records | 18,511,943 |
| Daily weather observations | 181 |
| Unique station-date observations | 492,721 |
| Duplicate station-date pairs / unmatched weather dates | 0 / 0 |
| Stations before filtering | 2,807 |
| Stations with fewer than 50 rentals excluded | 30 |
| Stations retained | 2,777 |
| Final behavioral variables | 10 |

Median trip distance was removed because it was strongly correlated with median duration (r = 0.91). We clipped the remaining behavioral features at the first and 99th percentiles and standardized them before applying PCA. The official daily rental summary reports 17,978,991 rentals, 532,952 fewer than the trip data (2.88% of the trip total). The difference remains unexplained; we use the trip records consistently.

| Component | Explained variance | Cumulative variance | Interpretation |
|---|---:|---:|---|
| PC1 | 31.8% | 31.8% | Morning versus evening commuter direction |
| PC2 | 25.3% | 57.0% | Leisure-oriented versus everyday usage |
| PC3 | 12.7% | 69.8% | Nighttime usage |
| PC4 | 11.3% | 81.0% | Overall rental activity |
| PC5 | 6.2% | 87.2% | Secondary round-trip contrast |

In our earlier PCA report, four components met the Kaiser criterion and explained approximately 81% of the variance. For the final clustering model, we retained a fifth component to preserve an additional 6.2 percentage points of behavioral variation. This is an exploratory choice rather than evidence that five is statistically optimal. The scores remain unwhitened, so components explaining more variance have greater influence on Euclidean distances.

For detailed preprocessing and PCA results, see [Project 1: Data Integration and Preparation](Data%20Integration%20and%20Preparation.md) and [Project 2: PCA](PCA.md). The final analysis and updated PCA figures are in the [Python notebook](notebooks/Bike-S.ipynb).

## 3. Clustering methodology and evaluation

We selected K-means because the five retained PCA scores provide a numerical representation of station behavior in a reduced-dimensional space. We used k-means++ initialization, ten restarts and a random seed of 2025. To determine a reasonable number of clusters, we compared the elbow and silhouette scores for k = 2–6 and constructed a Ward hierarchical dendrogram. We also examined the Ward dendrogram using all ten standardized features as a supporting check.

| Number of clusters | Within-cluster sum of squares | Mean silhouette |
|---:|---:|---:|
| 2 | 18,567.829 | 0.230 |
| 3 | 15,057.677 | 0.252 |
| 4 | 12,611.010 | 0.220 |
| 5 | 11,450.001 | 0.200 |
| 6 | 10,531.412 | 0.192 |

![Elbow plot](figures/final_elbow.png)

![Mean silhouette by number of clusters](figures/final_silhouette_by_k.png)

The reduction in inertia becomes smaller after four clusters. Although three clusters have the highest silhouette score, four clusters provide a practically useful distinction, especially for the 224 leisure-oriented stations. The five-PC Ward dendrogram shows a four-group cut between merge heights 46.6 and 70.3, a gap of 23.7. The full ten-feature tree provides similar support, with a four-group gap of about 22.5.

![Ward dendrogram on five principal components](figures/final_ward_pca.png)

![Full Ward dendrogram on ten standardized features](figures/final_ward_all_stations.png)

The final four-cluster solution has a mean silhouette of 0.220. Across three additional K-means runs with different seeds, mean adjusted Rand index (ARI) is 0.999, suggesting that initialization has little effect. Agreement with the Ward four-group cut is moderate (ARI = 0.484). These results support a useful four-profile interpretation, but the modest silhouette and method-dependent assignments indicate that the groups overlap.

![Four clusters in the PC1–PC2 plane](figures/final_clusters_pc1_pc2.png)

The first two components show the main behavioral directions. The final assignments also use PC3–PC5, so overlap in this two-dimensional figure does not necessarily imply identical station behavior.

## 4. Cluster profiles and interpretation

| Cluster | Stations | Share | Mean silhouette | Negative silhouette |
|---|---:|---:|---:|---:|
| 1 — Morning-departure commuter | 971 | 35.0% | 0.238 | 1.5% |
| 2 — Balanced all-day and night | 1,075 | 38.7% | 0.221 | 0.0% |
| 3 — Morning-arrival commuter | 507 | 18.3% | 0.202 | 12.2% |
| 4 — Leisure and long-trip | 224 | 8.1% | 0.179 | 21.9% |

Percentages are rounded independently. The following table presents cluster means of the original, unclipped station-level behavioral features, not pooled rental percentages.

| Feature | Cluster 1 | Cluster 2 | Cluster 3 | Cluster 4 |
|---|---:|---:|---:|---:|
| Total rentals per station | 6,049 | 7,065 | 6,879 | 6,946 |
| Morning peak share | 29.9% | 16.0% | 13.7% | 13.2% |
| Evening peak share | 18.6% | 24.2% | 35.7% | 27.7% |
| Night share | 9.1% | 15.4% | 7.8% | 10.6% |
| Weekend share | 25.4% | 26.7% | 18.5% | 34.8% |
| Median trip duration (min) | 10.1 | 11.7 | 11.2 | 22.6 |
| Round-trip share | 9.6% | 8.8% | 8.4% | 15.3% |
| Morning net flow | −0.474 | −0.044 | +0.371 | +0.004 |
| Evening net flow | +0.166 | −0.006 | −0.366 | −0.018 |
| Log rental volume | 3.644 | 3.711 | 3.672 | 3.589 |
| Non-member share | 0.6% | 0.8% | 0.8% | 2.8% |

Morning and evening peak shares use weekday rentals as the denominator (07:00–09:59 and 17:00–19:59). Night covers 22:00–04:59. Net flow is (returns − rentals) divided by (returns + rentals) during the respective peak period. Positive values indicate relatively more returns; negative values indicate relatively more rentals.

![Standardized behavioral profiles](figures/final_cluster_profiles.png)

**Cluster 1 — Morning-departure commuter stations.** These stations have the highest morning peak share (29.9%) and the lowest morning net flow (−0.474). In the evening the flow reverses, suggesting that bicycles leave these stations in the morning and return later in the day. Several representative stations are near apartment complexes, which is consistent with a residential-origin interpretation.

**Cluster 2 — Balanced all-day and night stations.** The largest group has nearly balanced morning and evening flows and the highest nighttime share (15.4%). Many representative stations are near subway exits and markets. Rather than a strong directional commute pattern, this group exhibits more balanced usage throughout the day.

**Cluster 3 — Morning-arrival commuter stations.** These stations exhibit the opposite pattern to Cluster 1. Bicycles accumulate relatively more in the morning (+0.371) and leave relatively more in the evening (−0.366). Their evening peak share is the highest (35.7%) and weekend share the lowest (18.5%). Stations in employment districts support a workplace-destination interpretation.

**Cluster 4 — Leisure and long-trip stations.** Median trips last 22.6 minutes on average across stations, compared with 11.9 minutes overall. This group also has the highest weekend, round-trip and non-member shares. Representative stations near the Han River and parks suggest recreational usage, although individual trip purposes are not observed.

![Silhouette distributions by cluster](figures/final_silhouette_by_cluster.png)

Clusters 3 and 4 contain more ambiguous stations than the first two groups. Cluster 4 is distinctive in its average profile but still overlaps with other stations at the boundaries. The clusters should therefore be interpreted as usage profiles rather than fixed station categories.

![Station profiles across Seoul](figures/final_station_map.png)

All 2,777 stations retained for clustering passed the coordinate range check and appear on the map. Morning-arrival stations are concentrated in several employment districts, morning-departure stations are more common in outer residential areas, and leisure stations follow the Han River and parks. Balanced stations appear throughout the city. This is consistent with the profiles, even though location was not used to form the clusters. One mapped station lies outside the district boundaries and requires coordinate verification. Land-use and rider-purpose interpretations remain plausible explanations rather than directly measured characteristics.

### Additional feature distribution checks

The boxplots below compare the three features with the greatest separation between standardized cluster means. They show differences in the typical values as well as overlap between individual stations; outliers are hidden for display only.

![Feature distribution by cluster — 1](figures/final_cluster_distribution_1.png)

![Feature distribution by cluster — 2](figures/final_cluster_distribution_2.png)

![Feature distribution by cluster — 3](figures/final_cluster_distribution_3.png)

## 5. Classification methodology and performance

We used a Random Forest to predict the final K-means labels from the ten original behavioral variables, rather than the principal components. This makes it possible to explain cluster membership in terms of variables that are meaningful to the intended audience. Random Forest can capture nonlinear relationships between variables and is compatible with TreeSHAP.

The forest uses 300 trees and random seed 2025. We used an 80/20 stratified train-test split (2,221 training and 556 test stations) and five-fold stratified cross-validation on the training set. No hyperparameter search was used because our goal was to explain the cluster labels, not maximize classification performance.

| Cross-validation metric | Mean | Standard deviation |
|---|---:|---:|
| Accuracy | 0.928 | 0.011 |
| Macro F1 | 0.918 | 0.010 |
| Weighted F1 | 0.928 | 0.011 |

| Test class | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| Cluster 1 | 0.944 | 0.959 | 0.951 | 194 |
| Cluster 2 | 0.939 | 0.935 | 0.937 | 215 |
| Cluster 3 | 0.940 | 0.922 | 0.931 | 102 |
| Cluster 4 | 0.933 | 0.933 | 0.933 | 45 |
| Macro average | 0.939 | 0.937 | 0.938 | 556 |
| Weighted average | 0.941 | 0.941 | 0.941 | 556 |

**Test accuracy: 94.1%.**

![Row-normalized confusion matrix](figures/final_confusion_matrix.png)

The classifier reproduces all four clusters well, including the smallest group. Most errors occur between similar profiles; for example, 5.9% of Cluster 3 test stations were predicted as Cluster 2. This supports the use of the classifier to interpret the existing cluster labels. However, the PCA and K-means model were fitted using all stations, including the eventual test stations. The evaluation measures fidelity to a fixed clustering solution, not independent predictive generalization or validation of actual station categories.

## 6. SHAP analysis and interpretation

We used TreeExplainer on the trained Random Forest and the 556 held-out stations. Positive SHAP values increase the model's predicted probability for a particular class relative to its baseline, while negative values decrease it. We checked that the SHAP contributions plus the baseline reconstruct the model's predicted probabilities. Global importance is the mean absolute SHAP value across test stations and classes, weighting the four outputs equally.

| Feature | Mean absolute SHAP |
|---|---:|
| Morning peak share | 0.09353 |
| Night share | 0.07173 |
| Morning net flow | 0.05855 |
| Evening peak share | 0.05599 |
| Evening net flow | 0.04437 |
| Weekend share | 0.04038 |
| Non-member share | 0.02489 |
| Median trip duration | 0.02125 |
| Round-trip share | 0.00891 |
| Log rental volume | 0.00285 |

![Global SHAP importance](figures/final_shap_global.png)

The most influential variables describe the timing and direction of usage. Log rental volume is the least influential feature. This is especially important because it suggests that a station's profile is distinguished more by how it is used than by how many trips originate there.

### Cluster-specific explanations

Each beeswarm presents contributions for one class output across all held-out stations, including stations belonging to other classes. Red indicates higher feature values and blue indicates lower values. Values to the right increase that class's predicted probability relative to the baseline.

![Cluster 1 SHAP beeswarm](figures/final_shap_cluster_1.png)

Cluster 1 is primarily associated with higher morning peak share and lower morning net flow. Lower night share also contributes positively. This agrees with the morning-departure pattern in the descriptive profile.

![Cluster 2 SHAP beeswarm](figures/final_shap_cluster_2.png)

Cluster 2 is distinguished by higher nighttime usage and lower morning peak usage. Both the lowest and highest evening-share quartiles have negative mean SHAP contributions, suggesting a nonlinear relationship in which the balanced profile is associated with intermediate evening shares.

![Cluster 3 SHAP beeswarm](figures/final_shap_cluster_3.png)

Cluster 3 is favored by higher evening peak share, lower evening net flow and lower weekend usage. Higher morning net flow also increases its predicted probability. These relationships are consistent with the morning-arrival commuter profile.

![Cluster 4 SHAP beeswarm](figures/final_shap_cluster_4.png)

Cluster 4 is primarily distinguished by higher non-member share, longer trips and greater weekend usage. These features are more important for explaining this group than their global ranking suggests. Its SHAP values are concentrated among fewer stations, which is consistent with its relatively small share of the dataset.

![SHAP importance by cluster](figures/final_shap_by_cluster.png)

### Comparison with descriptive cluster profiles

| Cluster | Three most influential class-specific features | Profile difference (SD) | Higher minus lower quartile mean SHAP |
|---|---|---|---|
| 1 | Morning peak share; morning net flow; night share | +1.03; −0.86; −0.44 | +0.424; −0.266; −0.200 |
| 2 | Night share; morning peak share; morning net flow | +0.76; −0.45; +0.17 | +0.387; −0.311; +0.106 |
| 3 | Evening peak share; evening net flow; weekend share | +1.37; −1.33; −1.18 | +0.234; −0.192; −0.183 |
| 4 | Non-member share; median duration; weekend share | +2.20; +2.20; +1.61 | +0.096; +0.086; +0.111 |

For each cluster, the three most influential class-specific features have SHAP directions consistent with the descriptive profile. However, the rankings are not identical across groups. Non-member share ranks seventh globally but first for Cluster 4, while morning peak share ranks first globally but fourth for Cluster 4. The global summary alone would therefore understate the characteristics that distinguish the leisure profile. These comparisons show what the classifier uses to reproduce the clusters; they do not establish causal effects.

## 7. Key findings and practical implications

The analysis identified four usage profiles among Seoul's 2,777 stations. Commuting direction, nighttime usage and recreational characteristics distinguish the profiles more than total rental volume. PCA identified these underlying dimensions, clustering grouped stations with similar behavior, and Random Forest with SHAP provided a way to explain those groupings using the original variables.

| Station profile | Operational question to investigate |
|---|---|
| Morning-departure commuter | Would overnight or early-morning replenishment improve bicycle availability before 07:00? |
| Balanced all-day and night | Should overnight bicycle availability be monitored more closely? |
| Morning-arrival commuter | Would mid-morning bicycle pickup or additional dock capacity help accommodate morning arrivals? |
| Leisure and long-trip | Would weekend supply, inspections and first-time-user guidance be especially useful near parks and the Han River? |

The first and third profiles may be considered together when investigating bicycle redistribution because their morning and evening flows are opposite. However, we do not know whether individual stations experience shortages or capacity problems. These findings provide a basis for further operational investigation, not a proven redistribution schedule.

## 8. Limitations and future improvements

The analysis covers only six months, from winter into early summer. Station opening dates are unknown, and the trip records and daily summary differ by 2.88%. Citywide weather data cannot distinguish local conditions, and weather effects cannot be separated reliably from seasonality with the current descriptive analysis. Future work could use a full year of records and account for season, weekday effects and station availability.

The mean silhouette of 0.220 shows that the clusters overlap. Although the solution is stable across random seeds, stability across periods has not been evaluated. PCA also excludes 12.8% of standardized-feature variance. Alternative clustering methods and time-based validation could help determine whether these profiles are reproducible.

Random Forest predicts labels derived from the same dataset, and SHAP explains the classifier rather than actual travel intentions or causal effects. Additional information about land use, subway accessibility, population, station capacity, available bicycles and empty-station events would help evaluate both the interpretations and operational recommendations.

## Conclusion

Our findings suggest that understanding the timing, direction and characteristics of bicycle usage may be more useful for station-specific planning than considering rental volume alone. By combining PCA, clustering, classification and SHAP, we were able to identify distinct behavioral profiles and explain which variables distinguish them. The results provide a starting point for investigating different station management needs across Seoul.

## Supporting materials

- [Python notebook with code, saved outputs and additional diagnostics](notebooks/Bike-S.ipynb)
- [Data integration and preparation](Data%20Integration%20and%20Preparation.md)
- [Principal component analysis](PCA.md)
- [Data sources and access instructions](README.md#data-access-and-reproduction)
- [Paper summary](Paper%20Summary.md)
