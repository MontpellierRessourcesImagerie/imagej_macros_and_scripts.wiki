In images from transmission electron microscopy of the optic nerve, calculate the g-ratio of the axons. The pg-factor and the ag-factor will be measured. The pg-factor is the inner perimeter of the neuron divided by the outer perimeter including the myelin. The ag-factor is the square-root of the area of the inner surface divided by the area of the outer surface including the myelin.
You can find example input images [here](http://dev.mri.cnrs.fr/attachments/download/1804/854-13k-3b%20.tif) and [here](http://dev.mri.cnrs.fr/attachments/download/1805/883_0015.tif).

# Getting started

You need to have MorphoLibJ installed, see [here](https://imagej.net/MorphoLibJ#Installation). To install the tools, drag the link [MRI_g-ratio_tools](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/mri_g-ratio_tools/MRI_g-ratio_tools.ijm) to the ImageJ launcher window, save it under macros/toolsets in the ImageJ installation and restart ImageJ. To accelerate the calculation install the plugin Grow_Regions by saving the file [grow_regions.jar](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/releases/download/v1.0/grow_regions.jar) into the plugins folder of FIJI. The source code of the plugin is available here: [Grow_Regions.java](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/plugins/grow_regions/Grow_Regions.java).

![gRatio-toolbar.png](https://github.com/user-attachments/assets/149b727d-f8f4-4663-a48a-0ced34d9d485)
 
 * the first button (the one with the image) opens this help page
 * The *p* button runs a preprocessing step that creates a hyperstack of the original image and a thresholded version of it.
 * the *d* button will run the detection of the axons (the inner parts)
 * the *r* button renames the rois starting from the first selected roi in the roi-manager. Use this after manual additions/deletions so that the numbers in the results table will correspond to the numbers in the roi-names.
 * the *f* button will run the detection of the outer borders including the myelin
 * the *s* button allows to smooth the current selection
 * the *m* button will measure the pg-factor and the ag-factor

# Options

Open the options-dialog by right-clicking on the button with the image.

![gRatio-Options.png](https://github.com/user-attachments/assets/13988922-0311-47ba-8270-7fdb6effe921)

 * *radius of median filter* - Before the image is thresholded to create a mask a median filter with the given radius is applied
 * *min. size of axons* - When detecting the axons, objects smaller than the min. size will not be taken into account
 * *min. solidity of axons* - When detecting the axons, objects with a smaller solidity will be considered background
 * *axon roi colour* - The colour of the rois for the axons.
 * *axon roi width* - The width of the rois for the axons.
 * *myelin roi colour* - The colour of the rois for the myelin
 * *myelin roi width* - The width of the rois for the myelin.

By right-clicking on the *r*-button you can open the options dialog for the rename rois tool.

![gRatio-Options2.png](https://github.com/user-attachments/assets/e30e97f5-5847-47b8-a019-5a2e094ea29c)

  * *object name* - The name of the objects selected, i.e. the base name of the rois.

# Usage

Open an input image and press the *p*-button to prepare the image. This will create an overlay of the original image and a binary mask of the image which will be needed for the next steps. 

Press the *d*-button to detect the axons. If necessary correct the resulting selections manually. Remove background areas that have been selected, correct the contour of selections by clicking on the label of the selection, than using the brush selection tool and pressing update on the roi-manager. Make sure that all axons are selected including those that touch the borders of the image.

Press the *r*-button to rename the rois so that the numbers in the results table will correspond to the numbers in the roi-manager.

Press the *f*-button to detect the myelin around the axons. This step will take some time. While working the number of time steps (generations) is displayed in the log-window. After the detection finished you can again manually correct the selections. You can use the *s*-button to smooth an existing selection.

Press the *m*-button to measure the pg and the ag-factor.

# Results

Results before manual corrections:

![result01.png](https://github.com/user-attachments/assets/0f69e0a5-68d3-47bd-a98e-1cd6ee23aeca) ![measurements.png](https://github.com/user-attachments/assets/3d4d489e-c7b3-4a8f-bf6b-c6e2559a07aa) ![area.png](https://github.com/user-attachments/assets/ef6894a7-d699-491f-a8c7-dfb883854168)                      

# Method

## Detection of axons

A median filter is applied to the image. An automatic threshold (Default dark) is applied to the image and the image is converted to a mask. The fill hole command is called. The particle analyzer is used to detect the axons and axons too small or with a solidity not high enough are removed. For the remaining selections the convex hull is calculated and then interpolated with interval 1 and the smooth option activated. The selections are renamed to axon followed by a number consisting of 4 digits.

## Area and number of axons

When pressing the *f*-button. First the area covered by axons, by myelin and by empty space are calculated and the axons are counted.

## Detection of myelin

An index mask is created from the axon image and combined with the binary mask. The result is an image where pixels belonging to an axon have the number of the axon, pixels belonging to the surrounding myelin have the value 0 and background pixels (neither axon nor surrounding myelin) have the value 255.  A cellular automaton is used to determine for each myelin pixel to which axon it belongs. In each step for a pixel with value 0 the value in the next generation will be the maximum value of its neighbours (4-connected neighbourhood) where background pixels (255) are given the value 0. The iteration ends when in one step no more modifications are made.

# Publications using this tool

1. Wu, J., Wang, Y., Li, X., Ouyang, P., Cai, Y., He, Y., Zhang, M., Luan, X., Jin, Y., Wang, J., Xiao, Y., Liang, Y., Xie, F., Shu, Y., Hu, J., Chang, C., Jiang, J., Wu, D., Zhao, Y., Liu, T., Li, Yuxin, Huang, X., Li, Yao, Zhang, J., Cao, Y., Cheng, X., Mao, Y., Rao, Y., Cao, L., Peng, B., 2025. [Microglia replacement halts the progression of microgliopathy in mice and humans](https://doi.org/10.1126/science.adr1015). Science 389, eadr1015. 

1. Baudouin, L., Adès, N., Kanté, K., Bachelin, C., Hmidan, H., Deboux, C., Panic, R., Ben Messaoud, R., Velut, Y., Hamada, S., Pionneau, C., Duarte, K., Poëa‐Guyon, S., Barnier, J., Nait Oumesmar, B., Bouslama‐Oueghlani, L., 2024. [Antagonistic actions of PAK1 and NF2 /Merlin drive myelin membrane expansion in oligodendrocytes](https://onlinelibrary.wiley.com/doi/10.1002/glia.24570). Glia 72, 1518–1540. 

1. Baudouin, L., Adès, N., Kanté, K., Czarnecki, A., Bachelin, C., Baskaran, A., Langui, D., Millécamps, A., Gurchenkov, B., Velut, Y., Duarte, K., Barnier, J., Nait Oumesmar, B., Bouslama‐Oueghlani, L., 2021. [Co‐culture of exogenous oligodendrocytes with unmyelinated cerebella: Revisiting ex vivo models and new tools to study myelination](https://onlinelibrary.wiley.com/doi/10.1002/glia.24001). Glia 69, 1916–1931. https://doi.org/10.1002/glia.24001

1. Wolfe, T., Hoffman, K., Hogan, M.K., Salazar, B., Tang, X., Chaboub, L., Quini, C.C., Lu, Z., and Horner, P.J. (2021). [Quantification of Myelinated Nerve Fraction and Degeneration in Spinal Cord Neuropil by SHIFT MRI](https://onlinelibrary.wiley.com/doi/full/10.1002/jmri.27397). J Magn Reson Imaging 53, 1162–1174.

1. Atkinson, R. (2018). [Frontotemporal dementia and amyotrophic lateral sclerosis proteins in neurite health and dysfunction](https://eprints.utas.edu.au/28371/1/Atkinson_whole_thesis.pdf). University of Tasmania.

# Other (third party) solutions for the problem

 * [MyelTracer](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8298095/)
   * An opencv based semi-automatic solution for windows and mac.


 * [GRatio for ImageJ ](http://gratio.efil.de/)
   * An ImageJ plugin