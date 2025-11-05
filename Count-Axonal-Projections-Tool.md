Count the number of axonal projections that cross a given line. The tool detects and counts the maxima along a line-selection, for example a segmented line.

<table>
<tr>
<td>
<img src='https://github.com/user-attachments/assets/136d151d-dfdb-44ce-8b03-dad83e8463d0'>
</td>
<td>
<img src='https://github.com/user-attachments/assets/14af98c5-7736-424e-ac29-02247340135f'>
</td>
</tr>
<tr>
<td>
<img src='https://github.com/user-attachments/assets/14b0df29-44f7-495e-a611-94609a69d5fa'>
</td>
</tr>
</table>

# Getting started

To install the tool save the file [count_axonal_projections.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/count_axonal_projections/count_axonal_projections.ijm) into the folder macros/toolsets of your FIJI installation.

Select the "Count_Axonal_Projections_Tool" toolset from the >> button of the ImageJ launcher.

![toolbar.png](https://github.com/user-attachments/assets/4b284377-e01d-4432-aa9c-bbd29966ff12)

 * the first button opens this help page
 * the *c*-button runs the tool on the active image, which must have a line-selection

# Usage

Draw a line-selection (for example a segmented line) on the image and press the *c*-button. You can change the width of the line selection (double-click on the line-selection tool-button), before running the tool. If the line-width is smaller than 2, the tool will use a line width of 2.

# Options

![prj-options.png](https://github.com/user-attachments/assets/e78a365a-fbee-4e41-a0f3-e7c716c8c843)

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
