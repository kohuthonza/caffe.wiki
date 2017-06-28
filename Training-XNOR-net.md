<h2>Net structure</h2>

Net consists of start block, multiple binary convolution blocks and end block

<h3>Start block</h3>

* Convolution -> BatchNorm -> ReLU

<h3>Binary block</h3>

* BatchNorm -> Signum -> BinaryConvolution
* BatchNorm -> Signum -> BinaryConvolution -> Pooling

<h3>End block</h3>

* BatchNorm -> ReLU -> Conv

<h3>Tips</h3>

* If ReLU is followed by BatchNorm, BatchNorm mustn't be inplace (ReLU need it's output for backward pass)

<h3>Sample of XNOR net</h3>



<h2>Weights' gradients modification</h2>

Setting weight_diff_update and weight_diff_scale to true is recommended. However nets with both these parameters set to false has very similar behavior. If only weight_diff_update is set the learning process is slowed down (SGD). 