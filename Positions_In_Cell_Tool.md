Measure the distance of the accumulation of the molecule in the green channel to the centre of the cell and to the centres of the nuclei. The input image is a z-stack that has the nuclei stained in one channel and the molecule of interest in another channel. The tool finds the central slice of the central cell. It assumes the central slice to be the one on which the surface of the nuclei is maximal, without considering slices at the top or button.

![slicers](http://dev.mri.cnrs.fr/attachments/download/2069/slicers-small.png)
![result_image.png](http://dev.mri.cnrs.fr/attachments/download/2067/result_image.png)

The source code in git-hub can be found [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/blob/master/volker/toolsets/positions_in_cell_tool/positions_in_cell_tool.ijm).

# Getting started

To install the tool save the file [positions_in_cell_tool.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/positions_in_cell_tool/positions_in_cell_tool.ijm) into the folder ```macros/toolsets``` of your FIJI installation and restart FIJI.

Select the "positions_in_cell_tool" toolset from the >> button of the ImageJ launcher.

![toolset.png](http://dev.mri.cnrs.fr/attachments/download/2070/toolset.png)

* The first button (the one with the image) opens this help page
* The **m**-button runs the measurements on the current image
* The **b**-button runs the measurements in batch mode on all images in a folder

# Options

![options-measure.png](http://dev.mri.cnrs.fr/attachments/download/2072/options-measure.png)

* **nuclei channel** - The number of the channel containing the image of the nuclei
* **signal channel** - The number of the channel containing the staining of interest
* **min. area cell** - Objects smaller than the min. area are suppressed when the cell is detected
* **min. area nuclei** - Objects smaller than the min. area are suppressed when the nuclei are detected
* **min. area signal** - Objects smaller than the min. area are suppressed when the accumulation of the molecule is detected
* **title of table** - The title of the table to which the measurements will be written.

![options_batch.png](http://dev.mri.cnrs.fr/attachments/download/2071/options_batch.png)

* **file extension** - The file-extension of the input files
* **output folder** - The name of the folder into which the control-images will be written

# Results

A results table with the measurements is written into the input folder. 

![results_table.png](http://dev.mri.cnrs.fr/attachments/download/2073/results_table.png)

The column positive contains a one if an accumulation of the molecule of interest is present in the image and a 0 otherwise. The distances are measured from the centre of the accumulation to the centre of the cell or the nuclei.