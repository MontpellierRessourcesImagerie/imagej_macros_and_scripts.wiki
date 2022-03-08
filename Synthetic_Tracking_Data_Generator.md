The tool allows to simulated particle moving away from a center, moving towards a center or particles diffusing around a center.

![simulated_faster.gif](https://dev.mri.cnrs.fr/attachments/download/2562/simulated_faster.gif)
![tracks_table.png](https://dev.mri.cnrs.fr/attachments/download/2560/tracks_table.png)

The source code in git-hub can be found [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/synthetic_tracking_data_generator).

# Getting started

Download the [synthetic_tracking_data_generator.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/synthetic_tracking_data_generator/synthetic_tracking_data_generator.ijm) and put it into the ``macros/toolsets`` folder of your FIJI installation.

Select the "synthetic tracking data generator" toolset from the >> button of the ImageJ launcher.

![toolbar.png](https://dev.mri.cnrs.fr/attachments/download/2561/toolbar.png)

 * The first button opens this help-page.
 * The second button creates the moving particles in form of a table containing the ids and coordinates.
 * The third button creates a time-series stack showing the moving particles.

# Options

Right-click the ``c-button`` to open the options for the track creation.

![options_create_track.png](https://dev.mri.cnrs.fr/attachments/download/2565/options_create_track.png)

 <dl><dt> Nr. of Frames
     </dt>
      <dd>The number of frames in the time-series stack</dd>
     <dt> Image width
     </dt>
      <dd>The width of the images in pixel.</dd>
     <dt> Image height
     </dt>
      <dd>The height of the images in pixel.</dd>
      <dt> Nr. of particles
     </dt>
      <dd>The number of the particles. The number remains constant for all frames.</dd>
      <dt> Center
     </dt>
      <dd>The coordinates x, y around which the points are arranged and from which they move away.</dd>
     <dt> Initial distance
     </dt>
      <dd>The mean and stdDev of the initial distance of the points from the center.</dd>
     <dt> speed
     </dt>
      <dd>The mean and stdDev of the speed of the particles.</dd>
      <dt> angular deviation
     </dt>
      <dd>The mean and stdDev of the angle of deviation of the particles from their current direction in each step.</dd>
      <dt> Reverse time
     </dt>
      <dd>Reverses the time after creation of the tracks. This can be used to create particles moving towards the center</dd>
</dl>

Right-click the ``d-button`` to open the options for the drawing of the particles.

![options_draw_tracks.png](https://dev.mri.cnrs.fr/attachments/download/2564/options_draw_tracks.png)

  * spot radius - The radius with which the spots are drawn


