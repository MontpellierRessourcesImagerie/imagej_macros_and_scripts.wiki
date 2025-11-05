Analyze images from second harmonics microscopy of cardiac muscle cells (cardiomyocytes). The tool measures the length of the sarcomeres using the FFT of the image and the degree of organization of the sarcomeres by using the dispersion provided by the Directonality command of FIJI. Although the input images can be stacks only the middle slice is used for the analysis. Here are two example images: [image1.tif](http://dev.mri.cnrs.fr/attachments/download/1754/AVG_20161109_13_38_29_CM_control_XYTZ_ch_2.tif) and [image2.tif](http://dev.mri.cnrs.fr/attachments/download/1755/AVG_20161109_13_28_58_CM_control_XYTZ_ch_2.tif).

You can find the source code [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/analyze_cardiomyocytes).

## Getting started

To install the tool, drag the two links [Analyze_Cardiomyocytes.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/analyze_cardiomyocytes/Analyze_Cardiomyocytes.ijm) and [directionality_batch.py](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/analyze_cardiomyocytes/directionality_batch.py) to the FIJI launcher window, save it under macros/toolsets in the FIJI installation and restart FIJI.

Select the "Analyze_Cardiomyocytes" toolset from the >> button of the ImageJ launcher.

![cardiomyocytes-toolset.png](https://github.com/user-attachments/assets/c88bfc8c-f357-4fbc-81bc-261727867459)

* the first button (the one with the image) opens this help page
* the *r*-button runs the analysis on the active image
* the *b*-button runs the analysis in batch mode on a folder of input images

## Options

Open the options-dialog by right-clicking on the *r*-button.

![Cardiomyocytes-Options.png](https://github.com/user-attachments/assets/49b7bebb-cdcb-4bf8-ac95-0f1638356fac)

 * *file extension*: when in batch-mode the analysis will only be run on files with the given extension.
 * *number of width measurements*: this defines at how many places the width of the cardiomyocyte is measured

## Method

The tool uses the [Directionality](https://imagej.net/Directionality) command of FIJI to get a measure of the dispersion. The smaller the dispersion the more ordered are the sarcomeres. In order for this to work correctly there should only be one cell in the image. To measure the length of the sarcomeres the FFT of the image is computed and the local maxima are found. The reported R1 and R2 values correspond to the length of the sarcomeres. The cell is then segmented using a Mean-Threshold after the minimum intensity value in the image has been subtracted from the image. The angle of the cell is measured and the image is rotated so that the longer axis of the cell is parallel to the horizontal. The cell is segmented again using the Li-autothreshold. The image is transformed into a binary mask and the holes in the mask are filled. The bounding box of the cell is measured and the given number of width measurements is calculated at evenly distributed distances by finding the first and the last change from one color to the other in the mask at a horizontal line at each given x-position.

## Results

For each input image a control image showing the segmented cell and the places at which the width measurements have been calculated is created.

![result-image.png](https://github.com/user-attachments/assets/0a983b7b-11f2-46e5-aa69-9dd009229e19)

![measurements.png](https://github.com/user-attachments/assets/bb352a6a-bde5-41e9-8c7c-dc45881613e8)

The results include the dispersion as a measure of how unstructured the sarcomeres are, the lengths of the sarcomeres (R1 and R2) and the width of the cell at multiple places.