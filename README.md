# EUDR Deforestation Compliance — Ethiopian Coffee

Exploring whether satellite features can resolve a known EUDR compliance gap: distinguishing shade-grown/agroforestry coffee from natural forest — a documented weakness in global forest datasets (JRC, Hansen, ESA WorldCover) that hits smallholder origins like Ethiopia hardest.

## Why

EUDR requires proof a plot wasn't forest cleared after Dec 31, 2020. No existing global dataset fully implements EUDR's legal forest definition at the needed precision — only 2 of 21 evaluated maps satisfy all EUDR criteria, and even JRC's own EUDR reference map admits it underestimates agroforestry. Ethiopia's dense coffee agroforestry sits right in that gap.

## Phases

- **Phase 1 (Brazil):** Pixel-level Random Forest proof of concept, Sentinel-2 + MapBiomas.
- **Phase 2 (Mato Grosso, Brazil):** Seasonal composites, 43 engineered features, RF/XGBoost/LightGBM ensemble. AUC 0.9858. SWIR beat NDVI as the key separator.
- **Phase 3 (Ethiopia, zone-level):** K-Means/HDBSCAN clustering across 10 coffee zones. Surfaced the core problem: agroforestry and wild forest share overlapping spectral signatures.
- **Phase 3.2 (Ethiopia, woreda-level):** Re-clustered on 131 woredas with climate-leakage features removed. Produced 4 validated landscape clusters (Intact Forest-Coffee, Degraded and Accelerating, Smallholder Mosaic, Historically Cleared). Cross-cluster model transfer fails hard (0.209 avg AUC drop), confirming landscape type matters.

## Key Findings

- SWIR > NDVI for forest/cropland separation
- Sentinel-1 SAR is the strongest signal in fragmented agroforestry landscapes
- Cluster identity ranks 4th of 24 features by SHAP importance
- **Core bottleneck: ground-truth label quality in agroforestry zones, not model architecture**

## Stack

Google Earth Engine + Colab · Sentinel-1/2 · JRC TMF · Hansen GFC · ESA WorldCover · LightGBM/XGBoost/RF · GEE project `forest-497606`

## Status

Clustering validated. Not production-ready. Next: field-verified ground truth for agroforestry clusters (C0, C2).
