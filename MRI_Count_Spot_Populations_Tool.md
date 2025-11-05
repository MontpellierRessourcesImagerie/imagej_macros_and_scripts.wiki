The tool detects and and counts the spots (or blobs) in an image. It has been created for the counting of bacteria colonies in in Petri-dishes. It separates the spots into two populations and counts each population individually. The populations are separated by the area of the spots. The tool uses expectation maximisation clustering [1] from the weka software [2].

<table>
<tr>
<td>
<img src ='https://github.com/user-attachments/assets/bc597a99-4bbe-472c-b21b-e980f8ff1c56'> 
</td>
<td>
<img src='https://github.com/user-attachments/assets/b855aea4-91ff-4505-9469-664beddad1c6'>
</td>
</tr>
<tr>
<tr>
<td>
<img src='https://github.com/user-attachments/assets/79224978-c8fd-424c-a158-84bb55c96c9f'> 
</td>
<td>
<img src='https://github.com/user-attachments/assets/5dce451a-0eef-478b-b063-ffed9e698be6'>
'>
</td>
</tr>
</table>

# Getting Started

To install the tool save the files [Count_Spot_Populations_Tool.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/count_spot_populations_tool/Count_Spot_Populations_Tool.ijm) and [results_table-clusterer.py](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/blob/master/volker/toolsets/count_spot_populations_tool/results_table-clusterer.py) into the folder macros/toolsets of your FIJI installation.

Select the "3D_nuclei_clustering" toolset from the >> button of the ImageJ launcher.

![toolbar.png](https://github.com/user-attachments/assets/1289106f-09a5-40dc-ae96-d3cc86331174)

 * the first button opens this help page
 * the *c*-button starts counting and clustering of the spots on the active image
 * the *d*-button runs a DoG-filter on the active image
 * the *r*-button runs the clustering by area on a results table
 * the *p*-button plots a histogram and the distributions of the spot areas
 * the *e*-button opens an extras menu, from which example images can be downloaded

# Usage

## Complete analysis

Open an input image. The tool will detect dark spots on a bright background. If necessary invert the contrast of the image (Edit>Invert) before running the tool. Set the options for the detection of the Petri-dish and the spots (see below). Make sure that ``Area`` is selected in ``Analyze>Set Measurements...``. Press the c-button to run the analysis.

## Running the analysis on a results table

The clustering can also be run on a results table, using the *r*-button. The results table must contain the column ``Area``. The plotting of the area-histogram and distributions with the *p*-button is also possible in this case.

# Options

## Count spot populations

Right-click on the *c*-button to open the options dialog.

![count_options.png](https://github.com/user-attachments/assets/8463be5a-7b2a-43a5-8345-58a6ec894a7d)

 <dl>
<dt>Petri-dish margin</dt>
<dd> Allows to exclude a smaller or bigger part that corresponds to the border of the Petri-dish. Set to zero to use the whole Petri-dish or the whole image</dd>
<dt>threshold method</dt>
<dd> The auto-thresholding method used for the spot-segmentation.</dd>
<dt>min. circularity</dt>
<dd> Allows to filter spots by their circularity.</dd>
<dt>fit ellipse</dt>
<dd> If selected an ellipse will be fit to each segmented spots.</dd>
</dl>

## DoG Filter

![DoG_options.png](https://github.com/user-attachments/assets/b3995ccb-3ed3-44ee-b56c-3542f721d265)

 <dl>
<dt>contrast</dt>
<dd> Select the contrast of the image: auto, normal or inverted.</dd>
<dt>min. diameter of spots</dt>
<dd>The minimum diameter of the spots</dd>
<dt>max. diameter of spots</dt>
<dd>The maximum diameter of the spots</dd>
</dl>

## Plot options

![plot_options.png](https://github.com/user-attachments/assets/5eb18727-1e69-4798-ad5a-2a719ec45f5e)

<dl>
<dt>color cluster one</dt>
<dd>the color in which the distribution of the smaller areas is displayed</dd>
<dt>color cluster two</dt>
<dd>the color in which the distribution of the bigger areas is displayed</dd>
<dt>color histogram</dt>
<dd>the color in which the histogram of the areas is displayed</dd>
<dt>histogram bin width</dt>
<dd>the bin width of the area-histogram</dd>
<dt>distribution line width</dt>
<dd>the line width for the distributions in the plot</dd>
</dl>

# See also

* [[MRI_Create_Synthetic_Spots_Tool]]

# Literature

1. Yong Gyu Jung, Min Soo Kang & Jun Heo (2014) Clustering performance comparison using K-means and expectation maximization algorithms, Biotechnology & Biotechnological Equipment, 28:sup1, S44-S48, DOI: 10.1080/13102818.2014.949045

2. Eibe Frank, Mark A. Hall, and Ian H. Witten (2016). The WEKA Workbench. Online Appendix for "Data Mining: Practical Machine Learning Tools and Techniques", Morgan Kaufmann, Fourth Edition, 2016.