# Process DEM burning NHDPlus 

In this step, we burned the NHDPlus High definition network into the DEM and processed it using **TauDEM**
The burning process involved using the upstream area to determine the depth. The computation of this procedure 
can be found in the folder:

- [x] codes/dempre_nhd_depth2burn.py 

Examples and plots of the procedure can be found at 

- [x] notebooks/dempre_nhd_depth2burn.ipynb

## Processing the dem with TauDEM

After running *nhd_depth2butn.py* the map can be used to burn the DEM and process it in TauDEM using the code at:

- [x] codes/proces_dem.sh

Process_dem.sh will produce **demnet.shp** and **hills.shp** at the *Dedicated* folder. Both are analyzed in 

- [x] notebooks/dempre_test_hills_streams.ipynb

The Repository has an example of the files in the folder `maps`.

## Extract the netowrk for the area of interest

### Remove virtual links from the network

TauDem generates some virtual links to keep a binary treep structure. we remove those links form the *network.shp* using the following code 

- [x] codes/dempre_remove_virtual_links.py
- [x] notebooks/dempre_remove_virtual_links.ipynb

Both codes rely on the function `binary2multiple_parents` that can be found at `codes/network_functions.py`. The main parameter to the function is a network 
obtained with TauDEM. The user can also specify the maximum number of parents expected. This number is usually low (~4), however, for some networks it can increase. 
Its default value is set to 10. 

### Remove links out of domain

TauDEM generates **demnet.shp** a vector file with the network elements of the region. We use these elements to generate the network topology file (rvr) and the link with the hills used for the properties and forcings. Nevertheless, some network elements fall outside of the area of interest. In this step, we remove those elements to obtain the final network of interes. To perform this operation we used the following steps:

- [x] Get a list with the links inside Iowa and the ones that also intersect it. The difference between both lists create the list of links from where we need to obtain the  
- [x] Using the difference between both files, create a list of links from where we need to delinate watersheds to have a list of links inside of the state. 
- [x] Merge the list of links from the previous step with the list of links that are inside of Iowa. With this step we avoid to remove links that belong to the area of interes but that weren't selected due to parents not touching the border of the state.
- [x] Apply the numpy function `np.unique()` on the merged list. This one is the final selection of the links stored as `local_data/links_final_sel.csv` (not tracked in the github). 

All the steps from this subsection can be found at the notebook `dempre_links_of_interest.ipynb`. In the following figure we see the selection on yellow and the non selected links on blue.

<img src="figures/selected_links4iowa.png"
     alt="Markdown Monster icon"
     style="float: left; margin-right: 10px; width:700px;" />