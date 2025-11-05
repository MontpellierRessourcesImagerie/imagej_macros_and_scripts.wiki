# MRI Fibrosis Tool

Measure the relative area of sirius red stained fibrosis. The tool uses the [colour deconvolution plugin](https://imagej.net/Colour_Deconvolution) from Gabriel Landini.

You can find test images [here](http://dev.mri.cnrs.fr/attachments/download/1518/15010060%20RS1%20-%202015-04-24%2015.49.35.ndpi) and [here](http://dev.mri.cnrs.fr/attachments/download/1519/15010060%20RS2%20-%202015-04-24%2015.52.21.ndpi).

## Getting started

To install the tool, drag the link [MRI_Fibrosis_Tool.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/fibrosis_tool/MRI_Fibrosis_Tool.ijm) to the ImageJ launcher window, save it under macros/toolsets in the ImageJ installation.

Select the "MRI_Fibrosis_Tool" toolset from the >> button of the ImageJ launcher.

![fibrosis-toolset.png](https://github.com/user-attachments/assets/48b9baa3-d7d6-4216-b42f-716527a1b01b)

* the first button (the one with the image) opens this help page.
* the *m*-button runs the analysis on the active window. Note that you should crop the image and that there should be a selection (roi) on the cropped image.
* the *b*-button runs the analysis on a folder containing cropped images with a selection (roi) in tif-format.

## Options

Right-click on the *m*-button to open the general options dialog:

![general-options.png](https://github.com/user-attachments/assets/a69bdf39-762b-423e-acab-0270e85109bb)

* r1, g1, b1 - the RGB-components (between 0 and 1) of the colour we want to segment.
* r2, g2, b2 - the RGB-components (between 0 and 1) of the first background colour.  
* r3, g3, b3 - the RGB-components (between 0 and 1) of the second background colour.
* file ext. - the file extension (including the dot) of the input files

Right-click on the *b*-button to open the batch-options dialog:

![Batch-options.png](https://github.com/user-attachments/assets/bae699ea-a131-4c38-a1f1-c85038639807)

* control folder - the name of the sub-folder into which the control images will be saved
* results table - the name of the results table and the results spreadsheet file (csv text saved as .xls)

## Method

Colour deconvolution is used to separate the staining into a single image. A simple auto-threshold with the default method is applied and a selection is created. The area of the selection is measured and compared to the area of the selection on the input image. The colour deconvolution is done using the Colour Deconvolution Plugin<sup>[1](#myfootnote1)</sup> from Gabriel Landini

Note that you can use the colour deconvolution plugin if you need to find different colour vectors. You can then enter the new values in the options dialog or change the default values in the macro's source code.

<a name="myfootnote1">1</a>: [ImageJ.net - Colour Deconvolution](https://imagej.net/Colour_Deconvolution)

## Results

 ![input01.png](https://github.com/user-attachments/assets/81f209f7-4359-41f9-bd62-fd2c7b6dd26c)  ![result01.png](https://github.com/user-attachments/assets/1a6d8d7e-4008-40d1-a20b-b7c7ae8dd582")  ![input02.png](https://github.com/user-attachments/assets/708a72e5-db4a-440a-a35b-687337d918a2)  ![result02.png](https://github.com/user-attachments/assets/dc111adb-f2fd-4711-9f7a-600298279870) 
       ![result-measurements.png](https://github.com/user-attachments/assets/4628e17e-b800-4197-92e8-f14acc44df2d) |                        

## Publications using the tool

1. Soultoukis, G.A., Leer, M., Kehm, R., Villacorta, L., Benes, V., Grune, T., Höhn, A., Schulz, T.J., 2025. [Pancreatic stellate cells have adipogenic and fibrogenic potentials but only show increased pro-fibrogenic propensity upon aging](https://doi.org/10.1016/j.redox.2025.103791). Redox Biology 86, 103791. 

1. Lothstein, K.E., Chen, F., Mishra, P., Smyth, D.J., Wu, W., Lemenze, A., Kumamoto, Y., Maizels, R.M., Gause, W.C., 2024. [Helminth protein enhances wound healing by inhibiting fibrosis and promoting tissue regeneration](https://www.life-science-alliance.org/content/7/11/e202302249#ref-70). Life Sci. Alliance 7, e202302249. 10.26508/lsa.202302249

1. Schulz, A., Schellinger, I.N., Backhaus, S.J., Adler, A.S., Lange, T., Evertz, R., Kowallick, J.T., Hoffmann, A., Matek, C., Tsao, P.S., Hasenfuß, G., Raaz, U., Schuster, A., 2024. [Association of Cardiac MRI–derived Aortic Stiffness with Early Stages and Progression of Heart Failure with Preserved Ejection Fraction](https://pmc.ncbi.nlm.nih.gov/articles/PMC11369653/). Radiology: Cardiothoracic Imaging 6, e230344. 10.1148/ryct.230344

1. Osorio-Conles, Ó., Ibarzabal, A., Balibrea, J.M., Vidal, J., Ortega, E., and De Hollanda, A. (2023). [FABP4 Expression in Subcutaneous Adipose Tissue Is Independently Associated with Circulating Triglycerides in Obesity](https://www.mdpi.com/2077-0383/12/3/1013). JCM 12, 1013. 10.3390/jcm12031013.

1. Osorio-Conles, Ó., Jiménez, A., Ibarzabal, A., Balibrea, J.M., De Hollanda, A., and Vidal, J. (2023). [Limited Bariatric Surgery-induced Weight Loss in Subjects With Type 2 Diabetes: Predictor Variables in Adipose Tissue](https://academic.oup.com/jcem/article-abstract/108/11/e1205/7186048?redirectedFrom=fulltext). The Journal of Clinical Endocrinology & Metabolism 108, e1205–e1213. 10.1210/clinem/dgad271.

1. Grillet, P.-E., Desplanche, E., Wynands, Q., Gouzi, F., Bideaux, P., Fort, A., Scheuermann, V., Lacampagne, A., Virsolvy, A., Thireau, J., et al. (2023). [Diastolic Cardiomyopathy Secondary to Experimentally Induced Exacerbated Emphysema](https://hal.science/hal-04094438/document). Am J Respir Cell Mol Biol 69, 230–241. 10.1165/rcmb.2022-0382OC.

1. Matias, G.S.S., Carreira, A.C.O., Batista, V.F., Barreto, R.S.N., Miglino, M.A., and Fratini, P. (2023). [Ionic Detergent Under Pressure-Vacuum as an Innovative Strategy to Generate Canine Tracheal Scaffold for Organ Engineering](https://karger.com/cto/article-abstract/212/6/535/836430/Ionic-Detergent-Under-Pressure-Vacuum-as-an?redirectedFrom=fulltext). Cells Tissues Organs 212, 535–545. 10.1159/000525273.

1. Osorio-Conles, Ó., Olbeyra, R., Vidal, J., Ibarzabal, A., Balibrea, J.M., and De Hollanda, A. (2023). [Expression of Adipose Tissue Extracellular Matrix-Related Genes Predicts Weight Loss after Bariatric Surgery](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10177079/). Cells 12, 1262. 10.3390/cells12091262.

1. Kruppa, P., Gohlke, S., Łapiński, K., Garcia-Carrizo, F., Soultoukis, G.A., Infanger, M., Schulz, T.J., and Ghods, M. (2023). [Lipedema stage affects adipocyte hypertrophy, subcutaneous adipose tissue inflammation and interstitial fibrosis](https://www.frontiersin.org/articles/10.3389/fimmu.2023.1223264/full). Front. Immunol. 14, 1223264. 10.3389/fimmu.2023.1223264.

1. Krehl, K., Hahndorf, J., Stolzenburg, N., Taupitz, M., Braun, J., Sack, I., Schnorr, J., and Guo, J. (2023). [Characterization of renal fibrosis in rats with chronic kidney disease by in vivo tomoelastography](https://pubmed.ncbi.nlm.nih.gov/37455558/). NMR in Biomedicine, e5003. 10.1002/nbm.5003.

1. Rojo‐García, A.V., Vanmunster, M., Pacolet, A., and Suhr, F. (2023). [Physical inactivity by tail suspension alters markers of metabolism, structure, and autophagy of the mouse heart](https://europepmc.org/article/MED/36695670). Physiological Reports 11. 10.14814/phy2.15574.

1. Wertheim, B. M. et al. [Proline and glucose metabolic reprogramming supports vascular endothelial and medial biomass in pulmonary arterial hypertension](https://insight.jci.org/articles/view/163932). JCI Insight (2023) doi:10.1172/jci.insight.163932.

1. Boissière‑Michot, F., Mollevi, C., Baecker, V., Crapez, E., Jacot, W., 2022. [In situ hybridization for the assessment of urokinase plasminogen activator and plasminogen activator inhibitor type‑1 in formalin‑fixed paraffin‑embedded breast cancer specimens](https://www.spandidos-publications.com/10.3892/ijmm.2022.5138). Int J Mol Med 49, 82. https://doi.org/10.3892/ijmm.2022.5138

1. Benjamin Englert (2022). [The Role of Stromal Hedgehog Signaling in Intestinal Fibrosis of Mice](https://refubium.fu-berlin.de/bitstream/handle/fub188/35704/diss_b.englert.pdf?sequence=3&isAllowed=y). Universitätsmedizin Berlin.

1. Alle, Q., Le Borgne, E., Bensadoun, P., Lemey, C., Béchir, N., Gabanou, M., Estermann, F., Bertrand‐Gaday, C., Pessemesse, L., Toupet, K., et al. (2022). [A single short reprogramming early in life initiates and propagates an epigenetically related mechanism improving fitness and promoting an increased healthy lifespan](https://onlinelibrary.wiley.com/doi/10.1111/acel.13714). Aging Cell 21. 10.1111/acel.13714.

1. Osorio-Conles, Ó., Olbeyra, R., Moizé, V., Ibarzabal, A., Giró, O., Viaplana, J., Jiménez, A., Vidal, J., and de Hollanda, A. (2022). [Positive Effects of a Mediterranean Diet Supplemented with Almonds on Female Adipose Tissue Biology in Severe Obesity](https://www.mdpi.com/2072-6643/14/13/2617/pdf?version=1656061305). Nutrients 14, 2617. https://doi.org/10.3390/nu14132617.

1. Chaiyadet, S., Tangkawattana, S., Smout, M.J., Ittiprasert, W., Mann, V.H., Deenonpoe, R., Arunsan, P., Loukas, A., Brindley, P.J., and Laha, T. (2022). [Knockout of liver fluke granulin, Ov-grn-1, impedes malignant transformation during chronic infection with Opisthorchis viverrini](https://journals.plos.org/plospathogens/article?id=10.1371/journal.ppat.1010839). PLoS Pathog 18, e1010839. 10.1371/journal.ppat.1010839.

1. Balzer, M.S., Doke, T., Yang, Y.-W., Aldridge, D.L., Hu, H., Mai, H., Mukhi, D., Ma, Z., Shrestha, R., Palmer, M.B., et al. (2022). [Single-cell analysis highlights differences in druggable pathways underlying adaptive or fibrotic kidney regeneration](https://doi.org/10.1038/s41467-022-31772-9). Nat Commun 13, 4018.

1. Nguyen, A.V., Bagood, M.D., Wang, M., Caryotakis, S.E., Smith, G., Yee, S., Shen, H., Isseroff, R.R., and Soulika, A.M. (2022). [Montelukast, an Antagonist of Cysteinyl Leukotriene Signaling, Impairs Burn Wound Healing](https://escholarship.org/uc/item/16r0t4bm). Plastic & Reconstructive Surgery 150, 92e–104e. 10.1097/PRS.0000000000009228.

1. Enora LE BORGNE (2022). [Reprogrammation cellulaire pour améliorer la régénération tissulaire altérée dans les pathologies du vieillissement](https://theses.hal.science/tel-04033816v1/file/2021_LE_BORGNE_archivage.pdf).

1. Gasmi, I., Machou, C., Rodrigues, A., Brouillet, A., Nguyen, T.C., Rousseau, B., Guillot, A., Rodriguez, C., Demontant, V., Ait-Ahmed, Y., Calderaro, J., Luciani, A., Pawlotsky, J.-M., Lafdil, F., 2022. [Interleukin-17 programs liver progenitor cell transformation into cancer stem cells through mir-122 downregulation with increased risk of primary liver cancer initiation](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8935237/). Int. J. Biol. Sci. 18, 1944–1960. https://doi.org/10.7150/ijbs.70408

1. Osorio-Conles, Ó., Vega-Beyhart, A., Ibarzabal, A., Balibrea, J.M., Vidal, J., de Hollanda, A., 2022. [Biological Determinants of Metabolic Syndrome in Visceral and Subcutaneous Adipose Tissue from Severely Obese Women](https://www.mdpi.com/1422-0067/23/4/2394/htm). IJMS 23, 2394. https://doi.org/10.3390/ijms23042394

1. Kobayashi, H. et al. [The Balance of Stromal BMP Signaling Mediated by GREM1 and ISLR Drives Colorectal Carcinogenesis](https://booksc.eu/book/84749179/7bfa5e). Gastroenterology 160, 1224-1239.e30 (2021).

1. Tarasenko, N. et al. (2021) [Valproic Acid Prodrug Affects Selective Markers, Augments Doxorubicin Anticancer Activity and Attenuates Its Toxicity in a Murine Model of Aggressive Breast Cancer](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&ved=2ahUKEwjatbXHrM_0AhVSzRoKHXeiCec4FBAWegQIBxAB&url=https%3A%2F%2Fwww.mdpi.com%2F1424-8247%2F14%2F12%2F1244%2Fpdf&usg=AOvVaw3FQlxwuQnOttizazw4Til7), Pharmaceuticals, 14(12), p. 1244. doi:10.3390/ph14121244.

1. de Bakker, D.E.M., Bouwman, M., Dronkers, E., Simões, F.C., Riley, P.R., Goumans, M.-J., Smits, A.M., and Bakkers, J. (2021). [Prrx1b restricts fibrosis and promotes Nrg1-dependent cardiomyocyte proliferation during zebrafish heart regeneration](https://pubmed.ncbi.nlm.nih.gov/34486669/). Development 148, dev198937.

1. Hegemann, N., Primessnig, U., Bode, D., Wakula, P., Beindorff, N., Klopfleisch, R., Michalick, L., Grune, J., Hohendanner, F., Messroghli, D., et al. (2021). [Right‐ventricular dysfunction in HFpEF is linked to altered cardiomyocyte Ca 2+ homeostasis and myofilament sensitivity](https://europepmc.org/article/pmc/pmc8318431). ESC Heart Failure 8, 3130–3144.

1. Robert Peter Wiegmann (2021). [Dominant Negative Gαs mutant to block detrimental β-AR induced pathological hypertrophy in the heart](https://ediss.sub.uni-hamburg.de/bitstream/ediss/9405/1/Dissertation.pdf). Universität Hamburg.

1. Osorio-Conles, Ó., Vega-Beyhart, A., Ibarzabal, A., Balibrea, J.M., Graupera, I., Rimola, J., Vidal, J., and de Hollanda, A. de (2021). [A Distinctive NAFLD Signature in Adipose Tissue from Women with Severe Obesity](https://www.mdpi.com/1422-0067/22/19/10541). IJMS 22, 10541.

1. Kobayashi, H., Gieniec, K.A., Ng, J.Q., Goyne, J., Lannagan, T.R.M., Thomas, E.M., Radford, G., Wang, T., Suzuki, N., Ichinose, M., et al. (2021). [Portal Vein Injection of Colorectal Cancer Organoids to Study the Liver Metastasis Stroma](https://www.jove.com/t/62630/portal-vein-injection-colorectal-cancer-organoids-to-study-liver). JoVE 62630.

1. Dill, T.L., Carroll, A., Pinheiro, A., Gao, J., and Naya, F.J. (2021). [The long noncoding RNA Meg3 regulates myoblast plasticity and muscle regeneration through epithelial-mesenchymal transition](https://pubmed.ncbi.nlm.nih.gov/33298462/). Development 148, dev194027.

1. Thesis: Helena Fisk (2020) [Adipose tissue inflammation in obesity and the influence of marine long chain polyunsaturated omega-3 fatty acids](https://eprints.soton.ac.uk/449021/1/Adipose_tissue_inflammation_in_obesity_and_the_influence_of_marine_long_chain_polyunsaturated_omega_3_fatty_acids_H_FISK_Thesis_.pdf), University of Southampton, of Medicine, PhD Thesis.

1. Krystyna Anna Gieniec (2020). [Investigating the Contribution of Specific Cancer-Associated Fibroblast Subsets to Colorectal Tumourigenesis](https://www.google.fr/url?sa=t&source=web&rct=j&opi=89978449&url=https://digital.library.adelaide.edu.au/dspace/bitstream/2440/130896/1/Gieniec2021_PhD.pdf&ved=2ahUKEwjLrNeD5byFAxWGRqQEHeM3Do84MhAWegQIBBAB&usg=AOvVaw3h1qHP5PLZ7MB7rq8ULKm-)

1. de Bakker, D.E.M., Dronkers, E., Bouwman, M., Vink, A., Goumans, M.-J., Smits, A.M., and Bakkers, J. (2020). [Prrx1b directs pro-regenerative fibroblasts during zebrafish heart regeneration](https://www.biorxiv.org/content/10.1101/2020.06.13.149013v1). bioRxiv.

1. Fischer, A., Bockstahler, M., Müller, A.-M., Stroikova, V., Leib, C., Pfitzer, G., Katus, H.A., and Kaya, Z. (2019). [FN14 Signaling Plays a Pathogenic Role in a Mouse Model of Experimental Autoimmune Myocarditis](https://www.sciencedirect.com/science/article/abs/pii/S1071916418312387). Journal of Cardiac Failure 25, 674–685.

1. Rabacal, W., Schweitzer, F., Rayens, E., Tarantelli, R., Whang, P., Jimenez, V.C., Outwater, J.A., and Norris, K.A. (2019). [Statin treatment prevents the development of pulmonary arterial hypertension in a nonhuman primate model of HIV-associated PAH](https://www.nature.com/articles/s41598-019-55301-9). Sci Rep 9, 19832.

1. Arunsan, P., Ittiprasert, W., Smout, M.J., Cochran, C.J., Mann, V.H., Chaiyadet, S., Karinshak, S.E., Sripa, B., Young, N.D., Sotillo, J., et al. (2019). [Programmed knockout mutation of liver fluke granulin attenuates virulence of infection-induced hepatobiliary morbidity](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6355195/). ELife 8.

1. Romano, G., Reggi, S., Kutryb-Zajac, B., Facoetti, A., Chisci, E., Pettinato, M., Giuffrè, M.R., Vecchio, F., Leoni, S., De Giorgi, M., et al. (2018). [APOA-1Milano muteins, orally delivered via genetically modified rice, show anti-atherogenic and anti-inflammatory properties in vitro and in Apoe atherosclerotic mice](https://www.sciencedirect.com/science/article/pii/S0167527317362472). International Journal of Cardiology 271, 233–239.

1. Rinrada Kietadisorn (2018). [Drainage versus defense: The management of vascular leakage in cardiovascular diseases](https://cris.maastrichtuniversity.nl/portal/files/26669792/c6003_embargo.pdf), Maastricht University.

1. Hollenbach, M., Thonig, A., Pohl, S., Ripoll, C., Michel, M., and Zipprich, A. (2017). [Expression of glyoxalase-I is reduced in cirrhotic livers: A possible mechanism in the development of cirrhosis](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=68&cad=rja&uact=8&ved=2ahUKEwin9pqD_uvgAhUEhxoKHRgQCPo4PBAWMAd6BAgDEAI&url=https%3A%2F%2Fjournals.plos.org%2Fplosone%2Farticle%2Ffile%3Fid%3D10.1371%2Fjournal.pone.0171260%26type%3Dprintable&usg=AOvVaw2f-AXSSunitlfHE8h2UaMg). PLOS ONE 12, e0171260.

1. MARCIO APARECIDO PEREIRA (2016). [Tratamento com células derivadas do fígado embrionário retarda a progressão da fibrose hepática em ratos](http://www.teses.usp.br/teses/disponiveis/10/10132/tde-21032017-154002/publico/MARCIO_APARECIDO_PEREIRA_original.pdf). Universidade de São Paulo.

## Links

1. [Mondor Biomedical Research Institute](https://www.imrb.inserm.fr/en/news/imaging-platform-is-enriched-once-again-with-new-equipment/)

1. [Fibrosis (bio-protocol exchange)](https://bio-protocol.org/exchange/minidetail?id=7961256&type=30&searchid=EM1705968000021453&sort=6&pos=b)

## Other (third party) tools for the same problem

1. [Medindo fibrose com ImageJ/Measuring fibrosis with ImageJ](https://www.youtube.com/watch?v=beggMFwJqCk) (Portuguese)