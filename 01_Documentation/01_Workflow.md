# Workflow

In this workflow, you will acquire data on growth metric (biomass or
height) within naturally regrowing tropical forests of different ages,
as well as for nearby primary forests. You will use these data to model
trends in forest regrowth by year, and relate these to primary forest
values to quantify recovery trajectories.

Data acquisition and preprocessing occurs on [Google Earth
Engine](https://code.earthengine.google.com/) (GEE) using JavaScript.
Processing results and visualizations occurs on [Google
Colab](https://colab.research.google.com/) using a Python Jupyter
notebook.

When you have familiarized yourself with this project's conventions (by
reading all the files in the
[**01_Documentation**](https://github.com/fortht-mac/tropicalforestrecovery_guide/tree/main/01_Documentation) folder),
you may proceed to carry out the following workflow:

------------------------------------------------------------------------

## Data Acquisition on GEE

*There are two scripts, one for Biomass and one for Height. Their
function is essentially equivalent, but they reference [different
datasets](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/01_Documentation/02_Datasets.md)
to retrieve their respective metrics.*

1.  Select one Ecoregion (the script must be run repeatedly for each new
    Ecoregion).
    1.  Prepare landscape data for \~2020 forests.
        1.  Gather raster data classifying forests, Anthropogenic
            Influence, and Slope. Clip each layer to the Ecoregion of
            interest and remap classifications to a consistent schema.
        2.  Derive a layer for Primary Forest Agreement, keeping pixels
            where multiple sources' classifications of
            Primary/Undisturbed Forest overlap.
        3.  Derive a layer for cumulative Anthropogenic Influence, where
            any pixel with Anthropogenic Influence is kept.
        4.  Gather raster data for deriving forest age. The key dataset
            for this is the [EC JRC Tropical Moist Forests (TMF) Annual
            Change
            Collection](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/01_Documentation/02_Datasets.md),
            which is processed in the following way:
            1.  Select pixels that were classified as Regrowth in 2020.
            2.  Loop through years in descending order (2020, 2019,
                2018, ..., 1990) and collect pixels where Regrowth was
                consecutively mapped. Every time a pixel has been
                classified as Regrowth for another consecutive year,
                add 1. That way, any pixel that was regrowing in 2020 is
                kept, and pixels that were continuously regrowing for
                longer will have a "Years-Of-Regrowth" value that
                reflects this.
            3.  Mask out all non-Regrowth pixels and clip the layer to
                the Ecoregion.
        5.  Gather raster data for the forest growth metric of choice.
            The metric will be primarily measured using GEDI lidar data,
            but this raster dataset provides an alternative reference.
    2.  Combine all the above layers into sampling images with a band
        for each layer. Create two sampling images: one that includes
        all layers constrained to where there were valid Primary Forest
        Agreement pixels, and another with all layers constrained to
        where there were TMF Regrowth pixels.
    3.  Acquire GEDI footprint data on the forest growth metric and use
        each footprint point to collect all the sampling images' data.
        1.  Iterate through all GEDI granules that fall over the
            Ecoregion's geometry (the dataset is structured in a way
            that requires referencing granules in GEDI's table index).
            1.  Within each granule, collect all footprints that fall
                within the Ecoregion's geometry. Select GEDI properties
                of interest to retrieve, and add properties identifying
                the granule, Ecoregion, and coordinates.
            2.  Filter the footprints to ensure that they meet GEDI
                quality/non-degradation thresholds (l4_quality_flag =1,
                degrade_flag = 0).
            3.  Sample all layers from the sampling images at each
                point, generating a collection for Primary Forests and
                for TMF Regrowth.
            4.  Filter out any footprints where Anthropogenic Influence
                was classified, using the cumulative layer.
            5.  Filter out any footprints with Slopes \> 20 degrees.
        2.  Gather all footprints from all granules in the Ecoregion in
            cumulative collections.
        3.  Export all the Ecoregion's analysis-ready point data, for
            Primary Forests and for TMF Regrowth, to Google Drive.
2.  Repeat running the script for every Ecoregion. If desired, repeat to
    run for both Biomass and Height.

## Results Processing on Google Colab

1.  Select current script conditions: a forest growth metric, metric
    data source, and scale of analysis to run results for.
    1.  Set up Python libraries, Google Drive connections, statistical
        functions, and parameters specific to the script conditions set
        above.
    2.  For each Scale Unit (set by the scale of analysis, e.g. each
        Ecoregion, each Ecological Zone), generate results tables.
        1.  Read all the GEE-exported point tables for Primary Forests
            and TMF regrowth for every Ecoregion that pertains to the
            current Scale Unit.
        2.  Restrict TMF Regrowth data to show only 1-20
            Years-Of-Regrowth, as years 20-30 have considerable
            uncertainty and sparsity in the TMF dataset.
        3.  Calculate the Primary Forest Median metric value as the key
            recovery benchmark (along with confidence intervals).
        4.  Aggregate the median metric value per Years-Of-Regrowth
            value (along with confidence intervals).
        5.  Use the median metric by year data to model the trends,
            using two statistical methods: Linear Regression and the
            Chapman-Richards Growth model.
            1.  Calculate model parameters according to their
                [respective
                functions](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/Notes/Glossary.md).
            2.  Calculate statistical measures of model performance
                (e.g. standard error, Root Mean Square Error, etc.).
            3.  Use the models to predict regrowth trajectories: growth
                status and recovery progress after 20 Years-Of-Regrowth,
                and time to reach benchmark percentages of the Primary
                Forest Median.
        6.  Compile key trend results and yearly results into tables for
            reporting.
        7.  Conduct model sensitivity analyses using two methods.
            1.  Iterative subsampling: subsample 10% of footprint
                points, re-run all model processing steps, repeat for
                100 iterations. Return means and standard deviations of
                key parameters and trajectories.
            2.  Bootstrap uncertainty: subsample the same number of
                footprint points, but allowing points to be repeated in
                a sample, re-run all model processing steps, repeat for
                100 iterations. Return means and standard deviations of
                key parameters and trajectories. Also calculate model
                uncertainty using 95% Confidence Intervals of all 100
                iterations' outputs.
        8.  Build data visualization figures for each Scale Unit and for
            grouped trajectory results.
        9.  Export all results tables and figures to Google Drive.
2.  Repeat running the script for any combination of growth metric,
    metric data source, and scale of analysis, as desired.

------------------------------------------------------------------------

------------------------------------------------------------------------

$\rightarrow$ *Next Step: Read
**01_Documentation/[02_Datasets.md](https://github.com/fortht-mac/tropicalforestrecovery_guide/blob/main/01_Documentation/02_Datasets.md)***
$\rightarrow$

------------------------------------------------------------------------

------------------------------------------------------------------------
