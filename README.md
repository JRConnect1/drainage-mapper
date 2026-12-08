# Drainage Mapper tools for QGIS

Two QGIS Processing tools for site hydrology from public data. Each shows up under its own category in the Processing Toolbox.

## Drainage tool
Scripts > **Drainage tool** > *Map site drainage (terrain, outfalls, receiving waters)*

Flow arrows and slope classes (USGS 3DEP), drainage areas and outlets, the receiving creek and likely eventual outfall (NHD), HUC-8 / HUC-10 watersheds (HUC-12 and Cal Water optional), soil hydrologic groups (SSURGO), groundwater basins, public storm drains in San Diego and LA County (approximate), and NAIP imagery for the site.

## Rain tool
Scripts > **Rain tool** > *Find rain gauges (IDW2) and Atlas 14 design rainfall*

Recording rain gauges for a site by the quadrant inverse distance squared method (USACE HEC-HMS Technical Reference Manual; 1/d² weighting from Wei and McGuinness, 1973): selected and backup gauge per quadrant, weights, elevation flags. Gauges: LA County ALERT, San Diego County ALERT, USGS and ASOS elsewhere. Also NOAA Atlas 14 5-minute intensities and depths (10, 25, 50, 100-yr) and PRISM average annual precipitation. Saves one Excel workbook (Downloads by default) with the gauge list, weights, a rainfall input sheet and the method.

## Install
1. Open the [latest release](https://github.com/JRConnect1/drainage-mapper/releases/latest) and download **drainage_mapper.py** and **rain_gauges.py**.
2. In QGIS: Processing Toolbox > Python icon at the top > **Add Script to Toolbox...** > pick each file.
3. Run them from Scripts > Drainage tool and Scripts > Rain tool.

The first run downloads the shared code and any missing Python packages (about 60 MB, once) into %LOCALAPPDATA%\DrainageMapper. No admin rights needed. Later runs update the code automatically when a new release is published.

Needs QGIS 3.34 or newer on Windows and an internet connection. All results are inferred from public data; check them in the field.
