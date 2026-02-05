The tool stitches images from the Opera Phenix HCS System. It reads the ``Index.idx.xml`` file to pre-arrange the images and then stitches and fuses them using the ``Grid/Collection stitching``-plugin [1]. Images are stitched by plane and channel. Z-stacks and multi-channel images can optionally be created. Projections can also be created.

The source code in git-hub can be found [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/opera_exporter).
# Getting started

To install the tool save the files [opera_export_tools.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/opera_exporter/opera_export_tools.ijm) and [opera_export_tools.py](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/opera_exporter/opera_export_tools.py) into the folder macros/toolsets of your FIJI installation. To use the Pseudo flat-field correction you need to have the [biovoxxel-toolbox](https://imagej.net/plugins/biovoxxel-toolbox) installed.

Select the "opera_export_tools" toolset from the >> button of the ImageJ launcher.

<img width="239" height="29" alt="opera_toolset" src="https://github.com/user-attachments/assets/e360682a-dc9c-433b-b120-e25612dc6739" />

* the first button opens this help page
* second button allows to select the index-file 
* the third button allows to select the wells, that will be exported
* the fourth button allows to rename the wells (Optional)
* the fifth button allows to modify the export options
* the sixth button allows to modify the correction options (Optional)
* the seventh button starts the batch-export

# Usage

## Step 1 - Select the index-file
Press the ``Set index-file``-button and select the folder containing the images and the index file ``Index.idx.xml`` or ``Index.xml``. 

***

<strong><strong>The path must not contain space or special characters such as accents. If necessary rename folders before selecting the index-file!</strong></strong>

***

## Step 2 - Select the wells
Press the ``Select wells``-button and select the wells you want to export. If ``export all`` is selected, all wells will be exported.

<img width="825" height="280" alt="wells_dialog" src="https://github.com/user-attachments/assets/152ab013-1aca-4070-aeb1-e477b2e36b26" />


## Step 3 - Rename the wells
Press the ``Rename wells``-button and change the names of the wells. Well names will be saved and can be loaded from a ``wellNames.txt`` file

<img width="1153" height="272" alt="opera_rename" src="https://github.com/user-attachments/assets/22284dc4-2b8b-41d2-81e4-2e1bd6527e36" />

You can set the names of the wells automatically from a spreadsheet using [Opera_Wellnames_from_CSV](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/wiki/Opera_Wellnames_from_CSV)

## Step 4.1 - Modify the export-options
Press ``Set options``-button.

<img width="558" height="927" alt="opera_options" src="https://github.com/user-attachments/assets/a898d191-80cc-464f-a274-f8df79e38f67" />

<dl>
<dt>Base for stitching</dt>
<dt>Z-Slice / Max Intensity Projection</dt><dd>Select if the stitching is calculated from a z-slice or from a projection of each slices</dd>
<dt>z-slice for stitching</dt><dd>The z-slice used to calculate the stitching. Enter 0 to use the middle slice. (Not used if Max intensity Projection is selected)</dd>
<dt>channel for stitching</dt><dd>The channel, that is used to calculate the stitching</dd>

<br>
<dt>Fusion parameters</dt><dd>The parameters for the <a href='https://imagej.net/plugins/image-stitching#pairwise-stitching'>stitching plugin [1]</a></dd>

<br>
<dt>Export Options</dt>
<dt>Export Z-Stack of Fields</dt><dd>If selected will create a folder containing the Z-Stack.</dd>
<dt>Export Projection of Fields</dt><dd>If selected will create a folder containing the max intensity projection of each slices.</dd>
<dt>Export Z-Stack of Mosaics</dt><dd>If selected will create a folder containing the mosaics as a Z-Stack.</dd>
<dt>Export Projection of Mosaics</dt><dd>If selected will create a folder containing the mosaics as a max intensity projection of each slices.</dd>
<dt>+ Composite</dt><dd>When doing an export, also create a multi-channel composite image.</dd>

<dt>RGB of Projection of Mosaics</dt><dd>If selected will create a folder containing RGB images of the  mosaics' projection.</dd>
<dt>Invert and export individual channel</dt><dd>If selected will create a folder containing inverted images of individual channels of the mosaics' projection.</dd>

<br>
<dt>Export Colours</dt><dd>Set the colours for each channels.</dd>

<dt>Export Bounds</dt><dd>Set the bounds for each channels for RGB and individual channel export.</dd>
</dl>

## Step 4.2 - Modify the correction-options
Press ``Set correction options``-button.

<img width="644" height="291" alt="opera_corrections_options" src="https://github.com/user-attachments/assets/765476f3-173b-4d96-b7a5-4f1ba7c570b8" />

<dl>
<dt>Image correction/normalization</dt>
<dt>normalize</dt><dd>If selected the the intensities of the tiles of a mosaic are normalized.</dd>
<dt>pseudo flat field radius</dt><dd>The radius for the pseudo flat field correction. Set the radius to 0 if you do not want to apply a pseudo flat field correction. You must have the <a href='https://www.biovoxxel.de/development/'>biovoxxel toolbox [2]</a> installed</dd>
<dt>rolling ball radius</dt><dd>The radius for the rolling-ball background correction.  Set the radius to 0 if you do not want to apply a  rolling-ball background correction.</dd>
<dt>find background radius</dt><dd>The radius for the <a href='https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/wiki/Find_and_Subtract_Background_Tool'>find and subtract background</a> operation. Set the radius to 0 if you do not want to apply the <a href='https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/wiki/Find_and_Subtract_Background_Tool'>find and subtract background</a> operation.</dd>
</dl>

## Step 5 - Launch the export

Press the ``Launch export``-button to start the batch export of the images.

# Results

The resulting images will be written into the parent folder of the folder containing the index-file.

Z-Stack of fields will be in the ``stack`` folder

Max intensity projection of fields will be in the ``projection`` folder

Z-Stack of mosaics will be in the ``stackMosaic`` folder

Max intensity projection of mosaics will be in the ``projectionMosaic`` folder

RGB of max intensity projections of mosaics  will be in the ``projectionMosaicRGB`` folder

Single channel of max intensity projections of mosaics  will be in the ``projectionMosaicChannel`` folder

An options file will also be written ``(YYYY-MM-DD_HH_MM_SS_options.txt)`` it contains the informations about your execution.

# Other (third party) solutions

 * [ijp-operetta-importer](https://github.com/BIOP/ijp-operetta-importer?tab=readme-ov-file#perkinelmerrevvity-operetta-importer-command-and-api)

# Version History

 * 03.09.2024 - The tool now handles both formats, the format of harmony 5 and the format of harmony 6.

# Literature

1. S. Preibisch, S. Saalfeld, P. Tomancak (2009) “Globally optimal stitching of tiled 3D microscopic image acquisitions”, Bioinformatics, 25(11):1463-1465. Webpage PDF

2. The BioVoxxel Image Processing and Analysis Toolbox. Brocher, 2015, EuBIAS-Conference, 2015, Jan 5