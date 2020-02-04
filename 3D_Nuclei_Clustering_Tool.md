Analyze the clustering behavior of nuclei in 3D images. The centers of the nuclei are detected. The nuclei are filtered by the presence of a signal in a different channel.  They clustered with the density based algorithm DBSCAN. The nearest neighbor distances between all nuclei and those outside and inside of the clusters are calculated.

<img src="http://dev.mri.cnrs.fr/attachments/download/2150/all-nuclei.png" width="32%">
<img src="http://dev.mri.cnrs.fr/attachments/download/2149/nuclei-above-threshold.png" width="32%">
<img src="http://dev.mri.cnrs.fr/attachments/download/2148/clusters.png" width="32%">
<img src="http://dev.mri.cnrs.fr/attachments/download/2151/results.png" width="99%">

You can download an example data-set: 

The source code in git-hub can be found [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/3D-nuclei-clustering).