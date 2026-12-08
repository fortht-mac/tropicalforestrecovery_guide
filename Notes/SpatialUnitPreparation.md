# Notes on Preparing Spatial Data & Metadata for Spatial Units of Analysis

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
    - The Geoprocessing tool **Select** was used to create a new feature
      class from the 291 selected records.

### Ecological Zones

1.  FAO Global Ecological Zone data (2010 second edition) were accessed
    from the [FAO Data
    Catalog](https://data.apps.fao.org/catalog/dataset/2fb209d0-fd34-4e5e-a3d8-a13c241eb61b),
    using the "Download Ecozones 2010 (ESRI Shapefile)" link.
2.  The downloaded .zip file was extracted and imported into ArcGIS Pro
    (Geographic Coordinate System: WGS 1984).
3.  The **Select by Location** tool was used to select the Ecological
    Zones that intersected with the 291 Tropical Forest Ecoregions.
    - The Geoprocessing tool **Select** was used to create a new feature
      class from the 12 selected records.

### Climate Zones

1.  Köppen-Geiger Climate Zone (v3) data were accessed from the [GLOH20
    site](https://www.gloh2o.org/koppen/), under "Data access."
2.  The downloaded .zip file was extracted and imported into ArcGIS Pro
    (Geographic Coordinate System: WGS 1984). This yielded several
    GeoTIFF files representative of Climate Zones for different year
    intervals. The 1991-2020, 0.1 degree GeoTIFF was used moving forward
    (Geographic Coordinate System: WGS 1984).

## Joining Data to Ecoregions

### Joining Ecological Zones

1.  The Geoprocessing tool **Spatial Join** was used to create a field
    in the Ecoregions attribute table. The following parameters were
    used:
    - Target Features: The Ecoregions shapefile with the 291 target
      Ecoregions.

    - Join Features: The Ecological Zones shapefile with the 12
      intersecting Ecoregions.

    - Join Operation: Join one to one

    - Match Option: Largest overlap
  
### Joining Climate Zones

1. The Geoprocessing tool **Zonal Statistics as Table** was used to create a table of the dominant Climate Zone class within each Ecoregion. The following parameters were used:
   - 
