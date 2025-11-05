The tool measures the areal number density of comets in cells.

![comets](https://github.com/user-attachments/assets/cfa0995f-602a-462f-a57e-8455e34c12a6)

![comets_table](https://github.com/user-attachments/assets/2a9acbdb-eaa1-48ac-ad7b-f8e3690c0939)

You can find the tool's source code [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/analyze_comets_tool).

# Getting started

To install the tool save the file [analyze_comets_tool.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/analyze_comets_tool/analyze_comets_tool.ijm) under macros/toolsets in your FIJI installation.

Select the analyze_comets_tool toolset from the >> button of the ImageJ launcher. You need to have [FeatureJ](https://imagescience.org/meijering/software/featurej/) installed.

![comets_toolset.png](https://github.com/user-attachments/assets/32af0914-f18d-4b2b-b09a-81660dd2e85e)

   * The first button on the toolset opens this help page.
   * The a-button runs the analysis on the current image.
   * The b-button runs the analysis on all the images in a given folder.

# Method

The comets are segmented and the binary mask is skeletonized. The end-points of the skeleton are marked and the number of end-points divided by two is given as an estimation of the number of comets.

# Options (analyze image)

Right-click on the *a*-button to open the options-dialog.

![comets_options.png](https://github.com/user-attachments/assets/462146a7-7ca9-4d54-91ef-ad8cef492e08)

## Stack layout

<dl>
<dt>red channel</dt>
<dd>The number of the channel in which the cells are stained.</dd>

<dt>comet channel</dt>
<dd>The number of channel containing the comets.</dd>

<dt>nuclei channel</dt>
<dd>The number of channel containing the nuclei.</dd>

<dt>z-slice</dt>
<dd>The number of the z-slice that will be used for the analysis.</dd>
</dl>

## Cell segmentation

<dl>
<dt>min size</dt>
<dd>Smaller objects will not be considered cells and will be removed from the analysis.</dd>

<dt>min. intensity red</dt>
<dd>Cells with a smaller mean intensity (in the nucleus area) will be removed.</dd>

<dt>thresholding method cytoplasm</dt>
<dd>The auto-thresholding method used for the segmentation of the cells (the cytoplasm).</dd>
</dl>

## Comet segmentation

<dl>
<dt>min. size comets</dt>
<dd>Smaller objects will not be considered comets and will be removed from the analysis.</dd>

<dt>max. circularity comets</dt>
<dd>Objects more circular will not be considered comets and will be removed from the analysis.</dd>

<dt>thresholding method comets</dt>
<dd>The auto-thresholding method used for the segmentation of the comets.</dd>

<dt>number of dilates</dt>
<dd>After segmentation and before skeletonization a number of dilate operations is executed, followed by a number of erode operations.</dd>

<dt>number of erodes</dt>
<dd>After segmentation and before skeletonization a number of dilate operations is executed, followed by a number of erode operations.</dd>
</dl>

# Options (batch analysis)

![batch_options.png](https://github.com/user-attachments/assets/56d179d9-850d-45b4-b721-87369e3c5137)

<dl>
<dt>file ext.</dt>
<dd>The file-extension of the input images.</dd>
<dl>