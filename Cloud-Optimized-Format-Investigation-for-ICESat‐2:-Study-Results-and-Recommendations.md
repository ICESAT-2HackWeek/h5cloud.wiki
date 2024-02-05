This wiki serves as a living document for the ICESat-2 cloud-optimized format investigation and ATL03 benchmarking activities, as part of the [2023 ICESat-2 Hackweek](https://icesat-2-2023.hackweek.io/). 

# The Problem

(pull from https://github.com/nsidc/uwg_2023_cloud_formats and Hackweek presentation (link?) ) 

# Cloud Optimized Geospatial Formats

_Descriptions of formats_

## Original HDF5 Granules

Current chunking strategy for the most relevant variables on ATL03, the numbers were taken from an ATL03 with high data density from the Antarctic Peninsula, see [data selection notebook](https://github.com/ICESAT-2HackWeek/h5cloud/blob/main/notebooks/01_data-selection.ipynb)

| dataset             	| data_type      	| ~points / ~km covered (max density) 	| size on disk 	| items 	| shape    	| avg_chunk_size 	|
|---------------------	|----------------	|-------------------------------------	|--------------	|-------	|----------	|----------------	|
| /gtx/heights/h_ph   	| float (4bytes) 	| 5000 / 2                            	| 160509659    	| 4584  	| (10000,) 	| 35kb           	|
| /gtx/heights/lat_ph 	| float (4bytes) 	| 5000 / 2                            	| 214649295    	| 4584  	| (10000,) 	| 46kb           	|
| /gtx/heights/lon_ph 	| float (4bytes) 	| 5000 / 2                            	| 232415912    	| 4584  	| (10000,) 	| 50kb           	|
|                     	|                	|                                     	|              	|       	|          	|                	|


## Repacked HDF5 Granules

## Kerchunk

## Geoparquet

## Flatgeobuf

# Access tools

_Describe access tools_

# Methodology 

We focused on benchmarking _in-region_ access to HDF5 ICESat-2 ATL03 granules stored in AWS S3 buckets in the AWS region `us-west-2`.  Region `us-west-2` is where NASA data are being stored.   The ICESat-2 ATL03 product is Global Geolocated Photon Data (10.5067/ATLAS/ATL03.005) and contains the heights above the ellipsoid, time, latitudes and longitudes, along with quality control and ancillary data, of individual photons emitted and detected by the ATLAS instrument on-board ICESat-2.  Each granule file contains estimated heights for photons from pairs of beams for three reference ground tracks. Photons for each beam have a nominal spacing of 0.7 m.  File sizes are of the order of 2 GB but can range from 40 MB to 10 GB, depending on the number of of background photons detected by the sensor.  Background photons are scattered towards the detector from sources outside of the beam emitted by the ATLAS instrument (e.g. from the Sun).  ATL03 is a Level 2 product and the lowest level product likely to be used on a regular basis by the science community.  ICESat-2 standard science products and community developed products start with ATL03 or high-level products.  The larger (relative) filesize and common use of ATL03 products, makes it a good test case for benchmarking cloud optimized formats and access tools.

Benchmarks are measured/set for six file formats (see [Cloud Optimized Formats](link to section)) and six common access methods.  Not all formats can be used with every access method.  Figure X shows the benchmark tests as a matrix of file format and access method.

<table>
  <caption>Benchmarks tested by file format and access method.  Greyed-out boxes indicate incomapatable format and tool combinations.</caption>
  <tr>
    <td></td>
    <th scope="col">Original HDF5</th>
    <th scope="col">Repacked HDF5</th>
    <th scope="col">Kerchunk Original</th>
    <th scope="col">Kerchunk Repacked</th>
    <th scope="col">Geoparquet</th>
    <th scope="col">Flatgeobuf</th>
`  </tr>
  <tr>
    <th scope="row">`h5py`</th>
    <td align="center">X</td>
    <td align="center">X</td>
    <td style="background-color:lightgrey"></td>
    <td style="background-color:lightgrey"></td>
    <td style="background-color:lightgrey"></td>
    <td style="background-color:lightgrey"></td>
  </tr>
  <tr>
    <th scope="row">GEDI Subsetter</th>
    <td align="center">X</td>
    <td align="center">X</td>
    <td style="background-color:lightgrey"></td>
    <td style="background-color:lightgrey"></td>
    <td style="background-color:lightgrey"></td>
    <td style="background-color:lightgrey"></td>
  </tr>
  <tr>
    <th scope="row">`xarray` + `h5netcdf`</th>
    <td align="center">X</td>
    <td align="center">X</td>
    <td align="center">X</td>
    <td align="center">X</td>
    <td style="background-color:lightgrey"></td>
    <td style="background-color:lightgrey"></td>
  </tr>
  <tr>
    <th scope="row">`h5coro`</th>
    <td></td>
    <td></td>
    <td style="background-color:lightgrey"></td>
    <td style="background-color:lightgrey"></td>
    <td style="background-color:lightgrey"></td>
    <td style="background-color:lightgrey"></td>
  </tr>
  <tr>
    <th scope="row">`geopandas` + `pyogrio/GDAL`</th>
    <td style="background-color:lightgrey"></td>
    <td style="background-color:lightgrey"></td>
    <td style="background-color:lightgrey"></td>
    <td style="background-color:lightgrey"></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <th scope="row">`geopandas` + `parquet`</th>
    <td style="background-color:lightgrey"></td>
    <td style="background-color:lightgrey"></td>
    <td style="background-color:lightgrey"></td>
    <td style="background-color:lightgrey"></td>
    <td></td>
    <td style="background-color:lightgrey"></td>
  </tr>
</table>

Each benchmark test includes in-region file access from an EC2 instance to a S3 bucket, and either calculating the mean of a whole data variable or calculating the mean of a spatial subset of a data variable.  The `photon_height` variable was used.  Subsetting was done by selecting a latitude range.  The subsetting task required accessing the `latitude` variable.  

Test granules were selected to represent a large and small filesizes.  X granules over the Antarctic Peninsula were selected because the highly reflective ice and snow surfaces, along with the complex topography, result in high photon return rates.  Y granules over <region-luis-selected> were selected because darker, less reflective, ocean surfaces have lower photon return rates.

<table>
  <caption>ATL03 granules used for benchmark test</caption>
  <tr>
    <th scope="col">Granule ID</th>
    <th scope="col">Size (GB)</th>
  </tr>
  <tr>
    <td align="center">_name_of_granule_</td>
    <td align="center">_size_of_granule_</td>
  </tr>
</table>

Benchmarking is implemented using python with a set of benchmark test [classes](link) executed in a series of [Jupyter notebooks](link) on an AWS EC2 instance with N cores/threads/processes using the Cryocloud Jupyter Hub.  _Do we need other information about the hub here?_    
# Results

# HDF5 Performance Recommendations for ICESat‐2 ATL03

## For end-users accessing ICESat-2 data in the cloud 
(e.g. What can we recommend for users in terms of the utilization of h5coro or other performant access methods)

* Level of Effort for end-user adoption

## For the adoption of cloud optimized HDF5
(e.g. What is recommended in terms of repacking or rechunking for ATL03, ICESat-2, or NASA Earthdata HDF5 support in general)

* Level of Effort to perform recommended cloud optimizations (i.e. what is the coding effort required to do that processing)

# Cloud Optimized Format Recommendations for ICESat‐2 ATL03

* Ideal format(s) for the science use cases we prioritized and tested for ATL03.
* Consider tradeoffs and existing value/benefit of HDF5 compared to the use cases that could benefit from cloud-optimized reformatting.