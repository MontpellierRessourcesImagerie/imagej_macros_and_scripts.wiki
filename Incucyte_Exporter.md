Export the images from the Incucyte. Stitch the images, create a time-series and align the frames.

The source code in git-hub can be found [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/incucyte_exporter).

# Getting started

You need to have the [HyperStackReg](https://dev.mri.cnrs.fr/attachments/download/2776/HyperStackReg_.jar) plugin installed, see [https://github.com/ved-sharma/HyperStackReg](https://github.com/ved-sharma/HyperStackReg) for details on the plugin. Please install the version from the first link above, by copying the jar-file into the folder plugins of your FIJI installation. This version is compiled for java 1.8. The HyperStackReg-plugin also needs the [TurboReg](https://imagej.net/plugins/turboreg)-plugin, which can be installed via the [BIG-EPFL update site](https://imagej.net/update-sites/big-epfl).

To install the tool save the file [incucyte_exporter.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/incucyte_exporter/incucyte_exporter.ijm) into the folder ``macros/toolsets`` of your FIJI installation.

Select the "incucyte_exporter" toolset from the >> button of the ImageJ launcher.

![incucyte_toolset.png](http://dev.mri.cnrs.fr/attachments/download/2396/incucyte_toolset.png)

<dl>
<dt>?</dt><dd>Open this help page.</dd>
<dt>export raw images as std. tif</dt><dd>Convert the images to a standard tif-format.</dd>
<dt>stitch images</dt><dd>Calculate the stitchings for the images.</dd>
<dt>clean images</dt><dd>Normalize the intensities and apply a rolling ball background subtraction.</dd>
<dt>merge images</dt><dd>Create the mosaic.</dd>
<dt>mark empty images</dt><dd>Prefixes the file name of the well-image with ``Empty_`` if no object has been found in the well.</dd>
<dt>make time series</dt><dd>Create a time series in one file from the different images of a well.</dd>
<dt>batch export images</dt><dd>Run all the before mentioned steps on the images.</dd>
</dl>

# Usage

The first time you run one of the steps, you will be asked for the base-folder of the image database. This is the folder that contains the subfolder ``EssenFiles``. A right click on one of the buttons opens the options dialog. The options dialog allows to change the image database, to limit the wells that will be exported and to specify the conditions under which a well is considered empty.

You can use the buttons from left to right to run the consecutive steps, or you can use the ``b``-button to run all steps automatically. At the end you will find a mosaic-time-series-file per well.

# Options

Right-click on any of the buttons to open the options-dialog.

![new_options.png](http://dev.mri.cnrs.fr/attachments/download/2426/new_options.png)

<dl>
<dt>db base folder</dt><dd>The base folder of the image database (contains a folder 'EssenFiles').</dd>
<dt>start year/month, end year/month</dt><dd>Restrict the images to be exported to those between start year/month and end year/month. The first two digits are for the year and the second two for the month: yymm. The default values mean January 2000 to January 2099.</dd>
<dt>start day, end day</dt><dd>Restrict the images to be exported to those between start day and end day.</dd>
<dt>start hour, end hour</dt><dd>Restrict the images to be exported to those between start hour and end hour.</dd>
<dt>start well, end well</dt><dd>Restrict the images to be exported to those in the wells between start well and end well. This options is only used by the first step. The following steps will use all images exported by the first step.</dd>
<dt>start image, end image</dt><dd>Restrict the images to be exported to those between start image and end image. This options is only used by the first step. The following steps will use all images exported by the first step.</dd>
<dt>nuclei channel</dt><dd>The number of the channel that is used to calculate the stitching and to decide whether a well is empty.</dd>
<dt>min. object area</dt><dd>The minimal area that must be detected so that the well is not considered empty.</dd>
<dt>max. object area</dt><dd>Bigger objects are not taken into account in the decision whether a well is empty or not.</dd>
</dl>

# Notes

 * The output images will be written into the ``ScanData``-folder
 * Running [HyperStackReg](https://github.com/ved-sharma/HyperStackReg) again on the result can help to get better aligned timepoints
