------------------------------------------------------------------------

## output: html_document

# Datasets

Below, find a list of all datasets used in the analysis, grouped by the
study variable they pertain to. All are acquired through Google Earth
Engine (GEE), whether directly through its Data Catalog or by
referencing a GEE asset made available by the source authors.

### Forest Classifications

| Subvariable | Dataset | About | Spatial Res. | Temporal Res. | Acquisition | Table Name |
|----------|---------------|----------------|---------|---------|-----------|----------|
| Primary Forest Agreement overlap | [Global 2020 Forest Classification for IPCC Aboveground Biomass Tier 1 Estimates, V1](https://developers.google.com/earth-engine/datasets/catalog/NASA_ORNL_global_forest_classification_2020_V1) (Hunka et al., 2024) | Primary, Old Secondary, Young Secondary (\>= 20 years) forest classes. Based on conservative agreement across other existing datasets. | 30m | 2020 | In GEE Data Catalog. | forest_ipcc $\rightarrow$ forest_pri |
| Primary Forest Agreement overlap | [EC JRC global map of forest types 2020, V1](https://developers.google.com/earth-engine/datasets/catalog/JRC_GFC2020_subtypes_V1#citations) (Bourgoin et al., 2026) | Classes for primary/naturally regenerating/planted. Based on many other datasets. | 10m | 2020 | In GEE Data Catalog. Use Primary Forest class. | forest_jrc $\rightarrow$ forest_pri |
| Primary Forest Agreement overlap | [JRC Tropical Moist Forests Annual Change Collection](https://forobs.jrc.ec.europa.eu/TMF/data) (Vancutsem et al., 2021) | Classification for TMF, including undisturbed/degraded/deforested/regrowth and important time series. Undisturbed = undisturbed over the 30 year time series they explored. | 30m | Annual, 1990-2025 | Copy asset into GEE. Use 2020 Annual, Undisturbed class. | forest_tmf $\rightarrow$ forest_pri |
| Primary Forest Agreement overlap | [Forest Typology (ForTy) 2020 v1.0](https://developers.google.com/earth-engine/datasets/catalog/projects_nature-trace_assets_forest_typology_forest_typology_2020_v1_0_collection) (Neumann et al., 2026) | Embeddings-based typology of primary, naturally regenerating, planted, plantation, tree crops/agroforestry | 10m | 2020 | In GEE Data Catalog. Use Primary Forest class. | forest_forty $\rightarrow$ forest_pri |
| Context only: IFL presence | [Intact Forest Landscapes for the year 2025](https://intactforests.org/data.ifl.html) (Potapov et al., 2017) | Classifying connected, large areas of undisturbed forest. | 30m | 2000, 2013, 2016, 2020, 2025 | Copy asset into GEE. Use 2025 extent. | forest_ifl |
| Context only: forest presence | [Global Land Cover and Land Use Change, 2000-2020](https://code.earthengine.google.com/f9f56ceb38ed9e911767c4014eeb536d) (Potapov et al., 2022) | Full land cover, forested classes are associated with GEDI L2-based height | 30m | Annual, 2000-2020 | Copy asset into GEE. Sample all land cover and forest-only simplified class. | forest_lclucforest |

### Anthropogenic Influence

| Subvariable | Dataset | About | Spatial Res. | Temporal Res. | Acquisition | Table Name |
|----------|--------------|----------------|--------|---------|-----------|-----------|
| Forest plantations | [EC JRC global map of forest types 2020, V1](https://developers.google.com/earth-engine/datasets/catalog/JRC_GFC2020_subtypes_V1#citations) (Bourgoin et al., 2026) | Classes for primary/naturally regenerating/planted. Based on many other datasets. | 10m | 2020 | In GEE Data Catalog. Use the Planted/Plantation Forest class | forest_jrc $\rightarrow$ anthro_all |
|  | [Forest Typology (ForTy) 2020 v1.0](https://developers.google.com/earth-engine/datasets/catalog/projects_nature-trace_assets_forest_typology_forest_typology_2020_v1_0_collection) (Neumann et al., 2026) | Embeddings-based typology of primary, naturally regenerating, planted, plantation, tree crops/agroforestry | 10m | 2020 | In GEE Data Catalog. Use classes 3-5 (Planted, Plantation, Tree Crops/Agroforestry). | forest_forty $\rightarrow$ anthro_all |
| Oil palm plantations | [Global Oil Palm Extent and Planting Year (1990-2021) v1.2](https://developers.google.com/earth-engine/datasets/catalog/BIOPAMA_GlobalOilPalm_v1_2?_gl=1*1dvqv5h*_up*MQ..*_ga*MzUxMzEzMDM3LjE3OTM4MDc5ODQ.*_ga_SM8HXJ53K2*czE3OTM4MDc5ODMkbzEkZzAkdDE3OTM4MDc5ODMkajYwJGwwJGgw) (Descals et al., 2024) | Classifications of industrial and smallholder oil palm plantations to exclude. They also have 30m planting year 1990-2021. | 10m | Annual, 2016-2021 | Copy asset into GEE. | anthro_oilpalm --\> anthro_all |
| Croplands | [Global annual cropland dynamics 2015 – 2024](https://glad.umd.edu/dataset/annual-croplands) (Khan et al., 2026) | Identifying active croplands | 30m | Annual, 2015-2024 | In GEE Data Catalog. Use classification band for extent, select 2020. | anthro_crop --\> anthro_all |
| Grasslands/Pastures | [GPW Annual Dominant Class of Grasslands v1](https://developers.google.com/earth-engine/datasets/catalog/projects_global-pasture-https://developers.google.com/earth-engine/datasets/catalog/projects_global-pasture-watch_assets_ggc-30m_v1_grassland_c#bands) (Parente et al., 2024) | Cultivated and natural/semi-natural grasslands with a deep time series. | 30m | Annual, 2000-2023 | In GEE Data Catalog. Use 2020 only. | anthro_gpw $\rightarrow$ anthro_all |

### Slope Filtering

| Subvariable | Dataset | About | Spatial Res. | Temporal Res. | Acquisition | Table Name |
|----------|--------------|----------------|---------|---------|-----------|-----------|
| Filtering for Slopes $\leq$ 20 degrees | [SRTM Digital Elevation Data Version 4](https://developers.google.com/earth-engine/datasets/catalog/CGIAR_SRTM90_V4#citations) (Jarvis et al., 2008) | Near-global, consistent, high quality elevation data, often used as a baseline. | 90m | 2000 | In GEE Data Catalog. | slope_srtm |

### Age

| Subvariable | Dataset | About | Spatial Res. | Temporal Res. | Acquisition | Table Name |
|----------|---------------|----------------|---------|---------|-----------|-----------|
| Years-Of-Regrowth (derived) | [JRC Tropical Moist Forests Annual Change Collection](https://forobs.jrc.ec.europa.eu/TMF/data) (Vancutsem et al., 2021) | Classification for TMF, including undisturbed/degraded/deforested/regrowth and important time series. | 30m | Annual, 1990-2025 | Copy asset into GEE. Use 2020 Annual, then count back where there has been continuous regrowth classified. | age_tmf_yearsofregrowth |
| Years-Post-Loss (derived) | [Hansen Global Forest Change v1.13 (2000-2025)](https://developers.google.com/earth-engine/datasets/catalog/UMD_hansen_global_forest_change_2025_v1_13) (Hansen et al., 2013) | Loss years for stand-replacing disturbances detected from Landsat time series | 30m | Annual, 2000-2025 | In GEE Data Catalog. Use 2000-2020, subtract lossyear from 2020. | age_gfc_yearspostloss |

### Aboveground Biomass

| Subvariable | Dataset | About | Spatial Res. | Temporal Res. | Acquisition | Table Name |
|----------|---------------|---------------|--------|----------|-----------|-----------|
| AGBD (Mg/ha) | [GEDI L4A Aboveground Biomass Density, Version 2.1](https://developers.google.com/earth-engine/datasets/catalog/LARSE_GEDI_GEDI04_A_002?_gl=1*1sanpqq*_up*MQ..*_ga*NzU3ODYzOTgzLjE3ODk2NzEyMTE.*_ga_SM8HXJ53K2*czE3ODk2NzEyMTEkbzEkZzAkdDE3ODk2NzEyMTEkajYwJGwwJGgw) (Dubayah et al., 2020) | Spaceborne LiDAR vector footprints with AGBD (Mg/ha) | 25m footprints | 2019-2024 with gaps | In GEE Data Catalog. Use Jan-Dec 2020 measurements, extract bands/attributes of interest, quality filter. | biomass_cci_agb |
| AGB (Mg/ha) | [ESA CCI Above-Ground Biomass for 2007, 2010, 2015-2022 (v6.0)](https://developers.google.com/earth-engine/datasets/catalog/ESA_CCI_Above_Ground_Biomass_V6_0) (Santoro and Cartus, 2024) | Gridded wall-to-wall AGBD (Mg/ha) | 100m | Annual, 2007, 2010, 2015-2022 | In GEE Data Catalog. Use 2020. | biomass_gedi_agbd |

### Forest Height

| Subvariable | Dataset | About | Spatial Res. | Temporal Res. | Acquisition | Table Name |
|----------|---------------|---------------|--------|----------|-----------|-----------|
| Canopy Top Height (m) | [GEDI L2A Vector Canopy Top Height (Version 3)](https://developers.google.com/earth-engine/datasets/catalog/LARSE_GEDI_GEDI02_A_003) (Dubayah et al., 2021) | Spaceborne LiDAR vector footprints of 3D canopy structure | 25m footprints | 2019-2024 with gaps | In GEE Data Catalog. Use Jan-Dec 2020 measurements, extract bands/attributes of interest, quality filter. | height_gedi_rh92, height_gedi_rh95, height_gedi_rh98 |
| AGB (Mg/ha) | [Global Land Cover and Land Use Change, 2000-2020: Terra Firma Forest Classes](https://developers.google.com/earth-engine/datasets/catalog/ESA_CCI_Above_Ground_Biomass_V6_0) (Potapov et al., 2022) | Land cover with forested classes differentiated by each m of height, from 3m to \$\ge\$25m. | 30m | 2000-2020 | In GEE Data Catalog. Use 2020. Classify "\>25" as 26, noting that taller trees are generalized beyond this threshold. | height_lcluc |
