Export the images from the Incucyte. Stitch the images, create a time-series and align the frames.

The source code in git-hub can be found [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/incucyte_exporter).

# Getting started

You need to have the [HyperStackReg](https://github.com/ved-sharma/HyperStackReg) plugin installed.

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