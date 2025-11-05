The tools help to compare the height in the z-dimension of the signals in different channels. It calculates the heights normalized by the maximum height in a reference channel. Only places where the signal is not zero and the reference channel maximal are taken into account. You can find a synthetic example image here: [sdata03.tif](http://dev.mri.cnrs.fr/attachments/download/2166/sdata03.tif).

The source code in git-hub can be found [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/heights_of_surfaces_tool).

# Getting started

To install the tools, drag the link [heights_of_surfaces_tools.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/heights_of_surfaces_tool/heights_of_surfaces_tools.ijm) to the FIJI launcher window and save it under _macros/toolsets_ in the FIJI installation. 

Select the "heights of surfaces tools" toolset from the >> button of the ImageJ launcher.

![toolset](https://github.com/user-attachments/assets/c4d36650-ec16-4731-aa23-5a5f2fe8f521)

* the first button (the one with an image) open this help page
* the _b_-button runs the background correction on the input image
* the _c_-button creates a 2D-surface image in which the pixel values correspond to the max. z-position at a point after the image has been thresholded
* the _p_-button will display a line-profile plot of the different channels.
* the _h_-button will calculate the heights of the signals in the different channels.
* the last button (with the gear-icon) will run the batch processing on a folder containing the input images

# Options

Options are available for the the creation of the surface image the creation of plots of the heights and the batch-processing. The options dialogs can be opened by a right-click on the _c_, _p_ and gear-buttons.

![options-create-surface.png](https://github.com/user-attachments/assets/1db30527-678a-4de5-a589-b640ec3e0a28)
![options-plots.png](https://github.com/user-attachments/assets/ad447236-e4f7-4246-9de9-c7c9c91ece5a)
![options-batch.png](https://github.com/user-attachments/assets/1b5db420-0614-4b7c-98a2-33f1fa5de6fa)

* _Auto-threshold method_: The method used to automatically determine the threshold for each channel
* _Reference channel_: The channel that defines the maximal height
* _Plot_channel_: Select the channels, which will be displayed in the plot
* _File extension_: The file extension of the input image files
* _Remove background_: If selected the background correction will be used in the batch processing

# Background correction

The method tries to find background regions and calculates the mean-background intensity per z-slice. The mean value of each z-slice is subtracted from the slice.

First regions that are clearly background for all z-positions are detected in the channel. The mean intensity  per z-position, in the background regions, is measured and a 3rd degree polynomial is fit to the data, in order to smooth it. The resulting mean background intensity is subtracted for each z-position. 

![2_Airyscan%20Processing.czi-0-0_HiRes.png](https://github.com/user-attachments/assets/48a72128-ca6a-4af8-a9db-734a1ef24f7e)

# 2D-Surface creation

The image is thresholded and a new 2d-image is created, in which each pixel value represents the maximum z-position of the pixel for which the thresholded intensity is not zero.

![sdata03.tif-surface.png](https://github.com/user-attachments/assets/50f12cf2-6dfe-4889-ad77-a89995668259)
![Surface_Plot_of_sdata03.png](https://github.com/user-attachments/assets/b5bd4336-3f59-4e86-b8e1-ac96907a9606)

# Plot heights

A line is drawn on the image and a line plot is displayed. The the x-axis represents the distance from the start of the line and the y-axis the maximum height of the signal. The result for both channels is displayed in the same plot. If the image already has a line selection when the command is run, the already existing selection is used, otherwise a default selection from the upper-right corner to the lower left corner is used.

![Height_of_channels_plot.png](https://github.com/user-attachments/assets/1fc0ff9f-0283-4f29-89e4-c02df68629ad)

# Measure heights
The heights of the surfaces are reported in the results table. The columns ``Mean`` to ``Median`` report the absolute values, while the remaining columns report the values relative to the maximal height in the reference channel.

![results.png](https://github.com/user-attachments/assets/d0153041-b1da-4ebb-aa34-705160a29c46)

# Batch processing

When you run the batch-processing a first dialog will ask for the path to the folder containing the input images. All images that have the right file extension in the subtree of the input folder will be processed. A second dialog will ask for an output folder. The line plot, a control image of the 2D-surface image, the image with the measured regions as overlays (par default not displayed but accessible via the Overlay-menu in ImageJ) and the final results-table, containing the measurements of all images will be saved into this folder.

# Version history

**28.02.2020** [First version](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/fcf6ed0d39dd2ad6961e42c29161611f73b7141c/volker/toolsets/heights_of_surfaces_tool/heights_of_surfaces_tools.ijm)

# Publications using the tool

1. Fatima EL ALAOUI BELGHITI, 2023. [Mechanisms of membrane organization and remodeling by septins and F -BAR domain](https://theses.hal.science/tel-04974946v1/file/VERSION%20FINALE.pdf). University of Montpellier, Montpellier.

1. El Alaoui, F., Casuso, I., Sanchez-Fuentes, D., Arpin-Andre, C., Rathar, R., **Baecker, V.**, Castro, A., Lorca, T., Viaud, J., Vassilopoulos, S., Carretero-Genevrier, A., Picas, L., 2022. [Structural organization and dynamics of FCHo2 docking on membranes](https://elifesciences.org/articles/73156). eLife 11, e73156. https://doi.org/10.7554/eLife.73156

1. Sansen, T., Sanchez-Fuentes, D., Rathar, R., Colom-Diego, A., El Alaoui, F., Viaud, J., Macchione, M., **de Rossi, S.**, Matile, S., Gaudin, R.,  **Bäcker, V.**, Carretero-Genevrier, A. and Picas L. (2020). [Mapping Cell Membrane Organization and Dynamics Using Soft Nanoimprint Lithography](https://pubs.acs.org/doi/10.1021/acsami.0c05432). ACS Appl. Mater. Interfaces acsami.0c05432.