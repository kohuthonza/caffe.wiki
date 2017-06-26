<h2>Signum</h2>
<h3>Usage</h3>

    layer {
      name: "name"
      type: "Signum"
      bottom: "bottom"
      top: "top"
    }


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
         update_weight_diff: bool
         scale_weight_diff: bool  
      }
    }
