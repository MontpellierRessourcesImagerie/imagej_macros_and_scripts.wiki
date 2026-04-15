The Wound Healing Coherency Tool can be used to analyze scratch assays. It measures the area of a wound in a cellular tissue on a stack of images representing a time-series. An example image can be found here: [TimeLapse_2.tif](http://dev.mri.cnrs.fr/attachments/download/1781/TimeLapse_2.tif).

The source code in github can be found [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/measure_wound_healing_coherency).

# Getting Started

The macro needs FeatureJ and MorphoLibJ to be installed. In FIJI they can be installed via the updater by activating the ImageScience update site and the IJPB-plugins site. To install the tools, drag the link [Measure_Wound_Healing_Coherency.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/measure_wound_healing_coherency/measure_wound_healing_coherency.ijm) to the ImageJ launcher window and save it under macros/toolsets in the FIJI installation.

Select the "Measure_Wound_Healing_Coherency" toolset from the >> button of the ImageJ launcher.

![toolset.png](http://dev.mri.cnrs.fr/attachments/download/1783/toolset.png)
 
* the first button opens this help-page.
* the *m* button starts the measurement on the active stack

# Options

By right-clicking on the m button you can open the options dialog.

![options.png](http://dev.mri.cnrs.fr/attachments/download/1784/options.png)

 * radius close: the radius of the morphological close filter that is applied after a mask has been created
 * radius open: the radius of the morphological open filter that is applied after a mask has been created
 * radius big close: after small objects have been eliminated a close filter with this radius is applied
 * min-size: minimum size of tissue objects that will be taken into account
 * sigma for coherency: to calculate the coherency, "FeatureJ structure" is used to calculate the smallest and largest structure eigenvalues. Sigma is passed to the FeatureJ Structure smoothing parameter.
 * window size for coherency: to calculate the coherency, "FeatureJ structure" is used to calculate the smallest and largest structure eigenvalues. Window size is passed to the FeatureJ Structure integration parameter.

# Results

![res01.png](http://dev.mri.cnrs.fr/attachments/download/1785/res01.png) ![res02.png](http://dev.mri.cnrs.fr/attachments/download/1786/res02.png) ![measurements.png](http://dev.mri.cnrs.fr/attachments/download/1787/measurements.png)

# See also

* [[Wound Healing Tool]]

# Other links

1. [ImageJ practical skills - cell scratch test analysis (plug-in articles)](https://zhuanlan.zhihu.com/p/82852406) (Chinese) - Instructions of how to install and use the tool.

# Publications using the tool

1. Jiang, J., Cai, C., Li, S., Xiong, Y., Liu, C., Shu, Z., Yang, J., Zheng, M., Tang, T., Liu, W., Zhu, H., Shahbazi, M.-A., Xiao, J., 2025. [Triple-effect strategy with taxifolin-whitlockite nanoparticles embedded hydrogel for osteoporotic bone defect repair and bone homeostasis modulation](https://doi.org/10.1016/j.cej.2025.163133). Chemical Engineering Journal 515, 163133. 

1. Zhu, M., Deng, X., Zhang, N., Zhang, P., Lai, C., Cai, S., Huang, J., Chen, X., Liu, Y., Zeng, W., Ke, M., 2024. [Dexamethasone induces trabecular meshwork cell myofibroblast transdifferentiation through ARHGEF26](https://faseb.onlinelibrary.wiley.com/doi/abs/10.1096/fj.202400400RR). The FASEB Journal 38, e23848. 10.1096/fj.202400400RR

1. Zhou, H., Sun, W. & Zou, J. [Analysis of expression profiles and prognostic value of COP9 signalosome subunits for patients with head and neck squamous cell carcinoma](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8477071/). Oncol Lett 22, 803 (2021).

1. Ye, X., Wei, X., Liao, J., Chen, P., Li, X., Chen, Y., Yang, Y., Zhao, Q., Sun, H., Pan, L., et al. (2021). [4-Hydroxyphenylpyruvate Dioxygenase-Like Protein Promotes Pancreatic Cancer Cell Progression and Is Associated With Glutamine-Mediated Redox Balance](https://www.frontiersin.org/articles/10.3389/fonc.2020.617190/full). Front. Oncol. 10, 617190.

