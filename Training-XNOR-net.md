<h2>Net structure</h2>

<h3>Start block</h3>

* Convolution -> BatchNorm -> ReLU

<h3>Binary block</h3>

* BatchNorm -> Signum -> BinaryConvolution
* BatchNorm -> Signum -> BinaryConvolution -> Pooling

<h3>End block</h3>

* BatchNorm -> ReLU -> Conv

<h3>Tips</h3>

* If ReLU is followed by BatchNorm, BatchNorm mustn't be inplace (ReLU need it's output for backward pass)

<h2>Weights' gradients modification</h2>