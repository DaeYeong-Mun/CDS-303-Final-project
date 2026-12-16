# Patterns of Urban Mobility: Explainable Clustering of Seoul's Bike-Share Stations

**CDS 303: Scientific Data Mining · Final Project · Team 8**  
Dae Yeong Mun · Oscar Molina Romualdo

An explainable cluster analysis of Seoul's public bike-share system, Ttareungi (따릉이), using 18,511,943 trip records from January–June 2026.

**Project website:** [Project overview](https://daeyeong-mun.github.io/CDS-303-Final-project/)

## Research question

What distinct usage profiles do Seoul's Ttareungi bike-share stations show from January to June 2026, and which behavioral characteristics best explain these differences?

The intended audience is Seoul Facilities Corporation's Ttareungi operations team and the Seoul Metropolitan Government. We examine how station profiles could inform further investigation of bicycle redistribution, station management and service planning.

## Project reports and materials

| Deliverable | Link |
|---|---|
| Final Project 1 — Data Integration and Preparation | [Report](Data%20Integration%20and%20Preparation.md) |
| Final Project 2 — Principal Component Analysis | [Report](PCA.md) |
| Final Project 3 — Clustering, Classification and Explainable AI | [Final report](Final%20Project%20Report.md) |
| Complete Python implementation | [Bike-S.ipynb](notebooks/Bike-S.ipynb) |
| Research framework | [Paper summary](Paper%20Summary.md) |
| Feature definitions | [Variable selection](Variable%20Selection.md) |
| Supplementary data | [Supplementary dataset](Supplementary%20Dataset.md) |
| Visualizations | [Figures](figures/) |

## Methodology and results

We follow the explainable cluster analysis framework discussed in the paper summary: data preparation, dimensionality reduction, clustering, classification and interpretation using SHAP.

| Stage | Main result |
|---|---|
| Data integration | 18,511,943 trips, 492,721 station-date observations, 181 days of weather data |
| Feature preparation | 2,777 retained stations and 10 standardized behavioral features |
| PCA | Five components explain 87.2% of variance in the final analysis; the earlier four-component report retained 81.0% |
| K-means | Four profiles; mean silhouette 0.220 |
| Random Forest | 92.8% mean cross-validation accuracy; 94.1% test accuracy |
| SHAP | Morning peak share, night share and morning net flow are the leading global features |

| Final station profile | Stations |
|---|---:|
| Morning-departure commuter | 971 |
| Balanced all-day and night | 1,075 |
| Morning-arrival commuter | 507 |
| Leisure and long-trip | 224 |

The results suggest that timing, direction and characteristics of bicycle usage distinguish station profiles more strongly than total rental volume. These profiles provide a starting point for investigating station-specific operational needs. The clusters overlap, and the classifier reproduces labels generated from the full station dataset rather than independently observed station types. SHAP explains the classifier, not causal effects or rider intentions.

## Data access and reproduction

The raw trip file exceeds GitHub's file-size limit, so download the source data using the following links. The exact filenames below match the notebook's input paths. Use the January 1–June 30, 2026 study period for the rental and weather data.

| Required input | Source and access instructions | Filename in notebook directory |
|---|---|---|
| Individual bike rental history | [Seoul Open Data Plaza OA-15182](https://data.seoul.go.kr/dataList/OA-15182/F/1/datasetView.do); use the combined January–June file | `서울특별시 공공자전거 대여이력 정보_전체_2601-2606.csv` |
| Daily rental summary | [Seoul Open Data Plaza OA-14994](https://data.seoul.go.kr/dataList/OA-14994/F/1/datasetView.do); download January–June daily rental counts | `서울특별시 공공자전거 일별 대여건수_26.1-6.csv` |
| Daily weather | [KMA Open MET Data Portal](https://data.kma.go.kr/data/grnd/selectAsosRltmList.do?pgmNo=36); ASOS daily observations, Seoul station 108; login may be required | `seoul_weather_2026_01-06.csv` |
| Station coordinates | [Seoul Open Data Plaza OA-13252](https://data.seoul.go.kr/dataList/OA-13252/F/1/datasetView.do); use the station information dataset used in this project | `station_locations.csv` |
| District boundaries | [datainworld/administrative_district](https://github.com/datainworld/administrative_district); prepare the Seoul district GeoJSON with 25 districts matching the project file | `seoul_district_boundaries.geojson` |
| English station lookup | Optional locally generated file; the notebook creates it from the trip data if absent. For exact replication of the saved name-coverage check, use the original project lookup if available. | `station_lookup_en.csv` |

The CSV inputs are read using CP949 encoding (the optional generated station lookup uses the default UTF-8 encoding). The GeoJSON is read using UTF-8. Korean column names are translated inside the notebook. Additional context datasets are documented in the [Supplementary Dataset report](Supplementary%20Dataset.md), but subway, cycleway and population data are not required for the final model.

### Running the notebook

1. Clone or download this repository and place the required data files in `notebooks/`, beside `Bike-S.ipynb`. Keep only the combined January–June trip CSV matching the trip-file prefix in that directory: the notebook aggregates the first matching file.
2. Create a Python environment (the saved notebook used Python 3.13.9) and install the dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Start Jupyter from the `notebooks/` directory and open `Bike-S.ipynb`.
4. Restart the kernel and run all cells in order. The first run aggregates the full trip file in chunks; subsequent runs reuse the locally generated `.bike_cache` when the recorded input metadata is unchanged. To force a fresh aggregation, set `FORCE_REBUILD = True` in the station-feature aggregation cell. Do not use a cache obtained from an untrusted source.
5. Compare the results with the saved outputs and the final report. The main model settings are fixed at five PCA components, four clusters and a 300-tree Random Forest. The K-means and Random Forest seeds are 2025.

The original data snapshots are important for exact reproduction because station metadata may change over time. The source links above identify the datasets; they do not guarantee that later downloads will contain the same station metadata. Seoul Open Data Plaza datasets are attributed under KOGL Type 1 as documented in the supplementary report; KMA and district-boundary data are subject to their respective source terms.

## Generative AI disclosure

Generative AI was used to assist with organizing project materials, improving the layout of visualizations and reports, and modifying and debugging code. In particular, it helped improve the efficiency of the notebook by implementing a caching process for the large rental dataset, reducing the need to repeatedly process the raw data. AI was also used to assist with organizing, presenting the analytical results and revising project documentation. The reported findings are based on the actual dataset and notebook outputs.
