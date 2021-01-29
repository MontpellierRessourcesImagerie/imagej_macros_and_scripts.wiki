The tool measures the mean distance between the minima in the profile plot.

 ![image.png](http://dev.mri.cnrs.fr/attachments/download/2223/image.png)  ![plot.png](http://dev.mri.cnrs.fr/attachments/download/2224/plot.png) 
![results.png](http://dev.mri.cnrs.fr/attachments/download/2226/results.png)

# Getting Started

To install the tool save the file [Distance_Between_Minima_Tool.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/distance_between_minima_tool/Distance_Between_Minima_Tool.ijm) under macros/toolsets in your FIJI installation.

Select the Distance_Between_Minima_Tool from the >> button of the ImageJ launcher.

![toolset](http://dev.mri.cnrs.fr/attachments/download/2225/toolset.png)

# Usage

Make a line-selection on the image covering a repetitive structure. Set the line-width of the line selection to cover the width of the structure of interest to smooth the plot. Right-click on the tool-button and adjust the tolerance-option to ignore small local minima. Press the tool-button to measure the mean distance between the minima.

# Options

![options.png](http://dev.mri.cnrs.fr/attachments/download/2222/options.png)

 * **tolerance** - the minimum difference needed to separate two minima
 * **remove edge minima** - if checked minima at the beginning and the end of the selection are excluded
 * **show plot** - if checked the profile plot with the detected minima is shown

# Publications using the tool

Souidi, M., Sleiman, Y., Acimovic, I., Pribyl, J., Charrabi, A., Baecker, V., Scheuermann, V., Pesl, M., Jelinkova, S., Skladal, P., et al. (2021). [Oxygen Is an Ambivalent Factor for the Differentiation of Human Pluripotent Stem Cells in Cardiac 2D Monolayer and 3D Cardiac Spheroids](https://www.mdpi.com/1422-0067/22/2/662/htm). IJMS 22, 662.