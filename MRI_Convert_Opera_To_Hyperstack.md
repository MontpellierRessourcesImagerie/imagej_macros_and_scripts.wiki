The tool converts images taken with the Opera into hyperstacks. The image names are in the form

`r02c04f01p01-ch1sk1fk1fl1.tiff`

where r is the row, c the column, f the field, p the z-position and ch the channel. The tool converts all images in the input folder. You can find an example image here: [image.zip](http://dev.mri.cnrs.fr/attachments/download/1937/image.zip). Download and unzip it and run the tool on the image folder.

Please find the source code in github [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/convert_opera_to_hyperstack).

## Getting started

To install the tool, download the files [Convert_Opera_To_Hyperstack.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/convert_opera_to_hyperstack/Convert_Opera_To_Hyperstack.ijm) and [Convert_Opera_To_Hyperstack.py](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/convert_opera_to_hyperstack/Convert_Opera_To_Hyperstack.py), save them into the folder macros/toolsets of your FIJI installation and
restart FIJI.

Select the "Convert Opera to Hyperstack" toolset from the >> button of the ImageJ launcher.

<img width="57" height="30" alt="toolset(9)" src="https://github.com/user-attachments/assets/250b4cf4-a089-44ac-a8f6-3581c1c8a0d6" />

## Options

Right-click the **co**-button to open the options dialog:

<img width="381" height="199" alt="options(6)" src="https://github.com/user-attachments/assets/70e0fdd9-a671-40e7-927e-11fe48737dbd" />

* **saturated** - value used to adjust the display via the ImageJ command "Enhance Contrast".
* **output folder** - the name of the subfolder of the input folder into which the result images will be written

## Usage

Click the **co**-button to run the script. A file dialog will be opened. Select the folder with the input images. The result images will be written into a subfolder of the input folder.

## See also:

[MRI_Opera_export_tools](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/wiki/MRI_Opera_export_tools)
