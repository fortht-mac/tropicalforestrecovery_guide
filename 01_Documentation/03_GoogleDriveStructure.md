# Google Drive Structure

This workflow leverages Google Cloud environments to enable in-browser,
low setup, cloud/GPU-accelerated processing that is broadly accessible
and reproducible. As such, it is important to set up a script-compatible
Google Drive structure for storing and accessing files.

## Setting up your Drive folders

1.  First, create a Parent Folder to house all subfolders and files.
    Example: MyDrive/Education/.McMaster/Thesis/TropicalForestRecovery

2.  Within the Parent Folder, create the following subfolders:

- **Colab**
- **GEE**
  - **Exports_Biomass**
  - **Exports_Height**
- **ReferenceData**
- **Results**

3.  Download
    [**ScaleUnitReference.csv**](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/02_FilesToDownload/ScaleUnitReference.csv)and
    store it under the **ReferenceData** subfolder in Google Drive. This
    can be done now by clicking the link here, or in the next step by
    proceeding to
    [**02_FilesToDownload**](https://github.com/fortht-mac/tropicalforestrecovery_guide/tree/main/02_FilesToDownload)
    in this repository.

## Generating and storing files in each subfolder

The following steps detail how files will be stored after running
through the steps in this repository's
[**03_Scripts**](https://github.com/fortht-mac/tropicalforestrecovery_guide/tree/main/03_Scripts)
section.

1.  When the bare folder structure is set up, you can run either of the
    [**Biomass**](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/03_Scripts/01_GEE_AcquireBiomass.md)
    and
    [**Height**](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/03_Scripts/02_GEE_AcquireHeight.md)
    acquisition scripts in Google Earth Engine. Every time you repeat a
    run for a new Ecoregion, the results will automatically save to
    ***ParentFolder*****/GEE/Exports_Biomass** or
    ***ParentFolder*****/GEE/Exports_Height**.

2.  To process results, the Colab script will search your Parent Folder
    for files in the GEE export subfolders, as well as a Scale Unit
    reference table. Therefore, before running this script, ensure that
    GEE tables have been exported for at least one Ecoregion, and that
    ***ParentFolder*****/ReferenceData/ScaleUnitReference.csv** is
    stored appropriately.

3.  Then, you can run the [**results processing
    script**](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/03_Scripts/03_Colab_ProcessResults.md)
    (it is recommended to save the notebook in the Colab subfolder). The
    script includes a code block for you to indicate your Parent
    Folder's location as a starting point. The script will generate new
    subfolders and files under ***ParentFolder*****/Results.** It
    creates subfolders for figures and tables, each separated further by
    growth metric and (for figures) scale.

## Final folder structure

``` bash
# ParentFolder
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
#  |           └── ContClimZone 
#  |               └── ... ****
#  |           └── ContEcolZone
#  |               └── ...
#  |           └── EcolZone
#  |               └── ...
#  |           └── Ecoregion
#  |               └── ...
#  |       └── Height
#  |           └── ClimZone
#  |               └── ...
#  |           └── ContClimZone
#  |               └── ...
#  |           └── ContEcolZone
#  |               └── ...
#  |           └── EcolZone
#  |               └── ...
#  |           └── Ecoregion
#  |               └── ...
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

------------------------------------------------------------------------

------------------------------------------------------------------------

$\rightarrow$ *Next Steps:* $\rightarrow$

- *If you have not done so already, navigate to
  [**02_FilesToDownload**](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/01_Documentation/01_Workflow.md)
  to download
  [**ScaleUnitReference.csv**](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/AccompanyingFiles/ScaleUnitReference.csv)
  and store it in Google Drive as indicated above.*

  - *You may also choose to explore the geospatial data files in
    [**ScaleUnits.zip**](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/02_FilesToDownload/ScaleUnits.zip)
    and import the shapefile as an asset in GEE, but this is optional.*

- *If all folders/files are set up, proceed to
  [**03_Scripts**](https://github.com/fortht-mac/tropicalforestrecovery_guide/tree/main/03_Scripts)*
  *and start with either of the GEE Acquisition guides.*

------------------------------------------------------------------------

------------------------------------------------------------------------
