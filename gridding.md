## gridding

This tool is used to interpolate meteo variables observations stored in text files containing (lon, lat, value) into grids.
It uses by default angular distance weighting interpolation method from pyg2p.

A system of filters is provided to be used to parse and filter the input Kiwis files so they get prepared for processing.
Below there's the current available filters but some more can be developed for specific necessities.

### Available Filters

> __KiwisFilter:__
> Base class to filter Kiwis files metadata and obtain a dataframe containing only the coordinates and values to be used for interpolation.
> It implements the basic rules for parsing the Kiwis format.
> 
> __ObservationsKiwisFilter:__
> Class to filter Kiwis files metadata for stations that contain another station in the vicinity.
> Expects to have in filter_args a dictionary containing the provider ID whose stations we want to filter (as key) and the radius (in decimal degrees) to find the vicinity station from other providers (as value).
> 
> __ProvidersKiwisFilter:__
> Class to filter Kiwis files metadata for stations that belong to a list of providers and inside a defined list of time intervals.
> Expects to have in filter_args a dictionary containing the provider ID whose stations we want to filter (as key) and an array of pairs of start and end dates defining the intervals to filter the station from.
> filter_args = {1121: [('1992-01-02 06:00:00', '1993-01-01 06:00:00'), ('1995-01-02 06:00:00', '1996-01-01 06:00:00')]}
> 
> __SolarRadiationLimitsKiwisFilter:__
> Class to filter Solar Radiation Kiwis files whose data coordinates are both less equal a defined latitude and values less equal a defined threshold.
> This was developed to avoid wrong values of zero daily solar radiation in EFAS domain bellow 66 degrees Latitude (empirical).
> Expects to have in filter_args a dictionary containing the definition of the limits using the keys EXCLUDE_BELLOW_LATITUDE and EXCLUDE_BELLOW_VALUE.
> In case any of the exclude values are not present or empty it will use the default values of 70.0 Latitude and 0.0 Daily Solar Radiation.


#### Requirements
python3, pyg2p

### Usage

> __Note:__ This guide assumes you have installed the program with pip tool.
> If you cloned the source code instead, just substitute the executable `gridding` with `python bin/gridding` that is in the root folder of the cloned project.

The tool requires four mandatory command line input arguments:

- -i, --in: Set input folder path with kiwis/point files
- -o, --out: Set output folder base path for the tiff files or the NetCDF file path.
- -c, --conf: Set the grid configuration type to use. Right now only 5x5km, 1arcmin are available.
- -v, --var: Set the variable to be processed. Right now only variables pr,pd,tn,tx,ws,rg,pr6,ta6 are available.

The input folder must contain the meteo observations in text files in KIWIS format that will be parsed, filtered and the tool will generate another text file in TSV format with name pattern:  \<var\>YYYYMMDDHHMI_YYYYMMDDHHMISS.txt
These TSV files contain all the observation that will be used in the interpolation and have the columns longitude, latitude, observation_value separated by TAB and without the header.
Not mandatory but could help to store the files in a folder structure like: ./YYYY/MM/DD/\<var\>YYYYMMDDHHMI_YYYYMMDDHHMISS.txt

Example of command that will generate a NetCDF file containing the precipitation (pr) grids for March 2023:

```bash
gridding -i /meteo/pr/2023/ -o /meteo/pr/pr_MARCH_2023.nc --pathconf /path/to/configuration/ -c 1arcmin -v pr -s 202303010600 -e 202304010600
```

The input and output arguments are listed below and can be seen by using the help flag.

```bash
gridding --help
```

```text
usage: gridding [-h] -i /path/to/pr200102150600_all.kiwis
                [-o /path/to/pr2001.nc] -c {5x5km, 1arcmin,...}
                [-p /path/to/config] -v {pr,pd,tn,tx,ws,rg,...}
                [-d files2process.txt] [-s YYYYMMDDHHMISS] [-e YYYYMMDDHHMISS]
                [-q] [-t] [-n] [-f] [-u] [-g]
                [-m ['nearest', 'invdist', 'adw', 'cdd', 'bilinear', 'triangulation', 'bilinear_delaunay']]
                [-r ['0', '1', '2', '3', '4', '5']] [-b]

version v0.1 ($Mar 28, 2023 16:01:00$) This script interpolates meteo input
variables data into a single NETCDF4 file and, if selected, generates also a
GEOTIFF file per timestep. The resulting netCDF is CF-1.6 compliant.

optional arguments:
  -h, --help            show this help message and exit
  -i /path/to/pr200102150600_all.kiwis, --in /path/to/pr200102150600_all.kiwis
                        Set a single input kiwis file or folder path
                        containing all the kiwis files.
  -o /path/to/pr2001.nc, --out /path/to/pr2001.nc
                        Set the output netCDF file path containing all the
                        timesteps between start and end dates.
  -c {5x5km, 1arcmin,...}, --conf {5x5km, 1arcmin,...}
                        Set the grid configuration type to use.
  -p /path/to/config, --pathconf /path/to/config
                        Overrides the base path where the configurations are
                        stored.
  -v {pr,pd,tn,tx,ws,rg,...}, --var {pr,pd,tn,tx,ws,rg,...}
                        Set the variable to be processed.
  -d files2process.txt, --dates files2process.txt
                        Set file containing a list of filenames to be
                        processed in the form of
                        <var>YYYYMMDDHHMI_YYYYMMDDHHMISS.txt
  -s YYYYMMDDHHMISS, --start YYYYMMDDHHMISS
                        Set the start date and time from which data is
                        imported [default: date defining the time units inside
                        the config file]
  -e YYYYMMDDHHMISS, --end YYYYMMDDHHMISS
                        Set the end date and time until which data is imported
                        [default: 20240611060000]
  -q, --quiet           Set script output into quiet mode [default: False]
  -t, --tiff            Outputs a tiff file per timestep [default: False]
  -n, --netcdf          Outputs a single netCDF with all the timesteps
                        [default: False]
  -f, --force           Force write to existing file. TIFF files will be
                        overwritten and netCDF file will be appended.
                        [default: False]
  -u, --useexisting     Force to use existing point/txt filenames, so these
                        files will be used for gridding. [default: False]
  -g, --getexistingtiff
                        Force to use existing tiff files instead of
                        interpolating the values again. [default: False]
  -m ['nearest', 'invdist', 'adw', 'cdd', 'bilinear', 'triangulation', 'bilinear_delaunay'], --mode ['nearest', 'invdist', 'adw', 'cdd', 'bilinear', 'triangulation', 'bilinear_delaunay']
                        Set interpolation mode. [default: adw]
  -r ['0', '1', '2', '3', '4', '5'], --ramsavemode ['0', '1', '2', '3', '4', '5']
                        Set memory save mode level. Used to reduce memory
                        usage [default: 0]
  -b, --broadcast       When set, computations will run faster in full
                        broadcasting mode but require more memory. [default:
                        False]

```
