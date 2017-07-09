<h2>Signum</h2>



* Generates random input for Signum layer and compares it's output with output of numpy version of Signum layer
* Error is mean(abs(DifferenceOfOutputs))/mean(abs(ExpectedOutput))

<h3>Usage</h3>


* python test_signum_layer.py
* --tests-number, -tn number of tests to be done (default 1)
* --params, -p allows to use specific input parameters, has to be specified as string with following syntax "Input shape: H,W,C"
* --cpu, c set caffe CPU mode and test CPU version of layer (default GPU)
* --verbose, -v print full input and output of layers (default false)

<h3>Implementation</h3>


* xnor_tests/test_signum_layer.py

<h2>Binary convolution</h2>

* Generates random input and convolution parameters for BinaryConvolution layer and compares it's output with output of caffe Convolution with binary weights and additional multiplication with kernel alfas
* Error is mean(abs(DifferenceOfOutputs))/mean(abs(ExpectedOutput))

<h3>Usage</h3>


* python test_binary_convolution_layer.py
* --tests-number, -tn number of tests to be done (default 1)
* --update-weight-diff, -u apply update on weight diffs (default false)
* --scale-weight-diff, -s apply scale on weight diffs (default false)
* --params, -p allows to use specific input and convolution parameters, has to be specified as string with following syntax "Input shape: H,W,C Conv params: kernelNumber,kernelSize,stride,pad"
* --cpu, c set caffe CPU mode and test CPU version of layer (default GPU)
* --verbose, -v print full input and output of layers (default false)

<h3>Implementation</h3>

* xnor_tests/test_binary_convolution_layer.py