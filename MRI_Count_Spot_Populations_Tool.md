The tool detects and and counts the spots (or blobs) in an image. It has been created for the counting of bacteria colonies in in Petri-dishes. It separates the spots into two populations of different sizes and counts each population individually. It uses expectation maximisation clustering from the weka software.

<table>
<tr>
<td>
<img src ='http://dev.mri.cnrs.fr/attachments/download/2211/input_image.png'> 
</td>
<td>
<img src='http://dev.mri.cnrs.fr/attachments/download/2207/detected_spots.png'>
</td>
</tr>
<tr>
<tr>
<td>
<img src='http://dev.mri.cnrs.fr/attachments/download/2204/%20Area_Distributions.png'> 
</td>
<td>
<img src='http://dev.mri.cnrs.fr/attachments/download/2209/results_table.png'>
</td>
</tr>
</table>

# Getting Started

To install the tool save the files [Count_Spot_Populations_Tool.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/count_spot_populations_tool/Count_Spot_Populations_Tool.ijm) and [results_table-clusterer.py](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/blob/master/volker/toolsets/count_spot_populations_tool/results_table-clusterer.py) into the folder macros/toolsets of your FIJI installation.

Select the "3D_nuclei_clustering" toolset from the >> button of the ImageJ launcher.

![toolbar.png](http://dev.mri.cnrs.fr/attachments/download/2215/toolbar.png)