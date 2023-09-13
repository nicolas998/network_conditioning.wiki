# Process DEM burning NHDPlus 

In this step, we burned the NHDPlus High definition network into the DEM and processed it using **TauDEM**
The burning process involved using the upstream area to determine the depth. The computation of this procedure 
can be found in the folder:

- [x] codes/nhd_depth2burn.py 

Examples and plots of the procedure can be found at 

- [x] notebooks/nhd_depth2burn.ipynb

## Processing the dem with TauDEM

After running *nhd_depth2butn.py* the map can be used to burn the DEM and process it in TauDEM using the code at:

- [x] codes/proces_dem.sh

Process_dem.sh will produce **demnet.shp** and **hills.shp** at the *Dedicated* folder. Both are analyzed in 

- [x] notebooks/test_hills_streams.ipynb

The Repository has an example of the files in the folder `maps`.

## Remove virtual links from the network

TauDem generates some virtual links to keep a binary treep structure. we remove those links form the *network.shp* using the following code 

- [x] codes/remove_virtual_links.py
- [x] notebooks/remove_virtual_links.ipynb

Both codes rely on the function `binary2multiple_parents` that can be found at `codes/network_functions.py`. The main parameter to the function is a network 
obtained with TauDEM. The user can also specify the maximum number of parents expected. This number is usually low (~4), however, for some networks it can increase. 
Its default value is set to 10. 
