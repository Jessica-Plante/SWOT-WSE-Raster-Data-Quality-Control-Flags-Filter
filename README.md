# SWOT quality flags filter 

## Overview
This script processes NetCDF (`.nc`) files containing water surface elevation (`wse`) and quality flag (`wse_qual`) datasets derived from SWOT (Surface Water and Ocean Topography) raster data. The objective is to extract usable water surface elevation values, convert them into GeoTIFF format for GIS compatibility, and apply filtering based on quality flags to retain only the most reliable observations.

---

## Features

- Converts NetCDF subdatasets (`wse`, `wse_qual`) into GeoTIFF files using GDAL.
- Filters water surface elevation data based on `wse_qual` quality flags.
- Outputs filtered water surface elevation maps in GeoTIFF format.

---

## Dependencies

Install the following packages before running the script:

```bash
pip install xarray
pip install rioxarray
apt install gdal-bin

---

## About
The purpose of this tutorial is to filter and convert raw NASA data in netCDF format to TIFF files, which are lighter and more user-friendly. Data filtering based on quality flags ensures that only good quality data is retained for analysis.

---

## Quick start

If you wish to interact with the notebook directly:

1. Download the tutorial file [SWOT_qualityflags_filter.ipynb].
2. You can use this script in Google Colab (using your Gmail account).

The SWOT mission data needed for this tutorial is available on NASA's Earth Data site (https://search.earthdata.nasa.gov/search?q=SWOT_). Please note that you need to create an Earth Data account in order to download the images.  
We used the 'SWOT Level 2 Water Mask Raster Image Data Product, Version C' from the SWOT mission for this tutorial: 

- SWOT_L2_HR_Raster_100m_UTM10U_N_x_x_x_018_067_123F_20240712T073622_20240712T073644_PIC0_01
- SWOT_L2_HR_Raster_100m_UTM10U_N_x_x_x_019_373_123F_20240813T024416_20240813T024437_PIC0_01
- SWOT_L2_HR_Raster_100m_UTM10U_N_x_x_x_020_524_032F_20240908T082727_20240908T082748_PIC0_01
