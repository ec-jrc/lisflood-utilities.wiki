Lisflood Utilities is a set of tools to help LISFLOOD users (or any users of PCRaster/NetCDF files)
to execute some mundane tasks that are necessary to operate Lisflood.
Here's a list of the tools you can find in the `lisflood-utilities` package.

* __[`catchstats`](https://github.com/ec-jrc/lisflood-utilities/wiki/catchstats)__ calculates catchment statistics (mean, sum, std, min, max...) from NetCDF4 files given masks created with [`cutmaps`](#cutmaps:-a-NetCDF-files-cookie-cutter).

* __[`cddmap`](https://github.com/ec-jrc/lisflood-utilities/wiki/cddmap)__ is a tool to generate correlation decay distance (CDD) maps starting from station timeseries

* __[`compare`](https://github.com/ec-jrc/lisflood-utilities/wiki/compare)__ is a package containing a set of simple Python classes that helps to compare 
NetCDF, PCRaster and TSS files.

* __[`cutmaps`](https://github.com/ec-jrc/lisflood-utilities/wiki/cutmaps)__ is a tool to cut NetCDF files in order to reduce size. There are several options to define the extent, either as a bounding box or a catchment.

* __[`gridding`](https://github.com/ec-jrc/lisflood-utilities/wiki/gridding)__ is a tool to interpolate meteo variables observations stored in text files containing (lon, lat, value) into grids.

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
