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

Lookup tables link forcings (like rainfall and et) to the hillslopes with a many to one approach where multiple focring cells contribute to a single hillslope. We compute the contribution by weigthing with the intersected area between the forcing cells and the hillslopes. The **lut** files are processed using the following codes:

- [ ] codes/hlm_get_luts.py


## Testing HLM

After generating the required files, we test HLM using the new network, the files for the test can be found at:
- hlm_files/

The codes to set up the required files such as globals (**gbl**) and run files are at:
- [ ] codes/hlm_gen_global.py
- [ ] codes/hlm_gen_run.py
- [ ] codes/hlm_process_dats.py