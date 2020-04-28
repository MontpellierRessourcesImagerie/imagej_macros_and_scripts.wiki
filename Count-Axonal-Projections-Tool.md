Count the number of axonal projections that cross a given line. The tool detects and counts the maxima along a line-selection, for example a segmented line.

<table>
<tr>
<td>
<img src='http://dev.mri.cnrs.fr/attachments/download/2219/projections.png'>
</td>
<td>
<img src='http://dev.mri.cnrs.fr/attachments/download/2218/synthetic02.png'>
</td>
</tr>
<tr>
<td>
<img src='http://dev.mri.cnrs.fr/attachments/download/2221/results_table.png'>
</td>
</tr>
</table>

# Getting started

To install the tool save the file [count_axonal_projections.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/count_axonal_projections/count_axonal_projections.ijm) into the folder macros/toolsets of your FIJI installation.

Select the "Count_Axonal_Projections_Tool" toolset from the >> button of the ImageJ launcher.

![toolbar.png](http://dev.mri.cnrs.fr/attachments/download/2216/prj-toolbar.png)

 * the first button opens this help page
 * the *c*-button runs the tool on the active image, which must have a line-selection

# Usage

Draw a line-selection (for example a segmented line) on the image and press the *c*-button. You can change the width of the line selection (double-click on the line-selection tool-button), before running the tool. If the line-width is smaller than 2, the tool will use a line width of 2.

# Options

![prj-options.png](http://dev.mri.cnrs.fr/attachments/download/2217/prj-options.png)

<dl>
<dt>auto detect threshold</dt>
<dd>if selected the mean value in the selection is used as a global threshold for the maxima</dd>
<dt>threshold</dt>
<dd>if auto detect threshold is not selected, this threshold value is used
<dt>auto detect tolerance</dt>
<dd>if selected half of the standard deviation is used as tolerance value for the maximum detection</dd>
<dt>tolerance</dt>
<dd>if auto detect tolerance is not selected, this tolerance value is used</dd>
</dl>
