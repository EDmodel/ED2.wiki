# Input Meteorology

The header file for the meteorological files are specified by the ED_MET_DRIVER_DB setting in the ED2IN file.  The header file, which is in ASCII, then summarizes the content and frequency of various HDF5 met files.  The component met files are set up so that different variables can be stored at different frequencies.

## Meteorology Header File

The meteorological header file must adhere to the following standards:

### Preamble

```
<number of file formats>
{<path and prefix of files>                                            }  Repeat n blocks
{<nlon>, <nlat>, <dx>, <dy>, <xmin>, <ymin>                            }
{<flag for time averaging type>                                        }
{<number of variables>                                                 } 
{<list of variable names>                                              }
{<list of update frequencies (seconds) or scalar values if flag=4 or 5>}
{<list of variable flags>                                              }
```

* **nlon** — Number of longitude grid cells
* **nlat** — Number of latitude grid cells
* **dx** — Size of longitude grid cell (degrees)
* **dy** — Size of latitude grid cell (degrees)
* **xmin** — Minimum longitude (ignored if gridded longitude is provided). Default is that positive (negative) values are east (west) of Greenwich. If the grid crosses the international date line, it is possible to use the 0-360 standard too.
* **ymin** — Minimum latitude (ignored if gridded longitude is provided). Positive (negative) values are north (south) of the Equator.

### Instructions for time averaging type

This is used for variables that have flags 4 or 5 (see below), and instructs ED-2 on how to interpret the time stamps. The following options are available:

* **0**. Variables are not averages, but instantaneous records. The only case in which this is not deprecated is when meteorological data are **very** frequent (i.e., about every 5 minutes or even more frequent).
* **1**. Time stamp corresponds to the end of the averaging window
* **2**. Time stamp corresponds to the beginning of the averaging window
* **3**. Time stamp corresponds to the middle of the averaging window

For example, if measurements for one variable are provided every 3600 seconds (1 hour), a data associated with time stamp 2025-11-21 170000 UTC would be interpreted by ED-2 as follows:

| Time-averaging flag | Meaning                                                         | 
|---------------------|-----------------------------------------------------------------|
| 0                   | Instantaneous data at 2025-11-21 170000 UTC                     |
| 1                   | Average between 2025-11-21 160001 UTC and 2025-11-21 170000 UTC |
| 2                   | Average between 2025-11-21 170000 UTC and 2025-11-21 175959 UTC |
| 3                   | Average between 2025-11-21 163000 UTC and 2025-11-21 172959 UTC |

**Important!** Do not guess this number, make sure that this accurately describes the meteorological driver. Incorrectly setting up this flag may cause time interpolation of incoming solar irradiance to produce extremely high values (well above the solar constant) that may ultimately lead to the model to crash. 

**Also important!** Data **must** be always provided in  Coordinated Universal Time (UTC), also known as Greenwich Mean Time (GMT). Do **not** provide data in local time, summer time (daylight saving time) or any time convention.

### Instructions for variable time interpolation
* **0**. Read gridded data - no time interpolation
* **1**. Read gridded data - with time interpolatation
* **2**. Read gridded data - constant in time, not changing (if this is lat/lon, this will overwrite line 3 information)
* **3**. Read one value representing the whole grid - no time interpolation
* **4**. Specify a constant for all polygons, constant in time (most likely reference height)
* **5**. Specify a space-independent variable with time interpolation (most likely CO<sub>2</sub>)

### Variable names

All required variables must be provided in one of the data sets. The table below describes the expected variables, their description and the units they must be provided. 

| Variable | Type     | Description | Units |
|----------|----------|-------------|-------|
| `lon`    | Optional | Longitude of grid cells. If this variable is present, line 3 is ignored. Flag must be 2 if present | ° |
| `lat`    | Optional | Latitude of grid cells. If this variable is present, line 3 is ignored. Flag must be 2 if present | ° |
| `land`   | Optional | Land/sea mask. Values over water are ignored by ED-2. When not provided, ED-2 assumes all land. | 0 (water) or 1 (land) |
| `co2`    | Optional | Surface CO<sub>2</sub> mixing ratio.  When not provided, ED-2 uses the value set in [ED2IN](https://github.com/EDmodel/ED2/wiki/ED2IN-namelist) (variable `NL%INITIAL_CO2`)  | &mu;mol<sub>CO<sub>2</sub></sub> mol<sub>Air</sub><sup>-1</sup> |
| `dlwrf`  | Required | Downward thermal infrared (long wave) irradiance      | W m<sup>-2</sup> |
| `nbdsf`  | Required | Near-infrared direct (beam) downward solar irradiance | W m<sup>-2</sup> |
| `nddsf`  | Required | Near-infrared diffuse downward solar irradiance       | W m<sup>-2</sup> |
| `vbdsf`  | Required | Visible direct (beam) downward solar irradiance       | W m<sup>-2</sup> |
| `vddsf`  | Required | Visible diffuse downward solar irradiance                   | W m<sup>-2</sup>)
| `prate`  | Required | Precipitation rate. Refrain from using time interpolation.  | kg<sub>H<sub>2</sub>O</sub> m<sup>-2</sup> s<sup>-1</sup> |
| `pres`   | Required | Atmospheric pressure                                  | Pa |
| `hgt`    | Required | Geopotential height. Flag must be always 2 or 3.      | m  |
| `ugrd`   | Required | Zonal (west-east) wind                                | m s<sup>-1</sup> |
| `vgrd`   | Required | Meridional (south-north) wind                         | m s<sup>-1</sup> |
| `sh`     | Required | Specific humidity                                     | kg<sub>H<sub>2</sub>O</sub> kg<sub>Air</sub><sup>-1</sup> |
| `tmp`    | Required | Air temperature                                       | K                | 

**Note**. The convention for grid coordinates is that positive (negative) longitudes are east (west) of the Greenwich Meridian, and that positive (negative) latitudes are north (south) of the Equator. If needed, it is possible to use longitude coordinates spanning from 0 to 360 instead of -180 to 180. 

**Important**. 

### Examples
Below is an example of a meteorological header file for a single flux tower site, with only one data source, hourly data and where time stamps correspond to the end of the averaging window.
```
1
/path_to/ed22_met_driver/Paracou/Paracou_
1 1 1 1 -52.912222 5.281667
1
13
   'hgt'   'tmp'  'pres'    'sh'  'ugrd'  'vgrd' 'prate' 'dlwrf' 'dswrf' 'nbdsf' 'nddsf' 'vbdsf' 'vddsf'
      58    3600    3600    3600    3600    3600    3600    3600    3600    3600    3600    3600    3600
       4       1       1       1       1       1       0       1       1       1       1       1       1
```


## Instructions to generate drivers from single site data==

Some general `R` scripts that convert meteorological measurements to HDF5 are available [here](https://github.com/mpaiao/ED2_Support_Files/tree/master/tower_processing).  You must download the three `R` scripts and place them in the same directory:
* `radutils.r`. Script with functions to decompose shortwave radiation.
* `timeutils.r`. Script with functions to help with time calculation.
* `make_ed_driver.r`. The main script to generate drivers.  This is the only script that needs to be edited. 

In addition you will need to install packages `chron` and `rhdf5`.  To install `chron`, simply use the regular command in `R`:
```
install.packages("chron")
```
For `rhdf5`, follow instructions from the [Bioconductor](https://www.bioconductor.org/packages/release/bioc/html/rhdf5.html) website.

The meteorological data must be a CSV file, and must be placed in the same directory as the `R` scripts.  The CSV file must contain the following variables, in these units.  

The variable names (case sensitive) must be provided in the first line of the CSV.  The order does not matter, but you must provide all of them, in the units shown below:

| Variable name | Description                   | Units                                                     |
|---------------|-------------------------------|-----------------------------------------------------------|
| `year`        | Year                          | Time in **UTC**                                           |
| `month`       | Month                         | Time in **UTC**                                           |
| `day`         | Day                           | Time in **UTC**                                           |
| `hour`        | Hour                          | Time in **UTC**                                           |
| `min`         | Minute                        | Time in **UTC**                                           |
| `sec`         | Second                        | Time in **UTC**                                           |
| `atm.tmp`     | Air temperature               | K                                                         |
| `atm.prss `   | Atmospheric pressure          | Pa                                                        |
| `atm.shv `    | Specific humidity             | kg<sub>H<sub>2</sub>O</sub> kg<sub>Air</sub><sup>-1</sup> |
| `atm.vels`    | Wind speed                    | m s<sup>-1</sup>                                          |
| `atm.vdir`    | Wind direction                | °                                                         |
| `rain`        | Precipitation rate            | kg m<sup>-2</sup> s<sup>-1</sup>                          |
| `rlong.in`    | Incoming longwave radiation   | W m<sup>-2</sup>                                          |
| `rshort.in`   | Incoming shortwave radiation  | W m<sup>-2</sup>                                          | 

Additional notes on the CSV file:

* File name must follow the convention `filled_<NAME>.txt`, where `<NAME>` can be any simple name (no spaces or non-standard characters, underscores can be used). 
* The data must contain full calendar years of meteorological measurements.
* The time series of all variables must be complete, i.e. **no measurement gaps**.  In case your data set has gaps, use must fill the gaps as a pre-processing steps.  There are some `R`-based gap-filling scripts available [here](https://github.com/mpaiao/ED2_Support_Files/tree/master/tower_gapfilling_preproc), and you can find the technical documentation in [Longo (2014)](https://id.lib.harvard.edu/alma/990139660360203941/catalog) (Appendix D). Mind that these scripts likely need substantial editing/development to work in other sites.
* Time stamps must be in **UTC**, no daylight saving time. You must also know whether the time stamp corresponds to the beginning, middle, or end of the averaging period, and set variable `imetavg` at the beginning of the `make_ed_driver.r` script. 
* ED-2 needs subdaily data. Ideally use hourly data or more frequent.
*Wind direction is not critical, so in the unlikely case that wind direction is missing, it is fine to set a dummy vector with zeroes.


You will also need to make adjustments to the main script (<code>make_ed_driver.r</code>) before running:
* **Line 15**.  This is the directory where files will be written.
* **Lines 23-30**. These are the settings for each site:
  - **name**. Site name.  This is the `<NAME>` wildcard mentioned above. 
  - **longname**. Long name for site. Used only for standard output on screen.
  - **lon**. Longitude in decimal scale (range from -180 to 180). Make sure this variable is correctly set for your site.  This is used for radiation calculation.
  - **lat**. Latitude in decimal scale. Make sure this variable is correctly set for your site.  This is used for radiation calculation.
  - **h5pref**. Prefix of the hdf5 files.
  - **height**. Height of the measurements (metres).  Make sure this value is at least 10 m higher than the maximum possible height of the tallest PFT you are going to simulate.
  - **dtdat**. Time resolution (seconds) 
  - **imetavg**. Flag to describe the averaging window:
    - **1**. Averages ending at the time stamp (e.g. hourly data from 19 Jan 2019 2000 UTC are averages between 1900 and 2000 UTC).
    - **2**. Averages starting at the time stamp (e.g. hourly data from 19 Jan 2019 2000 UTC are averages between 2000 and 2100 UTC).
    - **3**. Averages starting at the time stamp (e.g. hourly data from 19 Jan 2019 2000 UTC are averages between 1930 and 2030 UTC).

Note that the script estimates the fraction of incoming shortwave radiation that is direct vs. diffuse and from PAR and NIR bands.  You may adjust your script to skip the radiation decomposition and use field measurements instead.  

##  Reanalyses

Below is a list of reanalysis and gridded data sets for which we have `R` preprocessors (check with @mpaiao for scripts not yet listed here) :
* [MERRA-2](https://dx.doi.org/10.1175/JCLI-D-16-0758.1). `R` scripts are available [here](https://github.com/mpaiao/ED2_Support_Files/tree/master/reanalysis_processing/MERRA2).
* [WFDE5](https://dx.doi.org/10.5194/essd-12-2097-2020). `R` scripts are available [here](https://github.com/mpaiao/ED2_Support_Files/tree/master/reanalysis_processing/WFDE5).
* [ERA5](https://dx.doi.org/10.1002/qj.3803).
* [Princeton Global Meteorological Forcing](https://dx.doi.org/10.1175/JCLI3790.1). 

Also, the ED-2 distribution comes with [[RAPP]], which pre-processes and converts NCEP reanalyses to ED-2 format; however we no longer update or maintain this feature, and consider it deprecated. This feature will be eventually removed from ED-2 distributions in the future.


# Phenology

There are two options to determine leaf phenology cycles in ED-2:

* **0**. _Predicted_. Calculate leaf flushing and abscission dates based on meteorological conditions, using the phenological model of [Botta et al. (2000)](https://dx.doi.org.10.1046/j.1365-2486.2000.00362.x) (cold-deciduous), [Longo et al. (2019)](https://dx.doi.org/10.5194/gmd-12-4309-2019) (drought-deciduous) or [Kim et al. (2012)](https://dx.doi.org/10.1111/j.1365-2486.2011.02629.x) (light-driven turnover for light deciduous).
* **1**. User prescribed. The user provides a table with the parameters controlling the shape of the flushing and abscission curves as described in [Medvigy (2006)](http://id.lib.harvard.edu/alma/990101274030203941/catalog).


# Land use and plantation rotation

## Land use transition matrix

To impose anthropogenic land use change in ED-2, you must provide ASCII files with instructions on the transition rates.  The format and rationale follow [Hurtt et al. (2006)](https://dx.doi.org/10.1111/j.1365-2486.2006.01150.x).  All land use drivers must be placed in the same path, and the path and prefix must be provided in [ED2IN](https://github.com/EDmodel/ED2/wiki/ED2IN-namelist) (variable `NL%LU_DATABASE`). Ensure that the .lu file is of the following structure: e.g. `prefix-lat50lon-25.lu` for a site level run with latitude 50 and longitude -25. The anthropogenic disturbance flag (variable `NL%IANTH_DISTURB`) must be set to 1. Disturbances are applied on yearly basis.

The land use transition file should look like the following:
```
WEST_LONGITUDE      = -52.500
EAST_LONGITUDE      = -52.000
SOUTH_LATITUDE      = -1.000
NORTH_LATITUDE      = -0.500
BLOCK_AREA          = 3090800389.4662
FIRST_LUYEAR        = 1500
LAST_LUYEAR         = 2099
SKID_AREA           = 0.600
THINNING_FRAC_AREA  = 0.25
THINNING_AGE_OFFSET = 10
N_PFT_HARVEST       = 13
HARVEST_PFT         = 2 3 4 6 7 8 9 10 11 12 13 14 15
MINDBH_SLOG         = 50 50 50 0 0 0 0 0 0 50 50 50 50
HARVPROB_SLOG       = 0.25 0.25 0.25 0.25 0.25 0.25 0.25 0.25 0.25 0.25 0.25 0.25 0.25
MINDBH_FPLT         = 50 50 50 0 0 0 0 0 0 50 50 50 50
HARVPROB_FPLT       = 0.25 0.25 0.25 0.25 0.25 0.25 0.25 0.25 0.25 0.25 0.25 0.25 0.25
SKID_DBH_THRESH     = 25 25 25 0 0 0 0 0 0 25 25 25 25
SKID_S_GTHARV       = 0.75 0.75 0.75 1.0 1.0 1.0 1.0 1.0 1.0 0.75 0.75 0.75 0.75
SKID_S_LTHARV       = 0.3 0.3 0.3 1.0 1.0 1.0 1.0 1.0 1.0 0.3 0.3 0.3 0.3
FELLING_S_LTHARV    = 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1
THIN_DBH_THRESH     = 20 20 20 5 5 5 5 5 5 20 20 20 20
THIN_S_LTHARV       = 0.25 0.25 0.25 0.0 0.0 0.0 0.0 0.0 0.0 0.25 0.25 0.25 0.25
THIN_S_GTHARV       = 1.0 1.0 1.0 1.0 1.0 1.0 1.0 1.0 1.0 1.0 1.0 1.0 1.0
year      cp      pc pv      vp      vc cv sc       cs sp       ps      vs        sbh   f_sbh        vbh   f_vbh sbh2 f_sbh2 vbh2 f_vbh2
2019 0.00041 0.00000  0 0.00946 0.00003  0  0 0.000030  0 0.004355 0.00030 1.7873e+07 0.00079 1.2453e+05 0.00033    0      0    0      0
2020 0.00000 0.00176  0 0.00431 0.00003  0  0 0.000030  0 0.008779 0.00115 1.8117e+07 0.00080 6.4521e+05 0.00236    0      0    0      0
2021 0.00000 0.00177  0 0.00389 0.00015  0  0 0.000148  0 0.008363 0.00078 1.8184e+07 0.00080 2.3257e+05 0.00098    0      0    0      0
2022 0.00000 0.00176  0 0.00347 0.00027  0  0 0.000266  0 0.007947 0.00000 1.8251e+07 0.00082 8.1743e+04 0.00019    0      0    0      0
```

**Required header lines**<sup>&dagger;</sup>:

* `WEST_LONGITUDE` – Western edge of the area.
* `EAST_LONGITUDE` – Eastern edge of the area.
* `SOUTH_LATITUDE` – Southern edge of the area.
* `NORTH_LATITUDE` – Northern edge of the area.
* `BLOCK_AREA` – Total area of the grid cell (m<sup>2</sup>).  This should be found using solid angle (see below).
* `FIRST_LUYEAR` – First year in the land use data set.
* `LAST_LUYEAR` – Last year in the land use data set.
* `SKID_AREA` - The fraction of area associated with additional disturbance impact associated with logging that is caused by collateral damage (e.g., skid trails, roads, logging decks). For example, if this number is 0.6, for every "x" area impacted by tree felling, and additional area of "0.6 x" will be impacted by collateral damage.
* `THINNING_FRAC_AREA` - The fraction of area of a logged patch that will experience additional disturbance due to canopy thinning (e.g., girdling). For example, if this number is 0.25, 25% of the logged patch will be thinning once the patch reaches the age defined by `THINNING_AGE_OFFSET`.
* `THINNING_AGE_OFFSET` - The age after logging in which canopy thinning will occur. By canopy thinning we mean forest management aimed at killing small trees to reduce competition for large trees (and thus reducing the canopy rotation period).

<sup>&dagger;</sup> Variable names must be in capital letters, and can use either `_` or `.` (e.g., the code will equally accept `WEST_LONGITUDE` or `WEST.LONGITUDE`)

**Optional header lines**<sup>&dagger;</sup>:
* `N_PFT_HARVEST` – Number of PFTs that may be harvested.
* `HARVEST_PFT` – List of PFTs that may be harvested in selective logging.
* `MINDBH_SLOG` – Minimum diameter at breast height (DBH) that can be harvested in selective logging.  For clear-cut logging, set the DBH to zero.
* `HARVPROB_SLOG` – Probability of tree of being selectively logged when no biomass demand is provided.  For clear-cut logging, set it to 1.0.
* `MINDBH_FPLT` – Minimum DBH that can be harvested in forest plantation.  For clear-cut logging, set the DBH to zero.
* `HARVPROB_FPLT` – Probability of tree of being harvested in forest plantation when no biomass demand is provided.  For clear-cut logging, set it to 1.0.
* `SKID_DBH_THRESH` - DBH threshold for collateral damage impacts on plants due to skid trails and roads. This must be defined for each PFT listed in HARVEST.PFT. For clear-cut logging, set DBH to any number but make sure the two quantities below are set to zero.
* `SKID_S_GTHARV` - Collateral damage survivorship for plants with DBH greater than `SKID_DBH_THRESH`. This must be defined for each PFT listed in HARVEST.PFT. For clear-cut logging, set DBH to zero.
* `SKID_S_LTHARV` - Collateral damage survivorship for plants with DBH less than `SKID_DBH_THRESH`. This must be defined for each PFT listed in HARVEST.PFT. For clear-cut logging, set DBH to zero.
* `FELLING_S_LTHARV` - Tree felling survivorship for plants with DBH less than `MINDBH_SLOG`. This represents the survivorship of trees directly impacted by the tree felling, within the footprint of the actual tree felling footprint. This must be defined for each PFT listed in HARVEST_PFT. For clear-cut logging, set DBH to zero.
* `FELLING_S_GTHARV` - (**Deprecated**) Tree felling survivorship for plants with DBH greater than `MINDBH_SLOG`. This represents the survivorship of trees directly removed by tree felling. For the time being, users should not set this variable in the header, because there is no reason for this number to be non-zero. In the future, if we implement resprouting in ED2, this may become relevant.
* `THIN_DBH_THRESH` - DBH threshold for canopy thinning. Typically, canopy thinning will selectively kill a large fraction of trees with DBH below the threshold.
* `THIN_S_LTHARV` - Canopy thinning survivorship for trees with DBH less than `THIN_DBH_THRESH`. These are trees typically targeted for canopy thinning, so this should be a small number.
* `THIN_S_GTHARV` - Canopy thinning survivorship for trees with DBH greater than `THIN_DBH_THRESH`. Typically this should be 1.0 and the code is mostly written with the assumption that canopy thinning has minimal impact by tree felling, so beware that if you make this number less than 1.0, thinning may overestimate the under storey survivorship. 

<sup>&dagger;</sup> Variable names must be in capital letters, and can use either _ or . (e.g., the code will equally accept `N_PFT_HARVEST` or `N.PFT.HARVEST`).


Transition table:
* `year` – Simulation year to apply the disturbances.
* `cp` – Transition rate: cropland to pasture (yr<sup>-1</sup>).
* `pc` – Transition rate: pasture to cropland (yr<sup>-1</sup>).
* `pv` – Pasture to primary forest (in ED-2 this goes to abandonment) (yr<sup>-1</sup>).
* `vp` – Primary forest to pasture (yr<sup>-1</sup>).
* `vc` – Primary forest to cropland (yr<sup>-1</sup>).
* `cv` – Cropland to primary forest (in ED-2 this goes to abandonment) (yr<sup>-1</sup>).
* `sc` – Secondary forest to cropland (yr<sup>-1</sup>).
* `cs` – Cropland to secondary forest (in ED-2 this goes to abandonment) (yr<sup>-1</sup>).
* `sp` – Secondary forest to pasture (yr<sup>-1</sup>).
* `ps` – Pasture to secondary forest (in ED-2 this goes to abandonment) (yr<sup>-1</sup>).
* `vs` – Primary forest to secondary forest (assumed logging in ED-2) (yr<sup>-1</sup>).
* `sbh` – Timber demand on mature secondary forest (kgC). If the selective logging is to be based on the header parameters instead of biomass-based, set this to -1.0.
* `f_sbh` – Timber demand on mature secondary forest (grid fraction). This is currently ignored in ED-2.
* `vbh` – Timber demand on mature primary forest (kgC).  This is combined with `vbh2` (see below). If the selective logging is to be based on the header parameters instead of biomass-based, set this to -1.0.
* `f_vbh` – Timber demand on mature primary forest (grid fraction). This is currently ignored in ED-2.
* `sbh` – Timber demand on young secondary forest (kgC). If the selective logging is to be based on the header parameters instead of biomass-based, set this to 0.0.
* `f_sbh2` – Timber demand on young secondary forest (grid fraction). This is currently ignored in ED-2.
* `vbh2` – Timber demand on primary vegetation other than forest (kgC).  This is combined with `vbh` (see above). If the selective logging is to be based on the header parameters instead of biomass-based, set this to 0.0.
* `f_vbh2` – Timber demand on primary vegetation other than forest (grid fraction). This is currently ignored in ED-2.

The transition rates (&lambda;) for an area (A<sub>0</sub>) are defined based on the area of the grid cell area that was disturbed (&Delta;A) using the following equation: &Delta;A = A<sub>0</sub> exp(-&lambda;)

The definition of primary and secondary forests can be quite confusing.  For ED-2 purposes, we assume that patches previously disturbed by tree fall are primary, whereas patches previously generated by fire, abandonment, and logging are considered secondary.  This may be revisited in the future because fires may be ambiguous: in tropical forests fires are almost exclusively anthropogenic, but they can be mostly natural in boreal forests, for example.

Scripts to convert the Land Use Harmonisation data set ([LUH-1.1](https://dx.doi.org/10.1007/s10584-011-0153-2), for CMIP5) to ED-2 format are available [here](https://github.com/mpaiao/ED2_Support_Files/tree/master/land_use_processing):
* `solid_angle.r` – Support script that computes the solid angle given the longitude and latitude edges.
* `make_lu_files_ed22.r` – The main script to convert the files. Follow instructions in the first few lines of the script.

## Forest plantation rotation
Forestry is driven by 1×1° *.fhr files in the `forestrybyage` directory and covers 1700-2050 at a 10-year time step.  File format is space-delimited ASCII:

`year harvest_rate secondary_base_f`

In addition, state variables are read from the reference.biomass and fraction.plantation files in the “forestry” folder.  Files are 1×1° degree ASCII space-delimeted formats:

`reference.biomass:  lat lon tagb`

`fraction.plantation:  lat lon fracplant`