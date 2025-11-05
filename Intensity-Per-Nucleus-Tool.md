The tool segments the nuclei in the dapi or hoechst channel of the  image and measures the mean intensity per nuclei in the other channels of the image. The macro can be applied recursively to all images in a folder and its subfolders.

![the control image of the mri intensity per nucleus tool](https://github.com/user-attachments/assets/cf847f62-f52e-48ab-9e02-8af1a96b2c04) 
![the measurements of the mri intensity per nucleus tool](https://github.com/user-attachments/assets/cbb24dd2-2fc9-437a-8cef-b4505e3f1c4d)

You can find the source-code in github here: [intensity_per_nucleus_tool](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/intensity_per_nucleus_tool)

# Getting started

To install the tool save the file [intensity_per_nucleus_tool.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/intensity_per_nucleus_tool/intensity_per_nucleus_tool.ijm) into the folder macros/toolsets of your FIJI installation.

Select the "intensity_per_nucleus_tool" toolset from the >> button of the ImageJ launcher.

![toolset.png](https://github.com/user-attachments/assets/8a875eec-950e-49bf-b341-9cabf4c68419)

 * The first button on the toolset opens this help page.
 * The m-button runs the analysis on the current image.
 * The b-button runs the analysis on all the images in a given folder.

You can find example input images here:
 * [h2axrTICRRv1.zip](http://dev.mri.cnrs.fr/attachments/download/2123/h2axrTICRRv1.zip)
 * [gwlmabrp875gwlv1.zip](http://dev.mri.cnrs.fr/attachments/download/2124/gwlmabrp875gwlv1.zip)

# The input images

The input image must be a multi-channel image with at least two channels. One of the channels must contain a staining of the nuclei, while the other channels contain the signals to be measured. By default the images are expected to have the ``.nd``-file extension. A channel with the name ``hoechst`` or ``dapi`` is by default considered as the channel containing the nuclei.

# Usage

First set the features you want to measure via the ImageJ-menu ``Analyze>Set Measurements``. 

For a manual analysis, for example to test the tool, open an image and press the ``m``-button.

For a batch analysis, press the ``b``-button and select the root-folder of the directory-tree that contains your input images.

# Method

The method to detect the nuclei works in the following way:

1. The image is scaled down to a smaller size using bilinear interpolation
1. An auto-threshold is set on the image. By default the ``Huang`` method is used.
1. The image is converted to a mask and holes in the mask are filled with the ``Fill Holes`` command of ImageJ
1. A binary watershed is applied to the mask
1. The mask is scaled back to the original image size using bilinear interpolation again
1. ImageJ's ``particle analyzer`` is used to create a roi for each nucleus, to remove objects with a too small area and to remove objects touching the border of the image.

# Options

# Image analysis options

![measure_intensity_options.png](https://github.com/user-attachments/assets/4ed613a2-1d20-46df-886a-281a6bd89f7f)

* **nuclei channels** \
: A comma separated list of channel-names. These are the possible names of the channel containing the nuclei.

* **scale factor** \
: The factor by which the image is scaled down before the watershed is applied. The bigger the value the smaller the risk of getting over-segmentation from the watershed algorithm. In the same time a bigger value will provide less accurate contours of the nuclei.

* **min size** \
: The minimum area in square-micrometer of the objects that will be considered nuclei.

* **thresholding method** \
: The auto-threshold method used to create the mask for the segmentation of the nuclei.

# Batch processing options 

![batch_processing_options.png](https://github.com/user-attachments/assets/8d335d02-02e7-496c-abac-4516e1c0ca49")

* **file ext.** \
: The file extension of the input-image-files.
