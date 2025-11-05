The tool detects, counts and measures the foci per nucleus. It reports the number of small, medium sized and big fosci per nucleus. It also measures the area and mean intensity of the nuclei.

![foci_input_image.png](https://github.com/user-attachments/assets/de85ed8b-6c4f-4424-816b-76c5dc7a9d8f)
![foci_measurements.png](https://github.com/user-attachments/assets/ea4e1a20-35f5-4d30-a64d-6aa840409415)
![foci_resuls_table.png](https://github.com/user-attachments/assets/4070ca8b-4f17-4aa9-8d7d-f31ea04b69b0)

You can find the source code in git-hub here: [foci_per_nucleus](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/foci_per_nucleus)

# Getting started

To install the tool save the file [foci_per_nucleus_tool.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/foci_per_nucleus/foci_per_nucleus_tool.ijm) under macros/toolsets in your FIJI installation.

Select the ``foci_per_nucleus_tool`` toolset from the >> button of the ImageJ launcher.

![foci_toolbar.png](https://github.com/user-attachments/assets/0c5793c1-ab19-4b40-a613-2ad252071671)

* The first button on the toolset opens this help page.
* The ``m``-button runs the foci-analysis on the current image.
* The ``b``-button runs the foci-analysis on all the images in a given folder.

You can find example input images here:
* [Ctr_SerP_2.tif](http://dev.mri.cnrs.fr/attachments/download/2121/Ctr_SerP_2.tif)
* [HU2h_Rad51_8.tif](http://dev.mri.cnrs.fr/attachments/download/2122/HU2h_Rad51_8.tif)

# Options

Open the options-dialog by right-clicking on the ``m``-button.

![foci_options.png](https://github.com/user-attachments/assets/4baef03a-2589-4eca-9939-c0f59774229c)

<dl>

  <dt>threshold one and threshold two</dt>
  <dd>The numbers of foci with an area below <em>threshold one</em>, between <em>threshold one</em> and <em>threshold two</em> and above <em>threshold two</em> will be reported.</dd>

  <dt>scale factor</dt>
  <dd>The nuclei are detected on a down-scaled image, this is the factor by which the image is reduced in size for the nuclei segmentation. If over--segmentation occurs, try a higher factor.</dd>

<dt>min. area</dt>
  <dd>Objects detected during the nuclei segmentation, which have a smaller area than <em>min. area</em> will be eliminated from the analysis.</dd>

<dt>nuclei thresholding method</dt>
  <dd>The auto-treshold method used for the segmentation of the nuclei.</dd>

<dt>sigma of Gaussian blur filter</dt>
  <dd>During the segmentation of the foci a blurred version of the image is subtracted from the original image to eliminate the nuclei and the background. This parameter is the sigma of the <em>Gaussian blur filter</em> used.</dd>

<dt>min. prominence of maxima</dt>
  <dd>A seeded watershed is used to separate touching foci. Local maxima in the image are used as seeds. The parameter gives the min. prominence of a maximum from the background to be used as a seed.</dd>

<dt>foci thresholding method</dt>
  <dd>The auto-threshold method used for the segmentation of the foci.</dd>

</dl>


Open the options-dialog by right-clicking on the ``b``-button.

![foci_batch_options.png](https://github.com/user-attachments/assets/28902da3-bbc9-4d9d-9dd0-31ac0de2d5f2)

<dl>
<dt>file extension</dt>
  <dd>The <em>file-extension</em> of the image-files that will be processed in the batch-processing.</dd>
</dl>

# Methods

## Nuclei segmentation

The image is scaled-down by a given factor using bilinear interpolation. A threshold determined by the given auto-thresholding method is applied. The image is converted to a binary mask and the holes of the objects are filled before the binary watershed is applied. The image is scaled back to its original size and the particle analyzer is used to detect the nuclei and to filter out nuclei with a too small area. Nuclei touching the edges of the image are also eliminated.

## Foci segmentation

A blurred version of the image is subtracted from the original image to eliminate most of the nuclei and the background resulting in the image C. The auto-thresholding method is used and a binary mask M is created. On the image C the maxima are detected and used as seeds for a seeded watershed resulting in the image D containing the watershed dams. To separate foci touching each other the AND-operation is applied to the mask M and the dam-image D resulting in the image I. The particle analyzer is used on the image I, individually for each nucleus in the image to detect the foci.

# Changelog

## 24.01.2020

It now works with multi-channel images.

## 19.02.2020

It is now possible to detect the nuclei in one channel and the foci in another.