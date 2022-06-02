The toolset helps to segment neurites, measure the distances on the neurites to the closest soma, assign each neurite to a soma and to measure the FISH-signal on the neurites.

![distance_neurites.png](https://dev.mri.cnrs.fr/attachments/download/2600/distance_neurites.png)
![labelled_neurites.png](https://dev.mri.cnrs.fr/attachments/download/2601/labelled_neurites.png)

# Getting Started

You must have the [ilastik4ij](https://github.com/ilastik/ilastik4ij#installation)-plugin and the [Neurite_Labelling_IJ_Plugin](https://github.com/MontpellierRessourcesImagerie/Neurite_Labelling_IJ_Plugin#installation) installed. Save the ilastik classifier [neurite_segmentation_3.ilp](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/raw/master/volker/toolsets/neurite_analyzer/neurite_segmentation_3.ilp) and the toolset [neurite_analyzer.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/neurite_analyzer/neurite_analyzer.ijm) into the ``macros/toolsets``-folder of your FIJI installation. Select ``neurite_analyzer`` from the `>>`-button:

![toolbar.png](https://dev.mri.cnrs.fr/attachments/download/2602/toolbar.png)

Before using the toolset, please configure the ``ilastik4ij``-plugin. Run ``Plugins>ilastik>configure ilastik executable location`` and set the path to your ilastik-executable.

  * the ``n``-button segments the nuclei in the active image
  * the ``s``-button segments the neurites in the active image (this might take a while)
  * the ``d``-button calculate the  