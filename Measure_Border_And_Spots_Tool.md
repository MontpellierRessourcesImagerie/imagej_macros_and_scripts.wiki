The tool counts the number of spots (foci) per nucleus and measures the intensity, form, size and position of the spots. It also optionally measures the intensity in the membrane of the nucleus. 

![output.png](http://dev.mri.cnrs.fr/attachments/download/2415/output.png)
![measurements.png](http://dev.mri.cnrs.fr/attachments/download/2411/measurements.png)

You can download some example images here:
[example_images.zip](http://dev.mri.cnrs.fr/attachments/download/2418/example_images.zip)

# Getting started

To install the tool save the file [measure_border_and_spots_tool.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/measure_border_and_spots_tool/measure_border_and_spots_tool.ijm) into the folder macros/toolsets of your FIJI installation.

Select the "measure_border_and_spots_tool.ijm" toolset from the >> button of the ImageJ launcher.

![toolbar.png](http://dev.mri.cnrs.fr/attachments/download/2414/toolbar.png)

* the first button opens the help page
* the ``a``-button runs the analysis on the current image
* the ``b``-button runs a batch-analysis on the images in a folder

# Usage

The tool expects separate files representing the different channels. The files must be in the same folder and have the same name except for the part of the name that represents the channel. For example:

![files.png](http://dev.mri.cnrs.fr/attachments/download/2416/files.png)

Open the nuclei-channel file and press the ``a``-button to run the analysis on the opened file. Modify the parameters (right-click on the ``a``-button) if necessary. Right-click on the ``b``-button to set the file-extension of your input files, then press the ``b``-button to run the batch-analysis. Select the folder containing the input images. The result-measurements and control-images will be written into a sub-folder ``out`` of the input-folder.

# Method

## Nuclei segmentation

A difference-of-Gaussian (DoG) filter is applied to the nuclei channel and an auto-threshold is applied. Holes in the resulting mask are filled with the ``Fill Holes`` command. Small objects are eliminated using the ``particle analyzer``.

## Membrane selection

The nuclei borders are transformed into band-selections using the ``Enlarge`` and ``Make Band...`` commands.

## Spot segmentation

The background is subtracted either using the ``Rolling ball``-method or by subtracting a blurred version of the image. An auto-threshold is applied and small objects are eliminated. A seeded watershed can optionally be applied to separate touching spots. 

## Distances of spots to the nucleus border

The ``Exact Euclidean Distance Transform (3D)`` command is used on the nuclei-channel. The pixel value in the EDT-image at the center of the spot is the distance of the spot to the border of the nucleus.

# Options

Right-click the ``a``-button to open the options dialog:

![options2.png](http://dev.mri.cnrs.fr/attachments/download/2417/options2.png)

<dl>
<dt>nuclei channel</dt><dd>The name of the nuclei-channel (must be part of the filename)</dd>
<dt>min. sigma dog</dt><dd>The smaller sigma-value for the Difference-of-Gaussians-Filter</dd>
<dt>max. sigma dog</dt><dd>The bigger sigma-value for the Difference-of-Gaussians-Filter</dd>
<dt>nuclei auto-thresholding method</dt><dd>The auto-thresholding method used for the nuclei segmentation</dd>
<dt>min. area nucleus</dt><dd>Objects with a smaller area are eliminated</dd>

<dt>border channel</dt><dd>The name of the channel in which the nuclei-border intensities are measured</dd>
<dt>measure border</dt><dd>When selected the intensity in the nuclei borders are measured</dd>
<dt>border radius</dt><dd>The radius of the band that will be created around the nuclei contours</dd>

<dt>spots channel</dt><dd>The name of the channel in which the spots (foci) are measured</dd>
<dt>min. spot area</dt><dd>Objects with a smaller area are eliminated</dd>
<dt>use rolling ball</dt><dd>If selected rolling-ball background correction is used, otherwise a blurred version is subtracted from the image</dd>
<dt>rolling-ball radius</dt><dd>The radius of the rolling ball (radius of the smallest feature that shall remain in the image)</dd>
<dt>sigma gaussian filter><dd>The sigma of the Gaussian-filter for the image that will be subtracted from the input image</dd>
<dt>foci auto-thresholding method</dt><dd>The auto-thresholding method used for the segmentation of the spots (foci)</dd>
<dt>do seeded watershed</dt><dd>If selected a seeded watershed is applied to separate touching spots</dd>
<dt>proeminence of max.</dt><dd>Tolerance for the maxima that will be detected as seed points for the watershed</dd>
<dt>threshold 1</dt><dd>Lower area-threshold for the spot groups. Spots will be reported in three groups: below t1, between t1 and t2 and above t2.</dd>
<dt>threshold 2</dt><dd>Upper area-threshold for the spot groups. Spots will be reported in three groups: below t1, between t1 and t2 and above t2.</dd>
<dt>name of table<dt><dd>The name of the table in which the global results are reported</dd>
</dl>