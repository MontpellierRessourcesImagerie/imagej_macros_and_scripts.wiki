The tool uses the [Directionality plugin](https://imagej.net/Directionality) to measure the main direction of the structures in the image and the dispersion. It is used in this context to analyze to which degree the muscles in the image are vertically aligned. The tool allows to run the Directionality plugin in batch-mode on a series of images. The direction-histograms and the measurements are exported as csv-files.

<img width="602" height="361" alt="example_of_results" src="https://github.com/user-attachments/assets/de7270a4-c20f-43f8-a7fd-33368de15195" />

# Getting started
To install the tool save the files [analyze_alignment_of_muscles_tool_.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/analyze_alignment_of_muscles/analyze_alignment_of_muscles_tool_.ijm) and [analyze_alignment_of_muscles_tool_.py](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/analyze_alignment_of_muscles/analyze_alignment_of_muscles_tool_.py) into the folder macros/toolsets of your FIJI installation.

Select the "analyze_alignment_of_muscles_tool" toolset from the >> button of the ImageJ launcher.

<img width="309" height="31" alt="toolbar" src="https://github.com/user-attachments/assets/c7a6a149-7363-4306-b199-24c3d1daab12" />

* the first button opens the help page
* the ``a``-button runs the analysis on the current image
* the ``b``-button runs a batch-analysis on the images in a folder

# Usage

The tool expects an RGB-image. In the options of the tool (right-click on the ``a``-button) set the channel you want to analyze (1-3), for example 2 for the green channel. 

Open an image and press the ``a``-button.

To apply the tool to all images in a folder, first right-click on the ``b``-button and set the file-extension of your images, for example ``jpg``. Press the ``b``-button and select the folder with input images.

# Method

The tool just runs Directionality and uses a script to assemble the results in an ImageJ Results-table. Directionality is run with the ``fourier-components``-method.

# Options

<img width="204" height="254" alt="Analyze_Current_Image" src="https://github.com/user-attachments/assets/416c1a4c-6bed-44c0-bc4c-42ebd0ae7de7" />

 * signal channel: the number of the channel (1-3) that contains the signal to be analyzed
 * number of bins: the number of the bins of the directions histogram for Directionality
 * bin start: the angle at which the histogram of the directions starts for Directionality
 * bin end: the angle at which the histogram of the directions ends for Directionality

<img width="171" height="154" alt="batch_options" src="https://github.com/user-attachments/assets/1a20c10e-c949-4b0d-978f-c91e0bbead28" />

 * file ext.: the file extension of the input image files

# Publications using the tool

1. DeFoe, A., Toth, J., Dhand, A.P., Deloney, L., Obenreder, M., Shenoy, V.B., Burdick, J.A., 2025. [Digital light processing of hydrogel molds to guide cell mechanosensing and the fabrication of meniscal tissue constructs](https://doi.org/10.1063/5.0289256). APL Bioengineering 9, 046111. 