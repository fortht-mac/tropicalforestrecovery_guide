# Acquiring Height Data on Google Earth Engine

## Process

In this step, you will export a table of Canopy Top Height,
Years-Of-Regrowth, & context data for one Ecoregion at a time.

1.  Open [this code link](https://code.earthengine.google.com/8cf0594af5f44fa5d68896b8709516be).
See below if the link does not work ([jump to section](https://github.com/fortht-mac/tropicalforestrecovery_guide#full-code)).

2.  Select an Ecoregion by its ID (see EcoregionReference.csv for a
    complete list), by modifying the following line:

```         
// >>> CHOOSE ONE ECOREGION BY ITS ID NUMBER >>>
var ECO_ID = 1; // Update for each new ecoregion (no leading zeroes)
```

3.  Click **Run** at the top right of the Code Editor.

4.  Click to open the **Tasks** tab on the right. You will see that two
    tasks are pending:

- EXP\_\_\_Ecoregion_XXX_Height_Pri: All point data (biomass and
  context) within Primary Forest pixels
- EXP\_\_\_Ecoregion_XXX_Height_TMF: All point data (biomass, age, and
  context) within Tropical Moist Forest Regrowth pixels

5.  Click **Run All** to begin processing both data tables. This can
    take anywhere from a few minutes to several hours, depending on how
    large the Ecoregion is and how many points there are to process.

6.  You can continue running this script for different Ecoregion IDs.
    GEE will only run 1-3 export tasks at a time, but you can submit
    many at once so that they queue up.

### Full Code

You may wish to copy/paste the entire code text into GEE's JavaScript API (it will not run here).

```
```