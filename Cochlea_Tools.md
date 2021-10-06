
Measure the area of the cochlea, the dead cells, the dead cells inside the cochlea and the length of the cochlea.

The source code in github can be found [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/cochlea_tools).

# Getting Started

You need to have the [MorpholibJ](https://github.com/ijpb/MorphoLibJ) plugin installed.

To install the tool save the file [cochlea_tools.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/cochlea_tools/cochlea_tools.ijm) into the folder ``macros/toolsets`` of your FIJI installation.

Select the "cochlea_tools" toolset from the >> button of the ImageJ launcher.

![cochlea_toolset.png](https://dev.mri.cnrs.fr/attachments/download/2469/cochlea_toolset.png)

<dl>
<dt>Cochlea tools help (f4)</dt><dd>Open this help page.</dd>
<dt>Measure Area of dead cells (f5)</dt><dd>Threshold the dead cells channel to measure the area of dead cells relative to the image area.</dd>
<dt>Measure area of cochlea (f6)</dt><dd>Threshold the cochlea channel to measure the area of cochlea relative to the image area.</dd>
<dt>Measure length of cochlea (f7)</dt><dd>Measure the length of the cochlea in the first slice of the image.</dd>
<dt>Measure area of dead cells in cochlea (f8)</dt><dd>Calculate and measure the intersection between dead cells and the cochlea.</dd>
<dt>Analyze image (f9)</dt><dd>Run all the before mentioned steps on the image.</dd>
<dt>Batch analyze images (f10)</dt><dd>Run all the before mentioned steps on all tif files in a folder. Save the images with the overlay and a file containing the measures. </dd>
</dl>

# Usage

A right click on one of the buttons opens the options dialog. The options dialog allows to specify which channels contain the cochlea and the dead cells, to change the thresholding methods used, to modify what is considered as part of the cochlea and how much to smooth the length calculation.

You can use the buttons from left to right to run the consecutive steps, or you can use the ``a``-button to run all steps automatically.
You can also use the ``b``-button to run all steps on all images inside a folder. 

# Options

Right-click on any of the buttons to open the options-dialog.

![cochlea_options.png](https://dev.mri.cnrs.fr/attachments/download/2468/cochlea_options.png)

<dl>
<dt>dead cells channel</dt><dd>The channel containing the dead cells</dd>
<dt>dead cells thresholding method:</dt><dd>The thresolding method used to find the dead cells.</dd>
<dt>cochlea channel:</dt><dd>The channel containing the cochlea.</dd>
<dt>cochlea thresholding method:</dt><dd>The thresolding method used to find the cochlea.</dd>
<dt>close count:</dt><dd>Amount of smoothing of the cochlea found, increase this parameter if some parts that should be connected are separated.</dd>
<dt>cochlea size threshold:</dt><dd>The minimal area that must be detected so that the selection is considered part of the cochlea, increase this parameter if unwanted elements are considered as part of the cochlea or reduce it if small parts of the cochlea are left out.</dd>
<dt>interpolation length:</dt><dd>The amount of smoothing done on the cochlea length measurement.</dd>
</dl>

# Notes
* Output of the batch will be written into a ``output``-folder.
* Measures obtained with the batch will be saved in ``output/Batch Cochlea Results.csv``
* It's possible to make a selection to reduce the area of the analysis.