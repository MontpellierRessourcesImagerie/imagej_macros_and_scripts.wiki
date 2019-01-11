The tool allows to measure the area of the invading spheroïd in a 3D cell invasion assay. You can find an example time-series of image here: [lzrs1.zip](http://dev.mri.cnrs.fr/attachments/download/1793/lzrs1.zip).

You can find the source code [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/analyze_spheroid_cell_invasion_in_3D_matrix).

## Getting Started

The macro needs [MorphoLibJ](http://imagej.net/MorphoLibJ) to be installed. In FIJI MorphoLibJ can be installed via the updater by activating the [IJPB](http://www-ijpb.versailles.inra.fr/en/bc/equipes/modelisation-imagerie/) plugins site. To install the tools, drag the link: [Analyze_Spheroid_Cell_Invasion_In_3D_Matrix.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/analyze_spheroid_cell_invasion_in_3D_matrix/Analyze_Spheroid_Cell_Invasion_In_3D_Matrix.ijm) to the ImageJ launcher window, save it under macros/toolsets in the FIJI installation and restart FIJI.

Select the ``Analyze_Spheroid_Cell_Invasion_In_3D_Matrix`` toolset from the >> button of the ImageJ launcher.

![spheroid-toolset.png](http://dev.mri.cnrs.fr/attachments/download/1795/spheroid-toolset.png)

 * the first button opens this help page
 * the *m* button measures the area of the spheroid on the active image
 * the *b* button runs the measurement of the spheroid in batch mode on a time-series of images

## Options

By right-clicking on the m button you can open the options dialog.

![options-dialog.png](http://dev.mri.cnrs.fr/attachments/download/1796/options-dialog.png)

 * *radius background subtraction*: the rolling ball radius for the [subtract background](https://imagej.nih.gov/ij/docs/guide/146-29.html#toc-Subsection-29.14) command
 * *remove small objects*: if selected small objects will be removed from the result
 * *min. object size*:  the min. size of objects that will be taken into account when ``remove small objects`` is selected

## Results

![control-images.png](http://dev.mri.cnrs.fr/attachments/download/1797/control-images.png)

![results-table.png](http://dev.mri.cnrs.fr/attachments/download/1798/results-table.png)

## Publications using this tool

1. Van Treuren, T., and Vishwanatha, J.K. (2018). [CRISPR deletion of MIEN1 in breast cancer cells](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0204976). PLoS ONE 13, e0204976.

1. Sperlich, J., and Teusch, N. (2018). [Pseudopterosin Inhibits Proliferation and 3D Invasion in Triple-Negative Breast Cancer by Agonizing Glucocorticoid Receptor Alpha](https://www.preprints.org/manuscript/201807.0224/v1). Molecules 23, 1992.

