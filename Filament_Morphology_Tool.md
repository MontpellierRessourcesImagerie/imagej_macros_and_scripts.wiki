The tool count filaments and measure their areas and forms. It specially measures the geodesic diameter of the objects and its curvature, coun
ts the branches and measures their lengths.

<img src='https://github.com/user-attachments/assets/15b555d0-7aa8-4aea-82f0-24ba8eb629f3' width='250'></img>![branch_info.png](https://github.com/user-attachments/assets/ab07c7e5-54a8-437e-bb59-33ae168098dc)
![summary_table.png](https://github.com/user-attachments/assets/8d139b4d-ca9f-44ac-8629-8a13626f7909)

You can download example images here:
- [image01.czi](http://dev.mri.cnrs.fr/attachments/download/2374/image01.czi)
- [image02.czi](http://dev.mri.cnrs.fr/attachments/download/2375/image02.czi)

The source code in git-hub can be found [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/filament_morphology_tool).

## Getting started
You need to have [MorpholibJ](https://imagej.net/MorphoLibJ.html#Installation) [2] installed. To install the tool save the file [filament_morphology_tool.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/filament_morphology_tool/filament_morphology_tool.ijm) into the folder macros/toolsets of your FIJI installation.

Select the "filament_morphology_tool" toolset from the >> button of the ImageJ launcher.

![toolset.png](https://github.com/user-attachments/assets/8b6b05e6-2cb9-4c15-810e-4fcab72a7b40)

- the first button (the one with the image) opens this help page
- the a-button runs the analysis on the active image
- the b-button runs the batch analysis on all images in a folder

## Options

![filament_morpho_options.png](https://github.com/user-attachments/assets/8bd8d9d4-2aee-445e-b33c-775e59789bae)

- ``filament channel``: the channel containing the filaments
- ``filament auto-thresholding method``: the auto-thresholding method used to segment the filaments
- ``filament min. area``: the minimum area of filaments, smaller objects are removed
- ``interpolation length``: the interpolation length for the geodesic-diameter

## Method

The tool assembles the measurements of ImageJ, [AnalyzeSkeleton](https://imagej.net/AnalyzeSkeleton) [1] and the geodesic-diameter from [MorpholibJ](https://imagej.net/MorphoLibJ.html) [2] in one table. The skeletons are analysed one by one to match the order of the particle-analyzer. It measures the curvature for each point of a filament and reports the sum, the max., the mean and the stdDev. The interpolation length will influence the measurement of the curvature.

## Literature

1. Ignacio Arganda-Carreras, Rodrigo Fernandez-Gonzalez, Arrate Munoz-Barrutia, Carlos Ortiz-De-Solorzano, [3D reconstruction of histological sections: Application to mammary gland tissue](https://pubmed.ncbi.nlm.nih.gov/20232465/), Microscopy Research and Technique, Volume 73, Issue 11, pages 1019–1029, October 2010.

2. Legland, D.; Arganda-Carreras, I. & Andrey, P. (2016), [MorphoLibJ: integrated library and plugins for mathematical morphology with ImageJ](https://academic.oup.com/bioinformatics/article/32/22/3532/2525592), Bioinformatics (Oxford Univ Press) 32(22): 3532-3534, PMID 27412086, doi:10.1093/bioinformatics/btw413 (on Google Scholar).