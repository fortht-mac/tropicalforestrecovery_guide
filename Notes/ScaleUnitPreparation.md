# Notes on Preparing Data for the Scale Units of Analysis

## Datasets

*For detailed information on each dataset, see the Documentation*
$\rightarrow$
[02_Datasets.md](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/01_Documentation/02_Datasets.md)
*document.*

## Accessing and Preparing Data

### Ecoregions

1.  RESOLVE Ecoregion data was accessed from [Esri's Living
    Atlas](https://www.arcgis.com/home/item.html?id=37ea320eebb647c6838c23f72abae5ef#overview)
    (Item ID: 37ea320eebb647c6838c23f72abae5ef).
2.  The full Ecoregion Feature Class layer (Biomes and Ecoregions 2017)
    was imported into ArcGIS Pro (Geographic Coordinate System: WGS
    1984).
3.  The dataset was queried to only include Ecoregions in Tropical
    Biomes that were not dominated by Coastal influences:
    - The **Select by Attributes** tool was used to perform an attribute
      query on the Feature Class.
    - The following SQL expression was used:
      `BIOME_NAME LIKE '%Tropical%' And BIOME_NAME LIKE '%Forests%' And ECO_NAME NOT LIKE '%Coastal%'`.
      This selected 291 out of 847 Ecoregions that broadly fit the
      study's criteria as the overall Area of Interest.
    - The Geoprocessing tool **Select** was used to create a new Feature
      Class from the 291 selected records.

### Ecological Zones

1.  FAO Global Ecological Zone data (2010 second edition) were accessed
    from the [FAO Data
    Catalog](https://data.apps.fao.org/catalog/dataset/2fb209d0-fd34-4e5e-a3d8-a13c241eb61b),
    using the "Download Ecozones 2010 (ESRI Shapefile)" link.
2.  The downloaded .zip file was extracted and imported into ArcGIS Pro
    (Geographic Coordinate System: WGS 1984).
3.  The **Select by Location** tool was used to select the Ecological
    Zones that intersected with the 291 Tropical Forest Ecoregions. This
    selected 12 out of 21 Ecological Zones.
    - The Geoprocessing tool **Select** was used to create a new Feature
      Class from the 12 selected records.
4.  The Geoprocessing tool **Feature To Raster** was run on the Feature
    Class to create a 0.01 degree raster.

### Climate Zones

1.  Köppen-Geiger Climate Zone (v3) data were accessed from the [GLOH20
    site](https://www.gloh2o.org/koppen/), under "Data access."
2.  The downloaded .zip file was extracted and imported into ArcGIS Pro
    (Geographic Coordinate System: WGS 1984). This yielded several
    GeoTIFF files representative of Climate Zones for different year
    intervals. The 1991-2020, 0.1 degree GeoTIFF was used moving forward
    (Geographic Coordinate System: WGS 1984).

### Continents

1.  World Countries data were accessed from [Esri's Living
    Atlas](https://mcmaster.maps.arcgis.com/home/item.html?id=ac80670eb213440ea5899bbf92a04998#overview)
    (Item ID: ac80670eb213440ea5899bbf92a04998).
2.  The Feature Class was reprojected to the WGS 1984 Geographic
    Coordinate System using the Geoprocessing tool **Project.**

## Combining Ecoregion and Zone Data

### Determining Dominant Zones Within Ecoregions

1.  The Geoprocessing tool **Tabulate Area** was used to create file
    geodatabase tables depicting each Zone's area within each Ecoregion.
    This was run separately for Ecological Zones and Climate Zones.
2.  In each output table with tabulated areas, a new text field was
    added to retrieve the Zone taking up the most area within each
    Ecoregion. The expressions in **Calculate Field** were as follows:

- For Ecological Zones:

```         
max([('Subtropical desert',!SUBTROPICAL_DESERT!),('Subtropical dry forest',!SUBTROPICAL_DRY_FOREST!),('Subtropical humid forest',!SUBTROPICAL_HUMID_FOREST!),('Subtropical mountain system',!SUBTROPICAL_MOUNTAIN_SYSTEM!),('Subtropical steppe',!SUBTROPICAL_STEPPE!),('Tropical desert',!TROPICAL_DESERT!),('Tropical dry forest',!TROPICAL_DRY_FOREST!),('Tropical moist forest',!TROPICAL_MOIST_FOREST!),('Tropical mountain system',!TROPICAL_MOUNTAIN_SYSTEM!),('Tropical rainforest',!TROPICAL_RAINFOREST!),('Tropical shrubland',!TROPICAL_SHRUBLAND!),('Water',!WATER!)],key=lambda x:x[1])[0]
```

- For Climate Zones:

```         
max([('Tropical, rainforest',!VALUE_1!),('Tropical, monsoon',!VALUE_2!),('Tropical, savannah',!VALUE_3!),('Arid, desert, hot',!VALUE_4!),('Arid, desert, cold',!VALUE_5!),('Arid, steppe, hot',!VALUE_6!),('Arid, steppe, cold',!VALUE_7!),('Temperate, dry summer, hot summer',!VALUE_8!),('Temperate, dry summer, warm summer',!VALUE_9!),('Temperate, dry winter, hot summer',!VALUE_11!),('Temperate, dry winter, warm summer',!VALUE_12!),('Temperate, dry winter, cold summer',!VALUE_13!),('Temperate, no dry season, hot summer',!VALUE_14!),('Temperate, no dry season, warm summer',!VALUE_15!),('Cold, dry winter, warm summer',!VALUE_22!),('Cold, dry winter, cold summer',!VALUE_23!),('Cold, no dry season, warm summer',!VALUE_26!),('Cold, no dry season, cold summer',!VALUE_27!),('Polar, tundra',!VALUE_29!)],key=lambda x:x[1])[0]
```

### Joining Zone Data to Ecoregions

1.  The **Add Join** tool was used to join the dominant Ecological Zone
    and Climate Zone field records to the study's Ecoregion Feature
    Class, using the Ecoregion Name as the join key.
2.  **Export Features** was used to create a distinct Feature Class with
    the newly joined fields.
3.  Fields were removed and renamed to keep the most relevant details:

- From the RESOLVE Ecoregions dataset: OBJECTID, ECO_ID, ECO_NAME,
  BIOME_NUM, BIOME_NAME, REALM
- Derived from Ecological Zones: ECOL_ZONE
- Derived from Climate Zones: CLIM_ZONE

4.  The following Ecoregions yielded no data from joining with either
    Ecological or Climate Zones (due to spatial mismatch on small
    islands), so they were assigned manually through visual inspection:

- Norfolk Island subtropical forests: Assigned Ecological Zone
  "Subtropical humid forest."
- Trindade-Martin Vaz Islands tropical forests: Assigned Ecological Zone
  "Tropical moist forest" and Climate Zone "Tropical, savannah."
- Bermuda subtropical conifer forests: Assigned Climate Zone "Temperate,
  no dry season, hot summer."
- Cayos Miskitos-San Andrés and Providencia moist forests: Assigned
  Climate Zone "Tropical, monsoon."
- Central Polynesian tropical moist forests: Assigned Climate Zone
  "Tropical, savannah."
- Fernando de Noronha-Atol das Rocas moist forests: Assigned Climate
  Zone "Tropical, savannah."
- Lord Howe Island subtropical forests: Assigned Climate Zone
  "Temperate, no dry season, hot summer."

## Joining Ecoregion and Continent Data

1.  The Geoprocessing tool **Spatial Join** was used to add fields for
    Country and Continent to the comprehensive Ecoregion attribute
    table, using the following parameters:

- Target Features: The Feature Class for Ecoregions with the Ecological
  and Climate Zone data included
- Join Features: The correctly projected World Countries Feature Class
- Join Operation: Join one-to-one
- Match Option: Largest overlap
- Fields: The fields from the original Ecoregions/Zone table, as well as
  the Continents field from World Countries were retained. All other
  fields were excluded.

------------------------------------------------------------------------

The complete resultant table is available as both a
[shapefile](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/AccompanyingFiles/ScaleUnits.zip)
(with .shp and dependencies in a .zip folder) and an exported [.csv
table](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/AccompanyingFiles/ScaleUnits.csv),
both in the AccompanyingFiles folder in this repository.

The shapefile was used in an ArcGIS Pro project for cartographic
visualization. It was also imported into Google Earth Engine as an
asset, through which each Ecoregion was selected and processed.

The .csv table has been cleaned so that ID numbers are stored as text
(to avoid decimals) and the table is sorted by ascending Ecoregion ID.
The table must be [stored in Google Drive](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/01_Documentation/04_GoogleDriveStructure.md) (or manually imported into
Google Colab) so that it can be referenced through the Google Colab
processing script.
