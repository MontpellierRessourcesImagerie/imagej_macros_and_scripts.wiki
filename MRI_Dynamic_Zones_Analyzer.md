Find and segment zones in which the intensity changes over time. Classify the zones into zones with increasing, decreasing, constant, u-shaped and n-shapes intensity profiles.

![active_zones.gif](https://dev.mri.cnrs.fr/attachments/download/2640/active_zones.gif)
![TotalIntDynamicZonesLabel=46.png](https://dev.mri.cnrs.fr/attachments/download/2641/TotalIntDynamicZonesLabel=46.png)

# Getting Started 

If you want to align the frames, you must have [stackreg](https://imagej.net/update-sites/big-epfl) installed. You also need to have [morpholibj (IJPB-plugins)](https://imagej.net/plugins/morpholibj#installation) installed.

To install the tool save the file [analyze_dynamic_zones.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/analyze_dynamic_zones/analyze_dynamic_zones.ijm) into the folder ``macros/toolsets`` of your FIJI installation and the file [cross_correlation.py](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/analyze_dynamic_zones/cross_correlation.py) into the folder ``plugins``of your FIJI installation. Restart FIJI.

Select the "analyze_dynamic_zones" toolset from the >> button of the ImageJ launcher.

![toolbar.png](https://dev.mri.cnrs.fr/attachments/download/2643/toolbar.png)

 * the first button opens this help-page
 * the ``a``-button runs the analysis on the current image
 * the ``t``-button displays a plot of the total intensity over time for a selected region (select the ROI in the image before pressing the button)
 * the ``p``-button displays a plot of the area over time for a selected region (select the ROI in the image before pressing the button)
 * the ``m``-button displays a plot of the mean intensity over time for a selected region (select the ROI in the image before pressing the button)

# Usage

Open a 2D-time-lapse image, adapt the parameters to your needs (right-click on the ``a``-button) and press the ``a``-button. Zones of activity (non constant signal over time) will be segmented and the corresponding labels will be overlaid over the image. Each zone will be labeled increasing, decreasing, constant, n or u. To be considered non-constant the activity must surpass a user selected threshold-value. You can plot the total-intensity, the area and the mean-intensity for a selected zone (click on the label in the image or on the row in the roi-manager) over time.

# Options

![options.png](https://dev.mri.cnrs.fr/attachments/download/2642/options.png) 

 <dl> <dt> Dynamic </dt><dd> Choose whether to use the total intensity, the area or the mean intensity classify the zones</dd>
      <dt> Dynamic threshold </dt><dd> The activity must be above the threshold to be considered non-constant</dd>
      <dt> Radius of background filter </dt><dd> The radius of the filter that will be used to remove the background. It should be large enough to make the objects of interest mostly disappear.</dd>
      <dt> Gradient filter xy-radius</dt><dd> The radius in x and y of the gradient filter. We are interested in the changes in time so the value for xy should be small</dd>
      <dt> Gradient filter z-radius</dt><dd> The radius in z (really t) of the gradient filter.</dd>
 <dt> Border size</dt><dd> The pixels up to the given distance from the border will be set to zero, to remove objects on the border of the image that would hinder the segmentation.</dd>
 <dt> Align frames</dt><dd> If selected the frames will be aligned with respect to rigid-body transformations, using stack-reg.</dd>
<dt>Show constant zones</dt><dd>If selected ROIs will also be created for constant zones, otherwise only for zones with some activity</dd>
</dl>

# Method

A blurred version of the image is subtracted from the input image to remove background. The z- and t-axes are swapped and a 3D morphological gradient filter is applied. The result is binarized using the Otsu-autothreshold (based on the stack histogram) and a connected component labeling is run after ``Fill holes`` has been applied and the border pixels have been removed. For each Label the t-profile for the mean intensity, the area and the total intensity are written to a table. The ``Error Function`` is fit to each plot. The values at the first frame, the last frame and a maximum or minimum between the two are compared to classify the zone.

# Literature

1. Legland, D., Arganda-Carreras, I., & Andrey, P. (2016). MorphoLibJ: integrated library and plugins for mathematical morphology with ImageJ. Bioinformatics, btw413.[ doi:10.1093/bioinformatics/btw413](https://doi.org/10.1093/bioinformatics/btw413)

2. P. Thévenaz, U.E. Ruttimann, M. Unser, "[A Pyramid Approach to Subpixel Registration Based on Intensity](http://bigwww.epfl.ch/publications/thevenaz9801.html)," IEEE Transactions on Image Processing, vol. 7, no. 1, pp. 27-41, January 1998. Other relevant on-line publications are available at http://bigwww.epfl.ch/publications/.

