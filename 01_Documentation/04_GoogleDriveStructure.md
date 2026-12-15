# Google Drive Structure

This workflow is based primarily through Google Cloud environments to
enable in-browser, cloud/GPU-accelerated processing that is more
accessible and reproducible across different computing resources and
capabilities. As such, it is important to set up a script-compatible
Google Drive structure to store your files in.

## Setting up your Drive folders

1.  First, you should create a Parent Folder to house all subfolders and
    files. Example:
    MyDrive/Education/.McMaster/Thesis/TropicalForestRecovery

2.  Within your Parent Folder, create the following subfolders:

- Colab
- GEE
  - Exports_Biomass
  - Exports_Height
- ReferenceData
- Results
  - Figures
  - Tables

## Storing files in each subfolder

1.  When you have set up the bare folder structure, you can run the
    [Biomass](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/02_Scripts/01_GEE_AcquireBiomass.md)
    and
    [Height](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/02_Scripts/02_GEE_AcquireHeight.md)
    acquisition scripts in Google Earth Engine. Every time you repeat a
    run for a new Ecoregion, the results for Primary Forests and
    Tropical Moist Forest Regrowth will automatically save to the
    GEE/Exports_Biomass or GEE/Exports_Height subfolders.

2.  Before moving to the in Google Colab, you must download
    [ScaleUnitReference.csv](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/AccompanyingFiles/ScaleUnitReference.csv)
    and store it in the ReferenceData subfolder.

3.  Then, you can run the [result processing
    script](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/02_Scripts/03_Colab_ProcessResults.md)
    in Google Colab (save it in the Colab subfolder if desired) and
    resultant tables and figures will store in Drive under the
    Results/Tables and Results/Figures subfolders. The Colab script will
    also create additional sub-folders, provided that Tables and Figures
    are pre-established to contain them.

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
#  |           └── ClimZone > ... **
#  |           └── ContClimZone > ...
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
#  |           └── SCALE_Biomass_Source_Results.csv ***
#  |           └── SCALE_Biomass_Source_Sensitivity.csv
#  |           └── SCALE_Biomass_Source_YearlyStats.csv
#  |       └── Height
#  |           └── SCALE_Height_Source_Results.csv
#  |           └── SCALE_Height_Source_Sensitivity.csv
#  |           └── SCALE_Height_Source_YearlyStats.csv
```

*\* XXX is a placeholder for a 3-digit unique Ecoregion ID. There will
be repeat files for each of many Ecoregions, as the GEE script is
iteratively run.*

*\*\* Each folder, broken down by metric and scale, will contain many
PNG images of results figures, following a naming structure that lists
an an abbreviation for the scale (e.g. ECO for Ecoregion, CEZ for
Continent/Ecological Zone), a unique identifier for a Scale Unit being
processed, the metric (Biomass or Height), the source (e.g. GEDI or an
Alternative source), and the statistical model used to generate trends
and trajectory results.*

*\*\*\* Will repeat for each unique permutation of scale, metric, and
source (e.g. ECO_Biomass_GEDI_Results.csv)*
