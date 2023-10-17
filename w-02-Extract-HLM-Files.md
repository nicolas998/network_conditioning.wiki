# Extract HLM required files and test HLM

## Extract rvr and prm

After processing the net, we extracted the **rvr** and **prm** files required for HLM. This step also includes the extraction of the lookup tables **"lut"** that 
relates forcings grids to the hillslopes. The rvr and prm are obtained through the following codes:

- [x] codes/hlm_net2rvr.py 
- [x] codes/hlm_net2prm.py (see the notebook `hlm_extract_files.ipynb`) 

The functions to write the **rvr** and **prm** can be found at `codes/network_functions.py` under the names of `hlm_write_rvr` and `hlm_write_prm` respectively. Both functions work with a table describing the network. In this case, the network can be found at: `local_data/link_ifis.gz` (a gunziped parquet file saved with pandas).

## Link USGS and IFC gauges with the IFIS network 

We validate the model by comparing the HLM simulated discharge with observations (USGS and IFC in this case). To perform the comparison, we fisrt require to find the model links corresponding to the observations. We found the corresponding links by comparing the upstream area reported by the USGS (and IFC) with the area computed by tauDEM and reported in the network as `DSContArea`. We perform the comparison with the relative difference between the areas as follows:

$Rel_{dif} = \frac{A_{net} - A_{usgs}}{A_{usgs}}$

where $A_{net}$ is the area of the IFIS network and $A_{usgs}$ the area reported by USGS. We look to have differences ($Rel_{dif}$) lower than 0.1 (or 10%). 

Examples of the usage of the rvr, prm, and USGS link scripts can be found at:
- [x] notebooks/hlm_extract_files.ipynb

## Extract the lookup tables (lut) 

Lookup tables link forcings (like rainfall and et) to the hillslopes with a many-to-one approach where multiple forcing cells contribute to a single hillslope. We compute the contribution by weighting with the intersected area between the forcing cells and the hillslopes. To perform this operation we used the following steps:

1. Get an image of the forcing that will be used (MRMS in this case).
3. Run `codes/luts_step1_get_ranks.py` using as arguments the original image (this step uses `codes/raster_functions.py`)
4. In Qgis or using `gald_polygonize` convert the ranks matrix to vector (.shp).
5. Run `codes/luts_step2_ranks2luts.py` using the hillslopes created by `codes/process_dem.sh` and the rnaks vector as arguments. 

The last step will produce a **npy** file indicating the cells that belong to each hillslope and the percentage of area shared by each. The **npy** file is used to create the binary files for the model using the following code. 

- [ ] codes/luts_step3_forcing2bin.py

The testbed and examples of its use can be found in the following notebook file:

- [ ] notebooks/hlm_luts.ipynb

_Note: I worked steps 1 through 4 on a local computer since IDAS does not count with GDAL._

## Testing HLM

After generating the required files, we test HLM using the new network. the files for the test can be found at:
- hlm_files/

The codes to set up the required files such as globals (**gbl**) and run files are at:
- [ ] codes/hlm_setup_project.py
- [ ] codes/dats2parquet.py

When run, `hlm_setup_project.py` generates a folder with the project name, the folder contains the following sub-folders:
- globals: contains the gbl file of the run.
- dats: place to store the model outputs.
- states: folder to store the .rec files at the end of each epoch.

Additionally, the code generates a `run_file.sh` that executes the code.