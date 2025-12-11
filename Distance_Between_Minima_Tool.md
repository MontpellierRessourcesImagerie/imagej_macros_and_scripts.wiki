The tool measures the mean distance between the minima in the profile plot.

<img width="209" height="181" alt="image" src="https://github.com/user-attachments/assets/1a230e25-835c-47a0-acda-2f5e23cfa81a" />
<img width="710" height="61" alt="results" src="https://github.com/user-attachments/assets/8e2077d8-65ae-488b-a714-110a9ff3dbd8" />


# Getting Started

To install the tool save the file [Distance_Between_Minima_Tool.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/distance_between_minima_tool/Distance_Between_Minima_Tool.ijm) under macros/toolsets in your FIJI installation.

Select the Distance_Between_Minima_Tool from the >> button of the ImageJ launcher.

<img width="144" height="28" alt="toolset" src="https://github.com/user-attachments/assets/860da921-26d8-4321-8fbc-63c06917beda" />

# Usage

Make a line-selection on the image covering a repetitive structure. Set the line-width of the line selection to cover the width of the structure of interest to smooth the plot. Right-click on the tool-button and adjust the tolerance-option to ignore small local minima. Press the tool-button to measure the mean distance between the minima.

# Options

<img width="212" height="213" alt="options(5)" src="https://github.com/user-attachments/assets/d0ac8711-c9db-43fe-bfd3-27c7a838d278" />

 * **tolerance** - the minimum difference needed to separate two minima
 * **remove edge minima** - if checked minima at the beginning and the end of the selection are excluded
 * **show plot** - if checked the profile plot with the detected minima is shown

# Publications using the tool

Souidi, M., Sleiman, Y., Acimovic, I., Pribyl, J., Charrabi, A., Baecker, V., Scheuermann, V., Pesl, M., Jelinkova, S., Skladal, P., et al. (2021). [Oxygen Is an Ambivalent Factor for the Differentiation of Human Pluripotent Stem Cells in Cardiac 2D Monolayer and 3D Cardiac Spheroids](https://www.mdpi.com/1422-0067/22/2/662/htm). IJMS 22, 662.