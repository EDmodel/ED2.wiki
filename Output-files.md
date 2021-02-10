#  Synopsis

ED2 output is formatted in Hierarchical Data Format 5 (HDF5).  For more information on this data format please see the main [HDF5](http://www.hdfgroup.org/HDF5/) web page.  The HDF5 format was chosen because it offers compression options, api's for parallel I/O, the ability to embed metadata/descriptions to the file, and self description regarding byte sizes and orders.  The current implementation of ED2 does not use compression for output files because compression both slows down file writes and complicates the parallel writing of hyper-slabs. This may change in the future.

# Output files

## File name convention

All output files in ED use the following convention: ```prefix-X-YYYY-MM-DD-HHNNSS-gGG.h5```:
* _prefix_: A unique identifier set by the user through variables [NL%FFILOUT](ED2IN-namelist#ed2in_ffilout) and [NL%SFILOUT](ED2IN-namelist#ed2in_sfilout) in ED2IN.  The prefix may contain a full leading path.
* _X_: A unique identifier for the type of output file (see table).
* _YYYY_: Year.
* _MM_: Month. 
* _DD_: Day. For output files generated at monthly or longer scales, this will be 00.
* _HHNNSS_: Hour (UTC).  For output files generated at daily or longer scales, this will be 000000.
* _gGG_: The grid or polygon of interest.  For single-polygon simulations, this will be always g01.

## File types 
ED2 can generate multiple types of output files, which cover different time scales.  These files are described as the following:

| File type | File identifier<br> (-X- tag) | ED2IN flag<br>controlling<br>output | Example of file name | Time span |
|-----------|---------------------------|-------------------------------|----------------------|-----------|
| State (history) | ```-S-``` | [NL%ISOUTPUT](ED2IN-namelist#ed2in_isoutput) | state-S-2021-02-09-120000-g01.h5 | Instantaneous |
| Sub-daily       | ```-I-``` | [NL%IFOUTPUT](ED2IN-namelist#ed2in_ifoutput) or<br>[NL%IOOUTPUT](ED2IN-namelist#ed2in_iooutput) | analy-I-2021-02-09-120000-g01.h5 | If NL%FRQFAST=3600, average from 2021-02-09 11 UTC to 2021-02-09 12 UTC |
| Daily           | ```-D-``` | [NL%IDOUTPUT](ED2IN-namelist#ed2in_idoutput) | analy-D-2021-02-09-000000-g01.h5 | Average from 2021-02-09 00 UTC to 2021-02-09 23:59:59 UTC |
| Monthly         | ```-E-``` | [NL%IMOUTPUT](ED2IN-namelist#ed2in_imoutput) | analy-E-2021-02-00-000000-g01.h5 | Average from 2021-02-01 00 UTC to 2021-02-28 23:59:59 UTC |
| Monthly &<br> Mean diel | ```-Q-``` | [NL%IQOUTPUT](ED2IN-namelist#ed2in_iqoutput) | analy-Q-2021-02-00-000000-g01.h5 | Average from 2021-02-01 00 UTC to 2021-02-28 23:59:59 UTC |
| Yearly            | ```-Y-``` | [NL%IYOUTPUT](ED2IN-namelist#ed2in_iyoutput) | analy-Y-2021-00-00-000000-g01.h5 | Average from 2021-01-01 00 UTC to 2021-12-31 23:59:59 UTC |
| Tower             | ```-T-``` | [NL%ITOUTPUT](ED2IN-namelist#ed2in_itoutput) | analy-T-2021-02-00-000000-g01.h5 | All sub-daily averages from 2021-02-01 00 UTC to 2021-02-28 23:59:59 UTC |

## Additional remarks on output files

* **Do not use state (history) files for research**. These files exist to allow resuming an interrupted simulation with binary reproducibility.  Many variables are either instantaneous or their contents are only meaningful to the model itself, and names may often be misleading.
* **Sub-daily files can quickly become numerous**.  Consider using alternative approaches to reduce unnecessary output files.  For example, use either NL%IOOUTPUT to subset only the times of interest (e.g., when comparing ED2 results with satellite imagery), or try using the NL%ITOUTPUT settings to generate fewer files with multiple times.

* **There are trade-offs between detail and file size**.  In general, use the coarser averages for longer simulations, otherwise the volume of information can become unmanageable.  For example, sub-daily averages are typically used in short simulations (~ 5-10 years), but probably too much information if your goal is to look at the forest dynamics over the past 500 years.

* **Trade-offs apply to time and level of detail**. Polygon averages are always written to their respective output files, and some variables provide a summary by plant functional type and DBH size class.  Site-, patch-, and cohort-level variables may be useful for short-term simulations (e.g., comparing with forest inventory data), but likely excessive for long-term simulations.  It is possible to control whether or not to output site, patch and cohort averages for each output file, by adjusting variables [NL%IADD_SITE_MEANS](ED2IN-namelist#ed2in_iadd_site_means), [NL%IADD_PATCH_MEANS](ED2IN-namelist#ed2in_iadd_site_means) and [NL%IADD_COHORT_MEANS](ED2IN-namelist#ed2in_iadd_site_means) in ED2IN.


# Variable names

Most averaged files used for analysis use the following structure: ```XMEAN_VARIABLE-DESCRIPTION_ZZ```, where the prefix ```XMEAN``` corresponds to the time-scale for the averages, the middle part has a unique descriptive name, and the suffix ```ZZ``` indicates the level of aggregation (polygon-, site-, patch-, and cohort-level averages).  The tables below describe prefixes and suffixes:


| Prefix     | Description                                  | ED2IN flag controlling output |
|------------|----------------------------------------------|-------------------------------|
| **FMEAN**  | Sub-daily (e.g., hourly) averages            | [NL%IFOUTPUT](ED2IN-namelist#ed2in_ifoutput)                   |
| **DMEAN**  | Daily averages                               | [NL%IDOUTPUT](ED2IN-namelist#ed2in_ifoutput)                   |
| **MMEAN**  | Monthly averages                             | [NL%IMOUTPUT](ED2IN-namelist#ed2in_imoutput) or [NL%IQOUTPUT](ED2IN-namelist#ed2in_iqoutput)                   |
| **MMSQU**  | Monthly averages of squares                  | [NL%IMOUTPUT](ED2IN-namelist#ed2in_imoutput) or [NL%IQOUTPUT](ED2IN-namelist#ed2in_iqoutput)                   |
| **QMEAN**  | Monthly averages by time of day              | [NL%IQOUTPUT](ED2IN-namelist#ed2in_iqoutput)                   |
| **QMSQU**  | Monthly averages of squares by time of day   | [NL%IQOUTPUT](ED2IN-namelist#ed2in_iqoutput)                   |

| Suffix     | Description                                  | ED2IN flag controlling output                                  |
|------------|----------------------------------------------|----------------------------------------------------------------|
| **PY**     | Polygon-level averages                       | None. Always present in the output                             |
| **SI**     | Site-level averages                          | [NL%IADD_SITE_MEANS](ED2IN-namelist#ed2in_iadd_site_means)     |
| **PA**     | Patch-level averages                         | [NL%IADD_PATCH_MEANS](ED2IN-namelist#ed2in_iadd_patch_means)   |
| **CO**     | Cohort-level averages                        | [NL%IADD_COHORT_MEANS](ED2IN-namelist#ed2in_iadd_cohort_means) |

## A few noteworthy points:
* Most variables can have metadata with description, units, and dimensions.  To include the information, set [NL%ATTACH_METADATA](ED2IN-namelist#ed2in_attach_metadata) to 1. 
* There are variables that do not follow the standard above and yet may be relevant for analyses of results.  Most of them are not averages, but constant values for the relevant time steps (for example, heartwood biomass does not change over the course of a month).  We are still working towards standardising the suffixes for such variables to help identifying their dimensions.  In the meantime, a full list of variables can be found at [here](https://xiangtaoxu.github.io/ED2Doc/namespaceed__state__vars.html).



# File Metadata Control

The output files can be written with or without metadata.  The metadata that is written with each variable data provides the end user with three types of information:

(1) a long description of the variable
(2) the units of the variable
(3) the meaning of the variable dimensions

This information is appended to each dataset as an attribute.  The attachement of the metadata does not add considerably to the size of the file, but it may compromise the speed of file writing. Although, this has never been tested.  If the user wishes to turn on file metadata, they can simply indicate this in the ED2IN namelist file with the following flag:

```NL%ATTACH_METADATA = 1```

# File Composition Control

In the prior mentioned description of each file type, the word intended was frequently used.  These descriptions refer to the default composition of the files.  The composition of each file can be changed if the user so desires.  These changes can only be activated by modifying a registry file in the model code, and then re-compiling the code.  This registry is contained in five subroutines in the core memory file of the model code set, '''ED/src/memory/ed_state_vars.f90'''.  

''Every single global variable in the model code is referenced in one of the following subroutines: filltab_globtype, filltab_edtype, filltab_polygontype, filltab_sitetype, filltab_patchtype.
''

Any global variable in the model code set, can be directed to any output file at write time. CAUTION: Only the default set of variable assigned to each output file type, have been tested.  Many variables are only correct, interpretable and properly averaged, because they are preprocessed at the correct time in the code.  Modifying file composition is therefore cautioned.

That being said, lets take an example.  Lets say you want the number of plants per each cohort to monthly files.  The variable is found in the registry, it is a cohort level variable, and is therefore assigned a "patch" level pointer; look for cpatch%nplant.  Its default registry entry can be found in ed_state_vars.f90 using the grep command or any text searching utility in your favorite editor.  Here it is.

[[Image:registry_nplant.png]]

As a default it is only included in the history file and the yearly output file (for good reasons, nplant only changes on a monthly time scale, and is one of the largest memory consuming variables in the code). To add nplant to monthly files, add the ":mont" token to the last parameter so that it reads 'NPLANT :41:hist:anal:mont'. The following is a full list of tokens used in this context:

*hist
*anal
*mont
*eorq
*dcyc
*dail
*year
*opti

# File (and Memory) Structure

ED2 has a unique spatial hierarchy for its variables.  Grids contain polygons, polygons contain sites, sites contain patches and patches contain cohorts.  In the HDF5 output files, every single variable is written as a vector.  When the model writes these variables to a file, it will append all the cohort data in the entire model state into a single, continuous block of vector data.  This single vector contains data that originally came from numerous other vectors with different pointers.  So given a single vector of something like cohort variables, how do we determine which patch, site, polygon and grid each cohort is a member of?

Here is a hypothetical example.  The domain is very small, lets just say 2 polygons in the grid (2 grid points).  Since we are not considering hillslopes, hydrologic or topographic effects within the polygon, each polygon has only one site.  Each site, will have only 4 patches, and each patch will have only 3 cohorts.  In this example the following are true:

A grid level variable such as ''latitude'', will be stored as a single vector of 2 entries (2 polygons).  Each index of the vector is unique to a single polygon.
A polygon level variable such as ''elevation'', will be stored as a single vector, also of 2 entries (2 polygons x 1 site/polygon).  Each index of the vector is unique to a single site (and polygon too, in this example)
A site level variable such as ''patch age'', will be stored as a single vector with 8 entries (2 sites x 4 patches/site).  Each index of the vector is unique to a single patch.
A patch level variable such as ''leaf biomass'', will be stored in a single vector with 24 entries (8 patches x 3 cohorts/patch).  Each index is unique to a single cohort.

To find which polygon, site and patch that any given cohort in the HDF5 output dataset is associated with, there is a set of mapping variables.  The mapping variables are simply pointers to the indices of their parent variables that signify where they start and how many of them are there.

'''/pysi_id'''
 (the index of the first site for each polygon, this points to their location in the site level vector)
'''/pysi_n'''
 (the number of sites for each polygon)     
'''/sipa_id'''
 (the index of the first patch for each site, this points to their locations in the patch level vector.)
'''/sipa_n'''
 (the number of patches for each site.)
'''/paco_id'''
 (the index of the first cohort for each patch, this points to their locations in the cohort level vector.)
'''/paco_n'''
 (the number of cohorts for each patch)

![](https://github.com/mpaiao/ED2_figures/blob/main/paco_id%2Bn.png)

# Sample Analysis Script

Attached is a zip file with a sample MATLAB script for making an analysis of ED2 output.  The contents of the file include the base matlab m file, an auxillary file used for generating the vertices of the ED polygons (used to make patch objects), a text file that lists a sequence of H5 files to be analyzed, and of course the sequence of H5 files to be analysed.

Give it a try!  The base code is documented to give you an idea of what is going on.  The test data is from a coarse resolution regional simulation of the Amazon rain basin in South America.  In this run we happened to be testing some respiration parameterizations, so the results are not valid.  The simulation was started at an arbitrary date, 1200 AD and continues for 199 years until 1399.  The simulation was initialized with a near bare ground condition.

Download file:  [http://web.mit.edu/~rknox/Public/sample_analysis_script.zip Sample Analysis Script]

The sample analysis tool should give you some maps of AGB and a histogram of cohort heights for each polygon.

[[Image:Sample_for_ed2_io.png]]