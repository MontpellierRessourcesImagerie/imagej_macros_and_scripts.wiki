Tools to estimate the width-profile of an object given as a binary mask image.

Calculate the width profile of the object
 * as local thickness 
 * as voronoi distance between two parts of the contour-line
 * perpendicular to the axis of inertia
 * at regular distances using rays perpendicular to a centerline segment 

<img align='top'  src="https://github.com/user-attachments/assets/c8bfc9df-282a-41cc-be3d-acc505d6e03f" height='400'/> 
<img align='top'  src="https://github.com/user-attachments/assets/e5c3be81-a493-4194-8c89-ca7e20043e70" height='350'/> 
<img align='top'  src="https://github.com/user-attachments/assets/9b5921d6-c2df-435a-b354-ee279c8c3757" height='200'/> 

---

The source code in github can be found [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/width_profile_tools). Example images can be downloaded from the toolset.

# Getting started

You must have the [MorphoLibJ-plugin](https://imagej.net/plugins/morpholibj#installation) [1] installed. 

To install the tool save the file [width_profile_tools.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/width_profile_tools/width_profile_tools.ijm) into the folder ``macros/toolsets`` of your FIJI installation. Start FIJI and select the ``width_profile_tools``-toolset from the ``>>``-button.

![toolset.png](https://github.com/user-attachments/assets/7ffc9678-f731-47ac-be36-84496c617c8b)

Press the install/update-button (cloud with an arrow) to install the tools and restart FIJI after the installation finished.

* the first button opens this help-page.
* the ``t``-button calculates the width profile using the **[local thickness plugins](https://imagej.net/imagej-wiki-static/Local_Thickness)**
* the ``v``-button calculates the width profile using the **voronoi-distance** between two parts of the outline of the object
* the ``i``-button calculates the width profile from line-segments **perpendicular to the axis of inertia** of the object
* the ``c``-button calculates the width profile from line-segments **perpendicular to the centerline** of the object
* the ``utilities``-menu contains utilities to 
    * select the centerline
    * smooth a mask image
    * create a line-roi from a mask image containing a one pixel wide line
    * re-measure the local-thickness after having suppressed widths from the thickness-image
* the ``install/update``-button installs the tools or updates them to a different version.
* the ``images``-menu allows to download an example dataset and to open the images from the dataset.

# Width profile using local thickness

The local thickness at a point p in a structure is defined in [2] as the diameter of the largest sphere, that contains the point p and that fits entirely into the structure. In the 2D-case we use a circle instead of the sphere.

![thickness_in_a_point.png](https://github.com/user-attachments/assets/bf85bc29-7057-4544-8d39-0887cdf68aaa) 

To calculate the local thickness, create a binary mask and press the ``t``-button. 

![thickness_result.png](https://github.com/user-attachments/assets/87c553b7-569a-4d5e-9e99-c7b3f54291d7)

If the border is not smooth we get some small thickness values for the bumpy regions. In case they are not wanted, we can suppress them as suggested in [2], if their thickness is smaller than the smallest thickness of the main structure. To do this in practice, set a lower threshold on the 32-bit result image, so that the unwanted values become excluded. Apply the threshold and make sure to answer ``Set to NaN`` in the dialog. This way the unwanted values will be eliminated without changing the remaining values. To measure the corrected thickness values (mean, min, max, ...) use the ``Re-Measure Thickness``-tool from the utilities menu of the toolbar. You can also create a new calibration bar for the 32-result image, using ImageJ's ``Analyze › Tools › Calibration Bar...`` command. Before running the command make sure that the contrast limits a reset with the ``Brightness & Contrast``-adjuster.

![thickness_result_corrected](https://github.com/user-attachments/assets/e77f22e3-f997-4cb0-ab34-aa9f129dafa6)

We can also create a centerline-roi from the input mask image, transfer it to the thickness image and create a profile plot. You can use the ``Select Centerline``-command from the utilities menu to create a centerline-roi. Select the thickness-image and click on the centerline-roi in the roi-manager to activate it on the image. Create the profile plot with the command ``̀Analyze › Plot Profile``.

![thickness_result_plot.png](https://github.com/user-attachments/assets/73af8393-1d49-4cb3-8b50-982742e866d6)

# Width Profile using the Voronoi-Distance

The Voronoi-diagram partitions the plane in a way that all points in the same cell have the same nearest object. See [3] for a list of literature about Voronoi-diagrams.

<img align='center'  src="https://github.com/user-attachments/assets/c234a599-5860-4928-ac84-0b76c559f471" height='255'/> 

---

By taking two parts of the outline of a structure as objects, we can find the Voronoi-separation-line on which all points have equal distance to both objects and the distance to the two objects on each point of the separation-line. To get the width of the structure we multiply the distance by 2.

You can calculate the width profile with the Voronoi-method by pressing the ``v``-button on the toolset.

![Voronoi-result.png](https://github.com/user-attachments/assets/f7b76a4f-16d9-43de-84b6-9aa338dc3d53)

If the structure touches the edges of the images on both ends, its outline is naturally separated into to parts. If that is not the case, two rois marking the opposite ends of the structure need to be provided. Draw each roi using ImageJ's Rectangle- or Polygon-Selection tool and add it to the overlay of the image (ctrl+b), before running the Voronoi-width-profile tool.

![voronoi_with_caps.png](https://github.com/user-attachments/assets/35cb884f-eb97-4506-b982-5e5d892ad0e0)

# Width profile using line segments perpendicular to the inertia axis

If the inertia axis of the structure is approximately straight, we can measure the width profile by using line segments from one border to the other, perpendicular to the inertia axis. Note that these widths do not generally correspond to shortest distances from one point on one border to a point on the other border. 

![perpendicular_inertia_axis_result.png](https://github.com/user-attachments/assets/33bf9174-0f1a-4dea-8633-4c72a43edd45)

You can run the width-profile perpendicular to the inertia axis by pressing the ``i``-button on the toolset. A right click on the button opens the option dialog. The options are:
 * Sample Width
    * The distance between two line segments. 
 * Left offset / Right offset
    * The distance from the ends of the structure for the first and last line-segment. Use this to avoid line-segments that are not entirely in the image

# Width profile using line segments perpendicular to the centerline

Create a centerline roi using one of the methods from the ``Select Centerline``-tool in the ``Utilities``-menu of the toolset, then press the ``c``-button. 

![perpendicular-centerline-result.png](https://github.com/user-attachments/assets/3c06a0c1-917b-40d3-a85e-92716d88f8a4)

Again we are not measuring shortest distances from one border to the other. The method will not work well if the object has knee or elbow-like forms, leading to sharp-curves in the centerline. 

A right-click on the ``c``-button allows to modify the options of the tool:

 * Sample Width
    * The distance between two line segments. 
 * Left offset / Right offset
    * The distance from the ends of the structure for the first and last line-segment. Use this to avoid line-segments that are not entirely in the image
 * Radius
    * Each line segment will be calculated perpendicular to a line segment with the start point radius points before the position and the end point radius points ahead of the position. Larger radii will give smoother changes of directions, however with too large radii, the whole rotated line segment might be outside of the structure.

# Macro-recordable commands

All tools and utilities available from the toolset are provided as separate commands and are macro-recordable. Run the commands from ``Plugins › Width-Profile-Tools`` to record the parameters.

# History

<dl>
<dt>01.09.2023 Wrote a new installer/updater</dt>
<di>The old version stopped working due to changes of github. The new one is implemented in jython. If you do not have jython installed, the first time you run the installer/updater, jython will be installed. You then have to restart Fiji and run the updater again.
</di>
</dl>

# Slides of the I2K 2024 workshop

 * [i2k2024-width-profile-tools.pdf](https://github.com/user-attachments/files/17482261/i2k2024-width-profile-tools.pdf)

# Filament Toolbox (Python - Napari)

The [filament toolbox](https://github.com/MontpellierRessourcesImagerie/filament-toolbox) also includes two methods that allow to measure the widths of 2D and 3D structures: [fast local thickness](https://github.com/MontpellierRessourcesImagerie/filament-toolbox/wiki/Local-Thickness) and the [medial axis transform](https://github.com/MontpellierRessourcesImagerie/filament-toolbox/wiki/Medial-Axis-Transform) with [kimimaro](https://github.com/seung-lab/kimimaro).

# Other (third party) width-profile software 

 * [InteredgeDistance macro](https://sourceforge.net/projects/interedgedistance/)

# Literature

[1] Legland, D., Arganda-Carreras, I., & Andrey, P. (2016). MorphoLibJ: integrated library and plugins for mathematical morphology with ImageJ. Bioinformatics, btw413.[ doi:10.1093/bioinformatics/btw413](https://doi.org/10.1093/bioinformatics/btw413)

[2] Hildebrand, T., and Rüegsegger, P. (1997). A new method for the model‐independent assessment of thickness in three‐dimensional images. Journal of Microscopy 185, 67–75. 10.1046/j.1365-2818.1997.1340694.x.

[3] Bernal, Javier. (1993). Bibliographic Notes on Voronoi Diagrams. 

# Publications using this tool

1. Bacchetti, R., Stevens, S., Lemgruber, L., Gonzalez Oliva, M.A., Sands, E.M., Alexandrou, K., Tinti, M., Robinson, L., Hanna, J.C., Seizova, S., Goddard, P., Vassalli, M., Pawlowic, M.C., 2025. [Cryptosporidium oocyst wall proteins are true components of the oocyst wall and COWP8 is not required for parasite transmission](https://doi.org/10.1371/journal.ppat.1013561). PLoS Pathog 21, e1013561. 