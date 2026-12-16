# Acquiring Height Data on Google Earth Engine

## Process

This step will export tables of Canopy Top Height, Years-Of-Regrowth, &
context data for Primary Forests and TMF Regrowth forests, running a
script for one Ecoregion at a time. Height is a key predictor of
Biomass, so this is provided as an additional metric to explore,
although it is not the main focus of this project and is therefore
optional.

- If you have not yet set up a GEE account/project, you may register
  [here](https://console.cloud.google.com/earth-engine/configuration).

1.  Open [this code
    link](https://code.earthengine.google.com/df8795960919d024fc6dd1542f484164).

    - See the full code below if the link does not work ([*jump to
      section*](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/02_Scripts/02_GEE_AcquireHeight.md#full-code)).
    - Import the following asset to the top of the script:
      [**RESOLVE_Ecoregions_Tropical**](https://code.earthengine.google.com/?asset=projects/ee-tessaforth/assets/RESOLVE_Ecoregions_Tropical)**.**
      - *Note: this asset contains the same Ecoregion-level spatial data
        as in
        [**ScaleUnits.zip**](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/AccompanyingFiles/ScaleUnits.zip)**,**
        but the asset's table is an older version - still using
        currently during preliminary project phases. If you would like
        to modify the GEE code with cleaner Zone or Continent data
        considerations, you may download **ScaleUnits.zip** and upload
        it independently as an asset in GEE, substituting that in the
        script.*

2.  Modify the lines marked with `>>>` at the top of the GEE script to
    set key conditions:

    - Ensure the export location is set appropriately in your Google
      Drive.
      - If you followed the [Google Drive setup
        guidelines](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/01_Documentation/04_GoogleDriveStructure.md)
        (recommended), the folder location already exists as
        ***ParentFolder*****/GEE/Exports_Height**, and there is no need
        to modify the code.
        - If there is no pre-existing Exports_Height folder, running the
          script in GEE will create a new folder, but this may have to
          be moved in order to run the [results processing
          script](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/02_Scripts/03_Colab_ProcessResults.md)
          in Colab.

    ```         
    // >>> Set the Google Drive folder for storing exports >>>
    var EXPORTFOLDER = 'Exports_Height';       
    ```

    - Select the Ecoregion you will run this script for by its ID (see
      [**ScaleUnitReference.csv**](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/AccompanyingFiles/ScaleUnitReference.csv)
      for a complete list).

    ```         
    // >>> Choose the Ecoregion to process >>>
    var ECO_ID = 1; // Assign the Ecoregion's unique ID number (no leading zeroes), update to run for each new Ecoregion
    ```

3.  Click **Run** at the top right of the Code Editor.

4.  Click to open the **Tasks** tab on the right. You will see that two
    tasks are pending:

- **EXP\_\_\_Ecoregion_XXX_Height_Pri:** All point data (height and
  context) within Primary Forest pixels
- **EXP\_\_\_Ecoregion_XXX_Height_TMF:** All point data (height, age,
  and context) within Tropical Moist Forest Regrowth pixels

5.  Click **Run All** to begin processing both data tables. This can
    take anywhere from a few minutes to several hours, depending on how
    large the Ecoregion is and how many points there are to process.

6.  You can continue running this script for different Ecoregion IDs.
    GEE will only run 1-3 export tasks at a time, but you can submit
    many at once so that they queue up. Note that to export every
    Ecoregion efficiently, a [GEE Partner
    Tier](https://developers.google.com/earth-engine/guides/noncommercial_tiers)
    project may be necessary - but subsamples of the full Ecoregion list
    should run fine on any tier account.

## Script Outputs

You can find the output tables under your Google Drive, in
***YourParentFolder*****/GEE/Export_Height.**

------------------------------------------------------------------------

------------------------------------------------------------------------

$\rightarrow$ *Next Step: Proceed to
**03_Scripts/[03_Colab_ProcessResults.md](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/03_Scripts/03_Colab_ProcessResults.md)***
$\rightarrow$

------------------------------------------------------------------------

------------------------------------------------------------------------

## Full Code

You can load this code in GEE using the link above, or you may wish to
copy/paste the entire code text into GEE's JavaScript API (it will not
run here).

[*See
here*](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/OtherContext/ScriptConventions.md)
*for a breakdown of script conventions*.

```         
// ________________________________________________________________________________________________________________________________________
// ========================================================================================================================================
/*
TROPICAL FOREST RECOVERY: HEIGHT BY ECOREGION

Acquire ~2020 forest Height and Age point data (among other context) for one Ecoregion at a time.
Export 2 CSV tables to drive: points within Primary Forests and points with forest Regrowth.

All points come from quality-filtered 2020 GEDI footprints.
Areas with Anthropogenic Influence and/or Slopes > 20 degrees are excluded.

Data included:
Scale Unit
 - RESOLVE Ecoregions (Dinerstein et al., 2017)
Forest Classifications
 - Primary Forest Agreement overlap:
   - IPCC Tier 1 Classifications - Primary class (Hunka et al., 2024)
   - JRC Global Forest Subtypes - Primary class (Bourgoin et al., 2026)
   - JRC Tropical Moist Forest Annual Change Collection - Undisturbed class (Vancutsem et al., 2021)
   - Google ForTy - Primary class (Neumann et al., 2026)
 - Additional context:
   - GLAD Intact Forest Landscapes (Potapov et al., 2017)
   - GLAD LCLUC - Terra Firma Forest classes (Potapov et al., 2022)
Anthropogenic Influence
   - JRC Global Forest Subtypes - Planted class (Bourgoin et al., 2026)
   - Google ForTy - Planted, Plantation, and Tree Crops/Agroforestry classes (Neumann et al., 2026)
   - GLAD Cropland (Khan et al., 2026)
   - BIOPAMA Global Oil Palm (Descals et al., 2024)
   - Global Pasture Watch (Parente et al., 2024)
Slope Filtering
   - NASA/CGIAR SRTM DEM (Jarvis et al., 2008)
Age / Disturbance Year
   - JRC Tropical Moist Forest Annual Change Collection - Regrowth classes (Vancutsem et al., 2021)
   - Hansen/GLAD Global Forest Change - Loss Year (Hansen et al., 2013)
Canopy Height
   - GEDI L2A V3 (Dubayah et al., 2021)
   - GLAD LCLUC - Terra Firma Forest Height classes (Potapov et al., 2022)
*/
// ________________________________________________________________________________________________________________________________________
// ========================================================================================================================================

// >>> Set the Google Drive folder for storing exports >>>
var EXPORTFOLDER = 'Exports_Height';

// >>> Choose the Ecoregion to process >>>
var ECO_ID = 1; // Assign the Ecoregion's unique ID number (no leading zeroes), update to run for each new Ecoregion

// ========================================================================================================================================

// Set the map to satellite view
Map.setOptions('SATELLITE'); 



// ________________________________________________________________________________________________________________________________________
// ========================================================================================================================================
// Establish analysis extent (Scale Unit)
// ========================================================================================================================================

// RESOLVE ECOREGIONS
// Source: GEE Imported Cloud Asset <-- From Esri's Living Atlas + attribute query for Tropical/Forests Biome & no Coastal

// Create a Feature from the Ecoregion chosen above
var ecoregion = ee.Feature(RESOLVE_Ecoregions_Tropical
  .filter(ee.Filter.eq('ECO_ID', ECO_ID))
  .first()
); 

// Add leading 0s to the ECO_ID number for future file sorting
ECO_ID = ee.Number(ECO_ID).format('%03d').getInfo();

// Display (optional)
print('RESOLVE Ecoregion:', ECO_ID, ecoregion.get('ECO_NAME'));
Map.addLayer(ecoregion, {color:'black'}, 'RESOLVE Ecoregion');
Map.centerObject(ecoregion, 7);



// ________________________________________________________________________________________________________________________________________
// ========================================================================================================================================
// Prepare landscape data
// ========================================================================================================================================

// ========================================================================================================================================
// DATA FOR FOREST CLASSIFICATIONS: PRIMARY FORESTS |||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
// ========================================================================================================================================

print('Forest Classifications:'); // Header for Console printing

// ----------------------------------------------------------------------------------------------------------------------------------------
// IPCC TIER 1 CLASSIFICATIONS
// Data Access: https://developers.google.com/earth-engine/datasets/catalog/NASA_ORNL_global_forest_classification_2020_V1

// All forest classifications (mosaic to a single Image)
var forest_ipcc_all = ee.ImageCollection('NASA/ORNL/global_forest_classification_2020/V1').mosaic();

// Unmask to -1 values for full spatial continuity + Clip to Ecoregion
var forest_ipcc_forsampling = forest_ipcc_all
  .unmask(-1) // Areas not mapped as forest now defined by class value = -1
  .clip(ecoregion)
;

// Display (optional)
print('- IPCC Tier 1 Classifications', '  (30m; 2020)');
/// Visualization parameters:
/// (-1) No Forest Mapped: Black
/// (1) Primary: Purple | (2) Young Secondary: Green | (3) Old Secondary: Cyan
var vis_forest_ipcc = {bands: ['classification'], min:-1, max:3, palette: ['black', 'black', '7766ff', 'bbff14', '5dd9ee']};
//Map.addLayer(forest_ipcc_forsampling, vis_forest_ipcc, 'Forest Classifications: IPCC Tier 1 (2020)')

// ----------------------------------------------------------------------------------------------------------------------------------------
// JRC GLOBAL FOREST SUBTYPES
// Data Access: https://developers.google.com/earth-engine/datasets/catalog/JRC_GFC2020_subtypes_V1#citations

// All forest classifications
var forest_jrc_all = ee.Image('JRC/GFC2020_subtypes/V1');

// Unmask + Remap class values + Clip to Ecoregion
var forest_jrc_forsampling = forest_jrc_all
  .unmask(-1)
  .remap([1, 10, 20], // Original classes for Naturally Regenerating, Primary, and Planted/Plantation
         [2, 1, 4],   // Remap to align more closely with other forest class datasets
         -1)          // Set default value (nodata/mask)
  .clip(ecoregion)
;

// Display (optional)
print('- JRC Global Forest Subtypes', '  (10m; 2020)');
/// Visualization parameters:
/// (-1) No Forest Mapped: Black
/// (1) Primary: Purple | (2) Naturally Regenerating: Teal | (4) Planted/Plantation Forest: Orange
var vis_forest_jrc = {bands: ['remapped'], min:-1, max:4, palette: ['black', 'black', '7766ff', '7be9a4', 'black', 'orange']};
//Map.addLayer(forest_jrc_forsampling, vis_forest_jrc, 'Forest Classifications/Anthropogenic: JRC Global Forest Subtypes (2020)')

// ----------------------------------------------------------------------------------------------------------------------------------------
// JRC TROPICAL MOIST FOREST - ANNUAL CHANGE COLLECTION
// Data Access: https://forobs.jrc.ec.europa.eu/TMF/data
// Code Reference: https://code.earthengine.google.com/9dcd136447873402ed2b69f80038ad70

// All TMF annual change classifications (mosaic as a single Image)
var forest_tmf_all = ee.ImageCollection('projects/JRC/TMF/v1_2025/AnnualChanges').mosaic();

// Select 2020 data + Unmask + Remap classes + Clip to Ecoregion
var forest_tmf_forsampling = forest_tmf_all
  .select('Dec2020')
  .unmask(-1)
  .remap([1, 2, 3, 4, 5, 6],
         [1, 7, 8, 2, -1, -1], // Regrowth becomes 2, Degraded TMF becomes 7, Deforested becomes 8
         -1)
  .clip(ecoregion)
;

// Display (optional)
print('- JRC Tropical Moist Forest', '  (30m; 2020)')
/// Visualization parameters:
/// (-1) Other/No Forest Mapped: Black
/// (1) Undisturbed TMF: Purple | (2) Forest Regrowth: Teal | (7) Degraded TMF: Murky Green | (8) Deforested Land: Brown
var vis_forest_tmf = {bands: ['remapped'], min:-1, max: 8, palette: ['black', 'black', '7766ff', '7be9a4', 'black', 'black', 'black', 'black', 'cba547', '4e2a20']};
//Map.addLayer(forest_tmf_forsampling, vis_forest_tmf, 'Forest Classifications: Tropical Moist Forest (2020)');

// ----------------------------------------------------------------------------------------------------------------------------------------
// GOOGLE FORTY (FOREST TYPOLOGY)
// Data Access: https://developers.google.com/earth-engine/datasets/catalog/projects_nature-trace_assets_forest_typology_forest_typology_2020_v1_0_collection

// All Google ForTy class probability scores (mosaic as a single Image)
var forest_forty_all = ee.ImageCollection('projects/nature-trace/assets/forest_typology/forest_typology_2020_v1_0_collection').mosaic();

// Convert to simple classes based on the class with the highest probability at a given pixel
/// Create a band based on probabilities
var forest_forty_band = ee.Image(250)
  .subtract(forest_forty_all
    .select([0, 1, 2, 3, 4])
  .reduce('sum'))
;
/// Create a properly classified Image
var forest_forty_class = forest_forty_all
  .addBands(forest_forty_band)
  .toArray()
  .arrayArgmax()
  .arrayGet([0])
  .add(1)
;

// Unmask + Remap Classes + Clip to Ecoregion
var forest_forty_forsampling = forest_forty_class
  .unmask(-1)
  .remap([1, 2, 3, 4, 5, 6],
         [1, 2, 4, 5, 6, -1],
         -1)
  .clip(ecoregion)
;

// Display (optional)
print('- Google ForTy', '  (10m; 2020)')
/// Visualization parameters:
/// (-1) Other/No Forest Mapped: Black
/// (1) Primary: Purple | (2) Naturally Regenerating: Teal
/// (4) Planted: Orange | (5) Plantation: Red | (6) Tree Crops & Agroforestry: Coral
var vis_forest_forty = {min: -1, max: 6, palette: ['black', 'black', '7766ff', '7be9a4', 'black', 'orange', 'red', 'f9b3a7']};
//Map.addLayer(forest_forty_forsampling, vis_forest_forty, 'Forest Classifications: Google ForTy (2020)');

// ========================================================================================================================================
// COLLECT ALL PRIMARY FOREST AGREEMENT PIXELS

// Create an Image that shows where IPCC Tier 1, JRC Subtypes, TMF, and Google ForTy ALL classify Primary/Undisturbed forest
var forest_pri = ee.Image(-1) // Start with "empty" -1 only Image
  .where(forest_ipcc_forsampling.select('classification').eq(1)
    .and(forest_jrc_forsampling.select('remapped').eq(1))
    .and(forest_tmf_forsampling.select('remapped').eq(1)) // Not explicitly "primary," but no disturbance recorded since 1990
    .and(forest_forty_forsampling.select('remapped').eq(1)),
    1) // Where they all agree, change values to 1
  .select(['constant'],
          ['forest_pri']) // Rename band
;

// Handle nodata/mask pixels + Clip to Ecoregion
var forest_pri_forsampling = forest_pri
  .updateMask(forest_pri.select('forest_pri').eq(1)) 
  .unmask(-1)
  .clip(ecoregion)
;

// Create a spatial constraint layer with masked pixels, for only sampling within Primary Forests
var forest_pri_forconstraint = forest_pri
  .updateMask(forest_pri.select('forest_pri').eq(1)) 
  .clip(ecoregion)
;

// Display (optional)
// Visualization parameters:
// (-1) No Primary Forest Agreement: Black
// (1) Overlap between all datasets as Primary Forest: Purple
var vis_forest_pri = {bands:['forest_pri'], min:-1, max:1, palette:['black', 'black', '7766ff']};
//Map.addLayer(forest_pri_forsampling, vis_forest_pri, 'Forest Classifications: Primary Forest Agreement');

// ========================================================================================================================================
// DATA FOR FOREST CLASSIFICATIONS: OTHER FOREST CONTEXT ||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
// ========================================================================================================================================

// ----------------------------------------------------------------------------------------------------------------------------------------
// GLAD INTACT FOREST LANDSCAPES
// Data Access: https://intactforests.org/data.ifl.html
/// Note that 2020 is not available in GEE, but IFL cannot be gained - only lost. Therefore, 2025 is a more conservative proxy.

// All IFL coverage in 2025 (2020 extent minus anything lost - anything that's IFL in 2025 was IFL in 2020)
var forest_ifl_all = ee.Image('projects/ee-potapovpeter/assets/IFL/IFL_2025m');

// Unmask + Remap classes + Clip to Ecoregion
var forest_ifl_forsampling = forest_ifl_all
  .unmask(-1)
  .remap([0, 1],
         [-1, 1], // Original data's class 0 for non-IFL becomes -1 for nodata/mask
         -1)
  .clip(ecoregion)
;

// Display (optional)
print('- GLAD Intact Forest Landscapes', '  (30m; 2025)');
/// Visualization parameters:
/// (-1) No IFL Mapped: Black
/// (1) IFL: Purple
var vis_forest_ifl = {bands: ['remapped'], min:-1, max:1, palette: ['black', 'red', '7766ff']};
//Map.addLayer(forest_ifl_forsampling, vis_forest_ifl, 'Forest Classifications: GLAD Intact Forest Landscapes (2025)');

// ----------------------------------------------------------------------------------------------------------------------------------------
// GLAD LCLUC
// Data Access: https://code.earthengine.google.com/f9f56ceb38ed9e911767c4014eeb536d

// All GLAD land cover in 2020
var forest_gladlcluc_all = ee.Image('projects/glad/GLCLU2020/v2/LCLUC_2020');

// Also create a simplified band for "is it forest or not"
/// Create an Image with binary forest/non-forest classifications
var forest_lclucforest = ee.Image(-1)       // Start with an "empty" -1 only Image
  .where(forest_gladlcluc_all.select('b1').gte(25) // But for any class values 25-48...
         .and(forest_gladlcluc_all.select('b1').lte(48)), 
         1)                                             // ... set the value to 1
  .rename('forest_lclucforest')
;

// Add the isforest band + Unmask + Clip to Ecoregion 
var forest_gladlcluc_forsampling = forest_gladlcluc_all
  .addBands(forest_lclucforest)
  .unmask(-1)
  .clip(ecoregion)
;

// Display (optional)
print('- GLAD LCLUC', '  (30m; 2020)');
/// All LCLUC: Visualization parameters:
/// Original Legend: https://storage.googleapis.com/earthenginepartners-hansen/GLCLU2000-2020/v2/legend.xlsx
var vis_forest_gladlcluc = {bands: ['b1'], min:0, max:255, palette: ["FEFECC","FAFAC3","F7F7BB","F4F4B3","F1F1AB","EDEDA2","EAEA9A","E7E792","E4E48A","E0E081","DDDD79","DADA71","D7D769","D3D360","D0D058","CDCD50","CACA48","C6C63F","C3C337","C0C02F","BDBD27","B9B91E","B6B616","B3B30E","B0B006","609C60","5C985C","589558","549254","508E50","4C8B4C","488848","448544","408140","3C7E3C","387B38","347834","317431","2D712D","296E29","256B25","216721","1D641D","196119","155E15","115A11","0D570D","095409","065106","643700","643a00","643d00","644000","644300","644600","644900","654c00","654f00","655200","655500","655800","655a00","655d00","656000","656300","666600","666900","666c00","666f00","667200","667500","667800","667b00","ff99ff","FC92FC","F98BF9","F685F6","F37EF3","F077F0","ED71ED","EA6AEA","E763E7","E45DE4","E156E1","DE4FDE","DB49DB","D842D8","D53BD5","D235D2","CF2ECF","CC27CC","C921C9","C61AC6","C313C3","C00DC0","BD06BD","bb00bb","000003","000004","000005","BFC0C0","B7BDC2","AFBBC4","A8B8C6","A0B6C9","99B3CB","91B1CD","89AFD0","82ACD2","7AAAD4","73A7D6","6BA5D9","64A3DB","5CA0DD","549EE0","4D9BE2","4599E4","3E96E6","3694E9","2E92EB","278FED","1F8DF0","188AF2","1088F4","0986F7","55A5A5","53A1A2","519E9F","4F9B9C","4D989A","4B9597","499294","478F91","458B8F","43888C","418589","3F8286","3D7F84","3B7C81","39797E","37767B","357279","336F76","316C73","2F6970","2D666E","2B636B","296068","285D66","bb93b0","B78FAC","B48CA9","B189A6","AE85A2","AA829F","A77F9C","A47B99","A17895","9E7592","9A718F","976E8C","946B88","916885","8D6482","8A617F","875E7B","845A78","815775","7D5472","7A506E","774D6B","744A68","714765","de7cbb","DA77B7","D772B3","D46EAF","D169AB","CE64A8","CB60A4","C85BA0","C4579C","C15298","BE4D95","BB4991","B8448D","B54089","B23B86","AF3682","AB327E","A82D7A","A52976","A22473","9F1F6F","9C1B6B","991667","961264","000000","000000","000000","1964EB","1555E4","1147DD","0E39D6","0A2ACF","071CC8","030EC1","0000BA","0000BA","040464","0000FF","3051cf","000000","000000","000000","000000","000000","000000","000000","000000","000000","000000","000000","000000","000000","000000","000000","000000","000000","000000","000000","000000","547FC4","4D77BA","466FB1","4067A7","395F9E","335895","335896","335897","ff2828","ffffff","d0ffff","ffe0d0","ff7d00","fac800","c86400","fff000","afcd96","afcd96","64dcdc","00ffff","00ffff","00ffff","111133","000000"]};
//Map.addLayer(forest_gladlcluc_forsampling, vis_forest_gladlcluc, 'Forest Classifications: GLAD LCLUC (2020)');
/// Forest Only: Visualization parameters:
/// (-1) No Forest Mapped: Black
/// (1) Any Stable Terra Firma Forest Tree Cover: Green
var vis_forest_lclucforest = {bands: 'forest_lclucforest', min:-1, max:1, palette: ['black', 'black', 'green']};
//Map.addLayer(forest_gladlcluc_forsampling, vis_forest_lclucforest, 'Forest Classifications: GLAD LCLUC Forest Only (2020)');

// ========================================================================================================================================
// DATA FOR ANTHROPOGENIC INFLUENCE |||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
// ========================================================================================================================================

print('Anthropogenic Influence:');
print('- JRC Global Forest SubTypes - Planted Class', '  (10m; 2020)');
print('- Google ForTy - Planted, Plantation, Tree Crops/Agroforestry Classes', '  (10m; 2020)');

// ----------------------------------------------------------------------------------------------------------------------------------------
// BIOPAMA GLOBAL CLOSED-CANOPY OIL PALM PLANTATIONS 
// Data Access: https://developers.google.com/earth-engine/datasets/catalog/BIOPAMA_GlobalOilPalm_v1_2

// All oil palm classifications (classification band only + mosaic to a single Image)
var anthro_oilpalm_all = ee.ImageCollection('BIOPAMA/GlobalOilPalm/v1_2').select('classification').mosaic();

// Unmask + Clip to Ecoregion
var anthro_oilpalm_forsampling = anthro_oilpalm_all
  .unmask(-1)
  .remap([1, 2, 3],
         [1, 2, -1], // Original data's class 3 for non-oil-palm becomes -1 for nodata/mask
         -1) 
  .clip(ecoregion)
;

// Display (optional)
print('- BIOPAMA Closed-Canopy Global Oil Palm Plantations', '  (10m; 1990-2021)'); 
/// Visualization parameters:
/// (-1) No Plantation Mapped: Black
/// (1) Industrial Plantations: Red | (2) Smallholder Plantations: Magenta
var vis_anthro_oilpalm = {bands: ['remapped'], min:-1, max:2, palette: ['black', 'black', 'red', 'magenta']};
//Map.addLayer(anthro_oilpalm_forsampling, vis_anthro_oilpalm, 'Anthropogenic: BIOPAMA Oil Palm Plantations (1990-2021)')

// ----------------------------------------------------------------------------------------------------------------------------------------
// GLAD GLOBAL ANNUAL CROPLAND DYNAMICS
// Data Access: https://glad.umd.edu/dataset/annual-croplands

// All mapped cropland for 2020 (mosaic to a single Image)
var anthro_crop_all = ee.ImageCollection('projects/glad/Cropland_Annual_2015_2024/2020').mosaic();

// Unmask + Remap classes + Clip to Ecoregion
var anthro_crop_forsampling = anthro_crop_all
  .unmask(-1)
  .remap([100],
         [1],
         -1)
  .clip(ecoregion)
;

// Display (optional)
print('- GLAD Global Annual Cropland Dynamics', '  (30m; 2020)'); 
/// Visualization parameters:
/// (-1) No Cropland Mapped: Black
/// (1) Cropland: Yellow
var vis_anthro_crop = {bands: ['remapped'], min:-1, max:1, palette: ['black', 'black', 'yellow']};
//Map.addLayer(anthro_crop_forsampling, vis_anthro_crop, 'Anthropogenic: GLAD Cropland Dynamics (2020)')

// ----------------------------------------------------------------------------------------------------------------------------------------
// GLOBAL PASTURE WATCH DOMINANT GRASSLAND CLASSES
// Data Access: https://developers.google.com/earth-engine/datasets/catalog/projects_global-pasture-watch_assets_ggc-30m_v1_grassland_c#bands

// All GPW grasslands for 2000-2023
var anthro_gpw_all = ee.ImageCollection("projects/global-pasture-watch/assets/ggc-30m/v1/grassland_c");

// Filter to select 2020 only + Unmask + Remap classes + Clip to Ecoregion
var anthro_gpw_forsampling = anthro_gpw_all
  .filterDate('2020-01-01', '2021-01-01')
  .first()
  .unmask(-1)
  .remap([-1, 0, 1, 2],
         [-1, -1, 1, 2], // Original data's class 0 for non-grassland becomes -1 for nodata/mask
         -1)
  .clip(ecoregion)
;

// Display (optional)
print('- Global Pasture Watch Grasslands', '  (30m; 2020)');
/// Visualization parameters:
/// (-1) No Grassland Mapped: Black
/// (1) Cultivated Grassland: Peach | (2) Natural/Semi-Natural Grassland: Light Green
var vis_anthro_gpw = {bands: ['remapped'], min:-1, max:2, palette:['black', 'black', 'ffcd73', 'd1ff93']};
//Map.addLayer(anthro_gpw_forsampling, vis_anthro_gpw, 'Anthropogenic: Global Pasture Watch Grasslands (2020)');

// ========================================================================================================================================
// COLLECT ALL ANTHROPOGENIC INFLUENCE PIXELS

/// New schema for a single-band Image broadly classifying Anthropogenic Influence:
/// (-1) No Anthropogenic Influence Mapped
/// (1) Grassland (cultivated or natural/semi-natural, via GPW): Light Green
/// (2) Cropland (via GLAD Cropland): Yellow
/// (3) Tree Crops & Agroforestry (via ForTy): Coral
/// (4) Planted/Plantation Forest (via JRC Planted/Plantation and/or ForTy Planted): Orange
/// (5) Plantations (via ForTy Plantation and/or BIOPAMA Oil Palm Plantations): Red

// Create a composite Image collecting any instance of Anthropogenic Influence + Clip to Ecoregion
/// - Note that this only partially preserves class overlap for general context, but overlap between broad classes gets hierarchically superseded
/// - Will later filter to only footprints with -1, which effectively masks out all general Anthropogenic Influence
var anthro_all_forconstraint = ee.Image(-1)                  // Start with an Image of all -1 values
  .where(anthro_gpw_forsampling.select('remapped').eq(1),    // GPW Cultivated Grassland (1) --> 1
         1)
  .where(anthro_gpw_forsampling.select('remapped').eq(2),    // GPW Natural/Semi-Natural Grassland (2) --> 1
         1)
  .where(anthro_crop_forsampling.select('remapped').eq(1),   // GLAD Cropland (1) --> 2
         2)
  .where(forest_forty_forsampling.select('remapped').eq(6),  // ForTy Tree Crops & Agroforestry (6) --> 3
         3)
  .where(forest_jrc_forsampling.select('remapped').eq(4),    // JRC Planted/Plantation --> 4
         4)
  .where(forest_forty_forsampling.select('remapped').eq(4),  // ForTy Planted (4) --> 4
         4)
  .where(forest_forty_forsampling.select('remapped').eq(5),  // ForTy Plantation (5) --> 5
         5)
  .where(anthro_oilpalm_forsampling.select('remapped').eq(1),// BIOPAMA Industrial Oil Palm Plantations (1) --> 5
         5)
  .where(anthro_oilpalm_forsampling.select('remapped').eq(2),// BIOPAMA Smallholder Oil Palm Plantations (2) --> 5
         5)
  .clip(ecoregion)
  .rename('anthro_all')
;

// Display (optional)
/// Visualization parameters (as above):
var vis_anthro_all = {bands: ['anthro_all'], min:-1, max:5, palette:['black', 'black', 'd8ffb1', 'yellow', 'f9b3a7', 'orange', 'red']};
//Map.addLayer(anthro_all_forconstraint, vis_anthro_all, 'Anthropogenic Influence');

// ========================================================================================================================================
// DATA FOR SLOPE FILTERING |||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
// ========================================================================================================================================

print('Slope Filtering:');

// ----------------------------------------------------------------------------------------------------------------------------------------
// NASA/CGIAR SRTM DEM
// Data Access: https://developers.google.com/earth-engine/datasets/catalog/CGIAR_SRTM90_V4#citations

// All SRTM slope data
var slope_srtm_all = ee.Terrain.slope(
  ee.Image('CGIAR/SRTM90_V4').select('elevation')
);

// Unmask + Clip to Ecoregion
var slope_srtm_forsampling = slope_srtm_all
  .unmask(-1)
  .clip(ecoregion)
;

// Display (optional)
print('- NASA/CGIAR SRTM DEM', '  (90m; 2000)');
/// Visualization parameters:
/// Low slope: Green | Medium slope: Yellow | High slope: Red
var vis_slope_srtm = {min:-1, max:20, palette:['green', 'yellow', 'red']};
//Map.addLayer(slope_srtm_forsampling, vis_slope_srtm, 'Slope Filtering: SRTM (2000)');

// ========================================================================================================================================
// DATA FOR DERIVING AGE ||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
// ========================================================================================================================================

print('Age:');

// ----------------------------------------------------------------------------------------------------------------------------------------
// JRC TROPICAL MOIST FOREST > YEARS-OF-REGROWTH
// Data Access: https://forobs.jrc.ec.europa.eu/TMF/data
// Code Reference: https://forobs.jrc.ec.europa.eu/TMF/resources/tutorial/gee#tutorial6

// All TMF Regrowth via Annual Change dataset (first accessed in Forest Classifications)
/// Create a Boolean Image where Regrowth = 1; no Regrowth = 0
var age_tmf_regrowth = forest_tmf_all
  .eq(4) // Original data's class value for Regrowth
;

// Calculate years of consecutive Regrowth, stopping at most recent non-Regrowth

/// Initialize "blank" Image of all 0 values to tally up Regrowth years from
var age_tmf_yearsofregrowth = ee.Image.constant(0);

/// Initialize baseline Image to compare consecutive years to (starting 2020)
//// Will next check where 2019 AND 2020 have true/non-zero Regrowth pixels, then add 1 there, then next year
var consecutiveregrowth = age_tmf_regrowth.select('Dec2020');

/// Loop backwards from 2020 through all available JRC TMF years
for (var year = 2020; year >= 1990; year--) { // By starting at 2020, Regrowth in 2020 = 1 year-of-regrowth, not 0
  
  //// Update consecutiveregrowth with where it currently is true, AND this year's Regrowth is true/non-zero
  consecutiveregrowth = consecutiveregrowth                      // Was it consecutive regrowth last loop?
                        .and(age_tmf_regrowth.select('Dec'+year) // Was it also Regrowth in this year?
  );
  
  //// Add 1 year to everywhere where both years have Regrowth (consecutiveregrowth already = 1 or 0)
  age_tmf_yearsofregrowth = age_tmf_yearsofregrowth.add(consecutiveregrowth);
  
}

// Mask out 0 non-Regrowth values and clip to Ecoregion
var age_tmf_yearsofregrowth_forsampling = age_tmf_yearsofregrowth
  .updateMask(age_tmf_yearsofregrowth.select('constant').gt(0))
  .unmask(-1) 
  .clip(ecoregion)
;

// Create a spatial constraint layer with masked pixels, for only sampling within TMF Regrowth pixels
var age_tmf_yearsofregrowth_forconstraint = age_tmf_yearsofregrowth
  .updateMask(age_tmf_yearsofregrowth.select('constant').gt(0))
  .clip(ecoregion)
;

// Display (optional)
print('- TMF Consecutive Regrowth', '  (30m; 1990-2020)');
/// Visualization parameters:
/// From most recent to earliest: black (if masked out) yellow, orange, pink, dark purple 
var vis_age_tmf_yearsofregrowth = {bands:['constant'], min:-1 , max:30, palette:['black', '#FFF36E', '#FFF36E', '#FFF36E', '#FDA237', '#FDA237', '#FDA237', '#E76F57', '#E76F57', '#E76F57', '#CF4C74', '#CF4C74', '#CF4C74', '#9712A1', '#9712A1', '#9712A1', '#44019F', '#44019F', '#44019F']};
//Map.addLayer(age_tmf_yearsofregrowth_forsampling, vis_age_tmf_yearsofregrowth, 'Age: TMF Years of Regrowth (1990-2020)');

// ----------------------------------------------------------------------------------------------------------------------------------------
// HANSEN/GLAD GLOBAL FOREST CHANGE > YEARS-POST-LOSS
// Data Access: https://developers.google.com/earth-engine/datasets/catalog/UMD_hansen_global_forest_change_2025_v1_13

// All Global Forest Change data from 2000-2025
var age_gfc_all = ee.Image('UMD/hansen/global_forest_change_2025_v1_13');

// Filter to 2000-2020 + Prepare age bands + Unmask + Clip to Ecoregion

var age_gfc_forsampling = age_gfc_all

  /// Mask out values from outside of years 2001-2020 (Loss is relative to 2000, so starts at 2001)
  .updateMask(age_gfc_all.select('lossyear').gte(1) // No 0 values in original data anyway, but to be sure
    .and(age_gfc_all.select('lossyear').lte(20))) 
    
  /// Add a band that calculates years-post-loss
  .addBands(
    ee.Image(2020) // Blank Image where all values are 2020
      .subtract(age_gfc_all.select('lossyear').add(2000)) // lossyear is originally as # years-post-2000
      .rename('age_gfc_yearspostloss')
    )
    
  .unmask(-1) // >>> Comment out to KEEP MASK if analyzing via GFC years-post-loss (making this the spatial constraint layer)
  .clip(ecoregion)
;

// Display (optional)
print('- Hansen/GLAD Global Forest Change', '  (30m; 2000-2020)');
/// Visualization parameters:
/// From earliest to most recent: dark purple, pink, orange, yellow
var vis_age_gfc_lossyear = {bands:['lossyear'], min:-1 , max:20, palette:['black', '#44019F', '#9712A1', '#CF4C74', '#E76F57', '#FDA237', '#FFF36E']};
//Map.addLayer(age_gfc_forsampling, vis_age_gfc_lossyear, 'Age: GLAD Forest Loss Year (2000-2020)');

// ========================================================================================================================================
// DATA FOR ALTERNATIVE HEIGHT METRIC |||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
// ========================================================================================================================================

print('Canopy Height:');

// ----------------------------------------------------------------------------------------------------------------------------------------
// GLAD LCLUC, including height classes (first accessed in Forest Classifications)
var height_gladlcluc_all = forest_gladlcluc_all.select(['b1']);

// Unmask + Remap classes + Clip to Ecoregion
var height_gladlcluc_forsampling = height_gladlcluc_all
  .unmask(-1)
.remap([25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48],
       [3,  4,  5,  6,  7,  8,  9,  10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26],
       -1)
  .clip(ecoregion)
;

// Display (optional)
print('- GLAD LCLUC Terra Firma Stable Forest Height Classes', ' (30m; 2020)')
/// All LCLUC: Visualization parameters:
/// Original Legend: https://storage.googleapis.com/earthenginepartners-hansen/GLCLU2000-2020/v2/legend.xlsx
//var vis_height_gladlcluc = {bands: ['remapped'], min:-1, max:26, palette: ["black","black","black","black", "609C60","5C985C","589558","549254","508E50","4C8B4C","488848","448544","408140","3C7E3C","387B38","347834","317431","2D712D","296E29","256B25","216721","1D641D","196119","155E15","115A11","0D570D","095409","065106"]};
var vis_height_gladlcluc = {bands: ['remapped'], min:-1, max:26, palette: ["000000","000000","000000","000000","f5ff5c","e3f94f","d1f342","bfed35","ade728","9be11b","89db0e","78d400","67cc03","56c406","45bc09","34b40c","23ac0f","12a412","009e18","009517","008c16","008315","007a14","007113","006812","005f11","005610","004d10"]};
//Map.addLayer(height_gladlcluc_forsampling, vis_height_gladlcluc, 'Height: GLAD LCLUC Forest Heights (2020)');



// ________________________________________________________________________________________________________________________________________
// ========================================================================================================================================
// Create Sampling Images that combine all above data layers
// ========================================================================================================================================

// Primary Forests
var sampling_image_pri = forest_ipcc_forsampling // Dataset to sample from
    .select(['classification'],                  // Select band to sample
            ['forest_ipcc'])                     // New name for table
  .addBands(forest_jrc_forsampling
    .select(['remapped'],
            ['forest_jrc']))
  .addBands(forest_tmf_forsampling
    .select(['remapped'],
            ['forest_tmf']))
  .addBands(forest_forty_forsampling
    .select(['remapped'],
            ['forest_forty']))
  .addBands(forest_pri_forconstraint
    .select(['forest_pri'],
            ['forest_pri']))
  .addBands(forest_ifl_forsampling
    .select(['remapped'],
            ['forest_ifl']))
  .addBands(forest_gladlcluc_forsampling
    .select(['forest_lclucforest'],
            ['forest_lclucforest']))
  .addBands(anthro_all_forconstraint
    .select(['anthro_all'],
            ['anthro_all']))
  .addBands(slope_srtm_forsampling
    .select(['slope'],
            ['slope_srtm']))
  .addBands(age_gfc_forsampling
    .select(['age_gfc_yearspostloss', 'lossyear'],
            ['age_gfc_yearspostloss', 'age_gfc_lossyear']))
  .addBands(age_tmf_yearsofregrowth_forsampling
    .select(['constant'],
            ['age_tmf_yearsofregrowth']))
  .addBands(height_gladlcluc_forsampling
    .select(['remapped'],
            ['height_lcluc']))
;

// TMF Regrowth
var sampling_image_tmf = forest_ipcc_forsampling 
    .select(['classification'],                  
            ['forest_ipcc'])                     
  .addBands(forest_jrc_forsampling
    .select(['remapped'],
            ['forest_jrc']))
  .addBands(forest_tmf_forsampling
    .select(['remapped'],
            ['forest_tmf']))
  .addBands(forest_forty_forsampling
    .select(['remapped'],
            ['forest_forty']))
  .addBands(forest_pri_forsampling
    .select(['forest_pri'],
            ['forest_pri']))
  .addBands(forest_ifl_forsampling
    .select(['remapped'],
            ['forest_ifl']))
  .addBands(forest_gladlcluc_forsampling
    .select(['forest_lclucforest'],
            ['forest_lclucforest']))
  .addBands(anthro_all_forconstraint
    .select(['anthro_all'],
            ['anthro_all']))
  .addBands(slope_srtm_forsampling
    .select(['slope'],
            ['slope_srtm']))
  .addBands(age_gfc_forsampling
    .select(['age_gfc_yearspostloss', 'lossyear'],
            ['age_gfc_yearspostloss', 'age_gfc_lossyear']))
  .addBands(age_tmf_yearsofregrowth_forconstraint
    .select(['constant'],
            ['age_tmf_yearsofregrowth']))
  .addBands(height_gladlcluc_forsampling
    .select(['remapped'],
            ['height_lcluc']))
;



// ________________________________________________________________________________________________________________________________________
// ========================================================================================================================================
// Acquire GEDI footprints/Height and sample at all points
// ========================================================================================================================================

// ----------------------------------------------------------------------------------------------------------------------------------------
// GEDI L2A CANOPY TOP HEIGHT V3
// Data Access (granules): https://developers.google.com/earth-engine/datasets/catalog/LARSE_GEDI_GEDI02_A_003_INDEX
// Data Access (footprints): https://developers.google.com/earth-engine/datasets/catalog/LARSE_GEDI_GEDI02_A_003

// Get granules to take footprints from ---------------------------------------------------------------------------------------------------

/// Get a Collection of granules from 2020 within the Ecoregion
var gedi_granules = ee.FeatureCollection('LARSE/GEDI/GEDI02_A_003_INDEX')
  .filter('time_start > "2020-01-01T00:00:00Z" && time_end < "2021-01-01T00:00:00Z"') 
  .filterBounds(ecoregion.geometry())
;

/// Get an array of just the IDs as strings
var gedi_granule_ids = gedi_granules
  .aggregate_array('table_id')
  .getInfo()
;

// Print to Console
print('- GEDI L2A V3 Vector Footprints', '  (Jan-Dec 2020, ~25m)');

// Acquire/Preprocess footprint points, granule by granule --------------------------------------------------------------------------------

// Initialize empty JavaScript arrays to contain all the footprint data - one for Primary Forests, one for TMF
var gedi_footprints_cumulative_pri = [];
var gedi_footprints_cumulative_tmf = [];

/// Create a client-side loop to handle footprints within each granule
gedi_granule_ids.forEach(function(thisgranule) {
  
  //// Get all footprints from this granule - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 
  var thisgranule_footprints = ee.FeatureCollection(thisgranule)
    .filterBounds(ecoregion.geometry()) // Ensure footprints fall within the Ecoregion only
    ///// Select properties of interest from the GEDI dataset
    .select(['degrade_flag',
             'delta_time',
             'quality_flag',
             'landsat_treecover', 'landsat_water_persistence',
             'pft_class', 'region_class',
             'rh92', 'rh95', 'rh98',
             'selected_algorithm', 'sensitivity', 'solar_elevation', 'urban_proportion'],
            ['gedi_degrade_flag', // Rename all to have gedi_ as a prefix and height tag
             'gedi_delta_time',
             'gedi_quality_flag',
             'gedi_landsat_treecover', 'gedi_landsat_water_persistence',
             'gedi_ease_pft_class', 'gedi_ease_region_class',
             'height_gedi_rh92', 'height_gedi_rh95', 'height_gedi_rh98', // include height tag for the main variables
             'gedi_selected_algorithm', 'gedi_sensitivity', 'gedi_solar_elevation', 'gedi_tandem_urban_proportion']
            )
    ///// Add properties for source granule, associated Ecoregion, lat/lon
    .map(function(footprint) {
      return footprint.set({
        'gedi_granule_id': thisgranule,
        'resolve_ecoregion_id': ECO_ID,
        'lat': footprint.geometry().coordinates().get(1),
        'lon': footprint.geometry().coordinates().get(0)
      });
  });
  
  //// Filter footprints for quality - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
  //// - Footprints must meet GEDI quality/non-degradation thresholds
  var thisgranule_footprints_qualityfilter = thisgranule_footprints
    .filter(ee.Filter.eq('gedi_quality_flag', 1)) // Meets criteria based on energy, sensitivity, amplitude, real-time surface tracking quality and difference to a DEM. 
    .filter(ee.Filter.eq('gedi_degrade_flag', 0)) // Not flagged as degraded data with low geolocation performance
  ;
  
  //// Sample values from the Sampling Images at each point - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 
  //// - This skips masked pixels for the spatial constraint layer (with unmask() commented out)
  //// - Note that scale is 30m - this does nearest neighbor resampling for any non-30m layers
  var thisgranule_footprints_sampled_pri = sampling_image_pri
    .sampleRegions({collection: thisgranule_footprints_qualityfilter, scale: 30, geometries: true})
  ;
  var thisgranule_footprints_sampled_tmf = sampling_image_tmf
    .sampleRegions({collection: thisgranule_footprints_qualityfilter, scale: 30, geometries: true})
  ;
  
  //// Filter out footprint with Anthropogenic Influence - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
  var thisgranule_footprints_anthrofilter_pri = thisgranule_footprints_sampled_pri
    .filter(ee.Filter.eq('anthro_all', -1))
  ;
  var thisgranule_footprints_anthrofilter_tmf = thisgranule_footprints_sampled_tmf
    .filter(ee.Filter.eq('anthro_all', -1))
  ;
  
  //// Filter out footprint with Slopes > 20 degrees - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 
  var thisgranule_footprints_slopefilter_pri = thisgranule_footprints_anthrofilter_pri
    .filter(ee.Filter.lte('slope_srtm', 20))
  ;
  var thisgranule_footprints_slopefilter_tmf = thisgranule_footprints_anthrofilter_tmf
    .filter(ee.Filter.lte('slope_srtm', 20))
  ;
  
  //// Append this granule's footprints to the cumulative footprint arrays - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
  gedi_footprints_cumulative_pri.push(thisgranule_footprints_slopefilter_pri);
  gedi_footprints_cumulative_tmf.push(thisgranule_footprints_slopefilter_tmf);
  
});

// Flatten the cumulative footprint arrays into Feature Collections for processing -------------------------------------------------------------
var gedi_footprints_foranalysis_pri = ee.FeatureCollection(gedi_footprints_cumulative_pri).flatten();
var gedi_footprints_foranalysis_tmf = ee.FeatureCollection(gedi_footprints_cumulative_tmf).flatten();



// ________________________________________________________________________________________________________________________________________
// ========================================================================================================================================
// Export all the Ecoregion's analysis-ready point data to Drive
// ========================================================================================================================================

// Primary Forests
Export.table.toDrive({
  collection: gedi_footprints_foranalysis_pri,
  description: 'EXP___Ecoregion_'+ECO_ID+'_Height_Pri',
  folder: EXPORTFOLDER,
  fileNamePrefix: 'Ecoregion_'+ECO_ID+'_Height_Pri',
  fileFormat: 'CSV'
});

// TMF Regrowth
Export.table.toDrive({
  collection: gedi_footprints_foranalysis_tmf,
  description: 'EXP___Ecoregion_'+ECO_ID+'_Height_TMF',
  folder: EXPORTFOLDER,
  fileNamePrefix: 'Ecoregion_'+ECO_ID+'_Height_TMF',
  fileFormat: 'CSV'
});
```
