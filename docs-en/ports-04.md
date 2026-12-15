# Image Filters · Node reference

[Node index](nodes.md) · [Previous](ports-03.md) · [Next](ports-05.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Poisson Noise Image](#node-31) | `PoissonNoise` | 7 / 0 | `IMAGE` |
| [Relight (Simple)](#node-32) | `RelightSimple` | 6 / 0 | `IMAGE` |
| [Remap Range](#node-33) | `RemapRange` | 3 / 0 | `IMAGE` |
| [Restore Detail](#node-34) | `RestoreDetail` | 6 / 0 | `IMAGE` |
| [Shuffle Channels](#node-35) | `ShuffleChannels` | 5 / 0 | `IMAGE` |
| [Tonemap](#node-36) | `Tonemap` | 4 / 0 | `IMAGE` |
| [UnTonemap](#node-37) | `UnTonemap` | 4 / 0 | `IMAGE` |
| [Extract N Frames](#node-38) | `ExtractNFrames` | 1 / 2 | `LIST` · `IMAGE` · `MASK` |
| [Merge Frames By Index](#node-39) | `MergeFramesByIndex` | 3 / 2 | `IMAGE` · `MASK` |
| [Batch Average Un-Jittered](#node-40) | `BatchAverageUnJittered` | 2 / 0 | `IMAGE` |

<a name="node-31"></a>

### Poisson Noise Image

Workflow ID `PoissonNoise` · Menu `Image-Filters/image`

![Poisson Noise Image · wiring diagram](../docs-cn/art/node-031.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `gain` | `FLOAT` | 0.001 to 1000000 |
| Required | `gain_r` | `FLOAT` | 0 to 1000000 |
| Required | `gain_g` | `FLOAT` | 0 to 1000000 |
| Required | `gain_b` | `FLOAT` | 0 to 1000000 |
| Required | `clamp` | `BOOLEAN` | Boolean |
| Required | `seed` | `INT` | Integer |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-32"></a>

### Relight (Simple)

Workflow ID `RelightSimple` · Menu `Image-Filters/image`

![Relight (Simple) · wiring diagram](../docs-cn/art/node-032.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `normals` | `IMAGE` | Image batch |
| Required | `x` | `FLOAT` | -1.0 to 1.0 |
| Required | `y` | `FLOAT` | -1.0 to 1.0 |
| Required | `z` | `FLOAT` | -1.0 to 1.0 |
| Required | `brightness` | `FLOAT` | 0.0 to 100 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-33"></a>

### Remap Range

Workflow ID `RemapRange` · Menu `Image-Filters/image`

![Remap Range · wiring diagram](../docs-cn/art/node-033.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `blackpoint` | `FLOAT` | 0.0 to 1.0 |
| Required | `whitepoint` | `FLOAT` | 0.01 to 1.0 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-34"></a>

### Restore Detail

Workflow ID `RestoreDetail` · Menu `Image-Filters/image`

![Restore Detail · wiring diagram](../docs-cn/art/node-034.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `detail` | `IMAGE` | Image batch |
| Required | `mode` | `COMBO` | `add` / `multiply` |
| Required | `blur_type` | `COMBO` | Dropdown |
| Required | `blur_size` | `INT` | 1 to 1023 |
| Required | `factor` | `FLOAT` | -10.0 to 10.0 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-35"></a>

### Shuffle Channels

Workflow ID `ShuffleChannels` · Menu `Image-Filters/image`

![Shuffle Channels · wiring diagram](../docs-cn/art/node-035.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `red` | `COMBO` | Dropdown |
| Required | `green` | `COMBO` | Dropdown |
| Required | `blue` | `COMBO` | Dropdown |
| Required | `alpha` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-36"></a>

### Tonemap

Workflow ID `Tonemap` · Menu `Image-Filters/image`

![Tonemap · wiring diagram](../docs-cn/art/node-036.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `input_mode` | `COMBO` | Dropdown |
| Required | `output_mode` | `COMBO` | Dropdown |
| Required | `tonemap_scale` | `FLOAT` | 0.1 to 10 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-37"></a>

### UnTonemap

Workflow ID `UnTonemap` · Menu `Image-Filters/image`

![UnTonemap · wiring diagram](../docs-cn/art/node-037.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `input_mode` | `COMBO` | Dropdown |
| Required | `output_mode` | `COMBO` | Dropdown |
| Required | `tonemap_scale` | `FLOAT` | 0.1 to 10 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-38"></a>

### Extract N Frames

Workflow ID `ExtractNFrames` · Menu `Image-Filters/image/frames`

![Extract N Frames · wiring diagram](../docs-cn/art/node-038.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `frames` | `INT` | Integer |
| Optional | `images` | `IMAGE` | Image batch |
| Optional | `masks` | `MASK` | Mask |
| Output 1 | `index_list` | `LIST` | — |
| Output 2 | `images` | `IMAGE` | Image batch |
| Output 3 | `masks` | `MASK` | Mask |

<a name="node-39"></a>

### Merge Frames By Index

Workflow ID `MergeFramesByIndex` · Menu `Image-Filters/image/frames`

![Merge Frames By Index · wiring diagram](../docs-cn/art/node-039.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `index_list` | `LIST` | — |
| Required | `orig_images` | `IMAGE` | Image batch |
| Required | `images` | `IMAGE` | Image batch |
| Optional | `orig_masks` | `MASK` | Mask |
| Optional | `masks` | `MASK` | Mask |
| Output 1 | `images` | `IMAGE` | Image batch |
| Output 2 | `masks` | `MASK` | Mask |

<a name="node-40"></a>

### Batch Average Un-Jittered

Workflow ID `BatchAverageUnJittered` · Menu `Image-Filters/image/jitter`

![Batch Average Un-Jittered · wiring diagram](../docs-cn/art/node-040.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `operation` | `COMBO` | `mean` / `median` |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Previous](ports-03.md) · [Next](ports-05.md)
