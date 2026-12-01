# SIH26042 — Heritage Circuit Clustering Dashboard

A self-contained, responsive UI/UX prototype for thematic and geo-thematic clustering of Sikkim monastery sites.

## Run
Open `index.html` in a modern browser. No server, build process, or internet connection is required.

## Included
- Dashboard overview with KPI cards and interactive charts
- Thematic vs geo-thematic mode switch
- Agglomerative hierarchical clustering (Gower distance + complete/average linkage) implemented in JavaScript
- Adjustable cluster count, linkage, and persona weights
- Cluster explorer, monastery table, site details, and CSV upload
- Download current clustered output as CSV
- Tourism arrivals trend (illustrative until official series is uploaded)
- Validation comparison against reference circuit IDs when provided in uploaded CSV

## Data note
The bundled 30-site demo records are synthetic/illustrative and must not be presented as verified official site facts. Replace them by importing your processed dataset CSV. CSV columns supported include:
`monastery_name`, `latitude`, `longitude`, `established_year`, `architecture_era`, `sect_lineage`, `major_festival`, `elevation_m`, `distance_from_gangtok_km`, `distance_from_nearest_hub_km`, `road_access_mode`, `trek_distance_km`, `indian_permit_required`, `foreign_permit_required`, `accessibility_score_1to5`, `seasonal_disruption_risk`, `footfall_prominence_tier`, `tourism_board_promoted`, `reference_circuit_id`.

## Methods
Mixed numeric/categorical fields use Gower-style distance; numeric features are range-normalized and categorical/boolean fields use mismatch distance. Geo-thematic mode includes latitude/longitude. Complete and average linkage are supported. Clusters are cut at the selected K.

Metrics: silhouette (precomputed distance), cophenetic correlation, and—when a reference circuit column is available—purity, ARI, and NMI.
