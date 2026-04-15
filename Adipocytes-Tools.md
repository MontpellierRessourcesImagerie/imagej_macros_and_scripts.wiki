The **Adipocytes Tools** help to analyze fat cells in images from histological sections such as this one: [example image](https://dev.mri.cnrs.fr/attachments/download/190/0178_x5_3.tif). 

The source code in git-hub can be found [here](https://github.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/tree/master/volker/toolsets/adipocyte_tools).

# Getting started

To install the tools, drag the link [Adipocyte_Tools.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/adipocyte_tools/Adipocyte_Tools.ijm) to the ImageJ launcher window and save it under _macros/toolsets_ in the ImageJ installation. In order to use the greyscale-watershed method (the **w**-button) you must have the [Watershed Algorithm](http://rsbweb.nih.gov/ij/plugins/watershed.html) installed. 

Select the "MRI Adipocytes Tools" toolset from the >> button of the ImageJ launcher.

<img width="225" height="30" alt="toolset(1)" src="https://github.com/user-attachments/assets/79de4608-aa6d-48ad-9173-051777a8022f" />

* the first button (the one with the image) opens this help page
* the p button runs a preprocessing step that clears the background of the image
* the s button runs a simple segmentation algorithm on the current image
* the w button runs a greyscale-watershed segmentation on the current image
* the l button runs a segmentation for large-magnification images on the current image

# Preprocessing

Open an image and press the **p** button. After a moment of calculation the background should become black. This preprocessing is used in the two segmentation methods when "watershed" is used. Without it the watershed-algorithm would split the background into objects as well. A right click on the **p** button opens the options dialog.

![options](https://github.com/user-attachments/assets/3246288a-c92a-4c49-ae12-d8ef743f2afe)

* **min. size** is the minimum size a cell must have to be taken into account
* **max. size** is the maximum size a cell can have to be taken into account
* **nr. of dilations** : to determine the background first the objects are detected. Since the objects are not connected dilate is called the given number of times to connect them
* **thresholding method** the thresholding method used to segment the objects. 

# Simple segmentation

## Method

You can run this method by pressing the *s* button.
The simple segmentation will basically run "find edges" and invert the contrast so that cells and the background become clear and membranes dark. Then an automatic threshold is applied and the particle analyzer is used to detect the cells. Cells touching the edges of the image are excluded, since they would falsify the mean area measurements. You will find that often multiple cells appear connected and are counted as one. You can decide to use a binary watershed with this method to get better results. In this case the background is first cleared as in the preprocessing above.

## Options

A right click on the *s* button opens the options dialog. In addition to the options of the preprocessing a "use binary watershed" checkbox can be selected or deselected.

## Hints for usage

1.  You can exclude regions from the analysis by making a selection and calling _Edit>Clear_ from ImageJ (supposed that the background color is black).
1.  You can select a detected cell by clicking on its label in the image. This will select the cell in the roi-manager as well.
1.  To delete a cell, select it and press the _Delete_ button on the roi-manager
1.  To add a cell, select the freehand-selection tool, draw the contour of the cell and press _Add_ on the roi-manager
1.  To merge two cells, click on the label of the first cell. Search the index of the second cell in the list in the roi-manager and click on it with _Ctrl_ held down. Click on _More>OR (Combine)_. Now press _Delete_ to remove the old cells. Use the freehand selection tool while holding down _Shift_ to fill the gap between the two parts of the selection that is still on the image and press _Add_. 
1.  To split a cell into two, select it by clicking on its label in the image. Press _Delete_ on the roi manager. Use the freehand selection tool with the _Alt_ key held down to draw a separation. Click on _More>Split_ on the roi-manager.
1.  Make sure that under _Analyze>Set Measurements_ _Area_ is selected. Press the measure button on the roi-manager. Be careful running the macro a second time will delete the results table. You can copy and paste the content into a spreadsheet application.
1. Options that you set remain valid until you change the current toolset or until you close ImageJ. After that the default-options well be active.
1. If you select the toolset with _Shift_ held down, the toolset will be opened in a text-editor you can change the default values for the options and save the file.

# Watershed segmentation

You can run this method by pressing the *w* button.
A greyscale watershed algorithm is used to separate touching cells. Before the application of the watershed a Gaussian-blur filter is used to smooth the image and to avoid over-segmentation. In the options the additional option sigma for the size of the Gaussian-blur filter must be supplied. The hints in the last section apply for this method as well.

# Segmentation of large magnification images

In this case the whole image should be filled with adipocytes. The background intensity across the image risks to be not homogene (i.e. higher in the middle and lower at the borders). Therefore the *Fit Polynomial* plugin is used to homogenize it. After thresholding the image is eroded to connect the cell membranes. Fill holes is used to get rid of the spots created in this process.

# Results
![result](https://github.com/user-attachments/assets/410dcde2-5f01-4cd1-bcbf-a0e4f99ff0a4)

# Other solutions (third party) for the problem

1. [AdipoQ](https://github.com/hansenjn/AdipoQ) - A simple toolbox of two ImageJ plugins for quantifying adipocyte morphology and function in tissues and in vitro.

1. Palomäki, V.A., Koivukangas, V., Meriläinen, S., Lehenkari, P., Karttunen, T.J., 2022. [A Straightforward Method for Adipocyte Size and Count Analysis Using Open-source Software QuPath](https://www.tandfonline.com/doi/full/10.1080/21623945.2022.2027610). Adipocyte 11, 99–107. https://doi.org/10.1080/21623945.2022.2027610 - A method to measure adipocytes using QuPath's pixel classifiers, check this out, especially if you are working on whole slide images.

1. [Adiposoft](http://imagej.net/Adiposoft)

1. Zhi, X., Wang, J., Lu, P., Jia, J., Shen, H.-B., and Ning, G. (2018). [AdipoCount: A New Software for Automatic Adipocyte Counting](https://www.frontiersin.org/articles/10.3389/fphys.2018.00085/full). Frontiers in Physiology 9.

1. [Adipocyte_QuPath](https://github.com/asm0028/Adipocyte_QuPath) - An ImageJ plugin (qupath is used to send regions of the slide containing tissue to ImageJ). See: Maguire, A.S., Woodie, L.N., Judd, R.L., Martin, D.R., Greene, M.W., and Graff, E.C. (2020). [Whole-slide image analysis outperforms micrograph acquisition for adipocyte size quantification](https://www.tandfonline.com/doi/full/10.1080/21623945.2020.1823139). Adipocyte 9, 567–575.

# Publications using this tool

1. Hoppe, C., Hönes, G.S., Prinz, A.D., Siemes, D., Wenzek, C., Grund, S.C., Schörding, A.-K., Machlah, Y.M., Bruinstroop, E., Laehnemann, D., Philipp, M., Gauthier, K., Flamant, F., Engel, D.R., Baba, H.A., Köster, J., Führer, D., Zwanziger, D., Lange, C.M., Moeller, L.C., 2025. [Extrahepatic effects of thyroid hormone and resmetirom override their beneficial hepatic effects in alcohol-associated liver disease in mice](https://doi.org/10.1101/2025.10.10.681680).

1. Mandala, A., Undi, R.B., Janssen, R.C., Sugino, K.Y., Zhao, W., Nelson, B.N., Teague, A.M., Patil, N.Y., Zemsky Berry, K., Varshney, R., Bergman, B.C., Rudolph, M.C., Joshi, A.D., Rajala, R.V.S., Jonscher, K.R., Friedman, J.E., 2026. [Reprogramming offspring liver health: maternal indole supplementation as a preventive strategy against MASLD](https://doi.org/10.1016/j.ebiom.2025.106098). eBioMedicine 123, 106098. 

1. Stewart, W., Hu, B., Li, F., Huang, J., Liu, Z., Zhang, C., Tang, M., Zhang, X.-Q., Xu, X., 2025. [A combinatorial siRNA and mRNA approach for obesity treatment using targeting lipid nanoparticles](https://doi.org/10.1016/j.jconrel.2025.113857). Journal of Controlled Release 383, 113857. 

1. Aboy-Pardal, M.C.M., Guadamillas, M.C., Guerrero, C.R., Català-Montoro, M., Toledano-Donado, M., Terrés-Domínguez, S., Pavón, D.M., Jiménez-Jiménez, V., Jimenez-Carretero, D., Zamai, M., Folgueira, C., Cerezo, A., Lolo, F.-N., Nogueiras, R., Sabio, G., Sánchez-Álvarez, M., Echarri, A., Garcia, R., Del Pozo, M.A., 2024. [Plasma membrane remodeling determines adipocyte expansion and mechanical adaptability](https://www.nature.com/articles/s41467-024-54224-y). Nat Commun 15, 10102. 

1. Widjaja, A.A., Lim, W.-W., Viswanathan, S., Chothani, S., Corden, B., Dasan, C.M., Goh, J.W.T., Lim, R., Singh, B.K., Tan, J., et al. (2024). [Inhibition of IL-11 signalling extends mammalian healthspan and lifespan.](https://www.nature.com/articles/s41586-024-07701-9) Nature. 10.1038/s41586-024-07701-9.

1. Osorio-Conles, Ó., Ibarzabal, A., Balibrea, J.M., Vidal, J., Ortega, E., and De Hollanda, A. (2023). [FABP4 Expression in Subcutaneous Adipose Tissue Is Independently Associated with Circulating Triglycerides in Obesity](https://www.mdpi.com/2077-0383/12/3/1013). JCM 12, 1013. 10.3390/jcm12031013.

1. Osorio-Conles, Ó., Olbeyra, R., Vidal, J., Ibarzabal, A., Balibrea, J.M., and De Hollanda, A. (2023). [Expression of Adipose Tissue Extracellular Matrix-Related Genes Predicts Weight Loss after Bariatric Surgery](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10177079/). Cells 12, 1262. 10.3390/cells12091262.

1. Soler-Vázquez, M.C., Romero, M.D.M., Todorcevic, M., Delgado, K., Calatayud, C., Benitez -Amaro, A., La Chica Lhoëst, M.T., Mera, P., Zagmutt, S., Bastías-Pérez, M., et al. (2023). [Implantation of CPT1AM-expressing adipocytes reduces obesity and glucose intolerance in mice](https://www.sciencedirect.com/science/article/pii/S1096717623000630). Metabolic Engineering 77, 256–272. 10.1016/j.ymben.2023.04.010.

1. Palomäki, V.A., Lehenkari, P., Meriläinen, S., Karttunen, T.J., and Koivukangas, V. (2023). [Dynamics of adipose tissue macrophage populations after gastric bypass surgery](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10107220/#oby23602-bib-0031). Obesity 31, 184–191. 10.1002/oby.23602.

1. Osorio-Conles, Ó., Olbeyra, R., Moizé, V., Ibarzabal, A., Giró, O., Viaplana, J., Jiménez, A., Vidal, J., and de Hollanda, A. (2022). [Positive Effects of a Mediterranean Diet Supplemented with Almonds on Female Adipose Tissue Biology in Severe Obesity](https://www.mdpi.com/2072-6643/14/13/2617/pdf?version=1656061305). Nutrients 14, 2617. https://doi.org/10.3390/nu14132617.

1. Osorio-Conles, Ó., Vega-Beyhart, A., Ibarzabal, A., Balibrea, J.M., Vidal, J., de Hollanda, A., 2022. [Biological Determinants of Metabolic Syndrome in Visceral and Subcutaneous Adipose Tissue from Severely Obese Women](https://www.mdpi.com/1422-0067/23/4/2394/htm). IJMS 23, 2394. https://doi.org/10.3390/ijms23042394

1. Noura El Habbal (2022). [Early Life Exposures and Milk Composition Affect Offspring Health](https://deepblue.lib.umich.edu/bitstream/handle/2027.42/172738/elhabbal_1.pdf?sequence=1). Dissertation. University of Michigan.

1. Palomäki, V.A., Koivukangas, V., Meriläinen, S., Lehenkari, P., Karttunen, T.J., 2022. [A Straightforward Method for Adipocyte Size and Count Analysis Using Open-source Software QuPath](https://www.tandfonline.com/doi/full/10.1080/21623945.2022.2027610). Adipocyte 11, 99–107. https://doi.org/10.1080/21623945.2022.2027610

1. Suchyta, M., Gibreel, W., Bakri, K., Amer, H., Mardini, S., 2020. [Transplanted fat adapts to the environment of the recipient: An animal study using a murine model to investigate the suitability of recipient obesity mismatch in face transplantation](https://www.sciencedirect.com/science/article/abs/pii/S1748681519303006). Journal of Plastic, Reconstructive & Aesthetic Surgery 73, 176–183. https://doi.org/10.1016/j.bjps.2019.06.021

1. Maguire, A.S., Woodie, L.N., Judd, R.L., Martin, D.R., Greene, M.W., and Graff, E.C. (2020). [Whole-slide image analysis outperforms micrograph acquisition for adipocyte size quantification](https://www.tandfonline.com/doi/full/10.1080/21623945.2020.1823139). Adipocyte 9, 567–575.

1. Zhao, Y., Tang, S., Lin, R., Zheng, T., Li, D., Chen, X., Zhu, J., Wen, J., and Deng, Y. (2020). [Deoxynivalenol Exposure Suppresses Adipogenesis by Inhibiting the Expression of Peroxisome Proliferator-Activated Receptor Gamma 2 (PPARγ2) in 3T3-L1 Cells](https://www.mdpi.com/1422-0067/21/17/6300/htm). IJMS 21, 6300.

1. Liu, Z., Dai, X., Zhang, H., Shi, R., Hui, Y., Jin, X., Zhang, W., Wang, L., Wang, Q., Wang, D., et al. (2020). [Gut microbiota mediates intermittent-fasting alleviation of diabetes-induced cognitive impairment](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7029019/). Nat Commun 11, 855.

1. Sonia Rodriguez Fernandez (2019). [Characterization of new regulatory mechanisms and metabolic roles for VAV proteins](https://gredos.usal.es/bitstream/handle/10366/141005/REDUCIDA_Characterization%20of%20new%20regulatory%20mechanisms.pdf?sequence=1&isAllowed=y). PhD thesis. Universidad de Salamanca.

1. Wang, J., Suo, Y., Zhang, J., Zou, Q., Tan, X., Yuan, T., Liu, Z., and Liu, X. (2019). [Lycopene supplementation attenuates western diet-induced body weight gain through increasing the expressions of thermogenic/mitochondrial functional genes and improving insulin resistance in the adipose tissue of obese mice](https://www.sciencedirect.com/science/article/abs/pii/S0955286318311082?via%3Dihub). The Journal of Nutritional Biochemistry 69, 63–72.

1. Yuan, T., Chu, C., Shi, R., Cui, T., Zhang, X., Zhao, Y., Shi, X., Hui, Y., Pan, J., Qian, R., et al. (2019). [ApoE-Dependent Protective Effects of Sesamol on High-Fat Diet-Induced Behavioral Disorders: Regulation of the Microbiome-Gut–Brain Axis](https://pubs.acs.org/doi/pdf/10.1021/acs.jafc.9b01436). J. Agric. Food Chem. 67, 6190–6201.

1. Lapid, K., Lim, A., Berglund, E.D., and Lu, Y. (2019). [Estrogen receptor inhibition enhances cold-induced adipocyte beiging and glucose tolerance](https://www.researchgate.net/publication/335159884_Estrogen_receptor_inhibition_enhances_cold-_induced_adipocyte_beiging_and_glucose_tolerance). DMSO Volume 12, 1419–1436.

1. Nguyen, L.V., Ta, Q.V., Dang, T.B., Nguyen, P.H., Nguyen, T., Pham, T.V.H., Nguyen, T.H., Baker, S., Le Tran, T., Yang, D.J., et al. (2019). [Carvedilol improves glucose tolerance and insulin sensitivity in treatment of adrenergic overdrive in high fat diet-induced obesity in mice](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0224674). PLoS ONE 14, e0224674.

1. Lalwani, A., Warren, J., Liuwantara, D., Hawthorne, W.J., O’Connell, P.J., Gonzalez, F.J., Stokes, R.A., Chen, J., Laybutt, D.R., Craig, M.E., et al. (2019). [β Cell Hypoxia-Inducible Factor-1α Is Required for the Prevention of Type 1 Diabetes](https://www.cell.com/cell-reports/pdf/S2211-1247(19)30566-2.pdf). Cell Reports 27, 2370-2384.e6.

1. Lee, C.-C., Shih, Y.-C., Kang, M.-L., Chang, Y.-C., Chuang, L.-M., Devaraj, R., and Juan, L.-J. (2019). [Naa10p Inhibits Beige Adipocyte-Mediated Thermogenesis through N-α-acetylation of Pgc1α](https://www.sciencedirect.com/science/article/abs/pii/S1097276519305647?via%3Dihub). Molecular Cell S1097276519305647.

1. Rossi, E.L., Khatib, S.A., Doerstling, S.S., Bowers, L.W., Pruski, M., Ford, N.A., Glickman, R.D., Niu, M., Yang, P., Cui, Z., et al. (2018). [Resveratrol inhibits obesity-associated adipose tissue dysfunction and tumor growth in a mouse model of postmenopausal claudin-low breast cancer](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6053655/). Mol Carcinog 57, 393–407.

1. Lemecha, M., Morino, K., Imamura, T., Iwasaki, H., Ohashi, N., Ida, S., Sato, D., Sekine, O., Ugi, S., and Maegawa, H. (2018). [MiR-494-3p regulates mitochondrial biogenesis and thermogenesis through PGC1-α signalling in beige adipocytes](https://www.nature.com/articles/s41598-018-33438-3). Sci Rep 8, 15096.

1. Zhai, X., Lin, D., Zhao, Y., Li, W., and Yang, X. (2018). [Enhanced anti-obesity effects of bacterial cellulose combined with konjac glucomannan in high-fat diet-fed C57BL/6J mice](https://www.ncbi.nlm.nih.gov/pubmed/30238111). Food & Function 9, 5260–5272.

1. Xu, Y.X.Z., Ande, S.R., and Mishra, S. (2018). [Gonadectomy in Mito-Ob mice revealed a sex-dimorphic relationship between prohibitin and sex steroids in adipose tissue biology and glucose homeostasis](https://bsd.biomedcentral.com/articles/10.1186/s13293-018-0196-4). Biology of Sex Differences 9.

1. Jonathan R Wray (2018). [Hypothalamic mechanisms mediating glucocorticoid-induced metabolic effects](https://www.research.manchester.ac.uk/portal/files/83388204/FULL_TEXT.PDF). University of Manchester.

1. Khadge, S., Thiele, G.M., Sharp, J.G., McGuire, T.R., Klassen, L.W., Black, P.N., DiRusso, C.C., and Talmadge, J.E. (2018). [Long-Chain Omega-3 Polyunsaturated Fatty Acids Modulate Mammary Gland Composition and Inflammation](https://link.springer.com/article/10.1007/s10911-018-9391-5). Journal of Mammary Gland Biology and Neoplasia 23, 43–58.

1. Kok, B.P., Galmozzi, A., Littlejohn, N.K., Albert, V., Godio, C., Kim, W., Kim, S.M., Bland, J.S., Grayson, N., Fang, M., et al. (2018). [Intestinal bitter taste receptor activation alters hormone secretion and imparts metabolic benefits](https://www.sciencedirect.com/science/article/pii/S2212877818306562). Molecular Metabolism 16, 76–87.

1. Porter, K.M. (2018). [Impact of the chromatin remodeller SMARCAD1 on murine intestinal intraepithelial lymphocyte and white adipose tissue biology](https://www.repository.cam.ac.uk/bitstream/handle/1810/270296/Porter-2017-PhD.pdf?sequence=1). Apollo - University of Cambridge Repository.

1. Caratti, G., Iqbal, M., Hunter, L., Kim, D., Wang, P., Vonslow, R.M., Begley, N., Tetley, A.J., Woodburn, J.L., Pariollaud, M., et al. (2018). [REVERBa couples the circadian clock to hepatic glucocorticoid action](https://www.jci.org/articles/view/96138). Journal of Clinical Investigation 128, 4454–4471.

1. Steven S. Doerstling (2017). [Comprehensive molecular characterization of surgical vs. dietary weight loss: impact on mammary tumor burden](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=53&cad=rja&uact=8&ved=2ahUKEwiLn9qK_5joAhWSyoUKHYGTBSE4MhAWMAJ6BAgCEAE&url=https%3A%2F%2Fpdfs.semanticscholar.org%2F9351%2Fb95b1de347f1a484550c7e873cc199d2d810.pdf&usg=AOvVaw3fKsvsKVVqi_aFYTF_tqRJ). The University of North Carolina at Chapel Hill.

1. Colitti, M., Pošćić, N., and Stefanon, B. (2017). [Proliferation and apoptosis in subcutaneous adipose tissue of lactating cows with different genetic merit for milk yield.](http://www.sciencedirect.com/science/article/pii/S0040816616302087), Tissue and Cell 49, 72–77.

1. Liu, Z., Qiao, Q., Sun, Y., Chen, Y., Ren, B., and Liu, X. (2017). [Sesamol ameliorates diet-induced obesity in C57BL/6J mice and suppresses adipogenesis in 3T3-L1 cells via regulating mitochondria-lipid metabolism](http://pubs.rsc.org/en/content/articlelanding/2017/fo/c6fo01562j?_escaped_fragment_=#!). Molecular Nutrition & Food Research 61, 1600717.

1. YUTA MIZUNO, SHIGETO SENOO, SEIRYO WATANABE, YOICHI TAKENAKA, TAKURO HIRAMATSU, TSUYOSHI GOTO, TERUO KAWADA, and HIDEO MATSUDA (2016). [Recognition of the cells in adipose tissue image using Deep learning](https://ipsj.ixsq.nii.ac.jp/ej/index.php?action=pages_view_main&active_action=repository_action_common_download&item_id=157922&item_no=1&attribute_id=1&file_no=1&page_id=13&block_id=8). IPSJ Technical Report VOL.2016-MPS-107,NO.10. (Japanese)

1. Giorgio Caratti (2016). [Modulation of Glucocorticoid Action in vivo: Role of Lipid Rafts and Clocks](https://www.research.manchester.ac.uk/portal/files/55559394/FULL_TEXT.PDF). University of Manchester.

1. Ceddia, R. P. et al.  [The PGE 2 EP3 Receptor Regulates Diet-Induced Adiposity in Male Mice.](http://www.ncbi.nlm.nih.gov/pubmed/26485614) 
Endocrinology 157, 220–232 (2016)

1. Dalgaard, K., Landgraf, K., Heyne, S., Lempradl, A., Longinotto, J., Gossens, K., Ruf, M., Orthofer, M., Strogantsev, R., Selvaraj, M., et al. (2016). [Trim28 Haploinsufficiency Triggers Bi-stable Epigenetic Obesity](http://www.cell.com/cell/pdfExtended/S0092-8674(15)01689-X). Cell 164, 353–364.

1. McGlashon, Jacob. [Serotonin neurons maintain central mechanisms regulating metabolic homeostasis and are vital to thermogenicactivation.](https://ir.uiowa.edu/cgi/viewcontent.cgi?article=6670&context=etd) PhD (Doctor of Philosophy) thesis, University of Iowa, 2016.

1. Kauffman, A.S., Thackray, V.G., Ryan, G.E., Tolson, K.P., Glidewell-Kenney, C.A., Semaan, S.J., Poling, M.C., Iwata, N., Breen, K.M., Duleba, A.J., et al. (2015). [A Novel Letrozole Model Recapitulates Both the Reproductive and Metabolic Phenotypes of Polycystic Ovary Syndrome in Female Mice](https://academic.oup.com/biolreprod/article/93/3/69,%201-12/2434418). Biology of Reproduction 93.

1. Lettieri Barbato, D., Tatulli, G., Maria Cannata, S., Bernardini, S., Aquilano, K., and Ciriolo, M.R. (2015). [Glutathione Decrement Drives Thermogenic Program In Adipose Cells](https://www.nature.com/articles/srep13091). Scientific Reports 5.

1. McGlashon, J.M., Gorecki, M.C., Kozlowski, A.E., Thirnbeck, C.K., Markan, K.R., Leslie, K.L., Kotas, M.E., Potthoff, M.J., Richerson, G.B., and Gillum, M.P. (2015). [Central Serotonergic Neurons Activate and Recruit Thermogenic Brown and Beige Fat and Regulate Glucose and Lipid Homeostasis](https://www.cell.com/cell-metabolism/fulltext/S1550-4131(15)00163-1). Cell Metabolism 21, 692–705.

1. Li, J.J., Ferry, R.J., Diao, S., Xue, B., Bahouth, S.W., and Liao, F.-F. (2015). [Nedd4 Haploinsufficient Mice Display Moderate Insulin Resistance, Enhanced Lipolysis, and Protection Against High-Fat Diet-Induced Obesity](http://press.endocrine.org/doi/10.1210/en.2014-1909). Endocrinology 156, 1283–1291.

1. Celia Lopez Herrera. [A novel strategy for the treatment of Obesity using the small molecule ABX300,
a modulator of the LMNA gene splicing](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=4&cad=rja&uact=8&ved=2ahUKEwjjvMqlnOzgAhWNgM4BHTiHAzEQFjADegQIBxAC&url=https%3A%2F%2Ftel.archives-ouvertes.fr%2Ftel-01549093%2Fdocument&usg=AOvVaw0ew6q2RKffqUead829fkvl). Human health and pathology. Université Montpellier, 2015.

1. Lehmann, Mareike (2014). [ARTD1 and poly-ADP-ribosylation enhance PPAR-dependent adipogenesis in vitro and in vivo](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=60&ved=2ahUKEwiLn9qK_5joAhWSyoUKHYGTBSE4MhAWMAl6BAgEEAE&url=https%3A%2F%2Fwww.zora.uzh.ch%2Fid%2Feprint%2F103783%2F1%2F20142047.pdf&usg=AOvVaw29Sh3JKuMUzUeo22GGf9IX). Dissertation. University of Zurich.

1. Li, Jingjing , [Effect of Nedd4 Haploinsufficiency on Insulin Sensitivity, Adiposity and Neuronal Behaviors](http://dc.uthsc.edu/cgi/viewcontent.cgi?article=1151&context=dissertations), (2014). Theses and Dissertations (ETD). Paper 141.

# Referenced at

1. [The Bridges Lab protocol site](http://bridgeslab.sph.umich.edu/protocols/index.php/Adipocyte_Cell_Counting_with_ImageJ)