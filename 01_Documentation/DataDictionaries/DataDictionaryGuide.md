# Data Dictionary Guide

The CSV files in this folder provide detailed context, descriptions, and
units for all fields within the major tables used in this analysis, and
exported as outcomes. They describe the broad shared structure of tables
that can vary between script runs. See below for a full breakdown of
what types of tables pertain to each Dictionary.

### Scale Unit Reference

- Dictionary:
  [Dictionary_ScaleUnitReference.csv](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/01_Documentation/DataDictionaries/Dictionary_ScaleUnitReference.csv)
- File Described:
  [ScaleUnitReference.csv](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/AccompanyingFiles/ScaleUnitReference.csv)
  - File Access: In this repository, in the
    [AccompanyingFiles](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/AccompanyingFiles/)
    folder
  - File Storage in Google Drive: Save to
    *YourParentFolder*/ReferenceData

### Google Earth Engine Exports

#### Biomass

- Dictionary:
  [Dictionary_GEE_Biomass.csv](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/01_Documentation/DataDictionaries/Dictionary_GEE_Biomass.csv)
- Files Described: Any GEE-exported table of footprint point-level
  Biomass observations across one full Ecoregion, broken down into
  tables for Primary Forests and for Tropical Moist Forest Regrowth
  pixels.
  - File Naming Structure: Ecoregion_XXX_Biomass_Pri.csv or
    Ecoregion_XXX_Biomass_TMF.csv
  - File Access: Run the
    [GEE_AcquireBiomass](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/02_Scripts/01_GEE_AcquireBiomass.md)
    script in Google Earth Engine
  - File Storage in Google Drive: *YourParentFolder*/GEE/Exports_Biomass
    (GEE will automatically create the Exports_Biomass folder, but the
    folder's location should be verified)

#### Height

- Dictionary:
  [Dictionary_GEE_Height.csv](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/01_Documentation/DataDictionaries/Dictionary_GEE_Height.csv)
- Files Described: Any GEE-exported table of footprint point-level
  Height observations across one full Ecoregion, broken down into tables
  for Primary Forests and for Tropical Moist Forest Regrowth pixels.
  - File Naming Structure: Ecoregion_XXX_Height_Pri.csv or
    Ecoregion_XXX_Height_TMF.csv
  - File Access: Run the
    [GEE_AcquireHeight](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/02_Scripts/01_GEE_AcquireHeight.md)
    script in Google Earth Engine
  - File Storage in Google Drive: *YourParentFolder*/GEE/Exports_Height
    (GEE will automatically create the Exports_Height folder, but the
    folder's location should be verified)

### Google Colab Exports

#### Results

- Dictionary:
  [Dictionary_Colab_Results.csv](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/01_Documentation/DataDictionaries/Dictionary_Colab_Results.csv)
- Files Described:
  - File Naming Structure: SCALE_Metric_Source_Results.csv (e.g.
    ECO_Biomass_GEDI_Results.csv)
  - File Access: Run the
    [Colab_ProcessResults](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/02_Scripts/03_Colab_ProcessResults.md)
    script in Google Colab (the script will create subfolders for
    Biomass and Height, provided there is an existing Results/Tables
    folder)
  - File Storage in Google Drive:
    *YourParentFolder*/Results/Tables/Biomass or
    *YourParentFolder*/Results/Tables/Height

#### Sensitivity Analyses

- Dictionary:
  [Dictionary_Colab_Sensitivity.csv](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/01_Documentation/DataDictionaries/Dictionary_Colab_Sensitivity.csv)
- Files Described:
  - File Naming Structure: SCALE_Metric_Source_Sensitivity.csv (e.g.
    ECO_Biomass_GEDI_Sensitivity.csv)
  - File Access: Run the
    [Colab_ProcessResults](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/02_Scripts/03_Colab_ProcessResults.md)
    script in Google Colab (the script will create subfolders for
    Biomass and Height, provided there is an existing Results/Tables
    folder)
  - File Storage in Google Drive:
    *YourParentFolder*/Results/Tables/Biomass or
    *YourParentFolder*/Results/Tables/Height

#### Yearly Statistics

- Dictionary:
  [Dictionary_Colab_YearlyStats.csv](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/01_Documentation/DataDictionaries/Dictionary_Colab_YearlyStats.csv)
- Files Described:
  - File Naming Structure: SCALE_Metric_Source_YearlyStats.csv (e.g.
    ECO_Biomass_GEDI_YearlyStats.csv)
  - File Access: Run the
    [Colab_ProcessResults](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/02_Scripts/03_Colab_ProcessResults.md)
    script in Google Colab (the script will create subfolders for
    Biomass and Height, provided there is an existing Results/Tables
    folder)
  - File Storage in Google Drive:
    *YourParentFolder*/Results/Tables/Biomass or
    *YourParentFolder*/Results/Tables/Height
