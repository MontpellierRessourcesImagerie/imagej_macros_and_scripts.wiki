Measure the width of a gap between cells where the gap is dark and the membranes of the cells or bright. 

![measure-width-example.png](http://dev.mri.cnrs.fr/attachments/download/2129/measure-width-example.png)
![measure-width-results-table.png](http://dev.mri.cnrs.fr/attachments/download/2127/measure-width-results-table.png)
![measure-width-summary.png](http://dev.mri.cnrs.fr/attachments/download/2128/measure-width-summary.png)

You can find the source code in git-hub here: [width_measurement_tool](https://github.com/MontpellierRessourcesImagerie
/imagej_macros_and_scripts/tree/master/volker/toolsets/width_measurement_tool)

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