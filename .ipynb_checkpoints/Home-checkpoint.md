# Network Conditioning

This repository contains the steps followed to generate the network and hillslopes used for IFIS to run the operational HLM model. 
The generation of the data relies on USGS 1/3 arc (~10m) Digital Elevation Models (DEM) obtained from https://apps.nationalmap.gov/
and the NHDPlus High definition network obtained form (XXXX). After the generation of the network, the process also includes the conflation between 
the network and the NHDPlus network and the generation of the tiles for the web.
In the process, we used the following software and Python packages:

- TauDEM
- GDAL
- geopandas 
- numpy 
