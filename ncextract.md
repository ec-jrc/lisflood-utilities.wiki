The `ncextract` tool extracts time series from (multiple) NetCDF or GRIB file(s) at user defined coordinates.

## Input

The tool takes as input a CSV file containing point coordinates and a directory containing one or more NetCDF or GRIB files. The CSV file must contain only three columns: point identifier, and its two coordinates. The name of the coordinate fields must match those in the NetCDF or GRIB files. For example:

```text
ID,lat,lon
0010,40.6083,-4.2250
0025,37.5250,-6.2750
0033,40.5257,-6.4753
```

## Output

The tool will produce one file (either NetCDF or CSV) for each of the points in the input CSV. These files contain the time series extracted from the input maps for the closest pixel.

## Usage

### In the command prompt

The tool can be run from the command prompt by indicating the CSV file of points of interest, the directory containing the NetCDF or GRIB files, and the name of the output directory.

```text
usage: ncextract.py [-h] -p POINTS -i INPUT -o OUTPUT [-f FORMAT] [-s START] [-e END]

Utility to extract time series of values from (multiple) NetCDF or GRIB files at specific coordinates.
Coordinates of points of interest must be included in a CSV file with at least 3 columns with the point
identifier and the two coordinates (e.g. 'id', 'lat', 'lon').
options:
  -h, --help            show this help message and exit
  -p POINTS, --points POINTS
                        CSV file of points of interest (id, lat, lon)
  -i INPUT, --input INPUT
                        Input directory with NetCDF or GRIB files
  -o OUTPUT, --output OUTPUT
                        Output directory for time series
  -f FORMAT, --format FORMAT
                        Output format: 'nc' or 'csv' (default: 'nc')
  -s START, --start START
                        Start datetime (YYYY-MM-DD) (default: None)
  -e END, --end END
                        End datetime (YYYY-MM-DD) (default: None)
```

**Example**

The following command extracts the discharge time series from EFAS simulations (NetCDF files in the directory _EFAS5/discharge/maps_) in a series of points where gauging stations are located (file _gauging_stations.csv_), and saves the extraction as NetCDF files (default option).

```bash
ncextract -p ./gauging_stations.csv -i ./EFAS5/discharge/maps/ -o ./EFAS5/discharge/time_series/ 
```

### In a Python script

The function can be imported in a Python script. It takes as inputs two `xarray.Dataset`: one defining the input maps and the other the points of interest. The result of the extraction can be another `xarray.Dataset`, or saved as a file either in CSV or NetCDF format.

```Python
from lisfloodutilities.ncextract import extract_timeseries

# load desired input maps and points
# maps: xarray.Dataset
# points: xarray.Dataset

# extract time series and save in a xarray.Dataset
ds = extract_timeseries(maps, points, output_dir=None)
```