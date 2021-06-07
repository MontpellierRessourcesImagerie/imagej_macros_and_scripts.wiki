The tool stitches images from the Opera Phenix HCS System. It reads the ``Index.idx.xml`` file to pre-arrange the images and then stitches and fuses them using the ``Grid/Collection stitching``-plugin [1]. Images are stitched by plane and channel. Z-stacks and multi-channel images can optionally be created. Projections can also be created.

The source code in git-hub can be found [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/opera_exporter).

# Getting started

To install the tool save the files [opera_export_tools.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/opera_exporter/opera_export_tools.ijm) and [opera_export_tools.py](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/opera_exporter/opera_export_tools.py) into the folder macros/toolsets of your FIJI installation.

Select the "opera_export_tools" toolset from the >> button of the ImageJ launcher.

![opera_toolset.png](http://dev.mri.cnrs.fr/attachments/download/2424/opera_toolset.png)

* the first button opens this help page
* second button allows to select the index-file 
* the third button allows to select the wells, that will be exported
* the fourth button allows to modify the export options
* the fifth button starts the batch-export

# Usage

## Step 1 - Select the index-file
Press the ``Set index-file``-button and navigate to the folder containing the images. Select the index file ``Index.idx.xml``. 

***

<strong><strong>The path (i.e. the folder names and the file name) must not contain spaces or special characters such as accents. If necessary rename folders and files before selecting the index-file!</strong></strong>

***

![opera_index.png](http://dev.mri.cnrs.fr/attachments/download/2423/opera_index.png)

## Step 2 - Select the wells
Press the ``Select wells``-button and select the wells you want to export. If ``export all`` is selected, all wells will be exported.

![wells_dialog.png](http://dev.mri.cnrs.fr/attachments/download/2425/wells_dialog.png) 

## Step 3 - Modify the export-options
Press ``Set options``-button.

![options.png](http://dev.mri.cnrs.fr/attachments/download/2422/options.png)

<dl>
<dt>z-slice for stitching</dt><dd>The z-slice, that is used to calculate the stitching. Enter 0 to use the middle slice.<dd>
<dt>channel for stitching</dt><dd>The channel, that is used to calculate the stitching</dd>
<dt>create z-stack</dt><dd>If selected one file per z-stack is created, otherwise one per slice is created.</dd>
<dt>merge channels</dt><dd>If selected the channels are merged into a hyperstack-image.</dd>
<dt>apply z-projection</dt><dd>If selected a maximum intensity projection (mip) is created instead of a z-stack.</dd>
<dt>pseudo flat field radius</dt><dd>The radius for the pseudo flat field correction. Set the radius to 0 if you do not want to apply a pseudo flat field correction. You must have the <a href='https://www.biovoxxel.de/development/'>biovoxxel toolbox [2]</a> installed</dd>
<dt>rolling ball radius</dt><dd>The radius for the rolling-ball background correction.  Set the radius to 0 if you do not want to apply a  rolling-ball background correction.</dd>
<dt>normalize</dt><dd>If selected the the intensities of the tiles of a mosaic are normalized.</dd>
<dt>find background radius</dt><dd>The radius for the <a href='https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/wiki/Find_and_Subtract_Background_Tool'>find and subtract background</a> operation. Set the radius to 0 if you do not want to apply the <a href='https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/wiki/Find_and_Subtract_Background_Tool'>find and subtract background</a> operation.</dd>
<dt>Fusion parameters:</dt><dd>The parameters for the <a href='https://imagej.net/plugins/image-stitching#pairwise-stitching'>stitching plugin [1]</a></dd>
<dt>Colours</dt><dd>Set the colours of the first seven channels.</dd>
</dl>

## Step 4 - Launch the export

Press the ``Launch export``-button to start the batch export of the images.

# Results

The result images will be written into a subfolder ``out`` of the folder that contains the index-file.

# Literature

1. S. Preibisch, S. Saalfeld, P. Tomancak (2009) “Globally optimal stitching of tiled 3D microscopic image acquisitions”, Bioinformatics, 25(11):1463-1465. Webpage PDF

2. The BioVoxxel Image Processing and Analysis Toolbox. Brocher, 2015, EuBIAS-Conference, 2015, Jan 5