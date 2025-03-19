The tool detects spots and measures the nearest neighbour distances between the spots in the image.

![image](https://github.com/user-attachments/assets/6d2d8c3d-1366-4328-9137-c01aaa4d445d)
![image](https://github.com/user-attachments/assets/7918f358-b7a5-42b5-9b18-81f35fb84f00)
![image](https://github.com/user-attachments/assets/5fdb1d8b-094c-47aa-8cb9-122dd235ffed)

You can download an example image here: [spots.tif](http://dev.mri.cnrs.fr/attachments/download/2448/spots.tif)

The source code in git-hub can be found [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/spot_distances_tool).

# Getting started

You must have [FeatureJ](https://imagescience.org/meijering/software/featurej/) installed.

To install the tool save the two files [find_nearest_neighbors.py](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/spot_distances_tool/find_nearest_neighbors.py) and [spot_distances_tool.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/spot_distances_tool/spot_distances_tool.ijm) into the folder ``macros/toolsets`` of your FIJI installation.

Select the "spot_distances_tool" toolset from the >> button of the ImageJ launcher.

![toolbar.png](http://dev.mri.cnrs.fr/attachments/download/2444/toolbar.png)

 * the first button (the one with the image) opens this help page
 * the ``a``-button runs the analysis on the active image
 * the ``b``-button runs a batch-analysis on a folder containing the input images

# Method

Spots are detected, using a ``LoG``-filter (``FeatureJ Laplacian``) with a sigma calculated from the mean radius ``r`` of the spots provided by the user: &sigma; = r / sqrt(2). ImageJ's ``Find Maxima`` command is used to detect the spots as the minima in the image resulting from the ``LoG``-filter. A python (jython) script is used to calculate the nearest neighbour distances.

# Options

Right click on the ``a``-button to open the options-dialog.

![options.png](http://dev.mri.cnrs.fr/attachments/download/2443/options.png)

 <dl>
 <dt>spots channel</dt><dd>the channel containing the spots</dd>
 <dt>spots z-slice</dt><dd>the z-slice containing the spots</dd>
 <dt>av. spot radius</dt><dd>the average radius of the spots will be used to calculate the sigma for the LoG-filter</dd>
 <dt>proeminence<dt><dd>the noise tolerance for the <a href='https://imagej.nih.gov/ij/docs/guide/146-29.html#toc-Subsection-29.4'>Find Maxima</a>-command.</dd>
 <dt>correct manually</dt><dd>if selected the execution is paused after the spot detection step and the user can manually correct the spots</dd>
 </dl>

Right click on the ``b``-button to open the batch-options-dialog.

![batch-options.png](http://dev.mri.cnrs.fr/attachments/download/2442/batch-options.png)

<dl>
<dt>image-file-extension</dt><dd>the file extension of the image-files (tif, czi, ...)</dd>
</dl>


