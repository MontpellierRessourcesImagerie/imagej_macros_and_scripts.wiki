The tool applies a "Difference of Gaussians"-filter to a copy of the active image. 

<img width="607" height="324" alt="dog" src="https://github.com/user-attachments/assets/b0ab62a5-edc9-4dea-80f0-d8c2f7602356" />

The DoG-filter is a bandpass filter. It is calculated as: Gauss_s1(img) - Gauss_s2(img) where img is the input image, Gauss_s1 is a Gaussian-filter with sigma s1 and Gauss_s2 is a Gaussian-filter with sigma s2 (s2>s1).

Right click on the button to set s1 and s2.

# Getting started

<img width="61" height="33" alt="dog-button" src="https://github.com/user-attachments/assets/0b5d47d0-9575-4f1e-bc2c-3a9d40e988d6" />

To install the tool save the file [MRI_DoG_Filter.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/mri_DoG_filter/MRI_DoG_Filter.ijm) into the folder macros/toolsets of your FIJI installation.

Select the "MRI_DoG_Filter" tool from the >> button of the ImageJ launcher.

Left-click the button to run the tool on the current image. Right-click the button to open the options dialog.

# 3rd party tools

* [ImageJ-op filter.dog](https://imagej.net/ImageJ2_Python_Scripts#Apply_DOG_Filter)
* The [gscd-utility plugins](http://www.sussex.ac.uk/gdsc/intranet/microscopy/UserSupport/AnalysisProtocol/imagej/utility) contain a DoG-filter