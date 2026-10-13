Segment kinetochores in yeast cells and measure the co-occurence with a molecule in a different fluorescent channel.

<img width="344"  alt="control image" src="https://github.com/user-attachments/assets/8a7020d5-ec20-42cc-8672-e2b7892cab57" />
<img width="344"  alt="measurments" src="https://github.com/user-attachments/assets/bb3b59f5-834f-487d-a73d-65871ebde33f" />


# Installation

- You must have [cellpose 3](https://github.com/msmsadegh/cellpose3#installation) installed.
- You must have the [MorphoLibJ-plugin](https://imagej.net/plugins/morpholibj#installation) [1] installed.
- You must have the [PTBIOP-plugin](https://wiki-biop.epfl.ch/en/ipa/fiji/update-site) installed.
- Download the [cellpose model](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/releases/download/v1.30/size_cyto3.npy) and the [labkit classifier](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/releases/download/v1.30/kinetochore.classifier) and note the paths under which you saved them.

Download the file [kinetochore_analyzer.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/refs/heads/master/volker/toolsets/kinetochores/kinetochore_analyzer.ijm) and put it into the ``macros/toolsets``-folder of your FIJI installation. Restart FIJI and select the ``kinetochore_analyzer``-toolset from the switch toolsets-button (``>>``). 

<img width="317" height="31" alt="image" src="https://github.com/user-attachments/assets/a24b4f86-a942-482a-b10e-bc99487fe7c7" />

Press the install or update button and follow the instructions.

# Options

A right-click on a tool-button opens its options-dialog.

<img width="500" alt="options" src="https://github.com/user-attachments/assets/462001be-f4ba-4f46-af51-d373da0b26a1" />

<dl>
<dt>signal channel</dt><dd>The channel containing the signal that will be measured.</dd>
<dt>kinetochore channel</dt><dd>The channel containing the kinetochores.</dd>
<dt>cell channel</dt><dd>The channel containing the cells (can be the same as the signal channel).</dd>
<dt>cell diameter</dt><dd>The diameter of the cells in the image in pixel to match to the diameter of cells with which cellpose was trained.</dd>
<dt>conda path</dt><dd>The path to the conda environment containing your cellpose installation</dd>
<dt>model path</dt><dd>The path to the cellpose model</dd>
<dt>labkit classifier path</dt><dd>The path to the labkit classifier used to segment the kinetochores and the signal</dd>
<dt>spot label</dt><dd>The label representing the kinetochores or the signal in the results of the labkit classifier. If you are using the provided classifier the value is 2.</dd>
<dt>background subtraction</dt><dd>The intensity in each cell is subtracted from the signal before the signal is measured. The option defines which value is used for the subtraction</dd>
<dt>use gpu</dt><dd>If selected the cellpose model is run using the gpu. You need to have an appropriate gpu and corresponding cuda version installed. If not selected, the model is run on the cpu.</dd>
</dl>

<img width="279" height="180" alt="image" src="https://github.com/user-attachments/assets/6d4b505c-83aa-4331-ae1f-a00c7690a8d3" />

<dl>
<dt>image file extension</dt><dd>The file extension of the files you want to analyze</dd>
</dl>

# Literature

1. Legland, D., Arganda-Carreras, I., & Andrey, P. (2016). MorphoLibJ: integrated library and plugins for mathematical morphology with ImageJ. Bioinformatics, btw413.[ doi:10.1093/bioinformatics/btw413](https://doi.org/10.1093/bioinformatics/btw413)