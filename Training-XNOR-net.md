<h2>Net structure</h2>

Net should consists of start block, multiple binary convolution blocks and end block

<h3>Start block</h3>
The network should not start directly with a binary layer. This would cause extensive loss of information - keep the first layer floating point. E.g.:

* Convolution-BatchNorm-ReLU
* Convolution-ReLU

<h3>Binary block</h3>
The behavior of a binary convolution layer is achieved by chaining Batch normalization, Signum, and BinaryConvolution layer. The Batch normalization centers the activations, Signum binarizes the activations, and, BinaryConvolution computes the convolution itself. Results of binary convolution are not binarized and can be pooled, concatenated, and subjected to elementwise operations as results of normal convolution.

* BatchNorm-Signum-BinaryConvolution
* BatchNorm-Signum-BinaryConvolution-Pooling

<h3>End block</h3>
It is not a good idea to have a BinaryConvolution at the end of a network (e.g. providing the ods for a softmax layer). It may work, but it is better to use normal floating point convolution. E.g.:
* BatchNorm-ReLU-Conv

<h3>Tips</h3>

* If ReLU is followed by BatchNorm, BatchNorm mustn't be inplace (ReLU need it's output for backward pass)

<h3>Sample of XNOR nets</h3>

<a href="https://gist.github.com/kohuthonza/9b34214170cbd08c4647b042cd77048d">
C16_P2_C32_P2_C64_P2_C128_P2_FC512_FC512_FC10
</a>
|
<a href="http://ethereon.github.io/netscope/#/gist/9b34214170cbd08c4647b042cd77048d">
Visualization
</a>

<a href="https://gist.github.com/kohuthonza/50b0bbcf3d400c9c1c73e161f4cd976c">
BIN_2xC128_P2_2xC256_P2_2xC512_P2_2xC1024_P2_FC4096_FC4096_FC10
</a>
|
<a href="http://ethereon.github.io/netscope/#/gist/50b0bbcf3d400c9c1c73e161f4cd976c">
Visualization
</a>

<a href="https://gist.github.com/kohuthonza/294454405164041a07eaa85a6f0f283a">
BIN_C128_3x2RES128_P2_FC1024_FC10_DROP30
</a>
|
<a href="http://ethereon.github.io/netscope/#/gist/294454405164041a07eaa85a6f0f283a">
Visualization
</a>

<a href="https://gist.github.com/kohuthonza/a9bba669ecd75392c57c81a3c1024b9a">
BIN_C128_INC128_C128_P2_INC256_C256_P2_INC512_C512_P2_FC1024_FC1024_FC10_DROP30
</a>
|
<a href="http://ethereon.github.io/netscope/#/gist/a9bba669ecd75392c57c81a3c1024b9a">
Visualization
</a>

<a href="https://gist.github.com/kohuthonza/6605fa2839b0e1db86b0aec4de0175cb">
BIN_C128_INC128RES128_C128_P2_INC256_C256_P2_FC1024_FC1024_FC10_DROP30
</a>
|
<a href="http://ethereon.github.io/netscope/#/gist/6605fa2839b0e1db86b0aec4de0175cb">
Visualization
</a>



<h2>Weights' gradients modification</h2>

Setting weight_diff_update and weight_diff_scale to true is recommended. However nets with both these parameters set to false has very similar behavior. If only weight_diff_update is set the learning process is slowed down (SGD). 