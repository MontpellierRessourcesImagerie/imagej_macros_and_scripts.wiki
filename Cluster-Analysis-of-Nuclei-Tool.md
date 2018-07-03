Analyze the clustering behavior of nuclei in DAPI stained images. The nuclei are detected as the maxima in the image. Using a threshold intensity value, maxima below the threshold are eliminated. The resulting points are clustered using the DBSCAN algorithm. The nearest neighbor distances between all nuclei, and those outside and inside of the clusters are calculated.
You can download an example data-set: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.1304211.svg)](https://doi.org/10.5281/zenodo.1304211)

The source code in git-hub can be found [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/cluster_analysis_of_nuclei).

# Getting started

To install the tool save the three files [cluster_analysis_of_nuclei_tool.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/cluster_analysis_of_nuclei/cluster_analysis_of_nuclei_tool.ijm), [dbscan_clustering.py](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/cluster_analysis_of_nuclei/dbscan_clustering.py) and [find_nearest_neighbors.py](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/cluster_analysis_of_nuclei/find_nearest_neighbors.py) into the folder macros/toolsets of your FIJI installation and restart FIJI.

Select the "Cluster Analysis of Nuclei Tool" toolset from the >> button of the ImageJ launcher.

![cluster_nuclei_toolbar.png](http://dev.mri.cnrs.fr/attachments/download/1967/cluster_nuclei_toolbar.png)

* the first button (the one with the image) opens this help page
* the **c** button runs the cluster analysis on the current image
* the **n** button creates a selection that shows the nearest neighbor relations between the points of a point roi
* the **sa** button can be used to select all nuclei after a cluster analysis has been run using the **c**-button.
* the **su** button can be used to select the unclustered nuclei after a cluster analysis has been run using the **c**-button.
* the **sc** button can be used to select the clustered nuclei after a cluster analysis has been run using the **c**-button.
* the **r** button runs the batch cluster analysis on a folder containing the input images.