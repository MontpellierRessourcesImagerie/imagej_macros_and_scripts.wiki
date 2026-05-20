The tool calculates the ratio of the intensity in the nuclei and the cytoplasm. It needs two images as input: the cytoplasm channel and the nuclei channel. The nuclei channel is used to segment the nuclei. The measurements are made in the cytoplasm channel after the background intensity has been corrected.

# Getting started

To install the tools, save the file [Intensity_Ratio_Nuclei_Cytoplasm.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/refs/heads/master/volker/toolsets/Intensity_Ratio_Nuclei_Cytoplasm/Intensity_Ratio_Nuclei_Cytoplasm.ijm) into the _macros/toolsets_ folder of your ImageJ installation.

Select the "Intensity_Ratio_Nuclei_Cytoplasm" toolset from the >> button of the ImageJ launcher.

<img width="224" height="29" alt="toolset(11)" src="https://github.com/user-attachments/assets/27042ea4-0cfc-4d0e-812b-69a47f72697c" />

* the first button (the one with the image) opens this help page
* the *c*-button runs the *correct background* method on the current image
* the *s*-button measures the the intensity ratio for a *single image* (the second channel is loaded automatically)
* the *b*-button runs the tool in *batch mode* on a given folder 

# Background correction

Open an image (cytoplasm channel) and press the *c*-button. The image will become black and after a moment the correction is done. Zero values will be displayed in blue. Everything displayed in grey will be counted as cytoplasm intensity later.

The operation will search the minimum value in the image and than take into account all pixels with intensities smaller than the minimum value in the image plus the offset. For all these pixels it will search the biggest value in the neighbourhood defined by the radius option. The biggest value found in one of those neighbourhoods will than be subtracted from the image.

Right click on the *c*-button to modify the options of the operation:

<img width="146" height="221" alt="correct-background-options" src="https://github.com/user-attachments/assets/e6fcaf05-a896-4479-80cf-37159cdae38e" />

* *radius* - the radius of the neighbourhood in which the max. value near a minimum is searched.
* *offset* - the maximum is searches around pixels with an intensity smaller than the global minimum plus the offset
* *iterations* - the number of times the procedure is repeated
* *skip limit* - the ratio of pixels with intensity zero in the image above which the operation is skipped to avoid subtracting from images for which the background is already zero

# Intensity ratio for single image

Open an image and press the *s*-button. The corresponding second channel will be loaded and the intensity ratio between the intensity within the nuclei and the cytoplasm will be measured.

A right click on the *s*-button (or the *b*-button) opens the options-dialog:

<img width="330" height="389" alt="intensity-ratio-options2" src="https://github.com/user-attachments/assets/24237a95-467d-4437-bb46-ff5b93da3eca" />

* *nuclei channel* - name of the staining for the nuclei channel (must be part of the filename)
* *cytoplasm channel* - name of the staining of the cytoplasm channel (must be part of the filename and the rest of the filename must be the same as for the nuclei image).
* *max. % saturation* - maximal percentage of saturated pixels allowed for the image to be taken into account
* *thresholding method* - the thresholding method used to segment the nuclei
* *min. nucleus area* - when selecting the nuclei, objects smaller than the min. area will not be taken into account 
* *use Gaussian-blur filter on nuclei image* - if selected a Gaussian-blur filter is applied to the nuclei image, before the nuclei are segmented
* *sigma of filter* - the sigma of the Gaussian-blur filter
* *remove scale* - if selected the spatial calibration of the image (if any) is removed, so that the area measurements are in pixel.

# Intensity ratio batch

Click on the *b*-button. A file-dialog will be opened. Browse to the folder containing the input images and select it. The progress will be displayed in a log window. When the batch processing finished you can find a file "INTENSITY-RATIO.xls" containing the result measurements in the input folder. A subfolder containing the control images has been created in the input folder as well.

# Results

<img width="1173" height="71" alt="results-table(2)" src="https://github.com/user-attachments/assets/063b4e04-eaa3-4662-8d13-3657dd610b52" />

The measured result values are:

* image - the name of the image
* icn factor - the factor between the cytoplasm and the nuclei intensity (%nuclei = %cytoplasm * icn)
* % nuclei - percentage of the total intensity in the nuclei area
* % cytoplasm - percentage of the total intensity in the cytoplasm area
* av. nuclei intensity - the average intensity in the nuclei area
* av. cytoplasm intensity - the average intensity in the cytoplasm area
* nuclei area - the surface of the nuclei area (in pixel or in the scale set in the image)
* cytoplasm area - the surface of the cytoplasm area (in pixel or in the scale set in the image)
* t. nuclei intensity - the total intensity in the nuclei area (sum of all the intensity values)
* t. cytoplasm intensity - the total intensity in the cytoplasm area (sum of all the intensity values)
* folder - the folder from which the image was loaded

The control image shows the segmented nuclei and the cytoplasm area taken into account:

<img width="174" height="260" alt="control-image" src="https://github.com/user-attachments/assets/93ca2359-250e-4c2f-9495-c78aeab55593" />

# How to cite the tool

You can use the tool's resource id (see [scicrunch.org](https://scicrunch.org/)):

(Intensity Ratio Nuclei Cytoplasm Tool, [RRID:SCR_018573](https://scicrunch.org/scicrunch/Resources/record/nlx_144509-1/SCR_018573/resolver?q=intensity%20ratio%20nuclei%20cytoplasm&l=intensity%20ratio%20nuclei%20cytoplasm))

# Publications using the tool

1.  Krzeski, J.C., Mientjes, E.J., Judson, M.C., Dong, G., Hipp, R.I., Lien, K.H., Gu, B., Philpot, B.D., Elgersma, Y., 2026. [UBE3A isoform-selective and non-selective contributions to Angelman syndrome phenotypes](https://doi.org/10.1038/s41380-026-03468-9). Mol Psychiatry. 

1. Kretschmer, M., Vollmar, A.M., Zahler, S., 2025. [Endothelial Sprout Formation Is Regulated by Substrate Stiffness and Notch Signaling](https://doi.org/10.3390/ijms26073155). IJMS 26, 3155. 

1. Tran, S.K., Lichtenberg, J.Y., Leonard, C.E., Williamson, J.R., Sterling, H.R., Panek, G.K., Pearson, A.H., Lopez, S., Lemmon, C.A., Conway, D.E., Hwang, P.Y., 2025. [P-cadherin-dependent adhesions are required for single lumen formation and HGF-mediated cell protrusions during epithelial morphogenesis](https://doi.org/10.1016/j.isci.2025.111844). iScience 28, 111844. 

1. Schuhknecht, L., Ortmayr, K., Jänes, J., Bläsi, M., Panoussis, E., Bors, S., Dorčáková, T., Fuhrer, T., Beltrao, P., Zampieri, M., 2025. [A human metabolic map of pharmacological perturbations reveals drug modes of action](https://doi.org/10.1038/s41587-024-02524-5). Nat Biotechnol. 

1. Mai, W., Bao, R., Liu, X., Li, M., Zhao, J., Zhang, H., Yao, Y., Wang, H., Wang, W., Zeng, C., Chen, X., 2026. [Metabolic Enzyme MeHNL11 Regulates  MeCAS1b  Transcription for Cyanide Reutilization in Response to Nitrate Deficiency in Cassava](https://doi.org/10.1111/pbi.70633). Plant Biotechnology Journal pbi.70633. 

1. Friedman, R.M., Truong, H.D., Aronson, M.R., Brown, E.A., Angelozzi, M., Chen, J.F., Zur, K.B., Lefebvre, V., Gottardi, R., 2025. [Inhibition of the MRTF-A/SRF signaling axis alleviates vocal fold scarring](https://doi.org/10.1016/j.matbio.2025.02.004). Matrix Biol 137, 1–11. 

1. Gerardo, H., Lourenço, T., Torres, J., Ferreira, M., Aveleira, C., Simões, S., Ferreira, L., Cavadas, C., Oliveira, P.J., Teixeira, J., Grãos, M., 2025. [Extracellular matrix mechanical cues (dys)regulate metabolic redox homeostasis due to impaired autophagic flux](https://doi.org/10.1111/eci.70051). Eur J Clin Invest 55, e70051. 

1. Sztachera, M., Wendlandt-Stanek, W., Serwa, R.A., Stanaszek, L., Smuszkiewicz, M., Wronka, D., Piwecka, M., 2025. [Interrogation of RNA-bound proteome with XRNAX illuminates molecular alterations in the mouse brain affected with dysmyelination](https://www.cell.com/cell-reports/fulltext/S2211-1247(24)01446-3). Cell Reports 44, 115095. https://doi.org/10.1016/j.celrep.2024.115095

1. Passi, M., Stöckl, J.B., Fröhlich, T., Moser, S., Vollmar, A.M., Zahler, S., 2024. [CDK5 interacts with MST2 and modulates the Hippo signalling pathway](https://febs.onlinelibrary.wiley.com/doi/full/10.1002/2211-5463.13962). FEBS Open Bio 2211-5463.13962.
1. Iwanski, J.B., Pappas, C.T., Mayfield, R.M., Farman, G.P., Ahrens-Nicklas, R., Churko, J.M., Gregorio, C.C., 2024. [Leiomodin 2 neonatal dilated cardiomyopathy mutation results in altered actin gene signatures and cardiomyocyte dysfunction](https://pmc.ncbi.nlm.nih.gov/articles/PMC11405699/). npj Regen Med 9, 21. 10.1038/s41536-024-00366-y

1. Marugán, C., Sanz‐Gómez, N., Ortigosa, B., Monfort‐Vengut, A., Bertinetti, C., Teijo, A., González, M., Alonso De La Vega, A., Lallena, M.J., Moreno‐Bueno, G., De Cárcer, G., 2024. [TPX2 overexpression promotes sensitivity to dasatinib in breast cancer by activating YAP transcriptional signaling](https://febs.onlinelibrary.wiley.com/doi/full/10.1002/1878-0261.13602). Molecular Oncology 18, 1531–1551. 10.1002/1878-0261.13602

1. Bougon, J., Kadijk, E., Gallot-Lavallee, L., Curtis, B.A., Landers, M., Archibald, J.M., Khaperskyy, D.A., 2024. [Influenza A virus NS1 effector domain is required for PA-X-mediated host shutoff in infected cells](https://journals.asm.org/doi/10.1128/jvi.01901-23). J Virol 98, e01901-23. 10.1128/jvi.01901-23

1. Papadimitriou, L., Karagiannaki, A., Stratakis, E., and Ranella, A. (2024). [Substrate topography affects PC12 cell differentiation through mechanotransduction mechanisms](https://www.sciencedirect.com/science/article/pii/S2949907024000020). Mechanobiology in Medicine 2, 100039. 10.1016/j.mbm.2024.100039.

1. Prekovic, S., Chalkiadakis, T., Roest, M., Roden, D., Lutz, C., Schuurman, K., Opdam, M., Hoekman, L., Abbott, N., Tesselaar, T., et al. (2023). [Luminal breast cancer identity is determined by loss of glucocorticoid receptor activity](https://www.embopress.org/doi/full/10.15252/emmm.202317737). EMBO Mol Med 15, e17737. 10.15252/emmm.202317737.

1. Li, Y., Shah, R.B., Sarti, S., Belcher, A.L., Lee, B.J., Gorbatenko, A., Nemati, F., Yu, H., Stanley, Z., Rahman, M., et al. (2023). [A noncanonical IRAK4-IRAK1 pathway counters DNA damage–induced apoptosis independently of TLR/IL-1R signaling](https://www.science.org/doi/10.1126/scisignal.adh3449). Sci. Signal. 16, eadh3449. 10.1126/scisignal.adh3449.

1. Claude-Taupin, A., Isnard, P., Bagattin, A., Kuperwasser, N., Roccio, F., Ruscica, B., Goudin, N., Garfa-Traoré, M., Regnier, A., Turinsky, L., et al. (2023). [The AMPK-Sirtuin 1-YAP axis is regulated by fluid flow intensity and controls autophagy flux in kidney epithelial cells](https://www.nature.com/articles/s41467-023-43775-1). Nat Commun 14, 8056. 10.1038/s41467-023-43775-1.

1. Mathai, C., Jourd’heuil, F., Pham, L.G.C., Gilliard, K., Howard, D., Balnis, J., Jaitovich, A., Chittur, S.V., Rilley, M., Peredo-Wende, R., et al. (2023). [Regulation of DNA damage and transcriptional output in the vasculature through a cytoglobin-HMGB2 axis](https://www.sciencedirect.com/science/article/pii/S2213231723002392). Redox Biology 65, 102838. 10.1016/j.redox.2023.102838.

1. Vélez, E.J., Schnebert, S., Goguet, M., Balbuena-Pecino, S., Dias, K., Beauclair, L., Fontagné-Dicharry, S., Véron, V., Depincé, A., Beaumatin, F., et al. (2023). [Chaperone-mediated autophagy protects against hyperglycemic stress](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwin9MOat9uCAxVFVKQEHUlLAMk4ChAWegQIDRAB&url=https%3A%2F%2Fhal.inrae.fr%2Fhal-04231578v1%2Fdocument&usg=AOvVaw1RxyI_Dunm6YHZE9Mw2UCq&opi=89978449). Autophagy, 1–17. 10.1080/15548627.2023.2267415.

1. Messelodi, D., Strocchi, S., Bertuccio, S.N., Baden, P., Indio, V., Giorgi, F.M., Taddia, A., Serravalle, S., Valente, S., Di Fonzo, A., et al. (2023). [Neuronopathic Gaucher disease models reveal defects in cell growth promoted by Hippo pathway activation](https://europepmc.org/article/pmc/pmc10115838). Commun Biol 6, 431. 10.1038/s42003-023-04813-2.

1. Mehak Passi (2023). [CDK5 interacts with STK3- A consequence to the Hippo Signaling](https://www.google.fr/url?sa=t&source=web&rct=j&opi=89978449&url=https://edoc.ub.uni-muenchen.de/31662/2/Passi_Mehak.pdf&ved=2ahUKEwjY0Mz06byFAxW9V6QEHbMeACE4HhAWegQIBhAB&usg=AOvVaw3eAnBL1OKwisM-awoeh3u_).

1. Richard Kondwani Maganga, [An investigation of the mechanisms underlying the developmental origins of health and disease and their impact on telomeres](https://api.research-repository.uwa.edu.au/ws/portalfiles/portal/237593790/THESIS_DOCTOR_OF_PHILOSOPHY_MAGANGA_Richard_2023.pdf), University of Western Australia, Perth, 2023.

1. Kretschmer, M., Mamistvalov, R., Sprinzak, D., Vollmar, A.M., and Zahler, S. (2023). [Matrix stiffness regulates Notch signaling activity in endothelial cells](https://journals.biologists.com/jcs/article/136/2/jcs260442/286810/Matrix-stiffness-regulates-Notch-signaling). Journal of Cell Science 136, jcs260442. 10.1242/jcs.260442.

1. Mehak Passi, [CDK5 interacts with STK3- A consequence to the Hippo Signaling](https://edoc.ub.uni-muenchen.de/31662/2/Passi_Mehak.pdf), Ludwig-Maximilians-Universität, München, 2023.

1. Dincã, D. M. et al. [Myotonic dystrophy RNA toxicity alters morphology, adhesion and migration of mouse and human astrocytes](https://www.nature.com/articles/s41467-022-31594-9). Nat Commun 13, 3841 (2022).

1. Li, H., Duann, P., Li, Z., Zhou, X., Ma, J., Rovin, B.H., Lin, P.-H., 2022. [The cell membrane repair protein MG53 modulates transcription factor NF-κB signaling to control kidney fibrosis](https://pmc.ncbi.nlm.nih.gov/articles/PMC8741748/). Kidney Int 101, 119–130.

1. Tak, Y.J., and Kang, S. (2022). [The E2 ubiquitin-conjugating enzyme HIP2 is a crucial regulator of quality control against mutant SOD1 proteotoxicity](https://www.sciencedirect.com/science/article/pii/S0925443921002490). Biochimica et Biophysica Acta (BBA) - Molecular Basis of Disease 1868, 166316. 10.1016/j.bbadis.2021.166316.

1. Liu, Q. et al. [Hypoxia Triggers TAZ Phosphorylation in Basal A Triple Negative Breast Cancer Cells](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&ved=2ahUKEwiDs-KfjN78AhXJVKQEHdmsAE0QFnoECFQQAQ&url=https%3A%2F%2Fwww.mdpi.com%2F1422-0067%2F23%2F17%2F10119%2Fpdf&usg=AOvVaw0fDCIG0nygSYGWXJicS3Qy). IJMS 23, 10119 (2022).

1. Guillon, A. et al. [Host succinate inhibits influenza virus infection through succinylation and nuclear retention of the viral nucleoprotein](https://www.embopress.org/doi/full/10.15252/embj.2021108306). The EMBO Journal 41, (2022).

1. Ghosh, S., Leng, W., Wilsch-Bräuninger, M., Barrera-Velázquez, M., Léopold, P., and Eaton, S. (2022). [A local insulin reservoir in Drosophila alpha cell homologs ensures developmental progression under nutrient shortage](https://www.cell.com/current-biology/pdfExtended/S0960-9822%2822%2900338-4). Current Biology 32, 1788-1797.e5. 10.1016/j.cub.2022.02.068.

1. Hurth, Z., Faber, M.-L., Gendrisch, F., Holzer, M., Haarhaus, B., Cawelius, A., Schwabe, K., Schempp, C.M., Wölfle, U., 2022. [The Anti-Inflammatory Effect of Humulus lupulus Extract In Vivo Depends on the Galenic System of the Topical Formulation](https://www.mdpi.com/1424-8247/15/3/350). Pharmaceuticals 15, 350. https://doi.org/10.3390/ph15030350

1. Daghero, H. et al. [Jejunum-derived NF-κB reporter organoids as 3D models for the study of TNF-alpha-induced inflammation](https://www.nature.com/articles/s41598-022-18556-3). Sci Rep 12, 14425 (2022).

1. Matthew T. Sacco, [Cytoplasmic N6-Methyladenosine Deposition on Hepatitis C Viral RNA](https://dukespace.lib.duke.edu/dspace/bitstream/handle/10161/26790/Sacco_duke_0066D_16987.pdf?sequence=1), Duke University, Durham, 2022.

1. Cai, W., Srivastava, P., Feng, D., Lin, Y., Vanderburg, C.R., Xu, Y., Mclean, P., Frosch, M.P., Fisher, D.E., Schwarzschild, M.A., et al. (2022). [Melanocortin 1 receptor activation protects against alpha-synuclein pathologies in models of Parkinson’s disease](https://molecularneurodegeneration.biomedcentral.com/articles/10.1186/s13024-022-00520-4). Mol Neurodegeneration 17, 16. 10.1186/s13024-022-00520-4.

1. Han P, Guo T, Jayasree A, et al. [Tunable Nano-engineered Anisotropic Surface for Enhanced Mechanotransduction and Soft-Tissue Integration](https://www.sciopen.com/article/10.1007/s12274-023-5379-y). Nano Research, 2022, https://doi.org/10.1007/s12274-023-5379-y

1. Sacco, M.T., Bland, K.M., and Horner, S.M. (2022). [WTAP Targets the METTL3 m 6 A-Methyltransferase Complex to Cytoplasmic Hepatitis C Virus RNA to Regulate Infection](https://journals.asm.org/doi/10.1128/jvi.00997-22). J Virol 96, e00997-22. 10.1128/jvi.00997-22.

1. Fort, L., Gama, V., and Macara, I.G. (2022). [Stem cell conversion to the cardiac lineage requires nucleotide signalling from apoptosing cells](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9054036/). Nat Cell Biol 24, 434–447. 10.1038/s41556-022-00888-x.

1. Kaur, N., Ruiz-Velasco, A., Raja, R., Howell, G., Miller, J.M., Abouleisa, R.R.E., Ou, Q., Mace, K., Hille, S.S., Frey, N., Binder, P., Smith, C.P., Fachim, H., Soran, H., Swanton, E., Mohamed, T.M.A., Müller, O.J., Wang, X., Chernoff, J., Cartwright, E.J., Liu, W., 2022. [Paracrine signal emanating from stressed cardiomyocytes aggravates inflammatory microenvironment in diabetic cardiomyopathy](https://www.sciencedirect.com/science/article/pii/S2589004222002437). iScience 25, 103973. https://doi.org/10.1016/j.isci.2022.103973

1. Kadiri, M., Charbonneau, M., Lalanne, C., Harper, K., Balg, F., Marotta, A., Dubois, C.M., 2021. [14-3-3η Promotes Invadosome Formation via the FOXO3–Snail Axis in Rheumatoid Arthritis Fibroblast-like Synoviocytes](https://www.proquest.com/docview/2618239347). IJMS 23, 123. https://doi.org/10.3390/ijms23010123

1. Zhu, C., Kim, S.-J., Mooradian, A., Wang, F., Li, Z., Holohan, S., Collins, P.L., Wang, K., Guo, Z., Hoog, J., Ma, C.X., Oltz, E.M., Held, J.M., Shao, J., 2021. [Cancer-associated exportin-6 upregulation inhibits the transcriptionally repressive and anticancer effects of nuclear profilin-1](https://pubmed.ncbi.nlm.nih.gov/33596420/). Cell Reports 34, 108749. 10.1016/j.celrep.2021.108749

1. Hsu, C. G., Fazal, F., Rahman, A., Berk, B. C. & Yan, C. [Phosphodiesterase 10A Is a Key Mediator of Lung Inflammation](https://www.scinapse.io/papers/3169835148). J.I. 206, 3010–3020 (2021).

1. Payapilly, A. et al. [TIAM1-RAC1 promote small-cell lung cancer cell survival through antagonizing Nur77-induced BCL2 conformational change](https://www.sciencedirect.com/science/article/pii/S2211124721014583). Cell Reports 37, 109979 (2021).

1. Ramic, M. et al. [Epigenetic Small Molecules Rescue Nucleocytoplasmic Transport and DNA Damage Phenotypes in C9ORF72 ALS/FTD](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8616043/). Brain Sciences 11, 1543 (2021).

1. Pablos, I. et al. [Mechanistic insights into COVID-19 by global analysis of the SARS-CoV-2 3CLpro substrate degradome](https://www.sciencedirect.com/science/article/pii/S2211124721013620). Cell Reports 37, 109892 (2021).

1. Gendrisch, F., Haarhaus, B., Schempp, C. M. & Wölfle, U. [Anti-Psoriatic Effects of Antimony Compounds In Vitro](https://freidok.uni-freiburg.de/data/221644). Molecules 26, 5814 (2021).

1. Daria Messelodi (2021). [Study of pathway alterations in Gaucher disease by induced pluripotent stem cell models](http://amsdottorato.unibo.it/9592/1/PhD_Thesis_DariaMesselodi.pdf).

1. Stanfield, B.A. et al. (2021) [IL-10 and class 1 histone deacetylases act synergistically and independently on the secretion of proinflammatory mediators in alveolar macrophages](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7816993/), PLOS ONE. Edited by P. Mukhopadhyay, 16(1), p. e0245169. doi:10.1371/journal.pone.0245169.

1. Licata, N.V. et al. (2021) [C9orf72 ALS/FTD dipeptide repeat protein levels are reduced by small molecules that inhibit PKA or enhance protein degradation](https://www.embopress.org/doi/full/10.15252/embj.2020105026), The EMBO Journal [Preprint]. doi:10.15252/embj.2020105026.

1. Chandrasekaran, A. et al. (2021) [Neural Derivates of Canine Induced Pluripotent Stem Cells-Like Cells From a Mild Cognitive Impairment Dog](https://www.frontiersin.org/articles/10.3389/fvets.2021.725386/full#B33), Frontiers in Veterinary Science, 8, p. 725386. doi:10.3389/fvets.2021.725386.

1. Tidu, F. et al. (2021) [NFAT signaling in human mesenchymal stromal cells affects extracellular matrix remodeling and antifungal immune responses](https://pubmed.ncbi.nlm.nih.gov/34195564/), iScience, 24(6), p. 102683. doi:10.1016/j.isci.2021.102683.

1. Slavoff, S., Cao, X., Khitun, A., Harold, C., Bryant, C., Zheng, S.-J., Baserga, S., 2021. [Nascent alt-protein chemoproteomics reveals a repressor of ribosome biogenesis (preprint)](https://www.researchsquare.com/article/rs-871945/v1). In Review. https://doi.org/10.21203/rs.3.rs-871945/v1

1. Tan, Y., and Song, J. (2021). [Independent and Synergistic Modulations of Viscoelasticity and Stiffness of Dynamically Cross-Linked Cell-Encapsulating ClickGels by Covalently Tethered Polymer Brushes](https://pubs.acs.org/doi/pdf/10.1021/acs.biomac.1c00477). Biomacromolecules 22, 3408–3415.

1. Lo Cascio, C., McNamara, J.B., Melendez, E.L., Lewis, E.M., Dufault, M.E., Sanai, N., Plaisier, C.L., and Mehta, S. (2021). [Nonredundant, isoform-specific roles of HDAC1 in glioma stem cells](https://insight.jci.org/articles/view/149232/version/1/pdf/render.pdf). JCI Insight 6, e149232.

1. Castellanet, O., Ahmad, F., Vinik, Y., Mills, G.B., Habermann, B., Borg, J.-P., Lev, S., Lamballe, F., and Maina, F. (2021). [BCL-XL blockage in TNBC models confers vulnerability to inhibition of specific cell cycle regulators](https://www.thno.org/v11p9180.pdf). Theranostics 11, 9180–9197.

1. Arakaki, A.K.S., Pan, W.-A., Wedegaertner, H., Roca-Mercado, I., Chinn, L., Gujral, T.S., and Trejo, J. (2021). [α-Arrestin ARRDC3 tumor suppressor function is linked to GPCR-induced TAZ activation and breast cancer metastasis](https://pubmed.ncbi.nlm.nih.gov/33722977/). Journal of Cell Science 134, jcs254888.

1. Gendrisch, F., Haarhaus, B., Krieger, N., Quirin, K.-W., Schempp, C.M., and Wölfle, U. (2021). [The Effect of Herbal Medicinal Products on Psoriasis-Like Keratinocytes](https://europepmc.org/article/pmc/pmc8000521). Biomolecules 11, 371.

1. Roggero, C. M. et al. [Poly-glutamine-dependent self-association as a potential mechanism for regulation of androgen receptor activity](https://www.biorxiv.org/content/10.1101/2021.10.08.463684v1.full). http://biorxiv.org/lookup/doi/10.1101/2021.10.08.463684 (2021) doi:10.1101/2021.10.08.463684.

1. Stanfield, B.A., Purves, T., Palmer, S., Sullenger, B., Welty-Wolf, K., Haines, K., Agarwal, S., and Kasotakis, G. (2021). [IL-10 and class 1 histone deacetylases act synergistically and independently on the secretion of proinflammatory mediators in alveolar macrophages](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0245169). PLoS ONE 16, e0245169.

1. Jiang, X., Maruyama, J., Iwasa, H., Arimoto-Matsuzaki, K., Nishina, H., and Hata, Y. (2021). [Heat shock induces the nuclear accumulation of YAP1 via SRC](https://www.sciencedirect.com/science/article/pii/S0014482720306923). Experimental Cell Research 399, 112439.

1. Chen, L.-F., Lyons, M.R., Liu, F., Green, M.V., Hedrick, N.G., Williams, A.B., Narayanan, A., Yasuda, R., and West, A.E. (2020). [The NMDA receptor subunit GluN3A regulates synaptic activity-induced and myocyte enhancer factor 2C (MEF2C)-dependent transcription](https://www.jbc.org/article/S0021-9258(17)49254-4/pdf). Journal of Biological Chemistry 295, 8613–8627.

1. Deville, S. S. et al. [The Intermediate Filament Synemin Regulates Non-Homologous End Joining in an ATM-Dependent Manner](https://pubmed.ncbi.nlm.nih.gov/32605308/). Cancers 12, 1717 (2020).

1. Caroline Stoten (2020). [CHMP7 regulation during nuclear envelope reformation](https://kclpure.kcl.ac.uk/ws/portalfiles/portal/154833740/2021_Stoten_Caroline_1520674_ethesis.pdf).

1. Victor Sebastian Tapia Olivare (2020). [Understanding the mechanisms of Interleukin-1αprocessing and secretion](https://www.research.manchester.ac.uk/portal/files/182558986/FULL_TEXT.PDF). University of Manchester.

1. Fomicheva, M., and Macara, I.G. (2020). [Genome-wide CRISPR screen identifies noncanonical NF-κB signaling as a regulator of density-dependent proliferation](https://elifesciences.org/articles/63603). ELife 9, e63603.

1. Panagiotakopoulou, V., Ivanyuk, D., De Cicco, S., Haq, W., Arsić, A., Yu, C., Messelodi, D., Oldrati, M., Schöndorf, D.C., Perez, M.-J., et al. (2020). [Interferon-γ signaling synergizes with LRRK2 in neurons and microglia derived from human induced pluripotent stem cells](https://pubmed.ncbi.nlm.nih.gov/33057020/). Nat Commun 11, 5163.

1. Deville, S.S., Delgadillo Silva, L.F., Vehlow, A., and Cordes, N. (2020). [c-Abl Tyrosine Kinase Is Regulated Downstream of the Cytoskeletal Protein Synemin in Head and Neck Squamous Cell Carcinoma Radioresistance and DNA Repair](https://pubmed.ncbi.nlm.nih.gov/33019757/). IJMS 21, 7277.

1. Xia, C., Wolf, J.J., Sun, C., Xu, M., Studstill, C.J., Chen, J., Ngo, H., Zhu, H., and Hahm, B. (2020). [PARP1 Enhances Influenza A Virus Propagation by Facilitating Degradation of Host Type I Interferon Receptor](https://pubmed.ncbi.nlm.nih.gov/31915279/). J Virol 94, e01572-19, /jvi/94/7/JVI.01572-19.atom.

1. Fisher, M.H., Kirkpatrick, G.D., Stevens, B., Jones, C., Callaghan, M., Rajpurkar, M., Fulbright, J., Cooper, M.A., Rowley, J., Porter, C.C., et al. (2020). [ETV6 germline mutations cause HDAC3/NCOR2 mislocalization and upregulation of interferon response genes](https://scholarlyexchange.childrensmercy.org/cgi/viewcontent.cgi?article=3256&context=papers). JCI Insight 5, e140332.

1. Dill, T.L., Carroll, A., Gao, J., and Naya, F.J. (2020). [The long noncoding RNA Meg3 regulates myoblast plasticity and muscle regeneration through epithelial-mesenchymal transition](https://www.biorxiv.org/content/10.1101/2020.06.15.152884v1.full) (Developmental Biology).

1. Guarnaccia, A.D., Rose, K.L., Wang, J., Zhao, B., Popay, T.M., Wang, C.E., Guerrazzi, K., Hill, S., Woodley, C.M., Hansen, T.J., et al. (2021). [Impact of WIN site inhibitor on the WDR5 interactome](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7871196/). Cell Reports 34, 108636.

1. Lavau, C.P., Aumann, W.K., Sze, S.-G.K., Gupta, V., Ripple, K., Port, S.A., Kehlenbach, R.H., and Wechsler, D.S. (2020). [The SQSTM1-NUP214 fusion protein interacts with Crm1, activates Hoxa and Meis1 genes, and drives leukemogenesis in mice](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7188244/). PLoS ONE 15, e0232036.

1. Wang, Y., Liu, Y., Nham, A., Sherbaf, A., Quach, D., Yahya, E., Ranburger, D., Bi, X., and Baudry, M. (2020). [Calpain-2 as a therapeutic target in repeated concussion–induced neuropathy and behavioral impairment](https://advances.sciencemag.org/content/6/27/eaba5547). Sci. Adv. 6, eaba5547.

1. Federico Tidu (2020). [PRR SIGNALLING IN MESENCHYMAL STROMAL CELL RESPONSE TO FUNGAL INFECTION](https://is.muni.cz/th/p8oj0/NON_public_thesis.pdf).

1. Endo, M., Tanaka, Y., Otsuka, M., and Minami, Y. (2020). [E2F1‐Ror2 signaling mediates coordinated transcriptional regulation to promote G1/S phase transition in bFGF‐stimulated NIH/3T3 fibroblasts](https://faseb.onlinelibrary.wiley.com/doi/full/10.1096/fj.201902849R). FASEB J. 34, 3413–3428.

1. Lucchetti, D., Colella, F., Perelli, L., Ricciardi-Tenore, C., Calapà, F., Fiori, M.E., Carbone, F., De Maria, R., and Sgambato, A. (2020). [CD147 Promotes Cell Small Extracellular Vesicles Release during Colon Cancer Stem Cells Differentiation and Triggers Cellular Changes in Recipient Cells](https://www.mdpi.com/2072-6694/12/2/260/htm). Cancers 12, 260.

1. Harman, J. (2019). [Investigating the role of histone H3 lysine 9 dimethylation in regulating disease-associated vascular smooth muscle cell gene expression (Doctoral thesis)](https://doi.org/10.17863/CAM.37204). https://doi.org/10.17863/CAM.37204

1. Sociale, Mariangela: [Ceramide Synthase in Transcriptional Regulation and Lipid Sensing](https://nbn-resolving.org/urn:nbn:de:hbz:5n-54540). - Bonn, 2019. - Dissertation, Rheinische Friedrich-Wilhelms-Universität Bonn.

1. Zhong, X., Lee, H.-N., Kim, S.H., Park, S.-A., Kim, W., Cha, Y.-N., and Surh, Y.-J. (2018). [Myc-nick promotes efferocytosis through M2 macrophage polarization during resolution of inflammation](https://www.fasebj.org/doi/full/10.1096/fj.201800223R). The FASEB Journal 32, 5312–5325.

1. Wan, Y., and Hopper, A.K. (2018). [From powerhouse to processing plant: conserved roles of mitochondrial outer membrane proteins in tRNA splicing](http://genesdev.cshlp.org/content/early/2018/09/18/gad.316257.118). Genes & Development 32, 1309–1314.

1. Sociale, M., Wulf, A.-L., Breiden, B., Klee, K., Thielisch, M., Eckardt, F., Sellin, J., Bülow, M.H., Löbbert, S., Weinstock, N., et al. (2018). [Ceramide Synthase Schlank Is a Transcriptional Regulator Adapting Gene Expression to Energy Requirements](http://www.cell.com/cell-reports/fulltext/S2211-1247(17)31927-7). Cell Reports 22, 967–978

1. Liang-Fu Chen (2017). [Mechanisms of Specificity in Neuronal Activity-regulated Gene Transcription](https://dukespace.lib.duke.edu/dspace/bitstream/handle/10161/16387/Chen_duke_0066D_14353.pdf?sequence=1&isAllowed=y). Duke University.

1. Chulkina, M., Negmadjanov, U., Lebedeva, E., Pichugin, A., Mazurov, D., Ataullakhanov, R., and Holmuhamedov, E. (2017). [Synthetic peptide TEKKRRETVEREKE derived from ezrin induces differentiation of NIH/3T3 fibroblasts](https://www.sciencedirect.com/science/article/pii/S0014299917304417). European Journal of Pharmacology 811, 249–259.

1. Purohit, M.P., Verma, N.K., Kar, A.K., Singh, A., Ghosh, D., and Patnaik, S. (2017). [Inhibition of Thioredoxin Reductase by Targeted Selenopolymeric Nanocarriers Synergizes the Therapeutic Efficacy of Doxorubicin in MCF7 Human Breast Cancer Cells](https://pubs.acs.org/doi/abs/10.1021/acsami.7b07056?src=recsys&journalCode=aamick). ACS Applied Materials & Interfaces 9, 36493–36512.

1. Grbeša, I., Kalo, A., Belužić, R., Kovačević, L., Lepur, A., Rokić, F., Hochberg, H., Kanter, I., Simunović, V., Muńoz-Torres, P.M., et al. (2017). [Mutations in S-adenosylhomocysteine hydrolase (AHCY) affect its nucleocytoplasmic distribution and capability to interact with S-adenosylhomocysteine hydrolase-like 1 protein](http://www.sciencedirect.com/science/article/pii/S0171933516300371?via%3Dihub). European Journal of Cell Biology 96, 579–590.

1. Sahoo, S.S., Quah, M.Y., Nielsen, S., Atkins, J., Au, G.G., Cairns, M.J., Nahar, P., Lombard, J.M., and Tanwar, P.S. (2017). [Inhibition of extracellular matrix mediated TGF-β signalling suppresses endometrial cancer metastasis](http://www.impactjournals.com/oncotarget/index.php?journal=oncotarget&page=article&op=view&path[]=18069&path[]=57899). Oncotarget.

1. Marina Chulkina, E.S. Lebedeva, Aleksei V Pichugin, E.L. Holmuhamedov, and Ravshan Inoyatovich Ataullakhanov (2017). [Regeneration-inducing tetradecapeptide tekkrretvereke activates mapk-kinase signaling in NIH/3T3 fibroblasts](https://cyberleninka.ru/article/n/induktor-regeneratsii-tetradekapeptid-tekkrretvereke-aktiviruet-mapk-kinaznyy-signalnyy-put-v-nih-3t3-fibroblastah). Immunologiya 38, 172–179.

1. Lucija Kovačević (2017). [S-ADENOSYLHOMOCYSTEINE HYDROLASE DEFICIENCY: MOLECULAR MECHANISMS OF NOVEL DISORDER](https://repository.biotech.uniri.hr/islandora/object/biotechri%3A50/datastream/PDF/view). University of Rijeka.

1. Lounis, M.A., Bergeron, K.-F., Burhans, M.S., Ntambi, J.M., and Mounier, C. (2017). [Oleate activates SREBP-1 signaling activity in SCD1-deficient hepatocytes](https://www.physiology.org/doi/abs/10.1152/ajpendo.00151.2017?journalCode=ajpendo#). American Journal of Physiology-Endocrinology and Metabolism 313, E710–E720.

1. Alexandra Candib (2016). [Characterization and Validation of MGMT-binding Partners Using a Proteomic-based Approach in Glioblastoma](http://digitool.library.mcgill.ca/R/?func=dbin-jump-full&object_id=143742). McGill University, Montreal, Canada

1. Dissertation zur Erlangung des Doktorgrades der Fakultät für Chemie und Pharmazie der Ludwig-Maximilians-Universität München. [The Rabies Virus Phosphoprotein:  Novel Targets and Functions Involved  in Interferon Antagonism](https://core.ac.uk/download/pdf/161997211.pdf). Marco Wachowius (2016). Ludwig-Maximilians-University, Munich.
