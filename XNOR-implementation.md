<h2>Signum</h2>
Computes signum(x).
<h3>Usage</h3>

* Cannot be used inplace (input is needed for backward pass)
<p></p>

    layer {
      name: "name"
      type: "Signum"
      bottom: "bottom"
      top: "top"
    }

<h3>Forward</h3>

* Producce output of the same shape as input
* Values of output are computed as signum of input values (zero is -1)

<h3>Backward</h3>

* If value of input is in range (-1, 1) the gradient is passed otherwise the gradient is multiplied by zero

<h3>Implementation</h3>

CPU: signum_layer.cpp<br>
GPU: signum_layer.cu<br>


<h2>Binary convolution</h2>

<h3>Usage</h3>

    layer {
      name: "name"
      type: "BinaryConvolution"
      bottom: "bottom"
      top: "top"
      param { lr_mult: val decay_mult: val}
      param { lr_mult: val decay_mult: val}
      convolution_param {
          bias_term: bool
          kernel_size: val
          num_output: val
          stride: val
          pad: val
          group: val
          weight_filler {
              type: "type"
              std: val
          }
          bias_filler {
              type: "type"
              value: val
          }
      }
      binary_convolution_param {
         update_weight_diff: bool (default: true)
         scale_weight_diff: bool (default: true)
      }
    }

* If scale_weight_diff is true and update_weight_diff is false it is the same as if both these parameters were set to false (weights' gradients can only be scaled after they were updated).

<h3>Forward</h3>

* Same as caffe convolution but binary weights are computed and passed to convolution instead of the original weights.
* Binary weights are computed as signum of the original weights (zero is -1).
* Output of binary convolution is multiplied by kernel alfas, each channel is multiplied by it's kernel alfa (one kernel creates one channel of output).
* Kernel alfa is computed as mean of absolute values of kernel's weights .
  

<h3>Backward</h3>

* Same as forward (gradients are computed with binary weights)
* Before backward pass is computed gradients are multiplied by kernel alfas
* Weights' gradients are computed with original gradients (not with gradients multiplied by kernel alfas) 
* Weights' gradients can be updated and scaled
* Update of weights' gradients: if the original weight is in range (-1, 1) the gradient is multiplied by sum of weight's kernel alfa  and 1/number of kernel weights otherwise it's multiplied just by 1/number of kernel weights 
* Scale of weights' gradients: gradients are multiplied by number of kernel weights

<h3>Implementation</h3>

CPU: binary_conv_layer.cpp<br>
GPU: cudnn_binary_conv_layer.cpp, cudnn_binary_conv_layer.cu<br>

* GPU implementation works only with cuDNN, if cuDNN isn't avalible and GPU mode is set, the CPU implementation is used.
