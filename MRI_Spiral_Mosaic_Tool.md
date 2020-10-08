<img align='left' src="http://dev.mri.cnrs.fr/attachments/download/2278/t1-head.tif-%20reconstructed-1.png" height='400'/> 
The tool copies the images in a stack into a new image and places them in a spiral order, i.e. the first image is in the middle, the second right of the first, the third above the second, the fourth left of the third, and so on. The spiral can be clockwise or anticlockwise. It can start to the east (right) or to the west (left) side of the first image.

# Getting started

Copy the file [Create_Spiral_Image.bsh](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/spiral_mosaic_tools/Create_Spiral_Image.bsh) into the plugins folder of your FIJI installation. Note: when you run it for the first time it might want to download the beanshell-interpreter. In this case answer yes in the dialog and restart FIJI after the downloaded finished.