# Image Filters · Node reference

[Node index](nodes.md) · [Previous](ports-05.md) · [Next](ports-07.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Upscale Hunyuan3Dv2 Latent By](#node-51) | `Hunyuan3Dv2LatentUpscaleBy` | 2 / 0 | `LATENT` |
| [Blur Mask (Fast)](#node-52) | `BlurMaskFast` | 3 / 0 | `MASK` |
| [Dilate/Erode Mask](#node-53) | `DilateErodeMask` | 3 / 0 | `MASK` |
| [Mask (Alpha) Clean](#node-54) | `MaskClean` | 5 / 0 | `MASK` |
| [Pack Video Mask](#node-55) | `PackVideoMask` | 4 / 0 | `MASK` |
| [CustomNoise](#node-56) | `CustomNoise` | 1 / 0 | `NOISE` |
| [Latent Stats](#node-57) | `LatentStats` | 1 / 0 | `STRING` · `FLOAT` |
| [Model Test](#node-58) | `ModelTest` | 2 / 0 | Output node |
| [Print Sigmas](#node-59) | `PrintSigmas` | 1 / 0 | `SIGMAS` |
| [Show Sigmas](#node-60) | `ShowSigmas` | 1 / 0 | `SIGMAS` |

<a name="node-51"></a>

### Upscale Hunyuan3Dv2 Latent By

Workflow ID `Hunyuan3Dv2LatentUpscaleBy` · Menu `Image-Filters/latent`

![Upscale Hunyuan3Dv2 Latent By · wiring diagram](../docs-cn/art/node-051.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `samples` | `LATENT` | Latent samples |
| Required | `scale_by` | `FLOAT` | 0.01 to 8.0 |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-52"></a>

### Blur Mask (Fast)

Workflow ID `BlurMaskFast` · Menu `Image-Filters/mask`

![Blur Mask (Fast) · wiring diagram](../docs-cn/art/node-052.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `masks` | `MASK` | Mask |
| Required | `radius_x` | `INT` | 0 to 1023 |
| Required | `radius_y` | `INT` | 0 to 1023 |
| Output 1 | `MASK` | `MASK` | Mask |

<a name="node-53"></a>

### Dilate/Erode Mask

Workflow ID `DilateErodeMask` · Menu `Image-Filters/mask`

![Dilate/Erode Mask · wiring diagram](../docs-cn/art/node-053.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `masks` | `MASK` | Mask |
| Required | `radius` | `INT` | -1023 to 1023 |
| Required | `shape` | `COMBO` | Dropdown |
| Output 1 | `MASK` | `MASK` | Mask |

<a name="node-54"></a>

### Mask (Alpha) Clean

Workflow ID `MaskClean` · Menu `Image-Filters/mask`

![Mask (Alpha) Clean · wiring diagram](../docs-cn/art/node-054.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask` | `MASK` | Mask |
| Required | `radius` | `INT` | 1 to 64 |
| Required | `fill_holes` | `INT` | 0 to 16 |
| Required | `white_threshold` | `FLOAT` | 0.001 to 1.0 |
| Required | `extra_clip` | `FLOAT` | 0.001 to 1.0 |
| Output 1 | `MASK` | `MASK` | Mask |

<a name="node-55"></a>

### Pack Video Mask

Workflow ID `PackVideoMask` · Menu `Image-Filters/mask`

![Pack Video Mask · wiring diagram](../docs-cn/art/node-055.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask` | `MASK` | Mask |
| Required | `blend_mode` | `COMBO` | `max` / `min` / `average` |
| Required | `causal` | `BOOLEAN` | Boolean |
| Required | `stride` | `INT` | Integer |
| Output 1 | `MASK` | `MASK` | Mask |

<a name="node-56"></a>

### CustomNoise

Workflow ID `CustomNoise` · Menu `Image-Filters/sampling`

![CustomNoise · wiring diagram](../docs-cn/art/node-056.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `noise` | `LATENT` | Latent samples |
| Output 1 | `NOISE` | `NOISE` | — |

<a name="node-57"></a>

### Latent Stats

Workflow ID `LatentStats` · Menu `Image-Filters/utils`

![Latent Stats · wiring diagram](../docs-cn/art/node-057.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Output 1 | `stats` | `STRING` | Text |
| Output 2 | `c0_mean` | `FLOAT` | Float |
| Output 3 | `c1_mean` | `FLOAT` | Float |
| Output 4 | `c2_mean` | `FLOAT` | Float |
| Output 5 | `c3_mean` | `FLOAT` | Float |

This node can serve as a workflow output.

<a name="node-58"></a>

### Model Test

Workflow ID `ModelTest` · Menu `Image-Filters/utils`

![Model Test · wiring diagram](../docs-cn/art/node-058.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `code` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-59"></a>

### Print Sigmas

Workflow ID `PrintSigmas` · Menu `Image-Filters/utils`

![Print Sigmas · wiring diagram](../docs-cn/art/node-059.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Output 1 | `SIGMAS` | `SIGMAS` | Sigma schedule |

This node can serve as a workflow output.

<a name="node-60"></a>

### Show Sigmas

Workflow ID `ShowSigmas` · Menu `Image-Filters/utils`

![Show Sigmas · wiring diagram](../docs-cn/art/node-060.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Output 1 | `SIGMAS` | `SIGMAS` | Sigma schedule |

This node can serve as a workflow output.

[Node index](nodes.md) · [Previous](ports-05.md) · [Next](ports-07.md)
