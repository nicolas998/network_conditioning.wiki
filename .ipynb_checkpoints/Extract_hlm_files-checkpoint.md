# Extract HLM required files and test HLM

## Extract rvr, prm, luts

After processing the net, we extracted the **rvr** and **prm** files required for HLM. This step also includes the extraction of the lookup tables **"lut"** that 
relates forcings grids to the hillslopes. The rvr and prm are obtained through the following codes:

- [ ] codes/net2rvr.py 
- [ ] codes/net2prm.py 

The **lut** files are processed using the following codes:

- [ ] codes/get_luts.py

## Testing HLM

After generating the required files, we test HLM using the new network, the files for the test can be found at:
- hlm_files/

The codes to set up the required files such as globals (**gbl**) and run files are at:
- [ ] codes/hlm_gen_global.py
- [ ] codes/hlm_gen_run.py
- [ ] codes/hlm_process_dats.py