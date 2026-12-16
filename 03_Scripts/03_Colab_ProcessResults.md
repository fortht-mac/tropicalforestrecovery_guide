# Processing Results Across Metrics and Scales on Google Colab

## Process

In this step, you will gather all exported data from GEE and process it
to generate results tables and figures, saved to your Google Drive. You
can customize the combination of metric, data source, and scale that you
use for the analysis.

- Importantly, before running this script, [ensure that your Google
  Drive is set up
  appropriately](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/01_Documentation/04_GoogleDriveStructure.md).
  The script will read and create files stored in subfolders of your
  project Parent Folder, so if you choose to make changes to the
  recommended structure, you must update the Colab code accordingly.

1.  Open [this code
    link](https://colab.research.google.com/drive/1wS-8xJMoJv5QhnMSQDxW_PxQgs4JhCkA?usp=sharing).

    - See the full code below if the link does not work ([jump to
      section](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/02_Scripts/03_Colab_ProcessResults.md#full-code)).

2.  Modify the lines marked with "\>\>\>" near the top of the Colab
    script to set key conditions. Keep the condition you'd like enabled
    active, and comment out the rest.

```         
# >>> Choose the forest growth metric >>>
metric = 'biomass'
#metric = 'height'
```

```         
# >>> Choose the data source for the growth metric >>>
source = 'gedi' # GEDI L4A for biomass, GEDI L2A for height
#source = 'alternative' # CCI for biomass, LCLUC for height
```

```         
# >>> Choose the scale of analysis >>>
#scale = 'Ecoregion'
scale = 'Ecological Zone'
#scale = 'Continent/Ecological Zone'
#scale = 'Climate Zone'
#scale = 'Continent/Climate Zone'
```

3.  Click "Run All" at the top of the IDE.

4.  You will be prompted to connect your Google Drive to the script.
    Accept and proceed so that the script runs. This can take up to 30
    minutes depending on the chosen scale of analysis and sensitivity
    analysis parameters.

5.  When the script finishes, you can also continue to run the script
    after tweaking different conditions at the top. If you run the same
    script twice (with the same conditions), any existing output files
    will refresh (or be updated if any script conditions were changed or
    new Ecoregions were exported from GEE).

## Script Outputs

You can find the output tables and figures under your Google Drive, in
*YourParentFolder*/Results.

------------------------------------------------------------------------

------------------------------------------------------------------------

$\rightarrow$ *Next Step: Explore your results in Google Drive, or view
examples of results under*
[**04_OutputSamples**](https://github.com/fortht-mac/tropicalforestrecovery_guide/tree/main/04_OutputSamples).
See
**OtherContext/[DataDictionaries](https://github.com/fortht-mac/tropicalforestrecovery_guide/tree/main/OtherContext/DataDictionaries)**
to help interpret tabular results. $\rightarrow$

------------------------------------------------------------------------

------------------------------------------------------------------------

## Full Code

You can load this code in Colab's Python IDE using the link above, or
for an internal reference, you may wish to view the code here (it will
not run here). Note that the version pasted below approximates for the
code blocks that the original script is broken up into.

[*See
here*](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/OtherContext/ScriptConventions.md)
*for a breakdown of script conventions*.

```         
# >>> Set the parent folder >>>

PARENTFOLDER = '/content/drive/MyDrive/Education/.McMaster/Thesis/TropicalForestRecovery' # Google Drive file path where all GEE exports and reference tables are stored


# ==================== Next Cell ====================

# >>> Choose the forest growth metric >>>

metric = 'biomass'
#metric = 'height'


# ==================== Next Cell ====================

# >>> Choose the data source for the growth metric >>>

source = 'gedi' # GEDI L4A for biomass, GEDI L2A for height
#source = 'alternative' # CCI for biomass, LCLUC for height


# ==================== Next Cell ====================

# >>> Choose the scale of analysis >>>

#scale = 'Ecoregion'
scale = 'Ecological Zone'
#scale = 'Continent/Ecological Zone'
#scale = 'Climate Zone'
#scale = 'Continent/Climate Zone'


# ==================== Next Cell ====================

# Import libraries

import pandas as pd
import numpy as np
from scipy.stats import binom, linregress
from scipy.optimize import curve_fit
import matplotlib.pyplot as plt
import gc
import os
from google.colab import drive
from google.colab import sheets


# ==================== Next Cell ====================

# Connect to Drive

drive.mount("/content/drive")


# ==================== Next Cell ====================

# Ensure there are folders to store figures and tables in (subfolders for each Metric, then each Scale)

FIGUREFOLDER = f'{PARENTFOLDER}/Results/Figures'
for subfolder_scale in ['Ecoregion', 'EcolZone', 'ClimZone', 'ContEcolZone', 'ContClimZone']:
  os.makedirs(f'{FIGUREFOLDER}/Biomass/{subfolder_scale}', exist_ok = True)
  os.makedirs(f'{FIGUREFOLDER}/Height/{subfolder_scale}', exist_ok = True)
TABLEFOLDER = f'{PARENTFOLDER}/Results/Tables'
os.makedirs(f'{TABLEFOLDER}/Biomass', exist_ok = True)
os.makedirs(f'{TABLEFOLDER}/Height', exist_ok = True)


# ==================== Next Cell ====================

# Metric and source parameters

if metric == 'biomass':
  label_metric = 'Biomass' # For referencing in file paths and fields
  label_unit = 'Mg/ha' # For displaying units in results and figures
  y_pad = 10 # For setting y axis limits in figures

  if source == 'gedi':
    label_source = 'GEDI L4A' # For displaying in figures
    label_metricparam = 'AGBD' # For displaying in figures
    metric_field = 'biomass_gedi_agbd' # For referencing in tables
    filepath_source = 'GEDI' # For referencing in file paths

  if source == 'alternative':
    label_source = 'CCI'
    label_metricparam = 'AGB'
    metric_field = 'biomass_cci_agb'
    filepath_source = 'CCI'

if metric == 'height':
  label_metric = 'Height'
  label_unit = 'm'
  y_pad = 2

  if source == 'gedi':
    label_source = 'GEDI L2A'
    label_metricparam = 'RH95'
    metric_field = 'height_gedi_rh95'
    filepath_source = 'GEDI'

  if source == 'alternative':
    label_source = 'LCLUC'
    label_metricparam = 'Height'
    metric_field = 'height_lcluc'
    filepath_source = 'LCLUC'


# ==================== Next Cell ====================

# Scale parameters

if scale == 'Ecoregion':
  scale_field = 'ECO_ID_NAME' # Reference table field to read
  filepath_scale = 'Ecoregion' # For referencing in file paths
  filepath_scaleabbrev = 'ECO' # For creating output files with consistent naming conventions

if scale == 'Ecological Zone':
  scale_field = 'ECOL_ZONE'
  filepath_scale = 'EcolZone'
  filepath_scaleabbrev = 'EZ'

if scale == 'Continent/Ecological Zone':
  scale_field = 'CONTINENT_ECOL_ZONE'
  filepath_scale = 'ContEcolZone'
  filepath_scaleabbrev = 'CEZ'

if scale == 'Climate Zone':
  scale_field = 'CLIM_ZONE'
  filepath_scale = 'ClimZone'
  filepath_scaleabbrev = 'CZ'

if scale == 'Continent/Climate Zone':
  scale_field = 'CONTINENT_CLIM_ZONE'
  filepath_scale = 'ContClimZone'
  filepath_scaleabbrev = 'CCZ'


# ==================== Next Cell ====================

# Function to calculate 95% Confidence Intervals of the Median (via the binomial order-statistic method)

def calculate_ci95(vals):
    arr = np.sort(vals.dropna().values)
    n = len(arr)
    if n < 2:
        return np.nan, np.nan
    lower_idx = max(0, int(binom.ppf(0.025, n, 0.5)))
    upper_idx = min(n - 1, int(binom.ppf(0.975, n, 0.5)))
    return arr[lower_idx], arr[upper_idx]


# ==================== Next Cell ====================

# Font for figures

!apt-get install -y fonts-urw-base35
import matplotlib.font_manager as fm
fm._load_fontmanager(try_read_cache=False)
plt.rcParams['font.family'] = 'sans-serif'
plt.rcParams['font.sans-serif'] = ['Liberation Sans']


# ==================== Next Cell ====================

# Consistent color palettes for figures

colors_continent = {'North America': '#2AC4CC', 'South America': '#5AA174',
                     'Africa': '#80622B', 'Asia': '#880015', 'Oceania':'#0039AB'}
colorsmuted_continent = {'North America': '#8FC1C4', 'South America': '#9EC0AA',
                          'Africa': '#B49F78', 'Asia': '#CB9DA3', 'Oceania':'#ACC2EF'}

if scale == 'Ecological Zone' or scale == 'Continent/Ecological Zone':
  colors_zone = {'Tropical rainforest': '#048244', 'Tropical moist forest': '#0CADAD', 'Tropical dry forest': '#739E15',
                 'Tropical shrubland': '#857D60', 'Tropical mountain system': '#3F25BA',
                 'Subtropical humid forest': '#8CB8A8', 'Subtropical mountain system': '#908A9F', 'Subtropical steppe': '#B8A86E'}
  colorsmuted_zone = {'Tropical rainforest': '#60A882', 'Tropical moist forest': '#7EC2C2', 'Tropical dry forest': '#AABF78',
                      'Tropical shrubland': '#C4B8A2', 'Tropical mountain system': '#9A90C8',
                      'Subtropical humid forest': '#BFCFC8', 'Subtropical mountain system': '#C8C4D4', 'Subtropical steppe': '#D4CCB0'}
                      
if scale == 'Climate Zone' or scale == 'Continent/Climate Zone':
  colors_zone = {'Tropical, savannah': '#87B826', 'Tropical, rainforest': '#048244', 'Tropical, monsoon': '#136885',
                'Temperate, no dry season, hot summer': '#F59299', 'Temperate, no dry season, warm summer': '#CD6699',
                'Temperate, dry winter, hot summer': '#CF89CE', 'Temperate, dry winter, warm summer': '#AA66CD',
                'Temperate, dry summer, warm summer': '#F5A27A',
                'Arid, desert, hot': '#E69800', 'Arid, steppe, hot': '#5AD7A9', 'Arid, steppe, cold': '#5AC7D7'}
  colorsmuted_zone = {'Tropical, savannah': '#C3DB92', 'Tropical, rainforest': '#81C0A1', 'Tropical, monsoon': '#89B3C2',
                      'Temperate, no dry season, hot summer': '#FAC8CC', 'Temperate, no dry season, warm summer': '#E6B2CC',
                      'Temperate, dry winter, hot summer': '#E7C4E6', 'Temperate, dry winter, warm summer': '#D4B2E6',
                      'Temperate, dry summer, warm summer': '#FAD0BC',
                      'Arid, desert, hot': '#F2CB7F', 'Arid, steppe, hot': '#ACEBD4', 'Arid, steppe, cold': '#ACE3EB'}


# ==================== Next Cell ====================

# Establish Scale Unit Reference data

## Access and organize the data
ScaleUnitReference = pd.read_csv(f'{PARENTFOLDER}/ReferenceData/ScaleUnitReference.csv').copy() # Read the Reference CSV and copy it into a new dataframe
ScaleUnitReference['ECO_ID'] = ScaleUnitReference['ECO_ID'].astype(str) # Sort the dataframe by Ecoregion ID, ensuring these are of the string data type

## Create fields for identifying Scale Units 
### Field combining Ecoregion ID and name
ScaleUnitReference['ECO_ID_NAME'] = ('Ecoregion ' + ScaleUnitReference['ECO_ID'].str.zfill(3) + ': ' + ScaleUnitReference['ECO_NAME']) # IDs are always 3 digits, with leading 0s if needed
### Field combining Continent and Ecological Zone
ScaleUnitReference['CONTINENT_ECOL_ZONE'] = ScaleUnitReference['CONTINENT'] + ': ' + ScaleUnitReference['ECOL_ZONE']
### Field combining Continent and Climate Zone
ScaleUnitReference['CONTINENT_CLIM_ZONE'] = ScaleUnitReference['CONTINENT'] + ': ' + ScaleUnitReference['CLIM_ZONE']

## Organize the dataframe columns
ScaleUnitReference = ScaleUnitReference[['ECO_ID', 'ECO_NAME', 'ECO_ID_NAME', 'BIOME_NUM', 'BIOME_NAME', 'REALM', 'CONTINENT',
                                         'ECOL_ZONE', 'CONTINENT_ECOL_ZONE', 'CLIM_ZONE', 'CONTINENT_CLIM_ZONE']]


# ==================== Next Cell ====================

def run_results(SCALEUNIT):

  # ============================================================================
  # DATA ACQUISITION |||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
  # ============================================================================

  # Establish empty variables to contain data
  ## Dataframes to collect all points within Primary and TMF across the given Scale Unit, concatenating tables from all applicable Ecoregions
  pri_df = pd.DataFrame() 
  tmf_df = pd.DataFrame()
  ## Variables to track how many Ecoregions do/don't have data
  eco_n_withdata = eco_n_empty = eco_n_nofile = 0
  reporterrormessage = ''

  # Array of all unique Ecoregion IDs within the given Scale Unit (only one per Ecoregion, but broader scales will have multiple Ecoregions per Zone)
  ECO_IDS = ScaleUnitReference[ScaleUnitReference[scale_field] == SCALEUNIT]['ECO_ID'].unique()

  # Build a dataframe collecting all data points from every Ecoregion within the Scale Unit
  for ECO_ID in ECO_IDS:

    ## Access each Ecoregion's GEE-exported point tables for Primary and TMF
    try:
      pri_df_thiseco = pd.read_csv(f'{PARENTFOLDER}/GEE/Exports_{label_metric}/Ecoregion_{str(ECO_ID).zfill(3)}_{label_metric}_Pri.csv',
                                   usecols = ['anthro_all', 'forest_pri', metric_field], # Limit columns used to save memory
                                   dtype = {metric_field: 'float32'}).copy() # Work with 32-bit floats to save memory
      tmf_df_thiseco = pd.read_csv(f'{PARENTFOLDER}/GEE/Exports_{label_metric}/Ecoregion_{str(ECO_ID).zfill(3)}_{label_metric}_TMF.csv',
                                   usecols = ['anthro_all', 'age_tmf_yearsofregrowth', 'gedi_granule_id', metric_field],
                                   dtype = {metric_field: 'float32'}).copy()
    ### If an Ecoregion is missing data, skip it and proceed to the next Ecoregion
    except pd.errors.EmptyDataError:
      eco_n_empty += 1
      reporterrormessage = '  OOO Empty data exported' # Ecoregion run in GEE with empty result
      continue
    except FileNotFoundError:
      eco_n_nofile += 1
      reporterrormessage = '  XXX No available export from GEE' # Ecoregion never run in GEE
      continue

    eco_n_withdata += 1 # Count Ecoregions with viable data exports

    ## Concatenate this Ecoregion's dataframes to the cumulative Scale Unit-wide dataframes
    pri_df = pd.concat([pri_df, pri_df_thiseco], ignore_index=True)
    tmf_df = pd.concat([tmf_df, tmf_df_thiseco], ignore_index=True)

    #---# Release from memory
    del pri_df_thiseco, tmf_df_thiseco

  # If no viable data across all Ecoregions in this Scale Unit, skip, report, and end this function's current run with results outputs as None
  if pri_df.empty or tmf_df.empty:
    print(f'{reporterrormessage}') 
    return None, None, None, None, (eco_n_withdata, eco_n_empty, eco_n_nofile) # Still track Ecoregion counts

  # ============================================================================
  # FILTERING ||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
  # ============================================================================

  ## TMF: Restrict data to years <= 20
  tmf_df = tmf_df[tmf_df['age_tmf_yearsofregrowth'] <= 20]

  # ============================================================================
  # KEY RESULTS ||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
  # ============================================================================

  # Primary and Yearly TMF Results =============================================

  # Calculate cumulative footprint counts for Primary and TMF (after the above filtering)
  pri_n = len(pri_df)
  tmf_n = len(tmf_df)

  # Primary Forest statistics --------------------------------------------------

  ## Primary Forest Median (key recovery benchmark)
  pri_median = pri_df[metric_field].median()
  ## 95% Confidence Intervals of the Primary Forest Median
  pri_ci95 = calculate_ci95(pri_df[metric_field]) # Creates a tuple to unpack in the following lines
  pri_ci95_lower = pri_ci95[0]
  pri_ci95_upper = pri_ci95[1]

  # Yearly TMF Years-Of-Regrowth statistics ------------------------------------

  ## Build a dataframe reporting the median Metric value per Years-Of-Regrowth value
  yearly_stats = tmf_df.groupby('age_tmf_yearsofregrowth').agg(**{
                                'yearly_median': (metric_field, 'median'), # Yearly median Metric values across all points of the same Years-Of-Regrowth
                                'yearly_footprintcount': ('gedi_granule_id', 'count') # Number of footprints for each Years-Of-Regrowth value
                                })
  ### Add 95% Confidence Intervals of the Median
  yearly_stats[['yearly_ci95_lower', 'yearly_ci95_upper']] = tmf_df.groupby('age_tmf_yearsofregrowth')[metric_field].apply(lambda x: pd.Series(calculate_ci95(x), index=['yearly_ci95_lower', 'yearly_ci95_upper'])).unstack()
  ### Columns for Years-Of-Regrowth
  yearly_stats['yearsofregrowth'] = yearly_stats.index # Create an explicit column from the index
  yearly_stats = yearly_stats.reset_index(drop = True) # Drop the index
  yearly_stats['ref_year'] = 2020 - (yearly_stats['yearsofregrowth'] - 1) # Reference year: the earliest year of TMF Regrowth that continuously tracked out to 2020
  ### Columns to document script conditions and Scale Unit
  yearly_stats['scriptconditions'] = f'{scale}, {label_metric}, {label_source}, {label_metricparam}'
  yearly_stats['scaleunit'] = SCALEUNIT
  ### Organize and rename columns
  yearly_stats = yearly_stats[['scriptconditions', 'scaleunit', 'yearsofregrowth', 'ref_year', 'yearly_footprintcount', 'yearly_median', 'yearly_ci95_lower', 'yearly_ci95_upper']]

  ## Report quality of data representation - - - - - - - - - - - - - - - - - - -

  data_qualityflags = [] # Establish empty container

  if pri_n < 1000: data_qualityflags.append('Pri n < 1000')
  if tmf_n < 1000: data_qualityflags.append('TMF n < 1000')
  if (yearly_stats['yearly_footprintcount'] < 5).sum() > 5: data_qualityflags.append('>5 years with <5 points')
  if yearly_stats['yearly_median'].median() > pri_median: data_qualityflags.append('Pri below most years')

  if data_qualityflags: data_quality = ', '.join(data_qualityflags) # If flags were found, join them in one string
  else: data_quality = 'PASS' # Report passing quality if no flags found

  # Model Trend Results ========================================================

  ## Model: Linear Regression --------------------------------------------------
  ##        y(x) = slope * x + int

  ### Model parameters - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

  reg_params = linregress(yearly_stats['yearsofregrowth'], yearly_stats['yearly_median'].values)
  reg_slope = reg_params.slope
  reg_int = reg_params.intercept

  ### Model performance - - - - - - - - - - - - - - - - - - - - - - - - - - - -

  #### Standard errors of model parameters
  reg_slope_se = reg_params.stderr
  reg_int_se = reg_params.intercept_stderr
  #### R^2 of the model: general measure of model fitness; how well the age explains the Metric (0-1, the higher, the better)
  reg_r2 = reg_params.rvalue ** 2
  #### Root Mean Square Error (RMSE) of the model: measure of how far model-predicted values are from measured values (in same units, the lower, the better)
  reg_rmse = np.sqrt(np.mean((yearly_stats['yearly_median'].values # Measured values
                              - (reg_slope * yearly_stats['yearsofregrowth'] + reg_int)) # Predicted values
                             ** 2))
  #### Normalized RMSE: normalized by the Primary Forest Median (more comparable across diverse Scale Units)
  reg_nrmse = reg_rmse / pri_median
  #### P-values of the model: confidence that there is a significant trend; < 0.05 rejects null hypothesis that the slope is zero.
  reg_2p = reg_params.pvalue # 2-tailed p value tests for nonzero (positive or negative)
  if reg_slope > 0: reg_1p = reg_2p / 2
  else: reg_1p = 1 # 1-tailed right p value tests for a positive slope.

  ### Model trajectory - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

  if reg_slope > 0: # Growth slope must be positive to predict a trajectory

    #### Growth status and recovery progress after 20 Years-of-Regrowth
    reg_yr20 = reg_slope * 20 + reg_int
    reg_yr20_pct = (reg_yr20 / pri_median) * 100
    #### Predicted time to reach benchmark percentages of the Primary Forest Median
    reg_timeto_50pct = (pri_median*0.50 - reg_int) / reg_slope
    reg_timeto_75pct = (pri_median*0.75 - reg_int) / reg_slope
    reg_timeto_95pct = (pri_median*0.95 - reg_int) / reg_slope

  else: # If slope is invalid, set all trajectory results to nodata
    reg_yr20 = reg_yr20_pct = reg_timeto_50pct = reg_timeto_75pct = reg_timeto_95pct = np.nan

  ### Report model quality - - - - - - - - - - - - - - - - - - - - - - - - - - - 

  reg_qualityflags = []

  #### Shorter flag for data representation (the data_quality column will contain more detail)
  if data_quality != 'PASS': reg_qualityflags.append('Poor data')
  #### Flag for trend validity
  if reg_slope <= 0: reg_qualityflags.append('Non-pos trend')
  if reg_slope > 0:
    #### Flags for trend feasibility
    if (reg_slope / pri_median) < 0.005: reg_qualityflags.append('Minimal growth rate (<0.5% of Primary Forest Median per year)')
    if reg_timeto_95pct > 800: reg_qualityflags.append('Recovery > 800 yr')
  #### Flag for model performance
  if reg_2p > 0.05: reg_qualityflags.append('2-tailed p failed')
  if reg_1p > 0.05: reg_qualityflags.append('Right-tailed p failed')

  if reg_qualityflags: reg_quality = ', '.join(reg_qualityflags)
  else: reg_quality = 'PASS'

  ## Model: Chapman-Richards Growth Model --------------------------------------
  ##        At t years-of-regrowth, Metric y(t) = A * ((1 - b * e^(-k * t)) ^ (1/(1-m)))
  ##        A: maximum asymptote value to converge towards
  ##        k: rate parameter, influences how quickly the curve reaches the maximum
  ##        m: allometric constant, influences the shape of the curve and its inflection point
  ##        b: biological constraint, influenced by the size at the beginning (similar to the intercept)

  ### Model & Model parameters - - - - - - - - - - - - - - - - - - - - - - - - -

  #### Set A at a fixed value: the Primary Forest Median (Heinrich et al., 2023; Zhou et al., 2026)
  crg_A = pri_median
  #### Define the model function. Parameters k, m, b will be determined after fitting the curve to the model.
  def crg_model(t, k, m, b):
    return crg_A * ((1 - b * np.exp(-k * t)) ** (1/(1-m)))
  #### Fit the model and its parameters to a curve
  try:
    crg_params, crg_covariance = curve_fit(
        crg_model,
        yearly_stats['yearsofregrowth'].values, yearly_stats['yearly_median'].values, # t and y pairs
        p0 = [0.05, 0.5, 0.5], # Initial values for k, m, b - model will refine these values
        bounds = ([0, -np.inf, 0], [np.inf, 1 - 1e-6, 1 - 1e-6])) # Parameter limits for k, m, b ([lower], [upper])
    crg_k, crg_m, crg_b = crg_params # Record the resultant curve-fitted values
  except RuntimeError: # If the curve fails to converge, return nodata
        crg_k, crg_m, crg_b = np.nan, np.nan, np.nan
        crg_covariance = np.nan

  ### Model performance - - - - - - - - - - - - - - - - - - - - - - - - - - - -

  if pd.notna(crg_k): # Model must converge to apply

    #### Standard error of model parameters
    crg_k_se, crg_m_se, crg_b_se = np.sqrt(np.diag(crg_covariance))
    #### RMSE of the model
    crg_rmse = np.sqrt(np.mean((yearly_stats['yearly_median'].values  # Measured values
                                - crg_model(yearly_stats['yearsofregrowth'].values, crg_k, crg_m, crg_b)) # Predicted values
                               ** 2))
    #### Normalized RMSE of the model: normalized by A (the Primary Forest Median)
    crg_nrmse = crg_rmse / crg_A

  else: crg_k_se, crg_m_se, crg_b_se, crg_rmse, crg_nrmse = np.nan, np.nan, np.nan, np.nan, np.nan

  ### Model trajectory - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

  if pd.notna(crg_k): # Model must have converged and produced a valid rate to predict a trajectory

    #### Growth status and recovery progress after 20 Years-of-Regrowth
    crg_yr20 = crg_model(20, crg_k, crg_m, crg_b)
    crg_yr20_pct = (crg_yr20 / pri_median) * 100 
    crg_yr20_rate = (crg_yr20 - crg_model(1, crg_k, crg_m, crg_b)) / (20 - 1) # Average annual growth rate between years 1-20 (Zhou et al., 2026)
    #### Predicted time to reach benchmark percentages of the Primary Forest Median
    crg_timeto_50pct = -np.log((1 - 0.50 ** (1 - crg_m)) / crg_b) / crg_k # Rearranges the equation for y = 0.50 * crg_A
    crg_timeto_75pct = -np.log((1 - 0.75 ** (1 - crg_m)) / crg_b) / crg_k
    crg_timeto_95pct = -np.log((1 - 0.95 ** (1 - crg_m)) / crg_b) / crg_k

  else: # If model did not converge, set all trajectory results to nodata
    crg_yr20 = crg_yr20_pct = crg_yr20_rate = crg_timeto_50pct = crg_timeto_75pct = crg_timeto_95pct = np.nan

  ### Report model quality - - - - - - - - - - - - - - - - - - - - - - - - - - - 

  crg_qualityflags = []

  #### Shorter flag for data representation
  if data_quality != 'PASS': crg_qualityflags.append('Poor data')
  #### Flags for trend validity
  if pd.isna(crg_k): crg_qualityflags.append('Curve failed to converge')
  if pd.notna(crg_k):
    if crg_timeto_95pct <= 0: crg_qualityflags.append('Non-pos trend')
    #### Flags for trend feasibility
    if crg_yr20_rate > 0 and (crg_yr20_rate / pri_median) < 0.005: crg_qualityflags.append('Minimal growth rate (< 0.5% of Primary Forest Median per year)')
    if crg_timeto_95pct > 800: crg_qualityflags.append('Recovery > 800 yr')

  if crg_qualityflags: crg_quality = ', '.join(crg_qualityflags) 
  else: crg_quality = 'PASS'

  # Compile Key Results Tables =================================================

  unitresults = pd.DataFrame({
      'scriptconditions': [f'{scale}, {label_metric}, {label_source}, {label_metricparam}'],
      'scaleunit': [SCALEUNIT],

      'eco_n_withdata': [eco_n_withdata],
      'eco_n_empty': [eco_n_empty],
      'eco_n_nofile': [eco_n_nofile],

      'pri_n': [pri_n],
      'pri_median': [pri_median],
      'pri_ci95_lower': [pri_ci95_lower],
      'pri_ci95_upper': [pri_ci95_upper],

      'tmf_n': [tmf_n],

      'reg_slope': [reg_slope],
      'reg_slope_se': [reg_slope_se],
      'reg_int': [reg_int],
      'reg_int_se': [reg_int_se],
      'reg_r2': [reg_r2],
      'reg_rmse': [reg_rmse],
      'reg_nrmse': [reg_nrmse],
      'reg_2p': [reg_2p],
      'reg_1p': [reg_1p],
      'reg_yr20': [reg_yr20],
      'reg_yr20_pct': [reg_yr20_pct],
      'reg_timeto_50pct': [reg_timeto_50pct],
      'reg_timeto_75pct': [reg_timeto_75pct],
      'reg_timeto_95pct': [reg_timeto_95pct],

      'crg_A': [crg_A],
      'crg_k': [crg_k],
      'crg_k_se': [crg_k_se],
      'crg_m': [crg_m],
      'crg_m_se': [crg_m_se],
      'crg_b': [crg_b],
      'crg_b_se': [crg_b_se],
      'crg_rmse': [crg_rmse],
      'crg_nrmse': [crg_nrmse],
      'crg_yr20': [crg_yr20],
      'crg_yr20_pct': [crg_yr20_pct],
      'crg_yr20_rate': [crg_yr20_rate],
      'crg_timeto_50pct': [crg_timeto_50pct],
      'crg_timeto_75pct': [crg_timeto_75pct],
      'crg_timeto_95pct': [crg_timeto_95pct],

      'data_quality': [data_quality],
      'reg_quality': [reg_quality],
      'crg_quality': [crg_quality]
  })

  ## Ecoregion counts aren't necessary when processing at the Ecoregion scale (only one Ecoregion per Scale Unit)
  if scale == 'Ecoregion':
    unitresults.drop(columns = ['eco_n_withdata', 'eco_n_empty', 'eco_n_nofile'], inplace = True)

  # ============================================================================

  # Return the key results tables for the given Scale Unit

  return pri_df, tmf_df, yearly_stats, unitresults, (eco_n_withdata, eco_n_empty, eco_n_nofile)


# ==================== Next Cell ====================

# Establish subsampling conditions 
## Number of iterations to run through
iterations_subsampling = 100
## Fraction of points to sample on each run
samplefraction_subsampling = 0.1

# ==================== Next Cell ====================

def run_sensitivity_subsampling(SCALEUNIT, pri_df, tmf_df):
  # Subset the input dataframes to only the needed fields, to save memory
  pri_df = pri_df[[metric_field]]
  tmf_df = tmf_df[['age_tmf_yearsofregrowth', metric_field]]
  # Set empty container for running sub-samples
  sampleruns_subsampling = []
  # Loop through the specified amount of iterations to generate results based on subsamples of the data
  for run in range(iterations_subsampling):
    ## Primary Forest Median for this sample ===================================
    ### Take a random sample of the specified fraction of the point records (each run uses a fixed random seed for reproducibility: run= 1, 2, 3, etc)
    pri_sample = pri_df.sample(frac = samplefraction_subsampling, random_state = run)
    ### Calculate the Primary Forest Median for this sample
    pri_median_thisrun = pri_sample[metric_field].median()
    ## TMF model trends for this sample ========================================
    ### Take a random sample of a fraction of points per each Years-Of-Regrowth value
    tmf_sample = tmf_df.groupby('age_tmf_yearsofregrowth').sample(frac = samplefraction_subsampling, random_state = run)
    ### Calculate the medians per year-of-regrowth of these yearly samples
    yearly_stats_thisrun = tmf_sample.groupby('age_tmf_yearsofregrowth').agg(**{'yearly_median': (metric_field, 'median')})
    ### Create/sort/rename columns for consistency
    yearly_stats_thisrun['yearsofregrowth'] = yearly_stats_thisrun.index
    yearly_stats_thisrun = yearly_stats_thisrun.reset_index(drop = True)
    yearly_stats_thisrun = yearly_stats_thisrun[['yearsofregrowth', 'yearly_median']]
    ### Linear Regression ------------------------------------------------------
    #### Model parameters
    reg_params_thisrun = linregress(yearly_stats_thisrun['yearsofregrowth'], yearly_stats_thisrun['yearly_median'].values)
    reg_slope_thisrun = reg_params_thisrun.slope
    reg_int_thisrun = reg_params_thisrun.intercept
    #### Model trajectory (selected parameters)
    reg_yr20_pct_thisrun = ((reg_slope_thisrun * 20 + reg_int_thisrun) / pri_median_thisrun) * 100
    if reg_slope_thisrun > 0: # Growth slope must be valid
      reg_timeto_95pct_thisrun = (pri_median_thisrun * 0.95 - reg_int_thisrun) / reg_slope_thisrun
    else: reg_timeto_95pct_thisrun = np.nan
    ### Chapman-Richards Growth ------------------------------------------------
    #### Model & Model parameters
    crg_A_thisrun = pri_median_thisrun
    def crg_model(t, k, m, b):
      return crg_A_thisrun * ((1 - b * np.exp(-k * t)) ** (1/(1-m)))
    ##### Fitting the model to a curve
    try:
      crg_params_thisrun, crg_covariance_thisrun = curve_fit(
          crg_model,
          yearly_stats_thisrun['yearsofregrowth'].values, yearly_stats_thisrun['yearly_median'].values,
          p0 = [0.05, 0.5, 0.5],
          bounds = ([0, -np.inf, 0], [np.inf, 1 - 1e-6, 1 - 1e-6])
          )
      crg_k_thisrun, crg_m_thisrun, crg_b_thisrun = crg_params_thisrun
    except RuntimeError:
          crg_k_thisrun, crg_m_thisrun, crg_b_thisrun = np.nan, np.nan, np.nan
          crg_covariance_thisrun = np.nan
    #### Model trajectory (selected parameters)
    if pd.notna(crg_k_thisrun):
      crg_yr20_pct_thisrun = (crg_model(20, crg_k_thisrun, crg_m_thisrun, crg_b_thisrun) / pri_median_thisrun) * 100
      crg_yr20_rate_thisrun = (crg_model(20, crg_k_thisrun, crg_m_thisrun, crg_b_thisrun) - crg_model(1, crg_k_thisrun, crg_m_thisrun, crg_b_thisrun)) / (20 - 1)
      crg_timeto_95pct_thisrun = -np.log((1 - 0.95 ** (1 - crg_m_thisrun)) / crg_b_thisrun) / crg_k_thisrun
    else: crg_yr20_pct_thisrun = crg_yr20_rate_thisrun = crg_timeto_95pct_thisrun = np.nan
    ## Build a dataframe of the current sample's results =======================
    subsampling_thisrun = pd.DataFrame({
        'pri_median': [pri_median_thisrun],
        'reg_slope': [reg_slope_thisrun],
        'reg_int': [reg_int_thisrun],
        'reg_yr20_pct': [reg_yr20_pct_thisrun],
        'reg_timeto_95pct': [reg_timeto_95pct_thisrun],
        'crg_A': [crg_A_thisrun],
        'crg_k': [crg_k_thisrun],
        'crg_m': [crg_m_thisrun],
        'crg_b': [crg_b_thisrun],
        'crg_yr20_pct': [crg_yr20_pct_thisrun],
        'crg_yr20_rate': [crg_yr20_rate_thisrun],
        'crg_timeto_95pct': [crg_timeto_95pct_thisrun]
    })
    ## Append this sample's results to a cumulative list =======================
    sampleruns_subsampling.append(subsampling_thisrun) # List of sample dataframes
    #---# Release from memory
    del pri_sample, tmf_sample, yearly_stats_thisrun
  ## Convert the list of sample dataframes to one cumulative dataframe
  sampleruns_subsampling = pd.concat(sampleruns_subsampling, ignore_index = True)
  ## Report subsampling sensitivity metrics across all iterations ==============
  ### Build a dataframe of subsampling sensitivity metrics
  sensitivitysummary_subsampling = pd.DataFrame({
      'subsamplingconditions': [f'Iterations: {iterations_subsampling}, Fraction: {samplefraction_subsampling}'],
      'scaleunit': [SCALEUNIT],
      'pri_median_subsampling_mean': [sampleruns_subsampling['pri_median'].mean()],
      'pri_median_subsampling_std': [sampleruns_subsampling['pri_median'].std()],
      'reg_slope_subsampling_mean': [sampleruns_subsampling['reg_slope'].mean()],
      'reg_slope_subsampling_std': [sampleruns_subsampling['reg_slope'].std()],
      'reg_int_subsampling_mean': [sampleruns_subsampling['reg_int'].mean()],
      'reg_int_subsampling_std': [sampleruns_subsampling['reg_int'].std()],
      'reg_yr20_pct_subsampling_mean': [sampleruns_subsampling['reg_yr20_pct'].mean()],
      'reg_yr20_pct_subsampling_std': [sampleruns_subsampling['reg_yr20_pct'].std()],
      'reg_timeto_95pct_subsampling_mean': [sampleruns_subsampling['reg_timeto_95pct'].mean()],
      'reg_timeto_95pct_subsampling_std': [sampleruns_subsampling['reg_timeto_95pct'].std()],
      'crg_A_subsampling_mean': [sampleruns_subsampling['crg_A'].mean()],
      'crg_A_subsampling_std': [sampleruns_subsampling['crg_A'].std()],
      'crg_k_subsampling_mean': [sampleruns_subsampling['crg_k'].mean()],
      'crg_k_subsampling_std': [sampleruns_subsampling['crg_k'].std()],
      'crg_m_subsampling_mean': [sampleruns_subsampling['crg_m'].mean()],
      'crg_m_subsampling_std': [sampleruns_subsampling['crg_m'].std()],
      'crg_b_subsampling_mean': [sampleruns_subsampling['crg_b'].mean()],
      'crg_b_subsampling_std': [sampleruns_subsampling['crg_b'].std()],
      'crg_yr20_pct_subsampling_mean': [sampleruns_subsampling['crg_yr20_pct'].mean()],
      'crg_yr20_pct_subsampling_std': [sampleruns_subsampling['crg_yr20_pct'].std()],
      'crg_yr20_rate_subsampling_mean': [sampleruns_subsampling['crg_yr20_rate'].mean()],
      'crg_yr20_rate_subsampling_std': [sampleruns_subsampling['crg_yr20_rate'].std()],
      'crg_timeto_95pct_subsampling_mean': [sampleruns_subsampling['crg_timeto_95pct'].mean()],
      'crg_timeto_95pct_subsampling_std': [sampleruns_subsampling['crg_timeto_95pct'].std()],
  })
  # Return the outcome summary
  return sensitivitysummary_subsampling

# ==================== Next Cell ====================

# Establish bootstrap conditions 

## Number of iterations to run through
iterations_bootstrap = 100

## Fraction of points to sample on each run (100% for bootstrap)
samplefraction_bootstrap = 1.0


# ==================== Next Cell ====================

def run_sensitivity_bootstrap(SCALEUNIT, pri_df, tmf_df):
  # Subset the input dataframes to only the needed fields, to save memory
  pri_df = pri_df[[metric_field]]
  tmf_df = tmf_df[['age_tmf_yearsofregrowth', metric_field]]
  # Set empty container for running sub-samples
  sampleruns_bootstrap = []
  # Loop through the specified amount of iterations to generate results based on subsamples of the data
  for run in range(iterations_bootstrap):
    ## Primary Forest Median for this sample ===================================
    ### Take a random sample of the same amount of points as the original, but allowing repeats (each run uses a fixed random seed for reproducibility: run= 1, 2, 3, etc)
    pri_sample = pri_df.sample(frac = samplefraction_bootstrap, replace=True, random_state = run)
    ### Calculate the Primary Forest Median for this sample
    pri_median_thisrun = pri_sample[metric_field].median()
    ## TMF model trends for this sample ========================================
    ### Take a random sample per each Years-Of-Regrowth value, using the same amount of points as the original but allowing repeats
    tmf_sample = tmf_df.groupby('age_tmf_yearsofregrowth').sample(frac = samplefraction_bootstrap, replace=True, random_state = run)
    ### Calculate the medians per year-of-regrowth of these yearly samples
    yearly_stats_thisrun = tmf_sample.groupby('age_tmf_yearsofregrowth').agg(**{'yearly_median': (metric_field, 'median')})
    ### Create/sort/rename columns for consistency
    yearly_stats_thisrun['yearsofregrowth'] = yearly_stats_thisrun.index
    yearly_stats_thisrun = yearly_stats_thisrun.reset_index(drop = True)
    yearly_stats_thisrun = yearly_stats_thisrun[['yearsofregrowth', 'yearly_median']]
    ### Linear Regression ------------------------------------------------------
    #### Model parameters
    reg_params_thisrun = linregress(yearly_stats_thisrun['yearsofregrowth'], yearly_stats_thisrun['yearly_median'].values)
    reg_slope_thisrun = reg_params_thisrun.slope
    reg_int_thisrun = reg_params_thisrun.intercept
    #### Model trajectory (selected parameters)
    reg_yr20_pct_thisrun = ((reg_slope_thisrun * 20 + reg_int_thisrun) / pri_median_thisrun) * 100
    if reg_slope_thisrun > 0: # Growth slope must be valid
      reg_timeto_95pct_thisrun = (pri_median_thisrun * 0.95 - reg_int_thisrun) / reg_slope_thisrun
    else: reg_timeto_95pct_thisrun = np.nan
    ### Chapman-Richards Growth ------------------------------------------------
    #### Model & Model parameters
    crg_A_thisrun = pri_median_thisrun
    def crg_model(t, k, m, b):
      return crg_A_thisrun * ((1 - b * np.exp(-k * t)) ** (1/(1-m)))
    ##### Fitting the model to a curve
    try:
      crg_params_thisrun, crg_covariance_thisrun = curve_fit(
          crg_model,
          yearly_stats_thisrun['yearsofregrowth'].values, yearly_stats_thisrun['yearly_median'].values,
          p0 = [0.05, 0.5, 0.5],
          bounds = ([0, -np.inf, 0], [np.inf, 1 - 1e-6, 1 - 1e-6])
          )
      crg_k_thisrun, crg_m_thisrun, crg_b_thisrun = crg_params_thisrun
    except RuntimeError:
          crg_k_thisrun, crg_m_thisrun, crg_b_thisrun = np.nan, np.nan, np.nan
          crg_covariance_thisrun = np.nan
    #### Model trajectory (selected parameters)
    if pd.notna(crg_k_thisrun):
      crg_yr20_pct_thisrun = (crg_model(20, crg_k_thisrun, crg_m_thisrun, crg_b_thisrun) / pri_median_thisrun) * 100
      crg_yr20_rate_thisrun = (crg_model(20, crg_k_thisrun, crg_m_thisrun, crg_b_thisrun) - crg_model(1, crg_k_thisrun, crg_m_thisrun, crg_b_thisrun)) / (20 - 1)
      crg_timeto_95pct_thisrun = -np.log((1 - 0.95 ** (1 - crg_m_thisrun)) / crg_b_thisrun) / crg_k_thisrun
    else: crg_yr20_pct_thisrun = crg_yr20_rate_thisrun = crg_timeto_95pct_thisrun = np.nan
    ## Build a dataframe of the current sample's results =======================
    bootstrap_thisrun = pd.DataFrame({
        'pri_median': [pri_median_thisrun],
        'reg_slope': [reg_slope_thisrun],
        'reg_int': [reg_int_thisrun],
        'reg_yr20_pct': [reg_yr20_pct_thisrun],
        'reg_timeto_95pct': [reg_timeto_95pct_thisrun],
        'crg_A': [crg_A_thisrun],
        'crg_k': [crg_k_thisrun],
        'crg_m': [crg_m_thisrun],
        'crg_b': [crg_b_thisrun],
        'crg_yr20_pct': [crg_yr20_pct_thisrun],
        'crg_yr20_rate': [crg_yr20_rate_thisrun],
        'crg_timeto_95pct': [crg_timeto_95pct_thisrun]
    })
    ## Append this sample's results to a cumulative list =======================
    sampleruns_bootstrap.append(bootstrap_thisrun) # List of sample dataframes
    #---# Release from memory
    del pri_sample, tmf_sample, yearly_stats_thisrun
  ## Convert the list of sample dataframes to one cumulative dataframe
  sampleruns_bootstrap = pd.concat(sampleruns_bootstrap, ignore_index = True)
  ## Generate bootstrap-based 95% Confidence Intervals of the Models ===========
  bootstrap_x_range = np.linspace(1, 800, 800) # x values, tracking model predictions for up to 800 Years-Of-Regrowth
  ### Linear Regression predictions across bootstrap iterations
  #### Create flat arrays of the parameter values
  bootstrap_reg_slope = sampleruns_bootstrap['reg_slope'].to_numpy()[:, None] # Create a flat array for all 800 years
  bootstrap_reg_int = sampleruns_bootstrap['reg_int'].to_numpy()[:, None]
  #### Calculate model predictions across all x values
  bootstrap_reg_y = (bootstrap_reg_slope * bootstrap_x_range + bootstrap_reg_int)
  #### Calculate pointwise 95% bootstrap percentile Confidence Intervals
  bootstrap_reg_ci95_lower = np.nanpercentile(bootstrap_reg_y, 2.5, axis=0)
  bootstrap_reg_ci95_upper = np.nanpercentile(bootstrap_reg_y, 97.5, axis=0)
  ### Chapman-Richards predictions across bootstrap iterations
  #### Create flat arrays of the parameter values
  bootstrap_crg_A = sampleruns_bootstrap['crg_A'].to_numpy()[:, None]
  bootstrap_crg_k = sampleruns_bootstrap['crg_k'].to_numpy()[:, None]
  bootstrap_crg_m = sampleruns_bootstrap['crg_m'].to_numpy()[:, None]
  bootstrap_crg_b = sampleruns_bootstrap['crg_b'].to_numpy()[:, None]
  #### Calculate model predictions across all x values
  with np.errstate(over = 'ignore', invalid = 'ignore', divide = 'ignore'):
    bootstrap_crg_y = bootstrap_crg_A * (1 - bootstrap_crg_b * np.exp(-bootstrap_crg_k * bootstrap_x_range)) ** (1 / (1 - bootstrap_crg_m))
  #### Calculate pointwise 95% bootstrap percentile Confidence Intervals
  bootstrap_crg_ci95_lower = np.nanpercentile(bootstrap_crg_y, 2.5, axis=0)
  bootstrap_crg_ci95_upper = np.nanpercentile(bootstrap_crg_y, 97.5, axis=0)
  ## Report bootstrap sensitivity metrics across all iterations ================
  ### Build a dataframe of bootstrap sensitivity metrics
  sensitivitysummary_bootstrap = pd.DataFrame({
      'bootstrapconditions': [f'Iterations: {iterations_bootstrap}, Fraction: {samplefraction_bootstrap}'],
      'scaleunit': [SCALEUNIT],
      'pri_median_bootstrap_mean': [sampleruns_bootstrap['pri_median'].mean()],
      'pri_median_bootstrap_std': [sampleruns_bootstrap['pri_median'].std()],
      'reg_slope_bootstrap_mean': [sampleruns_bootstrap['reg_slope'].mean()],
      'reg_slope_bootstrap_std': [sampleruns_bootstrap['reg_slope'].std()],
      'reg_int_bootstrap_mean': [sampleruns_bootstrap['reg_int'].mean()],
      'reg_int_bootstrap_std': [sampleruns_bootstrap['reg_int'].std()],
      'reg_yr20_pct_bootstrap_mean': [sampleruns_bootstrap['reg_yr20_pct'].mean()],
      'reg_yr20_pct_bootstrap_std': [sampleruns_bootstrap['reg_yr20_pct'].std()],
      'reg_timeto_95pct_bootstrap_mean': [sampleruns_bootstrap['reg_timeto_95pct'].mean()],
      'reg_timeto_95pct_bootstrap_std': [sampleruns_bootstrap['reg_timeto_95pct'].std()],
      'crg_A_bootstrap_mean': [sampleruns_bootstrap['crg_A'].mean()],
      'crg_A_bootstrap_std': [sampleruns_bootstrap['crg_A'].std()],
      'crg_k_bootstrap_mean': [sampleruns_bootstrap['crg_k'].mean()],
      'crg_k_bootstrap_std': [sampleruns_bootstrap['crg_k'].std()],
      'crg_m_bootstrap_mean': [sampleruns_bootstrap['crg_m'].mean()],
      'crg_m_bootstrap_std': [sampleruns_bootstrap['crg_m'].std()],
      'crg_b_bootstrap_mean': [sampleruns_bootstrap['crg_b'].mean()],
      'crg_b_bootstrap_std': [sampleruns_bootstrap['crg_b'].std()],
      'crg_yr20_pct_bootstrap_mean': [sampleruns_bootstrap['crg_yr20_pct'].mean()],
      'crg_yr20_pct_bootstrap_std': [sampleruns_bootstrap['crg_yr20_pct'].std()],
      'crg_yr20_rate_bootstrap_mean': [sampleruns_bootstrap['crg_yr20_rate'].mean()],
      'crg_yr20_rate_bootstrap_std': [sampleruns_bootstrap['crg_yr20_rate'].std()],
      'crg_timeto_95pct_bootstrap_mean': [sampleruns_bootstrap['crg_timeto_95pct'].mean()],
      'crg_timeto_95pct_bootstrap_std': [sampleruns_bootstrap['crg_timeto_95pct'].std()],
      'crg_success_n_bootstrap': [sampleruns_bootstrap['crg_k'].notna().sum()],
  })
  ### Build a dataframe of bootstrap 95% Confidence Interval results
  modelconfidence_bootstrap = pd.DataFrame({
      'scaleunit': SCALEUNIT,
      'bootstrap_x_range': bootstrap_x_range,
      'bootstrap_reg_ci95_lower': bootstrap_reg_ci95_lower,
      'bootstrap_reg_ci95_upper': bootstrap_reg_ci95_upper,
      'bootstrap_crg_ci95_lower': bootstrap_crg_ci95_lower,
      'bootstrap_crg_ci95_upper': bootstrap_crg_ci95_upper,
  })
  # Return the outcome summary
  return sensitivitysummary_bootstrap, modelconfidence_bootstrap

# ==================== Next Cell ====================

def getfigures_scaleunit(model, yearly_stats_thisunit, unitresults_thisunit, modelconfidence_thisunit): # model = reg for linear regression, or crg for Chapman-Richards Growth

  # Retrieve the name of the current Scale Unit
  SCALEUNIT = unitresults_thisunit['scaleunit']

  # ============================================================================
  # FUNCTION FOR SINGLE PLOT |||||||||||||||||||||||||||||||||||||||||||||||||||
  # ============================================================================

  def buildfigure_scaleunit(unitresults_thisunit):

    # Unpack results row to plain variables (avoids nested quotes in f-strings)
    ## Footprint counts
    pri_n = unitresults_thisunit['pri_n']
    tmf_n = unitresults_thisunit['tmf_n']
    data_quality = unitresults_thisunit['data_quality']
    ## Primary Forest Median
    pri_median = unitresults_thisunit['pri_median']
    pri_ci95_lower = unitresults_thisunit['pri_ci95_lower']
    pri_ci95_upper = unitresults_thisunit['pri_ci95_upper']
    ## Linear Regression model parameters & stats
    reg_slope = unitresults_thisunit['reg_slope']
    reg_int = unitresults_thisunit['reg_int']
    reg_r2 = unitresults_thisunit['reg_r2']
    reg_rmse = unitresults_thisunit['reg_rmse']
    reg_nrmse = unitresults_thisunit['reg_nrmse']
    reg_2p = unitresults_thisunit['reg_2p']
    reg_1p = unitresults_thisunit['reg_1p']
    reg_yr20 = unitresults_thisunit['reg_yr20']
    reg_yr20_pct = unitresults_thisunit['reg_yr20_pct']
    reg_timeto_50pct = unitresults_thisunit['reg_timeto_50pct']
    reg_timeto_75pct = unitresults_thisunit['reg_timeto_75pct']
    reg_timeto_95pct = unitresults_thisunit['reg_timeto_95pct']
    reg_quality = unitresults_thisunit['reg_quality']
    ## Chapman-Richards Growth model parameters & stats
    crg_A = unitresults_thisunit['crg_A']
    crg_k = unitresults_thisunit['crg_k']
    crg_m = unitresults_thisunit['crg_m']
    crg_b = unitresults_thisunit['crg_b']
    crg_rmse = unitresults_thisunit['crg_rmse']
    crg_nrmse = unitresults_thisunit['crg_nrmse']
    crg_yr20 = unitresults_thisunit['crg_yr20']
    crg_yr20_pct = unitresults_thisunit['crg_yr20_pct']
    crg_yr20_rate = unitresults_thisunit['crg_yr20_rate']
    crg_timeto_50pct = unitresults_thisunit['crg_timeto_50pct']
    crg_timeto_75pct = unitresults_thisunit['crg_timeto_75pct']
    crg_timeto_95pct = unitresults_thisunit['crg_timeto_95pct']
    crg_quality = unitresults_thisunit['crg_quality']

    # Set parameters based on model
    if model == 'reg':
      label_model = 'Linear Regression Model'
      label_model_equation = f'y = {reg_slope:.2f}x + {reg_int:.2f}'
      label_model_performance = f'R2 = {reg_r2:.2f}, RMSE = {reg_rmse:.2f}, nRMSE = {reg_nrmse:.2f}, p (2-tail) = {reg_2p:.3f}, p (1-tail) = {reg_1p:.3f}'
      if reg_slope > 0:
        label_model_trajectory = (f'Average yearly growth rate (1-20 years): {round(reg_slope, 2)} {label_unit}/year\n'
                                  f'Predicted {label_metricparam} at 20 Years = {round(reg_yr20, 2)} {label_unit} ({round(reg_yr20_pct, 2)}% of Primary Forest Median)\n'
                                  f'Estimated time to 95% Primary Forest Median {label_metricparam} = {round(reg_timeto_95pct, 2)} years')
      else: label_model_trajectory = 'No viable trajectory predicted (negative slope)'
      label_model_quality = reg_quality
    if model == 'crg':
      label_model = 'Chapman-Richards Growth Model'
      if pd.notna(crg_k):
        label_model_equation = f'y(t) = {crg_A:.2f} * (1 - {crg_b:.3f}e^(-{crg_k:.3f}t)) ^ (1 / (1- {crg_m:.3f}))'
        label_model_performance = f'RMSE = {crg_rmse:.2f}, nRMSE = {crg_nrmse:.2f}'
        label_model_trajectory = (f'Average yearly growth rate (1-20 years): {round(crg_yr20_rate, 2)} {label_unit}/year\n'
                                  f'Predicted {label_metricparam} at 20 Years = {round(crg_yr20, 2)} {label_unit} ({round(crg_yr20_pct, 2)}% of Primary Forest Median)\n'
                                  f'Estimated time to 95% of Primary Forest Median {label_metricparam} = {round(crg_timeto_95pct, 2)} years')
      else:
        label_model_equation = 'Model failed to converge'
        label_model_performance = 'No viable performance metrics'
        label_model_trajectory = 'No viable trajectory predicted'
      label_model_quality = crg_quality

    # Set colors by Continent for Ecoregions, or Zone for Ecological Zones or Climate Zones
    if scale == 'Ecoregion':
      currentcontinent = ScaleUnitReference[ScaleUnitReference[scale_field] == SCALEUNIT]['CONTINENT'].iloc[0]
      color_unit = colors_continent[currentcontinent]
      colormuted_unit = colorsmuted_continent[currentcontinent]
    if scale in ['Ecological Zone', 'Climate Zone']:
      color_unit = colors_zone[SCALEUNIT]
      colormuted_unit = colorsmuted_zone[SCALEUNIT]
    if scale in ['Continent/Ecological Zone', 'Continent/Climate Zone']:
      color_unit = colors_zone[SCALEUNIT.split(': ')[1]]
      colormuted_unit = colorsmuted_zone[SCALEUNIT.split(': ')[1]]

    # Set up overall figure with subplots
    fig, (ax_tmf, ax_tmf_footprintcounts) = plt.subplots(2, 1, figsize = (18, 6), gridspec_kw = {'height_ratios': [3, 1]})
    fig.subplots_adjust(wspace = 0.1, hspace = 0.6)
    center_x = (ax_tmf.get_position().x0 + ax_tmf.get_position().x1) / 2
    fig.suptitle(f'{label_source}/TMF Results for {SCALEUNIT}', fontweight = 'bold', fontsize = 16, x = center_x, y = 1.04)

    # --------------------------------------------------------------------------
    # Subplot 1: Metric/Regrowth Age Relationship

    ## Set up the subplot
    ax_tmf.set_title(f'{label_metric}/Regrowth Age Relationship: {label_model}',
                     pad = 30, fontweight = 'bold')
    ax_tmf.set_xlabel('TMF Years-Of-Regrowth')
    ax_tmf.set_xlim(min(yearly_stats_thisunit['yearsofregrowth']), max(yearly_stats_thisunit['yearsofregrowth']))
    ax_tmf.xaxis.set_major_locator(plt.MaxNLocator(nbins = 10, integer = True))
    ax_tmf.set_ylabel(f'{label_metricparam} ({label_unit})')
    ax_tmf.set_ylim(0, pri_median + y_pad)
    ax_tmf.grid(True, color = '#d3d3d3')

    ## Plot data on the graph --------------------------------------------------

    ### Plot Primary Forest median benchmark - - - - - - - - - - - - - - - - - -
    #### Line
    ax_tmf.axhline(pri_median, color = color_unit, linestyle = '-', alpha = 1.0,
                  label = f'Primary Forest {label_metricparam}: {round(pri_median, 2)} {label_unit}')
    #### Shade in 95% Confidence Intervals of the median values
    ax_tmf.axhspan(pri_ci95_lower, pri_ci95_upper,
                  alpha = 0.15, color = colormuted_unit, label = 'Primary Forest 95% CI')

    ### Plot median Metric per Years-Of-Regrowth - - - - - - - - - - - - - - - -
    #### Points and error bars (for 95% Confidence Intervals of the median)
    ax_tmf.errorbar(yearly_stats_thisunit['yearsofregrowth'], yearly_stats_thisunit['yearly_median'].values,
                    yerr = [yearly_stats_thisunit['yearly_median'].values - yearly_stats_thisunit['yearly_ci95_lower'].values, # Predicted value - lower CI
                    yearly_stats_thisunit['yearly_ci95_upper'].values - yearly_stats_thisunit['yearly_median'].values], # Upper CI - predicted value
                    fmt = 'o', capsize = 4, alpha = 0.8, color = color_unit, label = 'TMF Median')

    ### Plot Model trendline - - - - - - - - - - - - - - - - - - - - - - - - - -

    #### Linear Regression (if selected)
    if model == 'reg':
      ##### Line
      ax_tmf.plot(yearly_stats_thisunit['yearsofregrowth'], reg_slope * yearly_stats_thisunit['yearsofregrowth'] + reg_int,
                  color = color_unit, linestyle = ':', linewidth = 1.5, alpha = 1.0)
      ##### Shade in Bootstrap 95% Confidence Intervals of the model
      if modelconfidence_thisunit is not None:
        ax_tmf.fill_between(modelconfidence_thisunit['bootstrap_x_range'],
                            modelconfidence_thisunit['bootstrap_reg_ci95_lower'],
                            modelconfidence_thisunit['bootstrap_reg_ci95_upper'],
                            alpha = 0.15,  color = color_unit)

    #### Chapman-Richards Growth (if selected)
    if model == 'crg':
      if pd.notna(crg_k):
        ##### Get x (t) and y values for a range of 200 evenly spaced points
        crg_curvexvals = np.linspace(min(yearly_stats_thisunit['yearsofregrowth']), max(yearly_stats_thisunit['yearsofregrowth']), 200)
        crg_curveyvals = crg_A * ((1 - crg_b * np.exp(-crg_k * crg_curvexvals)) ** (1/(1-crg_m)))
        ##### Line
        ax_tmf.plot(crg_curvexvals, crg_curveyvals,
                    color = color_unit, linestyle = ':', linewidth = 1.5, alpha = 1.0)
        ##### Shade in Bootstrap 95% Confidence Intervals of the model
        if modelconfidence_thisunit is not None:
          ax_tmf.fill_between(modelconfidence_thisunit['bootstrap_x_range'],
                              modelconfidence_thisunit['bootstrap_crg_ci95_lower'],
                              modelconfidence_thisunit['bootstrap_crg_ci95_upper'],
                              alpha = 0.15,  color = color_unit)

    ## Annotate quantitative results -------------------------------------------

    ### Primary Forest median benchmark (by primary line)
    ax_tmf.annotate(f'Primary Forest Median {label_metricparam} = {round(pri_median, 2)} {label_unit}',
                    xy = (ax_tmf.get_xlim()[0], pri_median),
                    xytext = (5, -10), textcoords = 'offset points',
                    ha = 'left', fontsize = 9, fontweight = 'bold')

    ### Model equation (under subplot title)
    ax_tmf.text(0.5, 1.13,
                label_model_equation,
                transform = ax_tmf.transAxes, ha = 'center', va = 'top', fontsize = 11, fontweight = 'bold')

    ### Model statistical performance (under model equation)
    ax_tmf.text(0.5, 1.065,
                label_model_performance,
                transform = ax_tmf.transAxes, ha = 'center', va = 'top', fontsize = 9, fontstyle = 'italic')

    ### Model trajectory predictions (above the top right of the plot)
    ax_tmf.text(1, 1.18,
                label_model_trajectory,
                transform = ax_tmf.transAxes, ha = 'right', va = 'top', fontsize = 9)

    # --------------------------------------------------------------------------
    # Subplot 2: TMF Footprint Count Distributions

    ## Set up the subplot
    ax_tmf_footprintcounts.set_title('Distribution of Sampled Footprints by Age Group', pad = 18, fontweight = 'bold')
    ax_tmf_footprintcounts.set_xlim(min(yearly_stats_thisunit['yearsofregrowth']), max(yearly_stats_thisunit['yearsofregrowth']))
    ax_tmf_footprintcounts.xaxis.set_major_locator(plt.MaxNLocator(nbins=10, integer=True))
    ax_tmf_footprintcounts.set_ylabel('# Footprints')
    ax_tmf_footprintcounts.set_ylim(0, yearly_stats_thisunit['yearly_footprintcount'].max() + (yearly_stats_thisunit['yearly_footprintcount'].max() / 10))
    ax_tmf_footprintcounts.yaxis.set_major_locator(plt.MaxNLocator(nbins = 3, min_n_ticks = 2))
    ax_tmf_footprintcounts.yaxis.set_major_formatter(plt.FuncFormatter(lambda x, _: f'{int(x/1000)}k' if x >= 1000 else str(int(x))))
    ax_tmf_footprintcounts.grid(True, color = '#d3d3d3')
    ax_tmf_footprintcounts.set_axisbelow(True)

    ## Add data to the subplot
    ax_tmf_footprintcounts.bar(yearly_stats_thisunit['yearsofregrowth'], yearly_stats_thisunit['yearly_footprintcount'],
                               color = color_unit, alpha = 0.8)

    ## Write total footprint counts
    ax_tmf_footprintcounts.text(0.5, 1.2,
                                f'Total Sampled: {tmf_n:,} (TMF), {pri_n:,} (Primary Forests)',
                                transform = ax_tmf_footprintcounts.transAxes, ha = 'center', va = 'top', fontsize = 9)

    # --------------------------------------------------------------------------
    # Show flags for poor-quality data

    ## Scale unit's data doesn't meet the representation/trend quality flag thresholds
    if label_model_quality != 'PASS':
      ax_tmf.text(0, 1.1, f'!! {label_model_quality}',
                  fontsize = 9, color = 'red', alpha = 0.5, ha = 'left', va = 'top',
                  fontweight = 'bold', transform = ax_tmf.transAxes)

    # --------------------------------------------------------------------------

    # Return the single figure

    return fig

  # ============================================================================
  # CREATE THE PLOT ||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
  # ============================================================================

  figure_scaleunit = buildfigure_scaleunit(unitresults_thisunit)

  # ============================================================================

  # Return the unit plot for this Scale Unit

  return figure_scaleunit


# ==================== Next Cell ====================

if scale != 'Ecoregion':

  def buildfigure_cumulative(model, Results):

    # Set parameters based on model
    if model == 'reg':
      label_model = 'Linear Regression Model'
      x_max = max(Results[Results['reg_quality'] == 'PASS']['reg_timeto_95pct']) + 10
      if x_max > 300: x_max = 300
      y_max = max(Results[Results['reg_quality'] == 'PASS']['pri_median']) + y_pad
    if model == 'crg':
      label_model = 'Chapman-Richards Growth Model'
      x_max = max(Results[Results['crg_quality'] == 'PASS']['crg_timeto_95pct']) + 10
      if x_max > 300: x_max = 300
      y_max = max(Results[Results['crg_quality'] == 'PASS']['pri_median']) + y_pad

    # Set parameters based on scale
    if scale in ['Ecological Zone', 'Climate Zone']:
      ## List of all subplots to create: Single global plot for all Zones
      allsubplots = ['Global']
      ## Spatial arrangement of subplots/legend
      ncols = 1
      nrows = 1
      figheight = 6
      axes_hspace = 0.4
      axes_top = 0.86
      axes_bottom = 0.1
      if scale == 'Ecological Zone': legend_position = (0.5, -0.16)
      if scale == 'Climate Zone': legend_position = (0.5, -0.185)
      ## Visuals
      colors_unit = colors_zone
      colorsmuted_unit = colorsmuted_zone
      legendtitle = scale
    if scale in ['Continent/Ecological Zone', 'Continent/Climate Zone']:
      ## List of all subplots to create: One subplot per Zone with data quality-passing Scale Units (may return blank if model quality failed, but keeps consistent subplots across models)
      allsubplots = sorted(Results[Results['data_quality'] == 'PASS']['scaleunit'].str.split(': ').str[1].unique())
      ## Spatial arrangement of subplots/legend
      ncols = 3
      nrows = (len(allsubplots) + ncols - 1) // ncols # Fit all Zone subplots into 3 columns
      figheight = nrows * 4
      axes_hspace = 0.4
      axes_bottom = 0.08
      if scale == 'Continent/Ecological Zone':
        axes_top = 0.86
        legend_position = (0.5, -0.12)
      if scale == 'Continent/Climate Zone':
        axes_top = 0.9
        legend_position = (0.5, -0.052)
      ## Visuals
      colors_unit = colors_continent
      colorsmuted_unit = colorsmuted_continent
      legendtitle = 'Continent'

    # Set up the overall figure
    fig, axes = plt.subplots(nrows, ncols, figsize = (18, figheight), squeeze = False)
    axes_flat = axes.flatten() # Make axes array 1D (was broken up into rows/columns)
    fig.subplots_adjust(wspace = 0.25, hspace = axes_hspace, top = axes_top, bottom = axes_bottom)
    fig.suptitle(f'{label_source}/TMF {label_metric} Trajectories at the {scale} Scale\nRegrowth Trajectories: {label_model}',
                 fontweight = 'bold', fontsize = 16, ha = 'center')

    # Match each subplot axis to a Zone (just one global subplot if not using Continent scale)
    ax_zones = {}
    for thisax, zone in enumerate(allsubplots):
      ax_zones[zone] = axes_flat[thisax]
    ## Hide any unused Zone axes
    for thisax in range (len(allsubplots), len(axes_flat)):
      axes_flat[thisax].set_visible(False)

    # Create subplot/s

    for zone, ax in ax_zones.items():

      ## Subset the results to just this Zone (all results if not using Continent scale)
      if scale in ['Continent/Ecological Zone', 'Continent/Climate Zone']:
        Results_ThisGroup = Results[Results['scaleunit'].str.split(': ').str[1] == zone]
        if Results_ThisGroup.empty: # If there's no data for this Zone yet, proceed
          ax.set_visible(False)
          continue
      else: Results_ThisGroup = Results

      ## Set up the subplot
      if scale in ['Continent/Ecological Zone', 'Continent/Climate Zone']: ax.set_title(zone, fontweight = 'bold')
      ax.set_xlabel('TMF Years-Of-Regrowth')
      ax.set_xlim(1, x_max)
      ax.xaxis.set_major_locator(plt.MaxNLocator(nbins = 10, integer = True))
      ax.set_ylabel(f'{label_metricparam} ({label_unit})')
      ax.set_ylim(0, y_max)
      ax.grid(True, color='#d3d3d3')

      ## Add data to the plot for each Unit in this subplot
      for unusedindex, row in Results_ThisGroup.iterrows():

        ### Skip plotting the current Unit if it did not pass quality flags
        if model == 'reg' and row['reg_quality'] != 'PASS': continue
        if model == 'crg' and row['crg_quality'] != 'PASS': continue

        ### Unpack relevant fields
        UNIT = row['scaleunit'] # Name of the Zone or Continent/Zone
        UNIT_Yearly = YearlyStats_All[YearlyStats_All['scaleunit'] == UNIT]

        pri_median = row['pri_median']
        pri_ci95_lower = row['pri_ci95_lower']
        pri_ci95_upper = row['pri_ci95_upper']

        reg_slope = row['reg_slope']
        reg_int = row['reg_int']
        reg_rmse = row['reg_rmse']
        reg_timeto_50pct = row['reg_timeto_50pct']
        reg_timeto_75pct = row['reg_timeto_75pct']
        reg_timeto_95pct = row['reg_timeto_95pct']

        crg_A = row['crg_A']
        crg_k = row['crg_k']
        crg_m = row['crg_m']
        crg_b = row['crg_b']
        crg_rmse = row['crg_rmse']
        crg_timeto_50pct = row['crg_timeto_50pct']
        crg_timeto_75pct = row['crg_timeto_75pct']
        crg_timeto_95pct = row['crg_timeto_95pct']

        ### Retrieve Model Confidence
        ModelConfidence_ThisUnit = Sensitivity_Bootstrap_Confidence_All[Sensitivity_Bootstrap_Confidence_All['scaleunit'] == UNIT]

        ### Set colors
        if scale in ['Ecological Zone', 'Climate Zone']: # Color by Zone
          color_unit = colors_unit[UNIT]
          colormuted_unit = colorsmuted_unit[UNIT]
        if scale in ['Continent/Ecological Zone', 'Continent/Climate Zone']: # Color by Continent
          color_unit = colors_unit[UNIT.split(': ')[0]]
          colormuted_unit = colorsmuted_unit[UNIT.split(': ')[0]]

        ### Plot the Primary Forest Median - - - - - - - - - - - - - - - - - - -
        #### Median value line
        ax.axhline(pri_median,
                   color = color_unit, lw = 1, alpha = 0.8)
        #### Shade in 95% Confidence Intervals
        ax.axhspan(pri_ci95_lower, pri_ci95_upper,
                   color = colormuted_unit, alpha = 0.1)

        ### Plot the median Metric per Years-of-Regrowth - - - - - - - - - - - -
        ### >>> Toggled off, but comments can be removed if desired >>>
        #### Points
        #ax.plot(UNIT_Yearly['yearsofregrowth'], UNIT_Yearly['yearly_median'].values,
        #        color = colormuted_unit, alpha = 0.5, marker = '.', markersize = 3)

        ### Plot the model trend and benchmark points - - - - - - - - - - - - -

        #### Linear Regression
        if model == 'reg':
          ##### Regression line (stretch between end points)
          ax.plot([1, ((pri_median - reg_int) / reg_slope)], # x values: year 1 and year when it hits Primary Forest Median
                  [(reg_slope + reg_int), pri_median], # y values: Metric at year 1 and Primary Forest Median
                  color = color_unit, linestyle = ':', linewidth = 1.5, alpha = 0.7)
          ##### Points for percentage benchmarks leading to the Primary Forest Median
          ax.plot(reg_timeto_50pct, (pri_median*0.50),
                color = color_unit, alpha = 1, marker = 's', markersize = 4)
          ax.plot(reg_timeto_75pct, (pri_median*0.75),
                  color = color_unit, alpha = 1, marker = 'D', markersize = 6)
          ax.plot(reg_timeto_95pct, (pri_median*0.95),
                  color = color_unit, alpha = 1, marker = 'o', markersize = 8)
          ##### Shade in Bootstrap 95% Confidence Intervals of the model
          if not ModelConfidence_ThisUnit.empty:
            fillwithin = ModelConfidence_ThisUnit[ModelConfidence_ThisUnit['bootstrap_x_range'] <= ((pri_median - reg_int) / reg_slope)] # Filter dataframe to not extend shading beyond Primary Forest Median
            ax.fill_between(fillwithin['bootstrap_x_range'].to_numpy(),
                            fillwithin['bootstrap_reg_ci95_lower'].to_numpy(),
                            fillwithin['bootstrap_reg_ci95_upper'].to_numpy(),
                            alpha = 0.15, color = color_unit)

        #### Chapman-Richards Growth
        if model == 'crg':
          ##### Growth curve (200 evenly-spaced points spanning the entire x axis)
          crg_curvexvals = np.linspace(1, x_max, 200)
          crg_curveyvals = crg_A * ((1 - crg_b * np.exp(-crg_k * crg_curvexvals)) ** (1/(1-crg_m)))
          ax.plot(crg_curvexvals, crg_curveyvals,
                  color = color_unit, linestyle = ':', linewidth = 1.5, alpha = 0.7)
          ##### Points for percentage benchmarks leading to the Primary Forest Median
          ax.plot(crg_timeto_50pct, (pri_median*0.50),
                  color = color_unit, alpha = 1, marker = 's', markersize = 4)
          ax.plot(crg_timeto_75pct, (pri_median*0.75),
                  color = color_unit, alpha = 1, marker = 'D', markersize = 6)
          ax.plot(crg_timeto_95pct, (pri_median*0.95),
                  color = color_unit, alpha = 1, marker = 'o', markersize = 8)
          ##### Shade in Bootstrap 95% Confidence Intervals of the model
          if not ModelConfidence_ThisUnit.empty:
            ax.fill_between(ModelConfidence_ThisUnit['bootstrap_x_range'].to_numpy(),
                            ModelConfidence_ThisUnit['bootstrap_crg_ci95_lower'].to_numpy(),
                            ModelConfidence_ThisUnit['bootstrap_crg_ci95_upper'].to_numpy(),
                            alpha = 0.15, color = color_unit)

    ### Create the legend - - - - - - - - - - - - - - - - - - - - - - - - - - -

    #### Only include quality-passing results
    if scale in ['Ecological Zone', 'Climate Zone']: # All quality-passing Zones
      if model == 'reg': units_included = set(Results[Results['reg_quality'] == 'PASS']['scaleunit'].unique())
      if model == 'crg': units_included = set(Results[Results['crg_quality'] == 'PASS']['scaleunit'].unique())
    if scale in ['Continent/Ecological Zone', 'Continent/Climate Zone']: # All present Continents
      units_included = set(Results['scaleunit'].str.split(': ').str[0].unique())
    allitems = [(u, color) for u, color in colors_unit.items() if u in units_included]
    #### Build colorful point/line icons
    legend_handles = []
    legend_labels = []
    for unit, color in allitems:
      handle, = ax.plot([], [], color = color, marker = 'o', linestyle = ':', linewidth = 2) # Dummy subplot axis to base legend on
      legend_handles.append(handle)
      legend_labels.append(unit)
    #### Build the legend at the bottom
    if scale in ['Ecological Zone', 'Climate Zone']:
      if len(units_included) <= 5: legend_ncols = len(units_included)
      else: legend_ncols = -(-len(units_included) // 2) # 2 rows if there are more than 5 Zones
    if scale in ['Continent/Ecological Zone', 'Continent/Climate Zone']: legend_ncols = 5
    fig.legend(title = legendtitle, title_fontsize = 13,
                handles = legend_handles, labels = legend_labels, fontsize = 11,
                loc = 'lower center', ncol = legend_ncols, columnspacing = 3.5, borderpad = 1.2, bbox_to_anchor = legend_position)

    # ==========================================================================
    # Return the cumulative plot for all Zones
    return fig


# ==================== Next Cell ====================

# Get a list of all unique Scale Units (e.g. 1 Ecoregion, 1 Continent/Zone pair)
SCALEUNITS = ScaleUnitReference[scale_field].unique()
SCALEUNITS = np.sort(SCALEUNITS) # Sort alphabetically


# ==================== Next Cell ====================

# Establish empty containers to collect all Scale Unit results and plots as the cumulative reporting results
YearlyStats_All = []
Results_All = []
Sensitivity_Subsampling_All = []
Sensitivity_Bootstrap_All = []
Sensitivity_Bootstrap_Confidence_All = []
# Also count Ecoregion representation (starting at 0)
eco_n_withdata_total, eco_n_empty_total, eco_n_nofile_total = 0, 0, 0
# Loop to process each Scale Unit, cumulatively gathering all results and plots
for SCALEUNIT in SCALEUNITS:
  print(f'\n{SCALEUNIT}') # Keep track
  ## Generate key results and plots for this round's Scale Unit
  pri_df_thisunit, tmf_df_thisunit, yearly_stats_thisunit, unitresults_thisunit, eco_n_thisunit = run_results(SCALEUNIT)
  ## Count Ecoregions ==========================================================
  eco_n_withdata_total += eco_n_thisunit[0]
  eco_n_empty_total += eco_n_thisunit[1]
  eco_n_nofile_total += eco_n_thisunit[2]
  ## Add this Scale Unit to full reporting results =============================
  if unitresults_thisunit is not None: # Skip Scale Units with no data at all
    ### Add to the yearly medians table ----------------------------------------
    YearlyStats_All.append(yearly_stats_thisunit)
    ### Add to the results table -----------------------------------------------
    Results_All.append(unitresults_thisunit)
    ### Add to the Sensitivity Analysis tables ---------------------------------
    sensitivity_bootstrap_confidence_thisunit = None # Pre-define model confidence as unavailable
    if unitresults_thisunit['reg_quality'].iloc[0] == 'PASS' or unitresults_thisunit['crg_quality'].iloc[0] == 'PASS': # Quality-passing only
      Sensitivity_Subsampling_All.append(run_sensitivity_subsampling(SCALEUNIT, pri_df_thisunit, tmf_df_thisunit))
      sensitivity_bootstrap_summary_thisunit, sensitivity_bootstrap_confidence_thisunit = run_sensitivity_bootstrap(SCALEUNIT, pri_df_thisunit, tmf_df_thisunit)
      Sensitivity_Bootstrap_All.append(sensitivity_bootstrap_summary_thisunit)
      Sensitivity_Bootstrap_Confidence_All.append(sensitivity_bootstrap_confidence_thisunit)
    #---# Release from memory
    del pri_df_thisunit, tmf_df_thisunit
    gc.collect()
    ### Save Unit figures to Google Drive ======================================
    #### Set location to store to, e.g. Figures/Biomass/Ecoregions
    folderpath = f'{FIGUREFOLDER}/{label_metric}/{filepath_scale}'
    #### Set base file name for the unit, e.g. ECO_219_Biomass_CCI, CCZ_AfrTroRai_Height_GEDI
    if scale == 'Ecoregion': # For Ecoregions, get only the 3-digit ECO_ID
      eco_id_thisunit = SCALEUNIT.split(' ')[1][:3]
      figfilename_thisunit = f'{filepath_scaleabbrev}_{eco_id_thisunit}_{label_metric}_{filepath_source}'
    else: # For Zones or Continent/Zones, get an upper camel case, truncated, no space of the Unit name
      SCALEUNIT_titlecase = SCALEUNIT.title()
      SCALEUNIT_sameseparators = SCALEUNIT_titlecase.replace(' ', '-').replace(':', '-').replace('/', '-').replace(', ', '-')
      SCALEUNIT_truncated = ''
      for word in SCALEUNIT_sameseparators.split('-'):
        SCALEUNIT_truncated += word[:3] # Stack only the first 3 letters of each separated word in the Unit name
      figfilename_thisunit = f'{filepath_scaleabbrev}_{SCALEUNIT_truncated}_{label_metric}_{filepath_source}'
    #### Generate and save the Linear Regression figure
    if unitresults_thisunit.iloc[0]['reg_quality'] == 'PASS': # Currently only exporting quality-passing Unit figures
      figure_scaleunit_reg_thisunit = getfigures_scaleunit('reg', yearly_stats_thisunit, unitresults_thisunit.iloc[0], sensitivity_bootstrap_confidence_thisunit)
      figure_scaleunit_reg_thisunit.savefig(f'{folderpath}/{figfilename_thisunit}_Reg.png', dpi=100, bbox_inches='tight')
      #---# Release from memory
      del figure_scaleunit_reg_thisunit
      plt.close('all')
    #### Generate and save the Chapman-Richards Growth figure
    if unitresults_thisunit.iloc[0]['crg_quality'] == 'PASS':
      figure_scaleunit_crg_thisunit = getfigures_scaleunit('crg', yearly_stats_thisunit, unitresults_thisunit.iloc[0], sensitivity_bootstrap_confidence_thisunit)
      figure_scaleunit_crg_thisunit.savefig(f'{folderpath}/{figfilename_thisunit}_CRG.png', dpi=100, bbox_inches='tight')
      #---# Release from memory
      del figure_scaleunit_crg_thisunit
      plt.close('all')
    print('  === Processed!') # Keep track

# ==================== Next Cell ====================

# Store tables as dataframes

YearlyStats_All = pd.concat(YearlyStats_All, ignore_index = True)
Results_All = pd.concat(Results_All, ignore_index = True)
if Sensitivity_Subsampling_All: Sensitivity_Subsampling_All = pd.concat(Sensitivity_Subsampling_All, ignore_index = True)
if Sensitivity_Bootstrap_All: Sensitivity_Bootstrap_All = pd.concat(Sensitivity_Bootstrap_All, ignore_index = True)
if Sensitivity_Bootstrap_Confidence_All: Sensitivity_Bootstrap_Confidence_All = pd.concat(Sensitivity_Bootstrap_Confidence_All, ignore_index=True)


# ==================== Next Cell ====================

# Combine sensitivity tables into one dataframe
## Prepare reporting results to join for reference (using only key fields and updating column names)
Results_All_ToJoin = Results_All[
    ## Select fields
    ['scriptconditions', 'scaleunit',
     'data_quality',
     'pri_median',
     'reg_slope', 'reg_int',
     'reg_yr20_pct', 'reg_timeto_95pct',
     'crg_A', 'crg_k', 'crg_m', 'crg_b',
     'crg_yr20_pct', 'crg_yr20_rate', 'crg_timeto_95pct',
     'reg_quality', 'crg_quality']
    ## Copy the dataframe and rename parameter/trajectory columns to include _reported
    ].copy().rename(columns = {
    'pri_median': 'pri_median_reported',
    'reg_slope': 'reg_slope_reported', 'reg_int': 'reg_int_reported',
    'reg_yr20_pct': 'reg_yr20_pct_reported', 'reg_timeto_95pct': 'reg_timeto_95pct_reported',
    'crg_A': 'crg_A_reported', 'crg_k': 'crg_k_reported', 'crg_m': 'crg_m_reported', 'crg_b': 'crg_b_reported',
    'crg_yr20_pct': 'crg_yr20_pct_reported', 'crg_yr20_rate': 'crg_yr20_rate_reported', 'crg_timeto_95pct': 'crg_timeto_95pct_reported'
})
## Join dataframes
Sensitivity_All = pd.merge(Results_All_ToJoin, Sensitivity_Subsampling_All, on = 'scaleunit', how = 'left')
Sensitivity_All = pd.merge(Sensitivity_All, Sensitivity_Bootstrap_All, on = 'scaleunit', how = 'left')
## Reorder columns to group each parameter's reported and sensitivity values
basefields = Results_All_ToJoin.columns.drop(['scriptconditions', 'scaleunit', 'data_quality', 'reg_quality', 'crg_quality']).str.replace('_reported', '', regex = False)
columns_ordered = ['scriptconditions', 'scaleunit', 'subsamplingconditions', 'bootstrapconditions']
for field in basefields:
  for column_name in Sensitivity_All.columns:
    if column_name == f'{field}_reported' or column_name.startswith(f'{field}_subsampling') or column_name.startswith(f'{field}_bootstrap'):
      columns_ordered.append(column_name)
columns_ordered.append('crg_success_n_bootstrap')
columns_ordered.append('data_quality')
columns_ordered.append('reg_quality')
columns_ordered.append('crg_quality')
Sensitivity_All = Sensitivity_All[columns_ordered]

# ==================== Next Cell ====================

# Save to Google Drive
YearlyStats_All.to_csv(f'{TABLEFOLDER}/{label_metric}/{filepath_scaleabbrev}_{label_metric}_{filepath_source}_YearlyStats.csv', index = False)
Results_All.to_csv(f'{TABLEFOLDER}/{label_metric}/{filepath_scaleabbrev}_{label_metric}_{filepath_source}_Results.csv', index = False)
Sensitivity_All.to_csv(f'{TABLEFOLDER}/{label_metric}/{filepath_scaleabbrev}_{label_metric}_{filepath_source}_Sensitivity.csv', index = False)

# ==================== Next Cell ====================

def print_datasizes():
  ## Total processed from available data
  if scale in ['Ecological Zone', 'Climate Zone', 'Continent/Ecological Zone', 'Continent/Climate Zone']:
    print(f"{scale}s processed: {len(Results_All)}/{len(ScaleUnitReference[scale_field].unique())}")
    print(f"- Count of Ecoregion exports: {eco_n_withdata_total} ({eco_n_empty_total} with empty exports) ({eco_n_nofile_total} not run in GEE)")
  else:
    print(f"{scale}s processed: {eco_n_withdata_total}/{eco_n_withdata_total + eco_n_empty_total + eco_n_nofile_total} ({eco_n_empty_total} with empty exports) ({eco_n_nofile_total} not run in GEE)")
  print(f"  - Total points: {((Results_All['pri_n']).sum() + (Results_All['tmf_n']).sum()):,.0f}")
  print(f"    - Pri points: {(Results_All['pri_n']).sum():,.0f}")
  print(f"    - TMF points: {(Results_All['tmf_n']).sum():,.0f}")
  ## Total that pass quality flags
  ### Linear Regression model
  if scale in ['Ecological Zone', 'Climate Zone', 'Continent/Ecological Zone', 'Continent/Climate Zone']:
    print(f"{scale}s passing quality flags for the Linear Regression model: {len(Results_All[Results_All['reg_quality'] == 'PASS'])}")
    print(f"- Count of Ecoregion exports: {(Results_All[Results_All['reg_quality'] == 'PASS']['eco_n_withdata']).sum()} ({(Results_All[Results_All['reg_quality'] != 'PASS']['eco_n_withdata']).sum()} lost from Continent/Zones failing flags) ({eco_n_empty_total} with empty exports) ({eco_n_nofile_total} not run in GEE)")
  else:
    print(f"{scale}s passing quality flags for the Linear Regression model: {len(Results_All[Results_All['reg_quality'] == 'PASS'])} ({len(Results_All[Results_All['reg_quality'] != 'PASS'])} failed the flags) ({eco_n_empty_total} with empty exports) ({eco_n_nofile_total} not run in GEE)")
  print(f"  - Total points: {(((Results_All[Results_All['reg_quality'] == 'PASS']['pri_n']).sum() + (Results_All[Results_All['reg_quality'] == 'PASS']['tmf_n']).sum())):,.0f}")
  print(f"    - Pri points: {(Results_All[Results_All['reg_quality'] == 'PASS']['pri_n']).sum():,.0f}")
  print(f"    - TMF points: {(Results_All[Results_All['reg_quality'] == 'PASS']['tmf_n']).sum():,.0f}")
  ### Chapman-Richards Growth model
  if scale in ['Ecological Zone', 'Climate Zone', 'Continent/Ecological Zone', 'Continent/Climate Zone']:
    print(f"{scale}s passing quality flags for the Chapman-Richards Growth model: {len(Results_All[Results_All['crg_quality'] == 'PASS'])}")
    print(f"- Count of Ecoregion exports: {(Results_All[Results_All['crg_quality'] == 'PASS']['eco_n_withdata']).sum()} ({(Results_All[Results_All['crg_quality'] != 'PASS']['eco_n_withdata']).sum()} lost from Continent/Zones failing flags) ({eco_n_empty_total} with empty exports) ({eco_n_nofile_total} not run in GEE)")
  else:
    print(f"{scale}s passing quality flags for the Chapman-Richards Growth model: {len(Results_All[Results_All['crg_quality'] == 'PASS'])} ({len(Results_All[Results_All['crg_quality'] != 'PASS'])} failed the flags) ({eco_n_empty_total} with empty exports) ({eco_n_nofile_total} not run in GEE)")
  print(f"  - Total points: {(((Results_All[Results_All['crg_quality'] == 'PASS']['pri_n']).sum() + (Results_All[Results_All['crg_quality'] == 'PASS']['tmf_n']).sum())):,.0f}")
  print(f"    - Pri points: {(Results_All[Results_All['crg_quality'] == 'PASS']['pri_n']).sum():,.0f}")
  print(f"    - TMF points: {(Results_All[Results_All['crg_quality'] == 'PASS']['tmf_n']).sum():,.0f}")

# ==================== Next Cell ====================

if scale != 'Ecoregion':

  # Set location to store to, e.g. Figures/Biomass/ContEcolZones
  folderpath = f'{FIGUREFOLDER}/{label_metric}/{filepath_scale}'
  # Set base file name, e.g. AllCEZ_Biomass_GEDI
  figfilename = f'All{filepath_scaleabbrev}_{label_metric}_{filepath_source}'

  # Generate and save the Linear Regression figure
  Figure_Cumulative_Reg = buildfigure_cumulative('reg', Results_All)
  Figure_Cumulative_Reg.savefig(f'{folderpath}/{figfilename}_Reg.png', dpi=100, bbox_inches='tight')
  #---# Release from memory
  del Figure_Cumulative_Reg
  plt.close('all')

  # Generate and save the Chapman-Richards Growth figure
  Figure_Cumulative_CRG = buildfigure_cumulative('crg', Results_All)
  Figure_Cumulative_CRG.savefig(f'{folderpath}/{figfilename}_CRG.png', dpi=100, bbox_inches='tight')
  #---# Release from memory
  del Figure_Cumulative_CRG
  plt.close('all')


# ==================== Next Cell ====================

print_datasizes()


# ==================== Next Cell ====================

Results_All


# ==================== Next Cell ====================

# Inspect those that failed model quality flags
Results_All[(Results_All['reg_quality'] != 'PASS') | (Results_All['crg_quality'] != 'PASS')][['scaleunit', 'data_quality', 'reg_slope', 'reg_timeto_95pct', 'crg_k', 'crg_yr20_rate', 'crg_timeto_95pct', 'reg_quality', 'crg_quality']]

# ==================== Next Cell ====================

# Inspect distribution of Linear Regression model outcomes for those that passed quality flags

Results_All[Results_All['reg_quality'] == 'PASS'][['pri_median', 'reg_slope', 'reg_timeto_95pct']].hist(bins = 20, figsize = (15, 2), layout = (1, 4))
plt.tight_layout()
plt.show()


# ==================== Next Cell ====================

# Inspect distribution of Chapman-Richards Growth model outcomes for those that passed quality flags
Results_All[Results_All['crg_quality'] == 'PASS'][['pri_median', 'crg_yr20_rate', 'crg_timeto_95pct']].hist(bins = 20, figsize = (15, 2), layout = (1, 4))
plt.tight_layout()
plt.show()

# ==================== Next Cell ====================

Sensitivity_All
```
