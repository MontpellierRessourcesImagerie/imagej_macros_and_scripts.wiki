![cell_invasion](https://github.com/user-attachments/assets/650dac4c-84c4-438b-a986-0446b2c68643)

The tool allows to measure the area of the invading spheroïd in a 3D cell invasion assay. It can also count and measure the area of the nuclei within the spheroïd. You can find an example time-series of image here: [lzrs1.zip](http://dev.mri.cnrs.fr/attachments/download/1793/lzrs1.zip).

You can find the source code [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/analyze_spheroid_cell_invasion_in_3D_matrix).

## Getting Started

The macro needs [MorphoLibJ](http://imagej.net/MorphoLibJ) to be installed. In FIJI MorphoLibJ can be installed via the updater by activating the [IJPB-plugins](https://github.com/ijpb/MorphoLibJ) site. To install the tools, drag the link: [Analyze_Spheroid_Cell_Invasion_In_3D_Matrix.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/analyze_spheroid_cell_invasion_in_3D_matrix/Analyze_Spheroid_Cell_Invasion_In_3D_Matrix.ijm) to the ImageJ launcher window, save it under macros/toolsets in the FIJI installation and restart FIJI.

Select the ``Analyze_Spheroid_Cell_Invasion_In_3D_Matrix`` toolset from the >> button of the ImageJ launcher.

<img width="224" height="28" alt="toolbar" src="https://github.com/user-attachments/assets/74ddc06d-3a6b-4e96-97b5-96cb0e3acc97" />

 * the first button opens this help page
 * the *m* button measures the area of the spheroid on the active image
 * the *s* button measures the area of the spheroid on a stack - it can also count the number of nuclei within the spheroid
 * the *b* button runs the measurement of the spheroid in batch mode on a time-series of images

## Options

By right-clicking on the m button you can open the options dialog.

<img width="280" height="197" alt="options-dialog" src="https://github.com/user-attachments/assets/c6e7a89d-34c3-4339-a3e1-933f30174bae" />

 * *radius background subtraction*: the rolling ball radius for the [subtract background](https://imagej.nih.gov/ij/docs/guide/146-29.html#toc-Subsection-29.14) command
 * *remove small objects*: if selected small objects will be removed from the result
 * *min. object size*:  the min. size of objects that will be taken into account when ``remove small objects`` is selected

By right-clicking on the m button you can open the options dialog for processing a stack.

<img width="299" height="422" alt="stack-options" src="https://github.com/user-attachments/assets/b2528e6f-b2cd-4930-a057-24d1513edbc4" />

* **min. nucleus size**: minimum size of objects that are considered to be nuclei
* **subtract background radius**: the radius of the rolling ball for the subtract background operation
* **unsharp mask radius**: the radius of the unsharp mask
* **unsharp mask weight**: the weight of the unsharp mask
* **median filter**: the radius of the median filter
* **remove small objects size**: object smaller than this size are removed in the pre-processing
* **color of the spheroid roi**: the color of the roi that represents the outline of the spheroid
* **stroke-width of the spheroid roi**: the stroke-width of the roi, augment to get a thicker outline
* **color of the nuclei roi**: the color of the roi that represents the outlines of the nuclei
* **stroke-width of the nuclei roi**: the stroke-width of the roi,  augment to get a thicker outline


## Results

<img width="768" height="512" alt="control-images" src="https://github.com/user-attachments/assets/bc92dc78-630b-488c-878b-6067087ef64f" />

<img width="220" height="117" alt="results-table" src="https://github.com/user-attachments/assets/cdf12285-2297-4232-8d6a-2d3c91827a03" />


## Results with nuclei counting

The *s*-button allows to analyse a film with 2 channels. The first channel must contain an image with a fluorescent staining of the nuclei and the second channel the spheroïd. 

![results.png](http://dev.mri.cnrs.fr/attachments/download/2017/results.png)

* **Count**: the number of detected nuclei in the frame (slice).
* **Total Area**: the total area of the detected nuclei in the frame (slice).
* **Average Size**: the average of the area of the nuclei in the frame (slice).
* **spheroid area**: the area of the spheroid in the frame (slice).

The image containing the rois as overlays and the results-table are saved into the results folder, the user specifies when running the tool. 

<img width="460" height="266" alt="Plot of Results_count" src="https://github.com/user-attachments/assets/4be45b24-85e5-48bd-9ab1-690bec0323ec" />

<img width="462" height="266" alt="Plot of Results_area" src="https://github.com/user-attachments/assets/2844a32d-1d92-497a-80ce-3ea87423e6f9" />

# How to cite the tool

You can use the tool's resource id (see [scicrunch.org](https://scicrunch.org/)):

(Analyze Spheroid Cell Invasion In 3D Matrix, RRID:SCR_021204)

## Publications using this tool

1. Menshikh, K., Antonaci, M., Radini, V., Salati, S., Daou, F., Cochis, A., Rimondini, L., 2025. [Pulsed electromagnetic field stimulation subtly modulates doxorubicin sensitivity in a spheroid co-culture model of osteosarcoma](https://doi.org/10.1038/s41598-025-26524-w). Sci Rep 15, 42441. 

1. Kayley Jaworska, 2025. [Developement of 3D in vitro models of glioblastoma](https://pure.hud.ac.uk/ws/portalfiles/portal/112534009/25_Final_thesis.pdf) (PhD). University of Huddersfield, Huddersfield, UK.

1. Quinteira, R., Gimondi, S., Monteiro, N.O., Sobreiro-Almeida, R., Lasagni, L., Romagnani, P., Neves, N.M., 2024. [Decellularized kidney extracellular matrix-based hydrogels for renal tissue engineering](https://www.sciencedirect.com/science/article/pii/S1742706124002083). Acta Biomaterialia 180, 295–307. 10.1016/j.actbio.2024.04.026

1. Menshikh, K., Reddy, A.K., Cochis, A., Fraulini, F., Zambon, A., Lusvardi, G., Rimondini, L., 2024. [Bifunctional mesoporous glasses for bone tissue engineering: Biological effects of doping with cerium and polyphenols in 2D and 3D in vitro models](https://www.sciencedirect.com/science/article/pii/S2666534424000084?via%3Dihub). Biomaterials and Biosystems 14, 100095. 10.1016/j.bbiosy.2024.100095

1. Moura, D.S., Mondaza-Hernandez, J.L., Sanchez-Bustos, P., Peña-Chilet, M., Cordero-Varela, J.A., Lopez-Alvarez, M., Carrillo-Garcia, J., Martin-Ruiz, M., Romero-Gonzalez, P., Renshaw-Calderon, M., Ramos, R., Marcilla, D., Alvarez-Alegret, R., Agra-Pujol, C., Izquierdo, F., Ortega-Medina, L., Martin-Davila, F., Hernandez-Leon, C.N., Romagosa, C., Salgado, M.A.V., Lavernia, J., Bagué, S., Mayodormo-Aranda, E., Alvarez, R., Valverde, C., Martinez-Trufero, J., Castilla-Ramirez, C., Gutierrez, A., Dopazo, J., Hindi, N., Garcia-Foncillas, J., Martin-Broto, J., 2024. [HMGA1 regulates trabectedin sensitivity in advanced soft-tissue sarcoma (STS): A Spanish Group for Research on Sarcomas (GEIS) study](https://via.hypothes.is/https://pmc.ncbi.nlm.nih.gov/articles/PMC11101398/). Cell. Mol. Life Sci. 81, 219. 10.1007/s00018-024-05250-y

1. Rodrigues, D.B., Moreira, H.R., Jarnalo, M., Horta, R., Marques, A.P., Reis, R.L., Pirraco, R.P., 2024. [Generation of 3D melanoma models using an assembloid-based approach](https://www.sciencedirect.com/science/article/pii/S1742706124000916). Acta Biomaterialia 178, 93–110. 10.1016/j.actbio.2024.02.023

1. Bidan, N., Dunsmore, G., Ugrinic, M., Bied, M., Moreira, M., Deloménie, C., Ginhoux, F., Blériot, C., De La Fuente, M., and Mura, S. (2023). [Multicellular tumor spheroid model to study the multifaceted role of tumor-associated macrophages in PDAC](https://link.springer.com/article/10.1007/s13346-023-01479-5). Drug Deliv. and Transl. Res. 10.1007/s13346-023-01479-5.

1. Daniel Barreira Rodrigues, 2023. [Bioengineering strategies for cancer therapy and modelling](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://repositorium.uminho.pt/bitstreams/16ad8888-d9fe-4d03-92b4-2b14b8873e13/download&ved=2ahUKEwiRpv6KjduQAxUfUKQEHSZ7FEk4FBAWegQIFRAB&usg=AOvVaw0BJvVIAZ_nRWWihvSAuXOm). University of Minho, Minho, Portugal.

1. Rikki Ann Mary Brown, 2023. [Investigating the roles of microRNA-7-5p in head and neck squamous cell carcinoma and response to chemotherapy](https://api.research-repository.uwa.edu.au/ws/portalfiles/portal/380712802/THESIS_-_DOCTOR_OF_PHILOSOPHY_-_BROWN_Rikki_Ann_Mary_-_2023_.pdf) (PhD). University of Western Australia, Perth, Australia.

1. Anstee, J.E., Feehan, K.T., Opzoomer, J.W., Dean, I., Muller, H.P., Bahri, M., Cheung, T.S., Liakath-Ali, K., Liu, Z., Choy, D., et al. (2023). [LYVE-1+ macrophages form a collaborative CCR5-dependent perivascular niche that influences chemotherapy responses in murine breast cancer](https://www.sciencedirect.com/science/article/pii/S1534580723003040). Developmental Cell, S1534580723003040. 10.1016/j.devcel.2023.06.006.

1. Mondaza-Hernandez, J.L., Moura, D.S., Lopez-Alvarez, M., Sanchez-Bustos, P., Blanco-Alcaina, E., Castilla-Ramirez, C., Collini, P., Merino-Garcia, J., Zamora, J., Carrillo-Garcia, J., et al. (2022). [ISG15 as a prognostic biomarker in solitary fibrous tumour](https://www.ejcancer.com/article/S0959-8049(22)01087-5/fulltext). Cell. Mol. Life Sci. 79, 434. 10.1007/s00018-022-04454-4.

1. Yang, H., Ting, X., Geng, Y.-H., Xie, Y., Nierenberg, J.L., Huo, Y.-F., Zhou, Y.-T., Huang, Y., Yu, Y.-Q., Yu, X.-Y., et al. (2022). [The risk variant rs11836367 contributes to breast cancer onset and metastasis by attenuating Wnt signaling via regulating NTN4 expression](https://www.science.org/doi/10.1126/sciadv.abn3509). Sci. Adv. 8, eabn3509. 

1. Hundsberger, H., Stierschneider, A., Sarne, V., Ripper, D., Schimon, J., Weitzenböck, H.P., Schild, D., Jacobi, N., Eger, A., Atzler, J., et al. (2021). [Concentration-Dependent Pro- and Antitumor Activities of Quercetin in Human Melanoma Spheroids: Comparative Analysis of 2D and 3D Cell Culture Models](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7866537/). Molecules 26, 717.

1. Nousi, A., Søgaard, M.T., Audoin, M., and Jauffred, L. (2021). [Single-cell tracking reveals super-spreading brain cancer cells with high persistence](https://www.sciencedirect.com/science/article/pii/S2405580821002144). Biochemistry and Biophysics Reports 28, 101120. 10.1016/j.bbrep.2021.101120.

1. Van Treuren, T., and Vishwanatha, J.K. (2018). [CRISPR deletion of MIEN1 in breast cancer cells](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0204976). PLoS ONE 13, e0204976.

1. Sperlich, J., and Teusch, N. (2018). [Pseudopterosin Inhibits Proliferation and 3D Invasion in Triple-Negative Breast Cancer by Agonizing Glucocorticoid Receptor Alpha](https://www.preprints.org/manuscript/201807.0224/v1). Molecules 23, 1992.

## See also

1. [[Phase Contrast Cell Analysis Tool (Trainable WEKA Segmentation)]]

## Other solutions for the problem (3rd party)

1. [SpheroidJ](https://github.com/joheras/SpheroidJ)

1. [INSIDIA: A FIJI Macro Delivering High-Throughput and High-Content Spheroid Invasion Analysis](https://pubmed.ncbi.nlm.nih.gov/28786556/)