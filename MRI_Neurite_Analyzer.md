The toolset helps to segment neurites, measure the distances on the neurites to the closest soma, assign each neurite to a soma and to measure the FISH-signal on the neurites.

![distance_neurites.png](https://dev.mri.cnrs.fr/attachments/download/2600/distance_neurites.png)
![labelled_neurites.png](https://dev.mri.cnrs.fr/attachments/download/2601/labelled_neurites.png)

# Getting Started

You must have the [ilastik4ij](https://github.com/ilastik/ilastik4ij#installation)-plugin, [morpholibj](https://imagej.net/plugins/morpholibj#installation), [FeatureJ](https://imagej.net/libs/imagescience) and the [Neurite_Labelling_IJ_Plugin](https://github.com/MontpellierRessourcesImagerie/Neurite_Labelling_IJ_Plugin#installation) installed. Save the toolset [neurite_analyzer.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/neurite_analyzer/neurite_analyzer.ijm) into the ``macros/toolsets``-folder of your FIJI installation. Download and unzip the [ilastik classifier and the training images](https://dev.mri.cnrs.fr/attachments/download/2604/neurite_segmentation_ilp.zip). Unzip the archive in the ``macros/toolbars``-folder. Select ``neurite_analyzer`` from the `>>`-button:

![toolbar.png](https://dev.mri.cnrs.fr/attachments/download/2602/toolbar.png)

Before using the toolset, please configure the ``ilastik4ij``-plugin. Run ``Plugins>ilastik>configure ilastik executable location`` and set the path to your ilastik-executable. It might also be useful to download the lookup-table [Random.lut](https://dev.mri.cnrs.fr/attachments/download/2610/Random.lut) into the ``luts``-folder of your FIJI installation.

  * the first button opens this help page
  * ``n``-button: segment the nuclei in the active image
  * ``s``-button: segment the neurites in the active image (this might take a while)
  * ``d``-button: calculate for each point on a neurite, the length of the shortest path along the neurites to the closest soma
  * ``l``-button: label each point with the label of the closest soma following a path on the neurites
  * ``f``-button: detect the FISH spots and measures the distance along a neurite to the closest soma and the label of the neurite
  * ``bn``-button: batch segment the nuclei, segement the nuclei in all the images in all direct subfolders of the input folder
  * ``h5``-button: batch export the neurite images as h5-images, optionally apply histogram equalization
  * ``i``-button: the button does nothing, but remind the user to use ilastik for the neurite segmentation
  * ``bs``-button: batch convert the output of the ilastik segmentation into ImageJ rois
  * ``bd``-button: batch calculate the distances and the neurite labelling
  * ``bf``-button: batch detect the FISH spots and measure the label and the distance to the soma
  * ``b``-button: run all the batch steps after having segmented the neurites with ilastik, i.e. ``bn``, ``bs``, ``bd`` and ``bf``. 

# Segment nuclei

<img align="left" src="https://dev.mri.cnrs.fr/attachments/download/2614/segmented_nuclei.png">
Nuclei are segmented by applying a Gaussian blur filter, followed by an auto-threshold. The particle analyzer is then used to create rois.

# Options

Right-click the n-button to open the options-dialog:

![segment_nuclei_options.png](https://dev.mri.cnrs.fr/attachments/download/2609/segment_nuclei_options.png)

 <dl>
  <dt>sigma of Gaussian blur</dt>
  <dd>The sigma of the Gaussian blur filter. Select a sigma that just makes the inner structures of the nuclei disappear.</dd>
  <dt>Thresholding method</dt>
  <dd>The auto-thresholding method used to segment the nuclei</dd>
 </dl>

# Segment neurites

<img align="left" src="https://dev.mri.cnrs.fr/attachments/download/2612/segmented_neurites.png">
The neurites are segmented using a pretrained ilastik-classifier. The execution of this operation may be long. It might be preferable to use ilastik directly for the neurite segmentation. You can use the provided ilastik classifier or create your own.

## Options

![segment_neurites_options.png](https://dev.mri.cnrs.fr/attachments/download/2607/segment_neurites_options.png)

 <dl>
  <dt>equalize histogram</dt>
  <dd>If selected a histogram equalization is run on the image before the classifier is applied. The equalization should be used consistently between training and application</dd>
  <dt>/exported_data</dt>
   <dd>The dataset within the h5-file to be used</dd>
   <dt>axis order</dt>
    <dd>The meaning of the different dimensions of the dataset.</dd>
    <dt>classifier folder</dt>
    <dd>The path  to the folder containing the classifier (ilp-file)</dd>
    <dt>classifier</dt>
    <dd>The trained ilastik classifier. The training images must available at the relative paths stored in the classifier</dd>
 </dl>

## Calculate distances

<img align="left" src="https://dev.mri.cnrs.fr/attachments/download/2613/distances.png">

First, nuclei not on a neurite and neurites containing no nuclei are removed. Then, the tool calculates the [Geodesic Distance Map](https://imagej.net/plugins/morpholibj#geodesic-distance-transform) using [MorphoLibJ](https://imagej.net/plugins/morpholibj). The masks of the nuclei are dilated and used as the marker image for the Geodesic Distance Map.

## Options

![calculate_distances_options.png](https://dev.mri.cnrs.fr/attachments/download/2611/calculate_distances_options.png)

<dl>
<dt>nuclei channel</dt>
<dd>The part of the name that identifies the file as the channel containing the nuclei (for example 405, DAPI, ...) </dd>
<dt>neurite channel</dt>
<dd>The part of the name that identifies the file as the channel containing the neurites (for example 640, Cy5, ...) </dd>
<dt>FISH channel</dt>
<dd>The part of the name that identifies the file as the channel containing the FISH spots (for example 488, Alexa, ...) </dd>
<dt>Number of dilates on nuclei mask</dt>
<dd>The number of times the dilate operation is run on the nuclei mask so that nuclei belonging to the same soma become connected</dd>
</dl>

# Label neurites

<img align="left" src="https://dev.mri.cnrs.fr/attachments/download/2615/labelled_neurites2.png">

From the dilated nuclei mask a labelled mask is created. In the neurite mask the value 255 is changed to 65535 and the two images are combined. The [Neurite_Labelling_IJ_Plugin](https://github.com/MontpellierRessourcesImagerie/Neurite_Labelling_IJ_Plugin#installation) is used to label the neurites with the label of the closest soma following a path on the neurites.

## Options

![label_neurites_options.png](https://dev.mri.cnrs.fr/attachments/download/2608/label_neurites_options.png)

<dl>
<dt>connectivity</dt>
<dd>The connectivity used for the connected components labeling </dd>
</dl>

# Measure FISH signal on neurites

<img align="left" src="https://dev.mri.cnrs.fr/attachments/download/2618/FISH_spots.png">

The spots are detected by applying a LOG-filter with the given scale and then finding minima. 
 
## Options

![measure_FISH_options.png](https://dev.mri.cnrs.fr/attachments/download/2616/measure_FISH_options.png)

<dl>
<dt>scale</dt><dd>The sigma of the Gaussian used in the LoG filter</dd>
<dt>proeminence</dt><dd>The maximum must at least stand out by this value from the surroundings to be taken into account</dd>
</dl>

# Results

For each FISH-spot the distance along the neurites to the nearest soma and the ID of neurite are reported.

![results.png](https://dev.mri.cnrs.fr/attachments/download/2617/results.png)
![disttosomadist.png](https://dev.mri.cnrs.fr/attachments/download/2619/disttosomadist.png)

For comparison, here the distribution of the distances to the nearest soma for all points on neurites:

![distdistribution.png](https://dev.mri.cnrs.fr/attachments/download/2620/distdistribution.png)

# Batch processing

Batch-export the images as h5-files using the ``h5``-button. Use Ilastik to batch-segment the neurites and save each mask in the folder of the input image. Press the ``b``-button to batch-execute the remaining steps:
 * batch-nuclei-segmentation (bn) - saves the rois of the nuclei on the nuclei images
 * batch-mask-to-selection (bs) - converts the segmentation masks from Ilastik to ImageJ rois
 * batch-calculate-distances (bd) - creates a hyperstack containing the nuclei and the neurite image and the distances and neurite-ID results
 * batch-measure FISH signal (bf) - detects the FISH spots and saves a csv-file for each image, containing the coordinates, distances and ids
