Consider the following generalization of a _k_-nearest neighbours scheme: 

![sum of weights](https://github.com/peteysoft/libmsci/raw/master/images/knn_gen.gif)

where **x** is a test point, _W_ is a constant, _c_[_i_] is the class associated with the _i_ th sample and _w_[_i_] is a weight calculated via a filter function or "kernel":

![kernel function](https://github.com/peteysoft/libmsci/raw/master/images/weights.gif)

were _f_ is the kernel and _h_ is the width of the filter or "bandwidth".

There parameter, _W_, is equivalent to the number of nearest neighbours in a _k_-nearest neighbours classifier and is held fixed by varying the bandwidth. This keeps a uniform number of samples within the central region of the kernel.

An obvious choice for _f_ would be a Gaussian:

![Gaussian](https://github.com/peteysoft/libmsci/raw/master/images/Gaussian.gif)

where the upright brackets denote the Cartesian metric, or "l2 norm". The width of the Gaussian can be solved for by numerical root-finding.

The primary advantage of the above over a _k_-nearest-neighbours, is that it generates estimates that are both continuous and differentiable. Both features may be exploited, first, to find the class border, then to perform classifications and finally to estimate the conditional probabilities. Let _R_ be the difference in conditional probabilities:

![difference in conditional probabilities](https://github.com/peteysoft/libmsci/raw/master/images/rdef.gif)

where 1 and 2 are the class labels. The border between the two is found by setting this expression to zero. The procedure used is to pick a pair points that straddle the class border and then solve along the line between the two. Analytical derivative are used as an aid to root-finding:

![difference in conditional probabilities](https://github.com/peteysoft/libmsci/raw/master/images/derivs.gif)

The class of the test point is estimated as follows:

![difference in conditional probabilities](https://github.com/peteysoft/libmsci/raw/master/images/class.gif)

where the set of vectors, {**b**[_i_]}, sample the class border and _c_ is the retrieved class. The value of _R_ may be extrapolated to the test point:

![difference in conditional probabilities](https://github.com/peteysoft/libmsci/raw/master/images/probability_estimate.gif)

This algorithm is robust, general and efficient, yet still supplies knowledge of the conditional probabilities which are useful for gauging the accuracy of estimates in the absence of prior knowledge of the true values.

### References

Peter Mills (2012). "Efficient statistical classification of satellite measurements," _International Journal of Remote Sensing_ **32**(21): 6109-6132.

Terrel and Scott (1992). "Variable kernel density estimation," _Annals of Statistics_ **20**: 1236-1265
