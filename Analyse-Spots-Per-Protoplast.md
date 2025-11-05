The tool counts the spots per protoplast. If a third channel is provided it is used to filter out detected protoplasts that do not have exactly one nucleus. The tool expects a hyperstack with the channels  

1. spots (green)
1. protoplasts (grey)
1. nuclei (blue, optional)

An example image can be found [here](http://dev.mri.cnrs.fr/attachments/download/1719/CP%20HCPRO%20C42%20H2O2%20duo%201.lsm).

You can find the source code of the tool [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/analyze_spots_per_protoplast).

## Getting started

To install the tools, drag this [link](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/analyze_spots_per_protoplast/Analyse_Spots_Per_Protoplast.ijm) to the ImageJ launcher window, save it under macros/toolsets in the ImageJ installation and restart ImageJ.
In order to be able to detect the spots, you need to download the [gdsc plugins](http://www.sussex.ac.uk/gdsc/intranet/files/gdsc_.jar) from the website of the [University of Sussex](http://www.sussex.ac.uk/gdsc/intranet/microscopy/imagej/plugins). Put the file into the plugin folder of your ImageJ.

Select the `Analyse_Spots_Per_Protoplast` toolset from the >> button of the ImageJ launcher.

![toolset.png](https://github.com/user-attachments/assets/a9732def-7553-4c7e-95e3-0f914aa69d63)

 * the first button (the one with the image) opens this help page
 * the *a*-button analyses the current image

## Options

Open the options-dialog by right-clicking on the a-button.

![options.png](https://github.com/user-attachments/assets/1fc568a3-8224-43d2-9b8e-5669a323c8ed)

 * *Protoplasts thresholding method*: the thresholding method used to segment the protoplasts (MinError or Huang should be good choices)
 * *Protoplasts min. size*: the minimum size for the segementation of the protoplasts, note that when remove-scale is selected the size is in pixel.
 * *Nuclei thresholding method*: the thresholding method used to segment the Nuclei (Huang should be a good choice)
 * *Nuclei min. size*: the minimum size for the segementation of the nuclei, note that when remove-scale is selected the size is in pixel.
 * *Remove scale*: when selected the scale will be removed from the image and the sizes must be provided in pixel

## Usage

Open an image which contains the two or three channels needed and press the *a*-button.

## Results

|![result-iamge.png](https://github.com/user-attachments/assets/9fff4c9f-cb88-4ce6-aba5-843db25d26e3)|![measurements.png](https://github.com/user-attachments/assets/3168dec0-3410-4e40-ad0b-10268deab25d)|

## Publications using this tool

1. Berthelot, E., Ducousso, M., Macia, J.-L., Bogaert, F., *Baecker, V.*, Thébaud, G., Gallet, R., Yvon, M., Blanc, S., Khelifa, M., et al. (2019). [Turnip mosaic virus is a second example of a virus using transmission activation for plant-to-plant propagation by aphids](https://jvi.asm.org/content/early/2019/02/08/JVI.01822-18.long). Journal of Virology.

1. Edwige Berthelot. [Etude de l’activation de la transmission du Turnip mosaic virus par pucerons](https://tel.archives-ouvertes.fr/tel-02533857/document). Sciences agricoles. Montpellier SupAgro, 2018. Français. ffNNT : 2018NSAM0039ff. fftel-02533857f