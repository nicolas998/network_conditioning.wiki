# Process DEM burning NHDPlus 

In this step, we burned the NHDPlus High definition network into the DEM using **GDAL** and processed it using **TauDEM**.
The burning process involved using the upstream area to determine the depth. The computation of this procedure 
can be found in the folder:

- [x] codes/proces_dem.sh

Examples and plots of the procedure can be found at 

- [x] notebooks/dempre_nhd_depth2burn.ipynb

Process_dem.sh will produce **demnet.shp** and **hills.shp** in the *Dedicated* folder. Both are analyzed in 

- [x] notebooks/dempre_test_hills_streams.ipynb

The Repository has an example of the files in the folder `maps`.

## Extract the netowrk for the area of interest

### Remove virtual links from the network

TauDem generates some virtual links to keep a binary tree structure. We removed those links from the *network.shp* using the following code 

- [x] codes/dempre_remove_virtual_links.py
- [x] notebooks/dempre_remove_virtual_links.ipynb

Both codes rely on the function `binary2multiple_parents` that can be found at `codes/network_functions.py`. The main parameter of the function is the network 
obtained with TauDEM. The user can also specify the maximum number of parents expected. This number is usually low (~4). However, for some networks, it can increase and therefore, we left the default value set to 10. 

### Remove links 

TauDEM generates **demnet.shp**, a vector file with the network elements of the region. We use these elements to generate the network topology file (rvr) and the link with the hills used for the properties and forcings. Nevertheless, some network elements fall outside of the area of interest. In this step, we remove those elements to obtain the final network of interest. To perform this operation we used the following steps:

- [x] Get a list with the links inside Iowa and the ones that also intersect it. The difference between both lists creates a list of links crossing the region of interest boundary. 
- [x] Using the difference between both files, we created a list of links from where we need to delineate watersheds. This list provided us a list of links inside of the state. 
- [x] Merge the list of links from the previous step with the list of links inside Iowa. With this step, we avoid removing links that belong to the area of interest but weren't selected due to parents not touching the state's border.
- [x] Apply the numpy function `np.unique()` on the merged list. This is the final selection of the links stored as `local_data/links_final_sel.csv` (not tracked in the GitHub repo). 

All the steps from this subsection can be found in the notebook `dempre_links_of_interest.ipynb`. In the following figure, we see the selection in yellow and the non-selected links in blue.

<img src="figures/selected_links4iowa.png"
     alt="Markdown Monster icon"
     style="float: left; margin-right: 10px; width:700px;" />