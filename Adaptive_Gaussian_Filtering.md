Consider the following generalization of a k-nearest neighbours scheme: 

![sum of weights](https://github.com/peteysoft/libmsci/raw/master/images/knn_gen.gif)

where **_x_** is a test point, _W_ is a constant, _c_\[_i_\] is the class associated with the _i_th sample and _w_[_i_] is a weight calculated via a filter function or "kernel":

![kernel function](https://github.com/peteysoft/libmsci/raw/master/images/weights.gif)

were _f_ the kernel and sigma is the width of the filter or "bandwidth".

There parameter, _W_, is equivalent to the number of nearest neighbours in a _k_-nearest neighbours classifier and is held fixed by varying the bandwidth. This keeps a uniform number of samples within the central region of the kernel.

An obvious choice for _f_ would be a Gaussian:

![Gaussian](https://github.com/peteysoft/libmsci/raw/master/images/Gaussian.gif)

where the upright brackets denote the Cartesian metric, or "l2 norm". The width of the Gaussian can be solved for by numerical root-finding.

The primary advantage of the above over a _k_-nearest-neighbours, is that it generates estimates that are both continuous and differentiable. Both features may be exploited, first, to find the class border, then to perform classifications and finally to estimate the conditional probabilities. Let _R_ be the difference in conditional probabilities:

![difference in conditional probabilities](https://github.com/peteysoft/libmsci/raw/master/images/rdef.gif)

