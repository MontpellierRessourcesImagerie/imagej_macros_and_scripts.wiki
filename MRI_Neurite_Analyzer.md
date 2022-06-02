The toolset helps to segment neurites, measure the distances on the neurites to the closest soma, assign each neurite to a soma and to measure the FISH-signal on the neurites.

![distance_neurites.png](https://dev.mri.cnrs.fr/attachments/download/2600/distance_neurites.png)
![labelled_neurites.png](https://dev.mri.cnrs.fr/attachments/download/2601/labelled_neurites.png)

# Getting Started

You must have the [ilastik4ij](https://github.com/ilastik/ilastik4ij#installation)-plugin and the [Neurite_Labelling_IJ_Plugin](https://github.com/MontpellierRessourcesImagerie/Neurite_Labelling_IJ_Plugin#installation) installed. Save the toolset [neurite_analyzer.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/neurite_analyzer/neurite_analyzer.ijm) into the ``macros/toolsets``-folder of your FIJI installation. Download and unzip the [ilastik classifier and the training images](https://dev.mri.cnrs.fr/attachments/download/2604/neurite_segmentation_ilp.zip). Unzip the archive in the ``macros/toolbars``-folder. Select ``neurite_analyzer`` from the `>>`-button:

![toolbar.png](https://dev.mri.cnrs.fr/attachments/download/2602/toolbar.png)

Before using the toolset, please configure the ``ilastik4ij``-plugin. Run ``Plugins>ilastik>configure ilastik executable location`` and set the path to your ilastik-executable. 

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

# Options

## Segment nuclei options

Nuclei are segmented by applying a Gaussian blur filter, followed by an auto-threshold. The particle analyzer is then used to create rois.
 
Right-click the n-button to open the options-dialog:

![segment_nuclei_options.png](https://dev.mri.cnrs.fr/attachments/download/2609/segment_nuclei_options.png)

 <dl>
  <dt>sigma of Gaussian blur</dt>
  <dd>The sigma of the Gaussian blur filter. Select a sigma that just makes the inner structures of the nuclei disappear.</dd>
  <dt>Thresholding method</dt>
  <dd>The auto-thresholding method used to segment the nuclei</dd>
 </dl>

## Segment neurites options

The neurites are segmented using a pretrained ilastik-classifier. The execution of this operation may be long. It might be preferable to use ilastik directly for the neurite segmentation. You can use the provided ilastik classifier or create your own.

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

