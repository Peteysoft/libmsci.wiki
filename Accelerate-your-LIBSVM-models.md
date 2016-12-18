Are you finding that your [support vector machines (SVMs)](https://en.wikipedia.org/wiki/Support_vector_machine) are just too slow? Maybe you've created them with a huge load of training data and there are just too many support vectors to make fast classifications, but you need to classify a large amount of data such as a satellite scene. 

LibAGF now has the capability to convert [LIBSVM](https://www.csie.ntu.edu.tw/~cjlin/libsvm/) models directly to _multi-borders_ models. In certain cases, the latter models, which consist of discretely sampled representations of the class borders, are orders of magnitude faster.

Suppose you've trained your LIBSVM model with a set of training data called `train.svm`:

`> svm-train train.svm model.svmmod`

(This might take a while... )

You can convert this to a libAGF-compliant, multi-borders model using only a single command:

`> svm_accelerate -AM -s 100 model.svmmod train.svm model.agf`

The `-s` switch determines how many border samples to use for each binary classifier, _n_(_n_-1)/2 in total, where _n_ is the number of class labels. So if there are 5 classes, there will be 1000 class borders in total.

Classification can be performed using either the
[classify_m](https://github.com/peteysoft/libmsci/blob/master/libagf/src/classify_m.cc) or 
[classify_s](https://github.com/peteysoft/libmsci/blob/master/libagf/src/classify_s.cc) command:

`> classify_m model.agf test.vec results`

where `test.vec` contains the test data in binary format. Results are also in binary format. For LIBSVM compliant classification, for both input and output, use the following command:

`> classify_s -AM model.agf test.svm results.svmout`

where `test.svm` is the test data in LIBSVM format.

For more info, executing a command without any parameters will print out a generous help screen. You can also consult the libAGF user guide, [libagf_guide.pdf](https://github.com/peteysoft/libmsci/raw/master/libagf/doc/libagf_guide.pdf).