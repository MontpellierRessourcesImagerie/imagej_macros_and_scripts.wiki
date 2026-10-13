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

# Literature

1. Legland, D., Arganda-Carreras, I., & Andrey, P. (2016). MorphoLibJ: integrated library and plugins for mathematical morphology with ImageJ. Bioinformatics, btw413.[ doi:10.1093/bioinformatics/btw413](https://doi.org/10.1093/bioinformatics/btw413)