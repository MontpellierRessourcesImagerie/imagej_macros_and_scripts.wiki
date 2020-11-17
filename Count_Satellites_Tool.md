The tool detects and counts the neurons and the neurons with satellite cells. The first channel is supposed to contain a staining of the neurons and the second channel a staining of all nuclei (neurons and satellite cells).

![TNE%20P60%20%20Medial%20A%20Cortex%20Frontal%2050x0.67%2020x%20NeuN%20Dapi-2.png](http://dev.mri.cnrs.fr/attachments/download/2305/TNE%20P60%20%20Medial%20A%20Cortex%20Frontal%2050x0.67%2020x%20NeuN%20Dapi-2.png)
<img src='http://dev.mri.cnrs.fr/attachments/download/2299/sel_TNE%20P60%20%20Medial%20A%20Cortex%20Frontal%2050x0.67%2020x%20NeuN%20Dapi-1_2020-11-17T17-29-30.474.png' height=396/>
![results.png](http://dev.mri.cnrs.fr/attachments/download/2303/results.png)
![measurements.png](http://dev.mri.cnrs.fr/attachments/download/2302/measurements.png)

# Getting started

You must have the plugins [3D ImageJ Suite](https://imagejdocu.tudor.lu/plugin/stacks/3d_ij_suite/start) [1] and [MorphoLibJ](https://imagej.net/MorphoLibJ.html) [2] installed. They are available via the FIJI-update-sites ``3D ImageJ Suite`` and ``IJPB-plugins``.

To install the tool save the file [count_satellites_tool.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/count_satellites_tool/count_satellites_tool.ijm) into the folder macros/toolsets of your FIJI installation.

Select the "count_satellites_tool" toolset from the >> button of the ImageJ launcher.

![toolset.png](http://dev.mri.cnrs.fr/attachments/download/2301/toolset.png)

* the first button (the one with the image) opens this help page
* the ``c``-button counts the satellites on the current image

# Method

Both channels are pre-processed. A blurred version of the image is subtracted from the original image and a Gaussian-Blur-filter with a small radius is applied to the result. The nuclei-channel is thresholded using the ``Triangle``-auto-thresholding. A 2d watershed and a 3D-watershed are applied to the mask to separate touching nuclei. The result is eroded (3D) and the nuclei are detected with the help of the ``3D Objects Counter``. The neuron-image is thresholded using the ``Triangle``-auto-thresholding method. Nuclei are labelled as belonging to neurons if the resulting mask is bigger than zero at the center of the nuclei and as possible satellites if the mask is zero. The minimal distances between the centers of the neurons and the possible satellites are calculated. Each possible satellite that is closer than a given distance to a nucleus is counted as an actual satellite cell.

# Literature

[1] Ollion, J., Cochennec, J., Loll, F., Escudé, C., and Boudier, T. (2013). TANGO: a generic tool for high-throughput 3D image analysis for studying nuclear organization. Bioinformatics 29, 1840–1841.

[2] Legland, D.; Arganda-Carreras, I. & Andrey, P. (2016), "MorphoLibJ: integrated library and plugins for mathematical morphology with ImageJ", Bioinformatics (Oxford Univ Press) 32(22): 3532-3534, PMID 27412086, doi:10.1093/bioinformatics/btw413 (on Google Scholar).