Randomly copy files from a number of input folders to create a test dataset.

![in.png](https://dev.mri.cnrs.fr/attachments/download/2592/in.png)
![out.png](https://dev.mri.cnrs.fr/attachments/download/2593/out.png)

# Getting started

Download the file [copy_random_data_tool.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/copy_random_data_tool/copy_random_data_tool.ijm) and save it into the folder ``macros/toolsets/`` of your FIJI-installation.

Select the "copy_random_data_tool" toolset from the >> button of the ImageJ launcher.

![toolbar.png](https://dev.mri.cnrs.fr/attachments/download/2596/toolbar.png)

# Options

A right-click on the button opens the options-dialog.

![options](https://dev.mri.cnrs.fr/attachments/download/2597/options.png)

<dl>

<dt>copy data from folders containing</dt>
<dd>The data will be taken from the sub-folders of the input folder. Only folders with a name containing the sub-string entered in this field will be taken into account, the other folder will be ignored.</dd>

<dt>number of images to be copied from each folder</dt>
<dd>The number of the images per folder that will randomly be selected.</dd>

<dt>subfolder containing the data<dt>
<dd>If the data is directly in the subfolders of the input-folder, enter /, otherwise enter the name of the folder in the subfolder of the input folder in which the data is.</dd>

<dt>channels</dt>
<dd>A comma separated list of channels. Only images containing the elements of the list in their name will be copied. The names of the different channel images must be identical except for channel identifier.</dd>

</dl>

