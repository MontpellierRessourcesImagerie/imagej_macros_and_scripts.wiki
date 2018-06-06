Because of the big size of the images the microscope cuts images along the time dimension into multiple files each with a number of frames. This tool will for each position and wavelength convert the image. It will do a z-projection, concatenate all time-chunks and save the resulting image. The user has to provide the number of slices in the z-dimension. The pixel size and time interval can automatically be set when provided by the user. 

The source code in git-hub can be found [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/convert_nikon_ti_andor_to_hyperstack).

# Getting started

To install the tool drag the files [MRI_Convert_Nikon_TI_Andor_To_Hyperstac.ijm](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/blob/master/volker/toolsets/convert_nikon_ti_andor_to_hyperstack/MRI_Convert_Nikon_TI_Andor_To_Hyperstac.ijm) and [MRI_Convert_Nikon_TI_Andor_To_Hyperstac.py](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/blob/master/volker/toolsets/convert_nikon_ti_andor_to_hyperstack/MRI_Convert_Nikon_TI_Andor_To_Hyperstac.py) to the Fiji launcher window, save them under _macros/toolsets_ in the Fiji installation and restart Fiji.

Select the "MRI_Convert_Nikon_TI_Andor_To_Hyperstac" toolset from the >> button of the ImageJ launcher.

![toolbar.png](http://dev.mri.cnrs.fr/attachments/download/1955/toolbar.png)