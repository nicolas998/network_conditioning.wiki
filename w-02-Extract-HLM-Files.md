# Extract HLM required files and test HLM

## Extract rvr, prm, luts

After processing the net, we extracted the **rvr** and **prm** files required for HLM. This step also includes the extraction of the lookup tables **"lut"** that 
relates forcings grids to the hillslopes. The rvr and prm are obtained through the following codes:

- [x] codes/hlm_net2rvr.py 
- [x] codes/hlm_net2prm.py (see the notebook `hlm_extract_files.ipynb`) 

The **lut** files are processed using the following codes:

- [ ] codes/hlm_get_luts.py

Examples of the usage of these scripts can be found at:
- [x] notebooks/hlm_extract_files.ipynb

## Testing HLM

After generating the required files, we test HLM using the new network, the files for the test can be found at:
- hlm_files/

The codes to set up the required files such as globals (**gbl**) and run files are at:
- [ ] codes/hlm_gen_global.py
- [ ] codes/hlm_gen_run.py
- [ ] codes/hlm_process_dats.py