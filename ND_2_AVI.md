The tool converts multi-position ND-time-series to avi movies and allows to add a time-stamp to each frame.

# Getting Started

You must have the [Timebar](https://imagej.net/plugins/timebar)-plugin installed. Save the file [nd_2_avi.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/nd2Avi/nd_2_avi.ijm) into the folder ``macros/toolsets`` of your FIJI installation. 

Select the "nd_2_avi" tool from the >> button of the ImageJ launcher.

![ns2avi_toolbar.png](https://dev.mri.cnrs.fr/attachments/download/2627/ns2avi_toolbar.png)

 * The first button opens this help-page
 * The ``c``-button converts an nd-file to an avi-movie, adds the timestamps and also creates a single tiff-image for each series

# Options

Right-click the ``c``-button to open the options-dialog.

![ns2avi_options.png](https://dev.mri.cnrs.fr/attachments/download/2626/ns2avi_options.png)

 <dl>
   <dt>time intervall in seconds</dt>
   <dd>The time between to frames in the time-series in seconds</dd>
   <dt>AVI frame rate</dt>
   <dd>The number of frames per second in the exported avi-movie</dd>
   <dt>offset</dt>
   <dd>The value at which the timestamp starts in the first frame of the movie (usually 0)</dd>
   <dt>thickness</dt>
   <dd>The thickness of the font</dd>
   <dt>font size</dt>
   <dd>The size of the font</dd>
   <dt>color</dt>
   <dd>The foreground color of the timestamp</dd>
   <dt>background color</dt>
   <dd>The background color of the timestamp</dd>
   <dt>location</dt>
   <dd>The location where the timestamp will be added to the frame, if "at selection" is chosen, the image must contain a selection.</dd>
   <dt>time format</dt>
   <dd>The format of the timestamp.</dd>
   <dt>bold</dt>
   <dd>If selected a bold font will be used</dd>
   <dt>hide bar</dt>
   <dd>If selected the progress bar will not be displayed with the timestamp</dd>
   <dt>serif font</dt>
   <dd>If selected a serif font will be used</dd>
   <dt>show units</dt>
   <dd>If selected the time units (days, minutes, seconds, ...) will be displayed</dd>
 </dl>

# Usage

Press the ``c``-button and in the file-dialog that will be opened, choose the folder containing the nd-file. The result avi and tif-files will be written to a subfolder  named ``converted`` of the input folder.