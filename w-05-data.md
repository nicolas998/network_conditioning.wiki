# Local data explanation 

This work comes along with a dataset for the configuration for the whole domain. The dataset contains vectors, plain text files, and binary files like npy and parquet. Nevertheless, the weigth of those files is large and therefore we can't include them in the repository. Instead, we have saved them in the `local_data` folder. The folder and the data are organized as follows:

## vector

This subfolder contains the vectors (ESRI shp format) related to the project:
- **hills_from_trimmed.shp**: Definition of the hillslopes polygons for the region.
- **usgs_temporal.shp**: Temporal file with the localization of the USGS gauges.
- **network_trimmed.shp**: Network defining the links and their connectivity in the region. 

## luts

The subfolder contains subfolders with the ranks (in shp format) and the luts (in npy format) for different forcings. The ranks must have a filed called 'ranks', the npy file has three variables: 
- **lid**: The link id corresponding to each element of the network. 
- **xy1d**: The position corresponding between a given link and one or more ranks after linearizing the forcing field. 
- **weight**: The weights of each rank position for the links.

## tables

The subforlder contains data in plain text format (.txt, .cvs, or .json) and also in parquet format (saved using pandas). The idea of this forlder is to store similar data as the one on **vector** but without the geometry making it ligther. The following variables can be found here:

- **hills_from_trimmed.csv**: Table with the final hillslope selection. 
- **links_final_sel_w_new_parents_trimmed.csv**: Table with the final selection of links and with the parents after removing the ghost links. 
- **links_ifis.gz**: Table with all the properties of the final links of the project, this is the preferred file to perform operations such as extracting rvr files or subwatersheds (pandas parquet).
- **usgs_links_upstream.json**: Contains the list of links upstream of each link that belongs to a usgs gauge. 
- **usgs_temporal_linked_w_trimmed.csv**: Has the link between the USGS gauges and the network links corrected. 
