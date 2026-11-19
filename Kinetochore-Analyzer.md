Segment kinetochores in yeast cells and measure the co-occurrence with a molecule in a different fluorescent channel. Two measurement approaches are available: the classic overlap-based approach and a dilated approach.

<img width="344"  alt="control image" src="https://github.com/user-attachments/assets/8a7020d5-ec20-42cc-8672-e2b7892cab57" />
<img width="344"  alt="measurments" src="https://github.com/user-attachments/assets/bb3b59f5-834f-487d-a73d-65871ebde33f" />

# Installation

- You must have [cellpose 3](https://github.com/msmsadegh/cellpose3#installation) installed.
- You must have the [MorphoLibJ-plugin](https://imagej.net/plugins/morpholibj#installation) [1] installed.
- You must have the [PTBIOP-plugin](https://wiki-biop.epfl.ch/en/ipa/fiji/update-site) installed.
- Download the [cellpose model](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/releases/download/v1.30/size_cyto3.npy) and the [labkit classifier](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/releases/download/v1.30/kinetochore.classifier) and note the paths under which you saved them.

Download the file [kinetochore_analyzer.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/refs/heads/master/volker/toolsets/kinetochores/kinetochore_analyzer.ijm) and put it into the ``macros/toolsets``-folder of your FIJI installation. Restart FIJI and select the ``kinetochore_analyzer``-toolset from the switch toolsets-button (``>>``). 

<img width="317" height="31" alt="image" src="https://github.com/user-attachments/assets/a24b4f86-a942-482a-b10e-bc99487fe7c7" />

Press the install or update button and follow the instructions. This installs the scripts of both measurement approaches into ``plugins/kinetochore_analyzer/``. The dilated approach is available as the menu commands ``Analyze Dilated Kinetochores`` and ``Batch Analyze Dilated Kinetochores`` in the Plugins menu.

# Options

A right-click on a tool-button opens its options-dialog.

<img width="500" alt="options" src="https://github.com/user-attachments/assets/462001be-f4ba-4f46-af51-d373da0b26a1" />

<dl>
<dt>signal channel</dt><dd>The channel containing the signal that will be measured.</dd>
<dt>kinetochore channel</dt><dd>The channel containing the kinetochores.</dd>
<dt>cell channel</dt><dd>The channel containing the cells (can be the same as the signal channel).</dd>
<dt>cell diameter</dt><dd>The diameter of the cells in the image in pixel to match to the diameter of cells with which cellpose was trained.</dd>
<dt>conda env path</dt><dd>The path to the conda environment containing your cellpose installation.</dd>
<dt>model path</dt><dd>The path to the cellpose model.</dd>
<dt>labkit classifier path</dt><dd>The path to the labkit classifier used to segment the kinetochores and the signal.</dd>
<dt>spot label</dt><dd>The label representing the kinetochores or the signal in the results of the labkit classifier. If you are using the provided classifier the value is 2.</dd>
<dt>background subtraction value</dt><dd>The value which is subtracted from the signal in each cell before the signal is measured. It can be the mean, the maximum, the mode or the median of the signal intensities in the cell. The value is computed on the cell region excluding the kinetochores and the signal regions, and is then subtracted from all signal pixels of that cell.</dd>
<dt>use gpu</dt><dd>If selected the cellpose model is run using the gpu. You need to have an appropriate gpu and corresponding cuda version installed. If not selected, the model is run on the cpu.</dd>
</dl>

<img width="279" height="180" alt="image" src="https://github.com/user-attachments/assets/6d4b505c-83aa-4331-ae1f-a00c7690a8d3" />

<dl>
<dt>image file extension</dt><dd>The file extension of the files you want to analyze.</dd>
</dl>

The dialog of the dilated approach contains two additional options:

<dl>
<dt>kinetochore dilation radius</dt><dd>The radius in pixels by which the kinetochores are dilated before the signal is measured. The dilated regions are restricted to the cells.</dd>
<dt>signal threshold</dt><dd>A threshold in intensity applied to the background-corrected signal. Only pixels with an intensity greater than or equal to the threshold are measured.</dd>
</dl>

# Methods

The cells are segmented with cellpose 3. The kinetochores and the spots in the signal image are segmented with a labkit classifier. Kinetochores and signal outside of cells are removed as false detections. The kinetochores are labelled with the labels of the corresponding cells.

For each cell, a background value is computed from the signal intensities in the cell region excluding the kinetochores and the signal regions. Depending on the option ``background subtraction value`` either the mean, the maximum, the mode or the median of these intensities is used. This value is subtracted from all signal pixels of the corresponding cell, resulting in a background-corrected signal.

<br>

**Overlap approach (``Kinetochore Measurements``):** The kinetochores and the signal are segmented independently, both restricted to the cells. For each cell with kinetochores, the background-corrected signal is measured over the complete segmented signal regions of that cell, i.e. not only over the part of the signal that overlaps the kinetochores. This was chosen because the signal spots sometimes lie next to the kinetochores rather than inside them. No dilation and no signal threshold are applied. Cells with kinetochores but without any signal are reported with zeros.

<br>

**Dilated approach (``Dilated Kinetochore Measurements``):** The kinetochores are dilated by the ``kinetochore dilation radius`` and the dilated regions are restricted to the cells. Only pixels of the background-corrected signal with an intensity greater than or equal to the ``signal threshold`` are measured. One entry is created per cell that has kinetochores. Cells with kinetochores but without a signal pixel above the threshold are reported with zeros.

<br>

The control image shows a maximum projection of the input image in which the signal channel is replaced by the background-corrected signal, so that the intensities displayed and overlaid with the measured regions correspond exactly to the values that are measured. The cell contours and the kinetochores are shown as overlays, and the measured signal regions (or measured zones) are highlighted.

The area, mean intensity, integrated density and the raw integrated density are reported. As in FIJI/ImageJ, the integrated density is the mean intensity multiplied by the area of the object in physical units. The raw integrated density is the sum of all pixel values or the mean intensity multiplied by the number of pixels of the object. 

# Literature

1. Legland, D., Arganda-Carreras, I., & Andrey, P. (2016). MorphoLibJ: integrated library and plugins for mathematical morphology with ImageJ. Bioinformatics, btw413.[ doi:10.1093/bioinformatics/btw413](https://doi.org/10.1093/bioinformatics/btw413)
