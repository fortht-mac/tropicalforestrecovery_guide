# Tropical Forest Recovery: A Methodological Guide

Tessa Forth ([Remote Sensing Laboratory of
McMaster](https://remotesensing-mcmaster.org/))

This is a guide for studying tropical forest recovery via remote
sensing. This is part of an M.Sc. thesis project affiliated with
McMaster University’s School of Earth, Environment and Society. This
repository and guide were created as the final deliverable for the
course
[GEO-712](https://github.com/paezha/Reproducible-Research-Workflow).

Below, find an introductory summary of the project and learn how to
navigate this guide *([jump to
section](https://github.com/fortht-mac/tropicalforestrecovery_guide#navigating-this-guide))*.

------------------------------------------------------------------------

## Biomass recovery across diverse tropical forests in an era of deforestation and global change

### The Issue

Tropical forests are critical contributors to the terrestrial carbon (C)
sink. Their rich biomass supports forest function and offsets
atmospheric C emissions, counteracting climate change. Yet disturbance
is widespread in the tropics. Affected forests must gradually regrow if
they are to restore their former C stocks and climate services, but
recovery rates depend on environmental and climatic influences that
range across the tropics. With gaps in global data, we have yet to fully
understand whether and how quickly tropical forests recover after severe
disturbance.

### The Project

This project leverages remote sensing to assess how biomass recovers
across worldwide tropical forests. We integrate the best available
biomass data, from 3D satellite laser scanning, in tandem with several
cutting-edge forest maps that monitor disturbance from historical
satellite records. Synthesizing these data, we can model the
relationship between biomass and forest age.

##### Objectives

1.  Quantify regrowth rates after severe disturbance.
2.  Estimate the time needed to reach old-growth biomass levels.
3.  Examine how drivers of recovery vary around the globe.

##### Hypothesis

Tropical forests have the greatest biomass return potential in warm
areas with high water availability, conditions that may support faster
recovery as global change elevates CO2 concentrations and nitrogen
deposition.

### The Impact

This research will fill knowledge gaps in quantifying biomass change,
and will bring novel pan-tropical detail to offer unprecedented insight
into why some tropical forests may fail to recover. The biomass-age
modelling approach and multi-source synthesis expand how far back we can
monitor biomass at large scales. Findings will support the global need
for dynamic forest C inventories and inform region-specific priorities
for conservation and restoration.

------------------------------------------------------------------------

## Project Status

As of Fall 2026, initial workflows for preprocessing and results
generation have been developed. Data acquisition is in progress, but a
majority of the necessary data points have been acquired. Analysis and
interpretation are underway, but remain preliminary.

------------------------------------------------------------------------

## Navigating this Guide

This repository provides resources to replicate the study’s methods, as
of Fall 2026. It starts with data acquisition, leads to data filtering
and post-processing, and ends with generating preliminary results and
visualizations.

### Getting Started

First, read this entire page to learn about the project and how to
navigate this guide.

Moving forward, this repository denotes all essential workflow
components with numbers at the front. Numbered folders and files should
be opened in order. Follow the order of outermost folders first, then
follow any internal numbered files' order before proceeding back out.
Items without numbers can be explored as needed, in any order.

#### Repository Structure

``` bash
# tropicalforestrecovery_guide
#  ├── 01_Documentation
#  |   └── 01_Workflow.md
#  |   └── 02_Datasets.md
#  |   └── 03_GoogleDriveStructure.md
#  ├── 02_FilesToDownload
#  |   └── ScaleUnits.csv
#  |   └── ScaleUnits.zip
#  ├── 03_Scripts
#  |   └── 01_GEE_AcquireBiomass.md
#  |   └── 02_GEE_AcquireHeight.md
#  |   └── 03_Colab_ProcessResults.md
#  ├── 04_OutputSamples
#  |   └── Figures
#  |       └── ...
#  |   └── Tables
#  |       └── ...
#  ├── OtherContext
#  |   └── DataDictionaries
#  |       └── DataDictionaryGuide.md
#  |       └── Dictionary_Colab_Results.csv
#  |       └── Dictionary_Colab_Sensitivity.csv
#  |       └── Dictionary_Colab_YearlyStats.csv
#  |       └── Dictionary_GEE_Biomass.csv
#  |       └── Dictionary_GEE_Height.csv
#  |       └── Dictionary_ScaleUnitReference.csv
#  |   └── Glossary.md
#  |   └── RepositorySetup.md
#  |   └── ScaleMaps.md
#  |       └── ...
#  |   └── ScaleUnitPreparation.md
#  |   └── ScriptConventions.md
#  ├── .gitignore
#  ├── README.md
#  ├── tropicalforestrecovery_guide.Rproj
```

#### Roadmap

Below are all the required elements for following through this guide:

- **README.md** $\rightarrow$
- **01_Documentation:** Get familiar with the workflow, datasets, how
  set up file storage.
  - $\rightarrow$ **01_Workflow.md** $\rightarrow$ **02_Datasets.md**
    $\rightarrow$ **03_GoogleDriveStructure.md** $\rightarrow$
- **02_FilesToDownload:**
  - Download **ScaleUnits.csv** and store in Google Drive.
  - **ScaleUnits.zip** is provided for context, and may be downloaded,
    extracted, and uploaded to Google Earth Engine as an asset (or
    another GIS software for visualization), but is not required.
- $\rightarrow$ **03_Scripts:** Read and run data acquisition scripts in
  Google Earth Engine (GEE) and a results processing script in Google
  Colab.
  - $\rightarrow$ **01_GEE_AcquireBiomass.md** $\rightarrow$
    **02_GEE_AcquireHeight.md** $\rightarrow$
    **03_Colab_ProcessResults.md** $\rightarrow$
- **03_OutputSamples:** Explore example figures and tables.

Additional files include data dictionaries (useful for navigating
tabular data), a glossary of terms, a reference of script conventions,
maps showing the different scales of analysis, notes on how the Scale
Unit data was generated, and notes on how this repository was set up.

### The Outcome

By following all the steps, you will produce report-worthy statistical
tables and graphical figures describing the relationship between forest
age and growth, across all pan-tropical forests. The parameters you show
can be customized:

- You can frame growth through one of two "metrics:" Biomass or Height
  (a key predictor of Biomass).
- You can compare multiple data sources’ outputs for either metric.
- You can generate results across different scales of analysis:
  Ecoregions, Global Ecological Zones, Ecological Zones by Continent,
  Climate Zones, or Climate Zones by Continent

See an example below of GEDI Biomass recovery trajectories across global
Ecological Zones:

![Ecoregions colored by their dominant Ecological
Zones](OtherContext/ScaleMaps/Map_EcologicalZones.png)

![Example figure of GEDI Biomass recovery trajectories across global
Ecological Zones.](04_OutputSamples/Figures/AllEZ_Biomass_GEDI_CRG.png)

------------------------------------------------------------------------

------------------------------------------------------------------------

$\rightarrow$ *Next Step: Read
**01_Documentation/[01_Workflow.md](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/01_Documentation/01_Workflow.md)***
$\rightarrow$

------------------------------------------------------------------------

------------------------------------------------------------------------
