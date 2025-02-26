# Vegetation Initialization

The initialization of vegetation structure in the ED-2.2 model requires that the user define, for each polygon, the attributes of the hierarchy of sites, patches, and cohorts.  It is usually relatively easy to convert plot census information into vegetation files by assuming each plot corresponds to a patch and each tree in a patch corresponds to a cohort.  It may be necessary to break large plots or mapped stands into subplots. The following sections explain the structure on how to build these files.  In order to use these files to initialize the model, the user must set [NL%IED_INIT_MODE = 6](ED2IN-namelist#ed2in_ied_init_mode). This option does not allow representing multiple sites. If users want to have multiple sites, they should follow instructions on how to set [NL%IED_INIT_MODE = 8](ED2IN-namelist#ed2in_ied_init_mode). 

In case users would like to retrieve the forest structure from a previous ED-2.1 or ED-2.2 simulation, they may set [NL%IED_INIT_MODE=5](ED2IN-namelist#ed2in_ied_init_mode) in ED2IN. **Important**: this will only set the forest structure from the previous simulation, but otherwise it will start a new simulation (e.g. soil moisture, vegetation temperature will use the typical initial conditions).  

There is a legacy option with multiple sites for running with TOPMODEL ([NL%IED_INIT_MODE=3](ED2IN-namelist#ed2in_ied_init_mode)), but TOPMODEL is no longer supported and may require code development and debugging to successfully run. <b>Users are advised to not set [NL%IED_INIT_MODE=3](ED2IN-namelist#ed2in_ied_init_mode) unless they are re-implementing TOPMODEL</b>.

In case users would like to resume a previous simulation, they must set ```NL%RUNTYPE='HISTORY'``` in [ED2IN](ED2IN-namelist).  This will read every variable in the history file, and continue the simulation.  <b>Important</b>: this option is intended to be used within the same version of the code (i.e. same Github commit): for example, you may want to use this option to resume a simulation interrupted due to a power outage.  <b>We strongly discourage setting ```NL%RUNTYPE='HISTORY'``` with a new commit and providing history files from an older commit.</b>  



## Files types and formats for [NL%IED_INIT_MODE=6](ED2IN-namelist#ed2in_ied_init_mode)

### _Patch_ file format (*.pss)

Below is the list of variables that must be provided in the pss file. The first line contains the header, and it is ignored.

**Important**. The columns must be given in the same order as below. The code will not check the header.

| Variable | Unit                               | Description                                                                      |
|----------|------------------------------------|----------------------------------------------------------------------------------|
| **time** | years                              | Year (dummy variable)                                                            |
|**patch** | string                             | Unique patch identifier (arbitrary, but it must be consistent with the css file) |
|**trk**   | integer                            | Disturbance type. Allowed classes are <ul><li> <b>-1</b>. Forest plantation</li><li> <b>0</b>. Pasture</li><li> <b>1</b>. Abandoned if [NL%IANTH_DISTURB=0](ED2IN-namelist#ed2in_ianth_disturb), or logging if [NL%IANTH_DISTURB=1](ED2IN-namelist#ed2in_ianth_disturb)</li><li> <b>2</b>. Tree fall</li><li> <b>3</b>. Burnt patch</li><li> <b>4</b>. Abandoned</li><li> <b>5</b>. Logged forest (felling)</li><li> <b>6</b>. Skid trails (felling)</li><li> <b>7</b>. Cropland </li></ul>       |
|**age**   | years                              | Patch age since last disturbance                                                 |
|**area**  | fraction                           | Fractional area represented by patch.  The sum of the areas of all patches within the same site must add 1. |
|**water** | m<sup>3</sup> m<sup>-3</sup>       | Soil moisture (dummy variable)                                                   |
|**fsc**   | KgC m<sup>-2</sup>                 | Fast soil carbon (below and above ground)                                        |
|**stsc**  | KgC m<sup>-2</sup>                 | Structural soil carbon (below and above ground)                                  |
|**stsl**  | KgL m<sup>-2</sup>                 | Structural soil lignin (below and above ground)                                  |
|**ssc**   | KgC m<sup>-2</sup>                 | Slow soil carbon.  If [NL%DECOMP_SCHEME = 5](ED2IN-namelist#decomp_scheme), this will be partitioned amongst microbial, humified (slow) and passive pools |
| **lai**  | m<sub>Leaf</sub><sup>2</sup> m<sub>Ground</sub><sup>-2</sup> | Leaf area index (dummy variable)                       |
|**msn**   | KgN m<sup>-2</sup>                 | Mineralized soil nitrogen                                                        |
|**fsn**   | KgN m<sup>-2</sup>                 | Fast soil nitrogen (below and above ground)                                      |
|**nep**   | kgC m<sup>-2</sup> yr<sup>-1</sup> | Net ecosystem productivity (dummy variable)                                      |
|**gpp**   | kgC m<sup>-2</sup> yr<sup>-1</sup> | Gross primary productivity (dummy variable)                                      |
|**rh**    | kgC m<sup>-2</sup> yr<sup>-1</sup> | Heterotrophic respiration (dummy variable)                                       |

Dummy variables are legacy variables that are no longer needed by ED-2.  You can set them to zero, for example.

### _Cohort_ file format (*.css)


Below is the list of variables that must be provided in the css file. The first line contains the header, and it is ignored.

**Important**. The columns must be given in the same order as below. The code will not check the header.

| Variable   | Unit     | Description                                                      |
|------------|----------|------------------------------------------------------------------|
| **time**   | years    | Year (dummy variable)                                            |
| **patch**  | string   | Patch identifier (arbitrary, but it must be consistent with the pss file) |
| **cohort** | string   | Cohort identifier (arbitrary, it must be unique within the same patch) |
| **dbh**    | cm       | Stem diameter at breast height                                   |
| **hite**   | m        | Tree height (dummy variable)                                     |
| **pft**    | integer  | Plant Functional Type, consistent with [the default numbers](Plant-functional-types) or [the XML-defined PFTs](Model-parameters-and-xml-parameter-files) |
| **n**      | plant (stem) m<sup>-2</sup> | Local (within-patch) stem density.            |
| **bdead**  | KgC plant<sup>-1</sup>      | Biomass of structural carbon (dummy variable) |
| **balive** | KgC plant<sup>-1</sup>      | Biomass of living tissues - leaf, fine root, sapwood, bark (dummy variable) |
| **lai**    | m<sub>Leaf</sub><sup>2</sup> m<sub>Ground</sub><sup>-2</sup> | Leaf area index (dummy variable) |


Dummy variables are legacy variables that are no longer needed by ED-2.  You may want to include the values to keep things consistent, but otherwise, you may set them to zero.


## Files types and formats for [NL%IED_INIT_MODE=8](ED2IN-namelist#ed2in_ied_init_mode)

### _Site_ file format (*.sss)

Below is the list of variables that must be provided in the sss file. The first line contains the header, and it is ignored.

**Important**. The columns must be given in the same order as below. The code will not check the header.

| Variable    | Unit                      | Description                                                                               |
|-------------|---------------------------|-------------------------------------------------------------------------------------------|
| **time**    | years                     | Year (ignored by ED2)                                                                     |
| **site**    | string                    | Unique site identifier (it must be consistent with pss/css files).                        |
| **area**    | fraction                  | Fractional area represented by site.  The sum of the areas of all patches within the same site must add 1.                                                                                                                      |
| **depth**   | m                         | Soil depth to bedrock.                                                                    |
| **nscol**   | integer                   | Soil colour, see the [Soil colour](Initial-conditions#soil_colour) section below          |
| **ntext**   | integer                   | Soil texture class. (ignored by ED2)                                                      |
| **sand**    | fraction                  | Sand fraction. Make sure that sand + clay < 1                                             |
| **clay**    | fraction                  | Clay fraction. Make sure that sand + clay < 1                                             |
| **slsoc**   | kg kg<sup>&minus;1</sup>  | Mass fraction of soil organic carbon                                                      |
| **slph**    | pH                        | Soil acidity                                                                              |
| **slcec**   | mol kg<sup>&minus;1</sup> | Cation exchange capacity                                                                  |
| **sldbd**   | kg m<sup>&minus;3</sup>   | Dry bulk density                                                                          |
| *elevation* | m                         | Terrain elevation (not used, may eventually be used with TOPMODEL)                        |
| **slope**   | degrees                   | Terrain slope (not used, may eventually be used with TOPMODEL)                            |
| **aspect**  | degrees                   | Terrain aspect (not used, may eventually be used with TOPMODEL)                           |
| **TCI**     | dimensionless             | Topography convergence index ([Bevin and Kirkby, 1979](https://dx.doi.org/10.1080/02626667909491834))                                                                                      |
| **moist_f** | m<sup>&minus;1</sup>      | Rate of exponential decay of soil conductance with depth (not used, may eventually be used with TOPMODEL)                                                                                                                        |
| **moist_w** | dimensionless             | Soil wetness index (not used, may eventually be used with TOPMODEL)                       |

Variables that are ignored by ED2 must be present, but do not need to have exact values (i.e., it is fine to set them to zero). However, it is best if they are filled with actual information for clarity.


### _Patch_ file format (*.pss)

Below is the list of variables that must be provided in the pss file. The first line contains the header, and it is ignored.

**Important**. The columns must be given in the same order as below. The code will not check the header.

| Variable  | Unit                                           | Description                                                          |
|-----------|------------------------------------------------|----------------------------------------------------------------------|
| **time**  | years                                          | Year (ignored by ED2)                                                |
| **site**  | string                                         | Unique site identifier (it must be consistent with sss/css files)    |
| **patch** | string                                         | Unique patch identifier (it must be consistent with sss/css files)   |
| **dtype** | integer                                        | Disturbance type. Allowed classes are <ul><li> <b>1</b>. Pasture</li><li> <b>2</b>. Forest plantation</li><li> <b>3</b>. Tree fall</li><li> <b>4</b>. Burnt patch</li><li> <b>5</b>. Abandoned managed land</li><li> <b>6</b>. Logged forest (felling)</li><li> <b>7</b>. Skid trails (felling)</li><li> <b>8</b>. Cropland </li></ul>              |
| **age**   | years                                          | Patch age since last disturbance                                     |
| **area**  | fraction                                       | Fractional area represented by patch.  The sum of the areas of all patches within the same site must add 1.                             |
| **fgc**   | KgC m<sup>-2</sup>                             | Fast soil carbon (above ground)                                      |
| **fsc**   | KgC m<sup>-2</sup>                             | Fast soil carbon (below ground)                                      |
| **stgc**  | KgC m<sup>-2</sup>                             | Structural soil carbon (above ground)                                |
| **stgl**  | KgL m<sup>-2</sup>                             | Structural soil lignin (above ground)                                |
| **stsc**  | KgC m<sup>-2</sup>                             | Structural soil carbon (below ground)                                |
| **stsl**  | KgL m<sup>-2</sup>                             | Structural soil lignin (below ground)                                |
| **msc**   | KgC m<sup>-2</sup>                             | Microbial soil carbon.  If [NL%DECOMP_SCHEME ≠ 5](ED2IN-namelist#decomp_scheme), this will be combined with humified (slow) and passive (very slow) pools                                   |
| **ssc**   | KgC m<sup>-2</sup>                             | Humified (slow) soil carbon.  If [NL%DECOMP_SCHEME ≠ 5](ED2IN-namelist#decomp_scheme), this will be combined with microbial and passive (very slow) pools                                         |
| **psc**   | KgC m<sup>-2</sup>                             | Passive (very slow) soil carbon.  If [NL%DECOMP_SCHEME ≠ 5](ED2IN-namelist#decomp_scheme), this will be combined with microbial and humified (slow) pools                                             |
| **fsn**   | KgN m<sup>-2</sup>                             | Fast soil nitrogen (below and above ground)                          |
| **msn**   | KgN m<sup>-2</sup>                             | Mineralised soil nitrogen                                            |
| **npl**   | plant (stem)  m<sub>Ground</sub><sup>-2</sup>  | Total stem number density (ignored by ED2, useful for checking)      |
| **agb**   | kgC m<sub>Ground</sub><sup>-2</sup>            | Aboveground biomass carbon density (ignored by ED2)                  |
| **bsa**   | cm<sup>2</sup> m<sub>Ground</sub><sup>-2</sup> | Basal area (ignored by ED2)                                          |
| **lai**   | m<sub>Leaf</sub><sup>2</sup> m<sub>Ground</sub><sup>-2</sup> | Leaf area index (ignored by ED2)                       |

Variables that are ignored by ED2 must be present, but do not need to have exact values (i.e., it is fine to set them to zero). However, it is best if they are filled with actual information for clarity.

### _Cohort_ file format (*.css)


Below is the list of variables that must be provided in the css file. The first line contains the header, and it is ignored.

**Important**. The columns must be given in the same order as below. The code will not check the header.

| Variable   | Unit     | Description                                                      |
|------------|----------|------------------------------------------------------------------|
| **time**   | years    | Year (ignored by ED2)                                            |
| **site**   | string   | Patch identifier (it must be consistent with sss/pss files) |
| **patch**  | string   | Patch identifier (it must be consistent with sss/pss files) |
| **cohort** | string   | Cohort identifier (arbitrary, it must be unique within the same patch) |
| **dbh**    | cm       | Stem diameter at breast height                                   |
| **height** | m        | Tree height (ignored by ED2)                                     |
| **pft**    | integer  | Plant Functional Type, consistent with [the default numbers](Plant-functional-types) or [the XML-defined PFTs](Model-parameters-and-xml-parameter-files) |
| **nplant** | plant (stem) m<sup>-2</sup> | Local (within-patch) stem density.            |
| **bdead**  | KgC plant<sup>-1</sup>      | Biomass of structural carbon (dummy variable) |
| **balive** | KgC plant<sup>-1</sup>      | Biomass of living tissues - leaf, fine root, sapwood, bark (dummy variable) |
| **agb**    | KgC plant<sup>-1</sup>      | Aboveground biomass (dummy variable) |
| **lai**    | m<sub>Leaf</sub><sup>2</sup> m<sub>Ground</sub><sup>-2</sup> | Leaf area index (dummy variable) |


Dummy variables are legacy variables that are no longer needed by ED-2.  You may want to include the values to keep things consistent, but otherwise, you may set them to zero.



## Files types and formats for [NL%IED_INIT_MODE=3](ED2IN-namelist#ed2in_ied_init_mode) (Currently not supported)


### _Site_ file format (*.site)

This file comes in two formats and file format is specified in the file header:

```
nsites  <num> file_format <ff>
```
Both file formats then contain a site attribute header line and then the following site attributes.

**Important**. The columns must be given in the same order as below. The code will not check the header.


| Attribute    | Unit          | Description                                                        |
|--------------|---------------|--------------------------------------------------------------------|
| **sitenum**  | Integer       | Site number                                                        |
| **area**     | Dimensionless | Site fractional area                                               |
| **TCI**      | Dimensionless | Topography convergence index ([Bevin and Kirkby, 1979](https://dx.doi.org/10.1080/02626667909491834))) |
| **elev**     | m             | Elevation                                                          |
| **slope**    | degrees       | Slope                                                              |
| **aspect**   | degrees       | Aspect                                                             |
| **soil**     | 1-17          | Soil class (see the [Soil texture](Initial-conditions#soil_texture) below) |


For file format #2 there is then an N x (N+1) adjacency matrix that is used in the runoff calculation.  For file format 1 the adjacency matrix is approximated based on the proportional abundance of each site and assuming a random distribution of sites.  File format #3 is like #1 but a soil class is specified for each soil layer rather than one class for all layers.  The adjacency matrix has N+1 columns because the last column is the transition to the water patch.


### _Patch_ file format (*.pss)

The patch file is a space delimited ASCII file, that describe patch-level properties such are the are and the soil carbon and nitrogen stocks. The first line contains the header, and it is ignored. 
**Important**. The columns must be given in the same order as below. The code will not check the header.

| Variable | Units                        | Description                                                                                    |
|----------|------------------------------|------------------------------------------------------------------------------------------------|
|**time**  | years                        | Year (dummy variable)                                                                          |
|**Site**  | integer                      | Site number (arbitrary, but it must be consistent with the site file)                          |
|**patch** | string                       | Unique patch identifier (arbitrary, but it must be consistent with the css file)               |
|**trk**   | integer                      | Disturbance type. Allowed classes are <ul><li> <b>-1</b>. Forest plantation</li><li> <b>0</b>. Pasture</li><li> <b>1</b>. Abandoned if [NL%IANTH_DISTURB=0](ED2IN-namelist#ed2in_ianth_disturb), or logging if [NL%IANTH_DISTURB=1](ED2IN-namelist#ed2in_ianth_disturb)</li><li> <b>2</b>. Tree fall</li><li> <b>3</b>. Burnt patch</li><li> <b>4</b>. Abandoned</li><li> <b>5</b>. Logged forest (felling)</li><li> <b>6</b>. Skid trails (felling)</li><li> <b>7</b>. Cropland </li></ul>       |
|**age**   | years                        | Patch age since last disturbance                                                               |
|**area**  | fraction                     | Fractional area represented by patch.  The sum of the areas of all patches within the same site must add 1. |
|**water** | m<sup>3</sup> m<sup>-3</sup> | Soil moisture (dummy variable)                                             |
|**fsc**   | KgC m<sup>-2</sup>           | Fast soil carbon (below and above ground)                                  |
|**stsc**  | KgC m<sup>-2</sup>           | Structural soil carbon (below and above ground)                            |
|**stsl**  | KgL m<sup>-2</sup>           | Structural soil lignin (below and above ground)                            |
|**ssc**   | KgC m<sup>-2</sup>           | Slow soil carbon.  If [NL%DECOMP_SCHEME = 5](ED2IN-namelist#decomp_scheme), this will be partitioned amongst microbial, humified (slow) and passive pools |
|**psc**   | dimensionless                | Dummy variable, for back-compatibility with ED-1                           |
|**msn**   | KgN m<sup>-2</sup>           | Mineralized soil nitrogen                                                  |
|**fsn**   | KgN m<sup>-2</sup>           | Fast soil nitrogen (below and above ground)                                |

Dummy variables are legacy variables that are no longer needed by ED-2.  You can set them to zero, for example.


### _Cohort_ file format (*.css)

Below is the list of variables that must be provided in the css file. The first line contains the header, and it is ignored.

**Important**. The columns must be given in the same order as below. The code will not check the header.

| Variable   | Unit     | Description                                                      |
|------------|----------|------------------------------------------------------------------|
| **time**   | years    | Year (dummy variable)                                            |
| **patch**  | string   | Patch identifier (arbitrary, but it must be consistent with the pss file) |
| **cohort** | string   | Cohort identifier (arbitrary, it must be unique within the same patch) |
| **dbh**    | cm       | Stem diameter at breast height                                   |
| **hite**   | m        | Tree height (dummy variable)                                     |
| **pft**    | integer  | Plant Functional Type, consistent with [the default numbers](Plant-functional-types) or [the XML-defined PFTs](Model-parameters-and-xml-parameter-files) |
| **n**      | plant (stem) m<sup>-2</sup> | Local (within-patch) stem density.            |
| **bdead**  | KgC plant<sup>-1</sup>      | Biomass of structural carbon (dummy variable) |
| **balive** | KgC plant<sup>-1</sup>      | Biomass of living tissues - leaf, fine root, sapwood, bark (dummy variable) |
| **lai**    | m<sub>Leaf</sub><sup>2</sup> m<sub>Ground</sub><sup>-2</sup> | Leaf area index (dummy variable) |

Dummy variables are legacy variables that are no longer needed by ED-2.  You may want to include the values to keep things consistent, but otherwise, you may set them to zero.



# Converting forest inventory data to pss/css files 

A sample set of scripts to convert forest inventory plots to pss/css files ([NL%IED_INIT_MODE=6](ED2IN-namelist#ed2in_ied_init_mode)) is available [here](https://github.com/mpaiao/ED2_Support_Files/tree/master/pss%2Bcss_processing).  Currently this script works only for tropical forest PFTs.

To use it, you must download all the three files, and place them in the same directory.
* ```allometry.r```.  This subroutine computes the dummy variables in the css files, so they are consistent.
* ```pft_allom_table.csv```. List of default parameters by allometry (consistent as of Jan 2019).
* ```make_bioinit.r```.  The main script, which calls/reads the other files.

You must also provide a standardised forest inventory plot file in CSV format.  The script expects the following variables (names are case sensitive and must appear in the first line of the CSV file, the order does not matter).

| Variable       | Description.                         |
|----------------|--------------------------------------|
| **plots**      | Unique plot identification. Refrain from using very large plots.  The definition of "gap" in ED-2 is typically associated with the crown area of a large tree (about 175 m<sup>2</sup> in the tropics).  In case the plot is much larger than this, split the original plots and provide the smaller plots in the CSV file. |
| **tag**        | Unique ID for tree.  Do not repeat tags for trees in the same plot. |
| **scientific** | Scientific name.  Currently not used by the script, but it could be useful for non-tropical PFTs.
| **wood.dens**  | Wood density (g cm<sup>-3</sup>).  In case the wood density is not known, use some wood density data base (e.g. [Chave et al.,2009](https://dx.doi.org/10.1111/j.1461-0248.2009.01285.x)) and the scientific names to provide estimates. |
| **dbh**        |  Stem diameter at breast height (cm). |

You must also edit the first few lines of the ```make_bioinit.r``` script, specifically, set the following variables:

| Variable | Description |
|----------|-------------|
| **place** | Name of the site, for output directory. |
| **census.csv** | Name of the CSV file with the forest inventory data (no paths). |
| **iata** | Short code used to identify the site. |
| **identity** | Tag for forest inventory data (it may be useful for multiple data sets in the same site). |
| **lon** | Site longitude.  Longitude goes from -180 to 180.  Make sure to use the correct coordinates, because ED-2 reads this information. |
| **lat** | Site latitude.  Make sure to use the correct coordinates, because ED-2 reads this information. |
| **year** | Year of measurements, used to populate dummy variable <i>year</i>. |
| **subplot.area** | Area of sub-plots (m<sup>2</sup>), in case of differential sampling efforts.  Put the full size in case all trees the same sampling effort was used for all measured trees. |
| **allplot.area** | Total plot area (m<sup>2</sup>). |
| **nplots** | Number of plots. |
| **min.dbh.subplot** | Minimum DBH (cm) for trees to be measured in the sub-plot.  In case the same sampling effort was used for all measured trees, set this to the minimum DBH measured in the plot. |
| **min.dbh.allplot** | Minimum DBH (cm) for trees to be measured in the entire plot. |
| **fast.soil.c** | Carbon stocks in the fast (metabolic litter + microbial) soil carbon (kg<sub>C</sub> m<sup>-2</sup>).  Currently the same value is used for all plots. |
| **struct.soil.c** | Carbon stocks in the structural (woody debris) soil carbon (kg<sub>C</sub> m<sup>-2</sup>).  Currently the same value is used for all plots. |
| **struct.soil.l** | Lignin stocks in the structural (woody debris) soil carbon (kg<sub>L</sub> m<sup>-2</sup>).  Currently the same value is used for all plots. |
| **fast.soil.c** | Carbon stocks in the slow (humified + passive) soil carbon (kg<sub>C</sub> m<sup>-2</sup>).  Currently the same value is used for all plots. |
| **min.soil.n** | Nitrogen stocks in the mineralised pool (kg<sub>N</sub> m<sup>-2</sup>).  Currently the same value is used for all plots. |
| **fast.soil.c** | Nitrogen stocks in the fast (metabolic litter + microbial) soil pool (kg<sub>N</sub> m<sup>-2</sup>).  Currently the same value is used for all plots. |
| **iallom** | Allometric setting to fill in the dummy variables in the css files.  This is consistent with [NL%IALLOM](ED2IN-namelist#ed2in_iallom) in ED2IN. |
| **pft.idx** | List of PFTs to use.  Currently the script works only for tropical forest PFTs (2,3,4). |

# Soil characteristics

## Soil texture <div name="soil_texture"></div> 

Soil texture is used to determine various hydraulic and thermal parameters in ED2.  The canonical soil texture types in ED2 represent the entire range of silt, clay, and sand fractions, and closely follows the [USDA texture classification](https://www.nrcs.usda.gov/wps/portal/nrcs/detail/soils/survey/?cid=nrcs142p2_054167) but with further division of clayey soils that are frequently found in tropical regions.<img src="https://github.com/mpaiao/ED2_figures/blob/main/soils_ed22.png" width="300" style="float: right;">


| Soil class             | [NL%SLCON](ED2IN-Namelist#ed2in_nslcon) | Sand (%) | Silt (%) | Clay (%) |
|------------------------|-----------------------------------------|----------|----------|----------|
| Sand (Sa)              |                                     1   |    92.0  |     5.0  |     3.0  |
| Loamy sand (LSa)       |                                     2   |    82.5  |    11.5  |    06.0  |
| Sandy loam (SaL)       |                                     3   |    66.0  |    23.0  |    11.0  |
| Silt loam (SiL)        |                                     4   |    20.0  |    64.0  |    16.0  |
| Loam (L)               |                                     5   |    41.0  |    42.0  |    17.0  |
| Sandy clay loam (SaCL) |                                     6   |    59.0  |    14.0  |    27.0  |
| Silty clay loam (SiCL) |                                     7   |    10.0  |    56.0  |    34.0  |
| Clay loam (CL)         |                                     8   |    32.0  |    34.0  |    34.0  |
| Sandy clay (SaC)       |                                     9   |    52.0  |     6.0  |    42.0  |
| Silty clay (SiC)       |                                    10   |     6.0  |    47.0  |    47.0  |
| Clay (C)               |                                    11   |    20.0  |    20.0  |    60.0  |
| Peat (P)               |                                    12   |      --  |      --  |      --  |
| Bedrock (BR)           |                                    13   |      --  |      --  |      --  |
| Silt (Si)              |                                    14   |     7.5  |    87.5  |     5.0  |
| Heavy clay (CC)        |                                    15   |    10.0  |    10.0  |    80.0  |
| Clayey sand (CSa)      |                                    16   |    37.5  |    10.0  |    52.5  |
| Clayey silt (CSi)      |                                    17   |    12.5  |    35.0  |    52.5  |

The peat and bedrock hydraulic and thermal properties are not determined through texture fraction.

Soil texture can be initialised in a few different ways in ED2:
* **Read from existing soil texture data bases**.  To do this, you must set [NL%ISOILFLG=1](ED2IN-namelist#ed2in_isoilflg) and provide the path to the collection of gridded texture files (in HDF5 format) in [NL%SOIL_DATABASE](ED2IN-namelist#ed2in_soil_database).  In case you have gridded sand, silt, and clay data (e.g., from [SoilGrids](https://soilgrids.org)) and would like to convert the data to HDF5, consider the R scripts available [here](https://github.com/mpaiao/ED2_Support_Files/tree/master/soil_data_processing). 
* **Specify the soil texture class for all polygons**. To do this, set [NL%ISOILFLG=2](ED2IN-namelist#ed2in_isoilflg), and set [NL%NSLCON](ED2IN-namelist#ed2in_nslcon) to the preferred texture.  Make sure variables [NL%SLXSAND](ED2IN-namelist#ed2in_slxsand) and [NL%SLXCLAY](ED2IN-namelist#ed2in_slxclay) are outside the range [0-1].
* **Specify the sand and clay fractions for all polygons**. To do this, set [NL%ISOILFLG=2](ED2IN-namelist#ed2in_isoilflg), and set variables [NL%SLXSAND](ED2IN-namelist#ed2in_slxsand) and [NL%SLXCLAY](ED2IN-namelist#ed2in_slxclay) are set bounded between 0 and 1, and that their sum is also bounded between 0 and 1.

Currently the three approaches assume constant soil texture classes across all layers.  There is ongoing efforts to allow heterogeneous textures and this may change in the future.   Also, note that if you use the [van Genuchten (1980)](https://dx.doi.org/10.2136/sssaj1980.03615995004400050002x) based parametrisation ([NL%SOIL_HYDRO_SCHEME=2](ED2IN-namelist#ed2in_soil_hydro_scheme)), you must specify additional properties, namely: soil organic content ([NL%SLSOC](ED2IN-namelist#ed2in_slsoc)), soil pH ([NL%SLPH](ED2IN-namelist#ed2in_slph)), soil cation exchange capacity (([NL%SLCEC](ED2IN-namelist#ed2in_slcec))), and dry bulk density (([NL%SLDBD](ED2IN-namelist#ed2in_sldbd))).  If unsure, you can obtain estimates from [SoilGrids](https://soilgrids.org), but currently the model cannot read gridded data for these properties. 


## Soil colour <div name="soil_colour"></div> 

Soil colour controls the soil albedo values along soil moisture variability, going from residual moisture (Dry) to porosity (Saturated). Possible classes, and the corresponding albedo under dry and saturated conditions are defined in the table below:

| [NL%ISOILCOL](ED2IN-Namelist#ed2in_isoilcol) | PAR<sub>Dry</sub> | NIR<sub>Dry</sub> | PAR<sub>Dry</sub> | NIR<sub>Sat</sub> |
|----------------------------------------------|-------------------|-------------------|-------------------|-------------------|
|                                            1 |              0.36 |              0.61 |              0.25 |              0.50 |
|                                            2 |              0.34 |              0.57 |              0.23 |              0.46 |
|                                            3 |              0.32 |              0.53 |              0.21 |              0.42 |
|                                            4 |              0.31 |              0.51 |              0.20 |              0.40 |
|                                            5 |              0.30 |              0.49 |              0.19 |              0.38 |
|                                            6 |              0.29 |              0.48 |              0.18 |              0.36 |
|                                            7 |              0.28 |              0.45 |              0.17 |              0.34 |
|                                            8 |              0.27 |              0.43 |              0.16 |              0.32 |
|                                            9 |              0.26 |              0.41 |              0.15 |              0.30 |
|                                           10 |              0.25 |              0.39 |              0.14 |              0.28 |
|                                           11 |              0.24 |              0.37 |              0.13 |              0.26 |
|                                           12 |              0.23 |              0.35 |              0.12 |              0.24 |
|                                           13 |              0.22 |              0.33 |              0.11 |              0.22 |
|                                           14 |              0.20 |              0.31 |              0.10 |              0.20 |
|                                           15 |              0.18 |              0.29 |              0.09 |              0.18 |
|                                           16 |              0.16 |              0.27 |              0.08 |              0.16 |
|                                           17 |              0.14 |              0.25 |              0.07 |              0.14 |
|                                           18 |              0.12 |              0.23 |              0.06 |              0.12 |
|                                           19 |              0.10 |              0.21 |              0.05 |              0.10 |
|                                           20 |              0.08 |              0.16 |              0.04 |              0.08 |
|                                           21 |              0.31 |              0.31 |              0.14 |              0.14 |

For classes 1-20, the scaling from dry to wet soil moisture conditions follow the CLM-4.0 approach (predictor is soil moisture in m<sup>3</sup> m<sup>&minus;3</sup>. For class 21, the scaling uses the original ED-2.1 approach (predictor is soil moisture relative to porosity).

Soil colour can be initialised in a few different ways in ED2:
* **Read from existing soil colour data bases**.  To do this, you must set [NL%ISLCOLFLG=1](ED2IN-namelist#ed2in_islcolflg) and provide the path to the collection of gridded colour files (in HDF5 format) in [NL%SLCOL_DATABASE](ED2IN-namelist#ed2in_slcol_database). 
* **Specify the soil texture class for all polygons**. To do this, set [NL% ISLCOLFLG =2](ED2IN-namelist#ed2in_islcolflg), and set [NL%ISOILCOL](ED2IN-namelist#ed2in_isoilcol) to the intended colour class.

## Soil depth

Soil depth to bedrock controls the maximum rooting depth of plants and can be an important abiotic constraint.  In ED2, there are a few different ways to specify the depth:
* For single polygon runs, it is possible to specify the soil layers in ED2IN (variable [NL%SLZ](ED2IN-namelist#ed2in_slz)) down to the depth to bedrock or the maximum rooting depth in the case of very deep soils. In both cases, it is advisable to also set the bottom soil boundary conditions accordingly (variables [NL%ISOILBC](ED2IN-namelist#ed2in_isoilbc) and [NL%SLDRAIN](ED2IN-namelist#ed2in_sldrain) in ED2IN).
* For regional simulations, or to avoid adjusting the soil layers for each polygon of interest, it is possible to read soil depth through gridded data bases.  In this case, set [NL%ISOILDEPTHFLG=2](ED2IN-namelist#ed2in_isoildepthflg) and provide the path and prefix of gridded data in [NL%SOILDEPTH_DB=2](ED2IN-namelist#ed2in_soildepth_db) in ED2IN.  The gridded data set must be provided in HDF5 format; in case you have gridded soil depth data (e.g., from [SoilGrids](https://soilgrids.org)) and would like to convert the data to HDF5, consider using the R scripts available [here](https://github.com/mpaiao/ED2_Support_Files/tree/master/soil_data_processing). 

## Soil temperature and soil moisture

There are a number of ways for the user to prescribe the initial soil temperature, and soil moisture content.  These are controlled by the ED2IN setting ISTWFLG:

* 0 – Interpolate from the coarser nested grid
* 1 – Read values from file (ISTWFLN)
* 2 – Set values prescribed values

For case 1, refer to the function “ecmwf_soil” for the exact file format.  For case 2, soil moisture is set based on the values given in the ED2IN setting SLMSTR.  Soil temperature, on the other hand, is based on subtracting the values in STGOFF from the air temperature.  In all cases, soil heat is set based on soil temperature and moisture.

# Land cover

Land cover setting is specified by the ED2IN setting IVEGTFLG. This setting is used only for regional runs, and the idea is to eliminate polygons that would fall over a water body (ocean, lakes, rivers).  In case of regional run, the first grid should always have IVEGTFLG set to 1.  The standard land cover setting comes from the Olson Global Ecosystem data with roughly 1 km resolution.  Even though the data itself contains information on which type of vegetation (or water) exists at each point, all that ED2 uses is the information on whether the point has land or water.

The subroutines that control the land cover mapping are adaptations of the ones available at RAMS and BRAMS.