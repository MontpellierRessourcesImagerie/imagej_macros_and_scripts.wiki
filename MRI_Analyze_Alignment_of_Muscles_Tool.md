The tool uses the [Directionality plugin](https://imagej.net/Directionality) to measure the main direction of the structures in the image and the dispersion. It is used in this context to analyze to which degree the muscles in the image are vertically aligned. The tool allows to run the Directionality plugin in batch-mode on a series of images. The direction-histograms and the measurements are exported as csv-files.

![example_of_results.png](http://dev.mri.cnrs.fr/attachments/download/2178/example_of_results.png)

# Getting started
To install the tool save the files [analyze_alignment_of_muscles_tool_.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/analyze_alignment_of_muscles/analyze_alignment_of_muscles_tool_.ijm) and [analyze_alignment_of_muscles_tool_.py](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/analyze_alignment_of_muscles/analyze_alignment_of_muscles_tool_.py) into the folder macros/toolsets of your FIJI installation.

Select the "analyze_alignment_of_muscles_tool" toolset from the >> button of the ImageJ launcher.

![toolset.png](http://dev.mri.cnrs.fr/attachments/download/2183/toolbar.png)