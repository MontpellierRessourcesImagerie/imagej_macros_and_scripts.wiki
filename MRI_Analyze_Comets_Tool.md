The tool estimates the number of comets per cell. 

![comets](http://dev.mri.cnrs.fr/attachments/download/2231/comets.png)
![comets_table](http://dev.mri.cnrs.fr/attachments/download/2232/comets_table.png)

# Getting started

To install the tool save the file [analyze_comets_tool.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/analyze_comets_tool/analyze_comets_tool.ijm) under macros/toolsets in your FIJI installation.

Select the analyze_comets_tool toolset from the >> button of the ImageJ launcher.

![comets_toolset.png](http://dev.mri.cnrs.fr/attachments/download/2233/comets_toolset.png)

   * The first button on the toolset opens this help page.
   * The a-button runs the analysis on the current image.
   * The b-button runs the analysis on all the images in a given folder.


# Options

![comets_options.png](http://dev.mri.cnrs.fr/attachments/download/2235/comets_options.png)

## Cell Segmentation
<dl>
<dt>comets channel</dt>
<dd>The number of the channel containing the comets.</dd>

<dt>other channel</dt>
<dd>The number of another channel in which the cells are stained. If none use the same number as for the comets channel.</dd>

<dt>sigma Gaussian blur for cell detection</dt>
<dd>The sigma of the Gaussian blur filter used for the cell segmentation. If cell are not separated, try a smaller value.</dd>

<dt>thresholding method for cells</dt>
<dd>The auto-thresholding method used for the segmentation of the cells.</dd>

<dt>proeminence for maxima detection</dt>
<dd>The proeminence of the maxima for the seeded watershed.</dd>

</dl>

## Border Correction
<dl>
<dt>delta x for border direction</dt>
<dd>The distance betwwen points used to calculate the perpendicular direction for the border points.<dd>

<dt>radius for border correction</dt>
<dd>The radius around the border points in which the minima a searched to correct the border.<dd>

<dt>line width for profile<dt>
<dd>The width over which the profile plot is averaged when searching for the minima to correct the border.</dd>

<dt>min. tolerance minima detection</dt>
<dd>The tolerance used when detecting the minima in the profile</dd>
</dl>

## Comets Segmentation
<dl>
<dt>min. size comets</dt>
<dd>The minimum area for a particle to be considered a comet.</dd>
<dt>thresholding method for comets</dt>
<dd>The auto-thresholding method used for the segmentation of the comets.</dd>
</dl>