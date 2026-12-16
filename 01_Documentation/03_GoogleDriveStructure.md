# Google Drive Structure

This workflow leverages Google Cloud environments to enable in-browser,
low setup, cloud/GPU-accelerated processing that is broadly accessible
and reproducible. As such, it is important to set up a script-compatible
Google Drive structure for storing and accessing files.

## Setting up your Drive folders

1.  First, create a Parent Folder to house all subfolders and files.
    Example: MyDrive/Education/.McMaster/Thesis/TropicalForestRecovery

2.  Within your Parent Folder, create the following subfolders:

- **Colab**
- **GEE**
  - **Exports_Biomass**
  - **Exports_Height**
- **ReferenceData**
- **Results**

## Storing files in each subfolder

1.  When the bare folder structure is set up, you can run the
    [**Biomass**](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/02_Scripts/01_GEE_AcquireBiomass.md)
    and
    [**Height**](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/02_Scripts/02_GEE_AcquireHeight.md)
    acquisition scripts in Google Earth Engine. Every time you repeat a
    run for a new Ecoregion, the results will automatically save to
    ***YourParentFolder*****/GEE/Exports_Biomass** or
    ***YourParentFolder*****/GEE/Exports_Height**.

2.  To process results, the next script will search your Parent Folder
    for files in the GEE export subfolders, as well as a Scale Unit
    reference table. Therefore, before running this script, you must
    export GEE tables for at least one Ecoregion (using the desired
    growth metric), and you must also download
    [**ScaleUnitReference.csv**](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/AccompanyingFiles/ScaleUnitReference.csv)
    and store it as
    ***YourParentFolder*****/ReferenceData/ScaleUnitReference.csv.**

3.  Then, you can run the [**result processing
    script**](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/02_Scripts/03_Colab_ProcessResults.md)
    in Google Colab (it is recommended to save the notebook in the Colab
    subfolder). There is an option to pre-establish your Parent Folder's
    location in this script. This script will generate new subfolders
    and files under ***YourParentFolder*****/Results.** It creates
    subfolders for figures and tables, each separated further by growth
    metric and (for figures) scale.

## Final folder structure

``` bash
# YourParentFolder
#  ├── Colab
#  |   └── TropicalForestRecovery.ipnyb
#  ├── GEE
#  |   └── Exports_Biomass
#  |       └── Ecoregion_XXX_Biomass_Pri.csv *
#  |       └── Ecoregion_XXX_Biomass_TMF.csv
#  |   └── Exports_Height
#  |       └── Ecoregion_XXX_Biomass_Pri.csv
#  |       └── Ecoregion_XXX_Biomass_TMF.csv
#  ├── ReferenceData
#  |       └── ScaleUnitReference.csv
#  ├── Results
#  |   └── Figures
#  |       └── Biomass
#  |           └── ClimZone
#  |               └── AllSCALE_Metric_Source_Model.png **
#  |               └── SCALE_ScaleUnit_Metric_Source_Model.png ***
#  |           └── ContClimZone > ... ****
#  |           └── ContEcolZone > ...
#  |           └── EcolZone > ...
#  |           └── Ecoregion > ...
#  |       └── Height
#  |           └── ClimZone > ...
#  |           └── ContClimZone > ...
#  |           └── ContEcolZone > ...
#  |           └── EcolZone > ...
#  |           └── Ecoregion > ...
#  |   └── Tables
#  |       └── Biomass
#  |           └── SCALE_Biomass_Source_Results.csv *****
#  |           └── SCALE_Biomass_Source_Sensitivity.csv
#  |           └── SCALE_Biomass_Source_YearlyStats.csv
#  |       └── Height
#  |           └── SCALE_Height_Source_Results.csv
#  |           └── SCALE_Height_Source_Sensitivity.csv
#  |           └── SCALE_Height_Source_YearlyStats.csv
```

*\* XXX represents any 3-digit Ecoregion ID. As you run the GEE script
for more Ecoregions, more files with unique IDs will appear.*

*\*\* SCALE (in abbreviated/acronym form), Metric, Source, and Model
will be replaced by the actual parameters set for each of those
conditions, depending on the combination chosen. The preceding "All"
signifies a cumulative figure showing all trajectories together
(available for all scales except for Ecoregion.*

*\*\*\* There will be a unique figure for each individual Scale Unit
(names truncated to the first 3 letter of each word).*

*\*\*\*\* Files within this subfolder will follow the same pattern as
above in **ClimZone.***

*\*\*\*\*\* SCALE (in abbreviated/acronym form) and Source will be
replaced by the actual parameters set for each of those conditions,
depending on the combination chosen.*
