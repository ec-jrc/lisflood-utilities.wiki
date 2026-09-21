Lisflood Utilities is a set of tools to help LISFLOOD users (or any users of PCRaster/NetCDF files)
to execute some mundane tasks that are necessary to operate Lisflood.
Here's a list of the tools you can find in the `lisflood-utilities` package.

* __[`catchstats`](https://github.com/ec-jrc/lisflood-utilities/wiki/catchstats)__ calculates catchment statistics (mean, sum, std, min, max...) from NetCDF4 files given masks created with [`cutmaps`](#cutmaps:-a-NetCDF-files-cookie-cutter).

* __[`cddmap`](https://github.com/ec-jrc/lisflood-utilities/wiki/cddmap)__ is a tool to generate correlation decay distance (CDD) maps starting from station timeseries

* __[`compare`](https://github.com/ec-jrc/lisflood-utilities/wiki/compare)__ is a package containing a set of simple Python classes that helps to compare 
NetCDF, PCRaster and TSS files.

* __[`cutmaps`](https://github.com/ec-jrc/lisflood-utilities/wiki/cutmaps)__ is a tool to cut NetCDF files in order to reduce size, using either
  - a bounding box of coordinates
  - a bounding box of matrix indices
  - an existing boolean area mask
  - a list of stations and a LDD ("local drain direction" in NetCDF format)

* __[`gridding`](https://github.com/ec-jrc/lisflood-utilities/wiki/gridding)__ is a tool to interpolate meteo variables observations stored in text files containing (lon, lat, value) into grids.
  - uses by default angular distance weighting (ADW) interpolation with the option to use other interpolation schemes
  - input file names should use format: \<var\>YYYYMMDDHHMI_YYYYMMDDHHMISS.txt but it can be changed in the configuration files
  - option to store all interpolated grids in a single NetCDF4 file
  - option to store each interpolated grid in a GeoTIFF file
  - output files are compressed
  - grids are setup in the configuration folder and are defined by a dem.nc file
  - meteo variables parameters are defined in the same configuration folder

* __[`decumulate`](https://github.com/ec-jrc/lisflood-utilities/wiki/decumulate)__ is a tool that performs the decumulation of daily kiwis files into the respective 4 grids of 6hourly precipitation kiwis files in order to increase the station density or to fill in 6hourly gaps.
  - While processing the 4 grids of 6hourly precipitation Day1 12:00, 18:00 and Day2 00:00, 06:00 we will use the daily precipitation of the corresponding period meaning Day2 06:00 to decumulate its values where there is missing 6hourly precipitation.
  - For each daily precipitation observation from one of the providers above, if there is no 6h observation in a radius of 1.5 km, insert the daily value divided by 4 in all 4 6hourly datasets.
  - If there is one or more 6hourly stations in the radius and the station have less then 4 values, insert the missing values in the corresponding 6hourly dataset by and changing its value using the formula (PR - Sum(PR6)) / (number of missing values), if and only if the resulting value is positive (>=0).
  - Daily stations that have a real 6h station in the radius (1.5km) that is complete, meaning it has all four 6hourly values. The decumulation is NOT done.
  - Do NOT decumulate the MARS stations without neighbors that have in the grid, a DWDSynop station with the same WMO Number, because they are actually the same station even though they might not be exactly within the defined radius.
  - If there are more than one 6h station in the radius, select according to the following rules by order:
    1. get the one with the highest number of slots
    2. get the one with the lowest positive difference to the 24h value
    3. get the one on the top

* __[`download_timeseries`](https://github.com/ec-jrc/lisflood-utilities/wiki/download_timeseries)__ is a tool to download timeseries of meteo variables observations from KIsters API and store them in text files in KIWI format containing the stations metadata and observations to be later used as input to generate meteo grids.


* __[`lfcoords`](https://github.com/ec-jrc/lisflood-utilities/wiki/lfcoords)__ is a tool that finds the appropriate coordinates in the LISFLOOD river network for any point (gauging station, dam...).

* __[`nc2pcr`](https://github.com/ec-jrc/lisflood-utilities/wiki/nc2pcr)__ is a tool to convert a NetCDF file into PCRaster maps.

* __[`ncextract`](https://github.com/ec-jrc/lisflood-utilities/wiki/ncextract)__ is a tool to extract values from NetCDF4 (or GRIB) file(s) at specific coordinates.

* __[`pcr2nc`](https://github.com/ec-jrc/lisflood-utilities/wiki/pcr2nc)__ is a tool to convert PCRaster maps to NetCDF4 files.
  
* __[`thresholds`](https://github.com/ec-jrc/lisflood-utilities/wiki/thresholds)__ is a tool to compute the discharge return period thresholds from NetCDF4 file containing a discharge time series.

* __[`water-demand-historic`](https://github.com/ec-jrc/lisflood-utilities/wiki/water-demand-historic)__ is a package allowing to generate sectoral (domestic, livestock, industry, and thermoelectric) water demand maps with monthly to yearly temporal steps for a range of past years, at the users’ defined spatial resolution and geographical extent. These maps are required by the LISFLOOD OS [water use module](https://ec-jrc.github.io/lisflood-model/2_18_stdLISFLOOD_water-use).

* __[`waterregions`](https://github.com/ec-jrc/lisflood-utilities/wiki/waterregions)__ is a package containing two scripts that allow to create and verify a water regions map, respectively.

* __[`mctrivers`](https://github.com/ec-jrc/lisflood-utilities/wiki/mctrivers)__ creates a river mask for MCT diffusive river routing in LISFLOOD.

* __[`rainbomb`](https://github.com/ec-jrc/lisflood-utilities/wiki/rainbomb)__ is a tool to correct rainbomb artifacts in ERA5 daily precipitation data. A rainbomb is an unrealistically high rainfall value at a single grid point that is not supported by surrounding points. This utility identifies and corrects such artifacts by comparing each grid point against its neighbours and applying threshold-based corrections. The input file must be in the standard ERA5 resolution of approximately 31 km or 0.25 arc-degrees.

* __[`generate_neighbours`](https://github.com/ec-jrc/lisflood-utilities/wiki/generate_neighbours)__ is a tool to generate neighbour indices for each grid point. It is used to reduce the computation time for the rainbomb correction by pre-computing and storing the indices of neighbours for each grid point. The resulting file is used as a parameter for the rainbomb tool.

* __[`twsmaps`](https://github.com/ec-jrc/lisflood-utilities/wiki/twsmaps)__ creates lakes and reservoirs extent maps in NetCDF format, needed for the output of Total Water Storage (TWS) maps in OS LISFLOOD. Each lake/reservoir polygon is rasterised on the LISFLOOD grid and cells whose covered fraction exceeds a threshold are assigned the lake/reservoir ID.

The package contains convenient classes for reading/writing:

* `PCRasterMap`
* `PCRasterReader`
* `NetCDFMap`
* `NetCDFWriter`
