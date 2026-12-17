# Glossary of Terms

## Concepts

- **Forest:** Land with woody vegetation where trees are at least 5m
  tall and canopy cover exceeds 10% ([FAO,
  2010](https://openknowledge.fao.org/handle/20.500.14283/ap861e); [Pan
  et al., 2013](https://doi.org/10.1146/annurev-ecolsys-110512-135914);
  [Bourgoin et al., 2026](https://doi.org/10.5194/essd-18-1331-2026)).
- **Primary Forest:** Old-growth, generally intact forest that has no
  recent disturbance history.
- **Secondary Forest:** Younger, successional forests recovering from
  disturbance that had completely removed old-growth forest.
- **Stand-replacing Disturbance:** Forest disturbance that results in
  the complete removal of a contiguous cluster of similar trees.
- **Deforestation:** Widespread and complete clearing of forested land.
- **Regrowth:** Consistent re-emergence of forested land (observed for
  at least 3 years) following deforestation/stand-replacing disturbance
  (observed loss of forest cover for over 2.5 years) ([Vancutsem et al.,
  2021](https://doi.org/10.1126/sciadv.abe1603)).
- **Forest Recovery:** Return of forest attributes to their average
  old-growth forest values over time, as succession occurs ([Poorter et
  al., 2021](https://doi.org/10.1126/science.abh3629)).
- **Aboveground Biomass:** Total living biomass above the ground,
  measured in units of mass per unit area ([Abbas et al.,
  2020](https://doi.org/10.3390/rs12203351)).

## Conditions of Analysis

- **Metric:** Variable that forest regrowth is measured through, either
  Biomass or Height.
- **Metric Source:** Data source that metric values are derived from,
  primarily GEDI, or an alternative source.
- **Scale:** Scale of analysis. From finest to coarsest: Ecoregion,
  Continent/Ecological Zone, Continent/Climate Zone, Ecological Zone,
  Climate Zone.
- **Model:** Type of statistical model used to predict regrowth
  trajectories, either Linear Regression or Chapman-Richards Growth.

## Used in Data Acquisition

- **Google Earth Engine (GEE):** Google Earth Engine, a cloud-based,
  open-access platform for code-driven remote sensing, used to acquire
  and pre-process data for this analysis in JavaScript.
- **Ecoregion:** Global terrestrial Ecoregions delineated by
  biodiversity and ecological function, per the
  [RESOLVE](https://www.arcgis.com/home/item.html?id=37ea320eebb647c6838c23f72abae5ef#overview)
  dataset ([Dinerstein et al.,
  2017](https://doi.org/10.1093/biosci/bix014)).
- **Primary Forest Agreement:** Conservative classification of Primary
  Forests that requires agreement/overlap of pixels across multiple
  datasets' "Primary Forest" classes ([*see datasets
  here*](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/01_Documentation/02_Datasets.md#forest-classifications)).
- **Anthropogenic Influence:** Any classified presence of cropland,
  grassland, pasture, plantation forest, planted forests, or
  agroforestry ([*see datasets
  here*](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/01_Documentation/02_Datasets.md#anthropogenic-influence)),
  excluded from this analysis of predominantly natural regrowth.
- **Tropical Moist Forests (TMF):** High-biomass and high-biodiversity
  moist forests in the tropical latitudes. TMF is primarily used in
  reference to the [EC JRC TMF
  dataset](https://forobs.jrc.ec.europa.eu/TMF/data), which monitors
  extent, typology, and changes in TMFs.
- **Years-Of-Regrowth:** Main proxy for forest age in this analysis,
  defined as the number of continuous years that a 30m TMF pixel was
  classified as "Regrowth" (following deforestation) for, via the TMF
  Annual Change dataset. Note that "Regrowth" requires that a pixel
  demonstrates 3+ years of forest re-emergence after 2.5+ years of
  complete forest loss, so this "age" framing is not exactly
  time-since-disturbance.
- **GEDI:** Main data source used for Biomass and Height measurements in
  this analysis. NASA's GEDI mission uses spaceborne lidar to create
  high-res, 3D measurements to estimate surface topography, canopy
  height metrics, canopy cover metrics, and vertical structure metrics
  ([Dubayah et al., 2022](https://doi.org/10.3334/ORNLDAAC/2056)).
- **Granule:** Units through which "packages" of GEDI footprints are
  collected.
- **Footprint/Footprint Point:** Points containing lidar waveform
  measurements of forest Height or Biomass via GEDI, at approximately a
  25m spatial resolution.

## Used in Results Processing

- **Google Colab:** A browser-based, openly accessible notebook coding
  interface used to process data results for this analysis in Python.

- **Scale Unit:** An individual sub-group that results are aggregated
  for based on the chosen scale (e.g. one Ecoregion, one Climate Zone, a
  particular Continent/Ecological Zone pair).

- **Primary Forest Median:** The key recovery benchmark that forest
  regrowth trajectories are compared to, calculated as the median
  Biomass or Height across an entire Scale Unit's collection of viable
  footprint points.

- **Linear Regression model:** Statistical model fitting a straight,
  constant trend, calculated as:

$$
y(x) = mx + b
$$

<div align="center">
  <p>y: Growth metric value after x years</p>
  <p>m: Slope, growth rate</p>
  <p>b: Intercept</p>
</div>


- **Chapman-Richards Growth model:** Statistical model fitting a
  flexible, non-linear (sigmoid) curve applicable to forest growth
  trends, calculated as:

$$
y(t) = A\left(1 - be^{-kt}\right)^{\frac{1}{1-m}}
$$

<div align="center">
  <p>y(t): Growth metric value after t years</p>
  <p>A: Maximum asymptote value to converge towards (set as the Primary Forest Median)</p>
  <p>b: Biological constraint, influenced by the size at the beginning (similar to the intercept)</p>
  <p>k: Rate parameter, influences how quickly the curve reaches the maximum</p>
  <p>m: Allometric constant, influences the shape of the curve and its inflection point</p>
</div>


- **Trajectory:** Model-based predictions of forest recovery progress
  and timelines, characterized as recovery progress after 20
  years-of-regrowth and predicted times to reach benchmark percentages
  of the Primary Forest Median.
