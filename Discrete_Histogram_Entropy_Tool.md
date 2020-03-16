The tool calculates the discrete histogram entropy H(X).

![f1]

where w is the width of the i-th histogram bin and f the frequency of the value x<sub>i</sub>.

The macro has originally be intended to be used with the histogram of directions created by the Directionality plugin. It can be used on an image or on a histogram table.

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=H(X)=-\sum_{i=1}^{n}f(x_i)\cdot\log\left({\frac{f(x_i)}{w(x_i)}}\right)