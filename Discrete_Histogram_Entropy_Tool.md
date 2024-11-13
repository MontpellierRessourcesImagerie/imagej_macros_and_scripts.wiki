The tool calculates the discrete histogram entropy H(X).

![f1]

where w is the width of the i-th histogram bin and f the frequency of the value x<sub>i</sub>.

![discrete_histogram_entropy.png](http://dev.mri.cnrs.fr/attachments/download/2196/discrete_histogram_entropy.png)

The macro has originally be intended to be used with the histogram of directions created by the [Directionality plugin](https://imagej.net/Directionality). It can be used on an image or on a histogram table.

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=H(X)=-\sum_{i=1}^{n}f(x_i)\cdot\log\left({\frac{f(x_i)}{w(x_i)}}\right)

# Getting started

To install the tool save the file [discrete_histogram_entropy.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/master/volker/toolsets/discrete_histogram_entropy/discrete_histogram_entropy.ijm) into the folder macros/toolsets of your FIJI installation.

Select the "discrete_histogram_entropy" toolset from the >> button of the ImageJ launcher.

![dhe-toolbar.png](http://dev.mri.cnrs.fr/attachments/download/2195/dhe-toolbar.png)

Left-click the button to run the tool on the current image. Right-click the button to open the options dialog.

# Options

![dhe-options.png](http://dev.mri.cnrs.fr/attachments/download/2194/dhe-options.png)

 * ``number of bins`` - the number of bins of the histogram when the input is an image
 * ``epsilon`` - a small number used to determine if the sum of the counts in the histogram is close enough to one to consider it normalized
 * ``bin column`` - the column containing the bin-starts when running on a table
 * ``count column`` - the column containing the counts when running on a table
 * ``auto`` - when auto is selected the bin- and count columns are found automatically (either ``bin start`` or ``index`` and ``count``)

# Publications citing the tool

1. Gerson, R., Tu, W., Abreu-Gomez, J., Udare, A., McPhedran, R., Ramsay, T., Schieda, N., 2022. [Evaluation of the T2-weighted (T2W) adrenal MRI calculator to differentiate adrenal pheochromocytoma from lipid-poor adrenal adenoma](https://link.springer.com/article/10.1007/s00330-022-08867-4). Eur Radiol 32, 8247–8255. 10.1007/s00330-022-08867-4

1. McPhedran, R., Gerson, R., Alfaleh, H., Sathiadoss, P., Schieda, N., 2022. [Inter-individual comparison of diagnostic accuracy of adrenal washout CT compared to chemical shift MRI plus the T2-weighted (T2W) adrenal MRI calculator in indeterminate adrenal masses: a retrospective non-inferiority study](https://pubmed.ncbi.nlm.nih.gov/35536326/). Abdom Radiol 47, 2453–2461. 
