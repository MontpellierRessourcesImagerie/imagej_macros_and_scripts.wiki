Measure the width of a gap between cells where the gap is dark and the membranes of the cells or bright. 

![measure-width-example.png](http://dev.mri.cnrs.fr/attachments/download/2129/measure-width-example.png)
![measure-width-results-table.png](http://dev.mri.cnrs.fr/attachments/download/2127/measure-width-results-table.png)
![measure-width-summary.png](http://dev.mri.cnrs.fr/attachments/download/2128/measure-width-summary.png)

You can find the source code in git-hub here: [width_measurement_tool](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/width_measurement_tool)

# Getting Started

To install the tool save the file [width_measurement_tool.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/width_measurement_tool/width_measurement_tool.ijm) under macros/toolsets in your FIJI installation.

Select the width_measurement_tool toolset from the >> button of the ImageJ launcher.

![measure-width-toolset.png](http://dev.mri.cnrs.fr/attachments/download/2126/measure-width-toolset.png)

* The first button on the toolset opens this help page.
* the ``r``-button rotates the image to align the major axis with the x-axis
* the ``w``-button measures the average width of a gap
* the ``m``-button measures the with of a gap at a give number of positions

You can find an input image here:
 * [measure-width-input-stack.tif](http://dev.mri.cnrs.fr/attachments/download/2131/measure-width-input-stack.tif)
 * Use a tolerance value of 3000 for the example input image

# Usage

Open the z-stack. Press the ``r``-button rotate the image. Make sure the cells are parallel to the horizontal axis after the rotation. Make a rectangular selection around the zone containing the gap you are interested in. You can either duplicate the zone as a 2D-image or as a stack. If you use a stack and the option ``measure stack`` is selected, the gap will be detected on all z-slices. Press the ``w``-button to measure the mean width of the gap from a plot averaged over the whole length of the input-zone. Press the ``m``-button to measure the width at a given number of positions. You might need to adapt the ``tolerance``-parameter that is used for finding the maxima and the minimum of the profile-plot.

# Method


