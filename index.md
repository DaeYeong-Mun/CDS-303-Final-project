# CDS 303 Final Project

**Team 8 — Dae Yeong Mun and Oscar Molina Romualdo**

## Patterns of Urban Mobility: Explainable Clustering of Seoul’s Bike-Share Stations

This project examines the different usage patterns of Seoul's public bicycle rental system, Ttareungi. Our goal is to understand how stations differ in timing of use, trip duration, rider mix and bicycle flows, and which characteristics distinguish the resulting profiles.

## Research question and intended audience

What distinct usage profiles do Seoul's Ttareungi bike-share stations show from January to June 2026, and which behavioral characteristics best explain these differences?

The findings are intended for the Ttareungi operations team at Seoul Facilities Corporation and the Seoul Metropolitan Government as a starting point for investigating station-specific management needs.

## Project reports

1. [Final Project 1 — Data Integration and Preparation](Data%20Integration%20and%20Preparation.md)
2. [Final Project 2 — Principal Component Analysis](PCA.md)
3. [Final Project 3 — Clustering, Classification and Explainable AI](Final%20Project%20Report.md)

[Complete Python notebook](https://github.com/DaeYeong-Mun/CDS-303-Final-project/blob/main/notebooks/Bike-S.ipynb) · [GitHub repository and data access instructions](https://github.com/DaeYeong-Mun/CDS-303-Final-project)

## Summary of the completed analysis

### Data integration and PCA

We integrated 18,511,943 individual rentals with 181 daily weather observations. The integrated dataset contains 492,721 unique station-date observations. After excluding 30 stations with fewer than 50 rentals, we retained 2,777 stations and ten behavioral variables for PCA.

The earlier PCA analysis retained four components (81.0% of explained variance). For the final clustering analysis we retained five components (87.2%), describing commuting direction, leisure versus everyday usage, nighttime usage, overall station activity and a secondary round-trip contrast. Weather and location are not inputs to clustering.

### Clustering and classification

Four usage profiles were identified using K-means on the five retained PCA scores. The mean silhouette score of 0.220 indicates overlapping profiles. A Random Forest using the ten original behavioral variables achieved 94.1% test accuracy in reproducing the fixed K-means labels.

| Profile | Stations |
|---|---:|
| Morning-departure commuter | 971 |
| Balanced all-day and night | 1,075 |
| Morning-arrival commuter | 507 |
| Leisure and long-trip | 224 |

![Geographic distribution of station profiles](figures/final_station_map.png)

### Explainable AI and practical implications

SHAP identified morning peak share, nighttime share and morning net flow as the leading global features. The leisure profile was distinguished primarily by non-member usage, trip duration and weekend usage. Rental volume had the lowest global importance.

Understanding these different profiles may help operators investigate time-specific bicycle redistribution, overnight bicycle availability and weekend supply needs. The profiles and SHAP explanations are not evidence of causal effects, and additional inventory and capacity data would be necessary to evaluate operational recommendations.

## Supporting documents

- [Paper summary](Paper%20Summary.md)
- [Variable selection](Variable%20Selection.md)
- [Supplementary dataset and source links](Supplementary%20Dataset.md)
- [Repository README, reproduction instructions and AI disclosure](https://github.com/DaeYeong-Mun/CDS-303-Final-project/blob/main/README.md)
