Measure the width of a gap between cells where the gap is dark and the membranes of the cells or bright. 

![measure-width-example.png](http://dev.mri.cnrs.fr/attachments/download/2129/measure-width-example.png)
![measure-width-results-table.png](http://dev.mri.cnrs.fr/attachments/download/2127/measure-width-results-table.png)
![measure-width-summary.png](http://dev.mri.cnrs.fr/attachments/download/2128/measure-width-summary.png)

You can find the source code in git-hub here: [width_measurement_tool](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/width_measurement_tool)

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

# Usage

Open the z-stack. Press the ``r``-button rotate the image. Make sure the cells are parallel to the horizontal axis after the rotation. Make a rectangular selection around the zone containing the gap you are interested in. You can either duplicate the zone as a 2D-image or as a stack. If you use a stack and the option ``measure stack`` is selected, the gap will be detected on all z-slices. Press the ``w``-button to measure the mean width of the gap from a plot averaged over the whole length of the input-zone. Press the ``m``-button to measure the width at a given number of positions. You might need to adapt the ``tolerance``-parameter that is used for finding the maxima and the minimum of the profile-plot.

# Method

![measure-width-derivative.png](http://dev.mri.cnrs.fr/attachments/download/2133/measure-width-derivative.png)

First the profile-plot of a vertical line with either the width of the image (``w``) or a width set by the user [``m``] is created. The lowest minimum between the highest maxima is detected. The two maxima the closest around the detected minimum are found. The inflection points (the second derivative is zero) between the minimum and the surrounding maxima are detected. The width is calculated as the difference of the x-coordinates of the inflection points.

See also: 
 * [[MRI_Plot_Tool]]

# Options

![options1.png](http://dev.mri.cnrs.fr/attachments/download/2135/options1.png)

<dl>
  <dt>tolerance</dt>
  <dd>The tolerance used when searching the extrema. The tolerance is the minimum amplitude difference needed to separate two peaks.
 </dd>
  <dt>display plot</dt>
  <dd>When selected the profile plot is displayed.
  </dd>
  <dt>measure stack</dt>
  <dd>When selected the gap is measured on all z-slices, otherwise only on the current z-slice.
  </dd>
</dl>

![options2.png](http://dev.mri.cnrs.fr/attachments/download/2134/options2.png)

<dl>
  <dt>nr. of lines</dt>
  <dd> The number of lines equally distributed along the width of the image, for which the width of the gap will be measured.
  </dd>
  <dt>line width</dt>
  <dd>The width over which the profile plots are averaged.
  </dd>
</dl>