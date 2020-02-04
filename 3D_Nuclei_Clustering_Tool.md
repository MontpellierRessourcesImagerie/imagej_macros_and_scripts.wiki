Analyze the clustering behavior of nuclei in 3D images. The centers of the nuclei are detected. The nuclei are filtered by the presence of a signal in a different channel.  They clustered with the density based algorithm DBSCAN. The nearest neighbor distances between all nuclei and those outside and inside of the clusters are calculated.

<img src="http://dev.mri.cnrs.fr/attachments/download/2150/all-nuclei.png" width="32%">
<img src="http://dev.mri.cnrs.fr/attachments/download/2149/nuclei-above-threshold.png" width="32%">
<img src="http://dev.mri.cnrs.fr/attachments/download/2148/clusters.png" width="32%">
<img src="http://dev.mri.cnrs.fr/attachments/download/2151/results.png" width="99%">

You can download an example data-set: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.3636087.svg)](https://doi.org/10.5281/zenodo.3636087)

The source code in git-hub can be found [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/3D-nuclei-clustering).

# Getting started

You must have the [3D ImageJ Suite](https://imagejdocu.tudor.lu/plugin/stacks/3d_ij_suite/start) [1] and [FeatureJ](https://imagescience.org/meijering/software/featurej/) installed. They are available via the FIJI-update-sites ``3D ImageJ Suite`` and ``ImageScience``.

To install the tool save the three files [3D_nuclei_clustering.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/3D-nuclei-clustering/3D_nuclei_clustering.ijm), [dbscan_clustering_3D.py](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/3D-nuclei-clustering/dbscan_clustering_3D.py) and [nearest_neighbor_distances_3D.py](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/3D-nuclei-clustering/nearest_neighbor_distances_3D.py) into the folder macros/toolsets of your FIJI installation.

Select the "3D_nuclei_clustering" toolset from the >> button of the ImageJ launcher.

![3D_nuclei_clustering.png](http://dev.mri.cnrs.fr/attachments/download/2152/toolset.png)

* the first button (the one with the image) opens this help page
* the ``p``-button runs the complete analysis on the active image
* the ``b``-button runs the batch analysis on all images in a folder
---
The remaining buttons execute one of the steps of the analysis at a time. This can be helpful for finding the best option-values.
* the ``d``-button detects the nuclei in the image
* the ``f``-button filters the nuclei, so that only nuclei with an intensity above a threshold in another channel remain.
* the ``c``-button runs the cluster analysis.
* the ``n``-button calculates the nearest-neighbor distances for the active table
* the ``v``-button visualizes the nearest-neighbor connections

# Options

Right-click one of the buttons ``b``, ``d``, ``f`` or ``c`` to open the options-dialog of each analysis step. 

## Batch-analysis

## Nuclei-detection

## Filtering by signal in another channel

## Clustering

# Literature
[1] Ollion, J., Cochennec, J., Loll, F., Escudé, C., and Boudier, T. (2013). TANGO: a generic tool for high-throughput 3D image analysis for studying nuclear organization. Bioinformatics 29, 1840–1841.

