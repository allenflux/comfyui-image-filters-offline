# Image Filters · Node reference

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Frequency Combine](#node-21) | `FrequencyCombine` | 4 / 0 | `IMAGE` |
| [Frequency Separate](#node-22) | `FrequencySeparate` | 4 / 0 | `IMAGE` |
| [Game Of Life](#node-23) | `GameOfLife` | 6 / 1 | `IMAGE` · `MASK` |
| [Guided Filter Image](#node-24) | `GuidedFilterImage` | 4 / 0 | `IMAGE` |
| [Image Constant Color (HSV)](#node-25) | `ImageConstantHSV` | 6 / 0 | `IMAGE` |
| [Image Constant Color (RGB)](#node-26) | `ImageConstant` | 6 / 0 | `IMAGE` |
| [Image Matting](#node-27) | `ImageMatting` | 7 / 0 | `MASK` · `IMAGE` |
| [Keyer](#node-28) | `Keyer` | 6 / 0 | `IMAGE` · `MASK` |
| [Median Filter Image](#node-29) | `MedianFilterImage` | 2 / 0 | `IMAGE` |
| [Normal Map (Simple)](#node-30) | `NormalMapSimple` | 2 / 0 | `IMAGE` |

<a name="node-21"></a>

### Frequency Combine

Workflow ID `FrequencyCombine` · Menu `Image-Filters/image`

![Frequency Combine · wiring diagram](../docs-cn/art/node-021.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `high_frequency` | `IMAGE` | Image batch |
| Required | `low_frequency` | `IMAGE` | Image batch |
| Required | `mode` | `COMBO` | `subtract` / `divide` |
| Required | `eps` | `FLOAT` | 0.01 to 0.99 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-22"></a>

### Frequency Separate

Workflow ID `FrequencySeparate` · Menu `Image-Filters/image`

![Frequency Separate · wiring diagram](../docs-cn/art/node-022.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `original` | `IMAGE` | Image batch |
| Required | `low_frequency` | `IMAGE` | Image batch |
| Required | `mode` | `COMBO` | `subtract` / `divide` |
| Required | `eps` | `FLOAT` | 0.01 to 0.99 |
| Output 1 | `high_frequency` | `IMAGE` | Image batch |

<a name="node-23"></a>

### Game Of Life

Workflow ID `GameOfLife` · Menu `Image-Filters/image`

![Game Of Life · wiring diagram](../docs-cn/art/node-023.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `width` | `INT` | 8 to 1024 |
| Required | `height` | `INT` | 8 to 1024 |
| Required | `cell_size` | `INT` | 8 to 1024 |
| Required | `seed` | `INT` | Integer |
| Required | `threshold` | `FLOAT` | 0.0 to 1.0 |
| Required | `steps` | `INT` | 1 to 999999 |
| Optional | `optional_start` | `MASK` | Mask |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `mask` | `MASK` | Mask |
| Output 3 | `off` | `MASK` | Mask |
| Output 4 | `on` | `MASK` | Mask |

<a name="node-24"></a>

### Guided Filter Image

Workflow ID `GuidedFilterImage` · Menu `Image-Filters/image`

![Guided Filter Image · wiring diagram](../docs-cn/art/node-024.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `guide` | `IMAGE` | Image batch |
| Required | `size` | `INT` | 0 to 1023 |
| Required | `sigma` | `FLOAT` | 0.01 to 100.0 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-25"></a>

### Image Constant Color (HSV)

Workflow ID `ImageConstantHSV` · Menu `Image-Filters/image`

![Image Constant Color (HSV) · wiring diagram](../docs-cn/art/node-025.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `width` | `INT` | 1 to 8192 |
| Required | `height` | `INT` | 1 to 8192 |
| Required | `batch_size` | `INT` | 1 to 4096 |
| Required | `hue` | `FLOAT` | 0.0 to 1.0 |
| Required | `saturation` | `FLOAT` | 0.0 to 1.0 |
| Required | `value` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-26"></a>

### Image Constant Color (RGB)

Workflow ID `ImageConstant` · Menu `Image-Filters/image`

![Image Constant Color (RGB) · wiring diagram](../docs-cn/art/node-026.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `width` | `INT` | 1 to 8192 |
| Required | `height` | `INT` | 1 to 8192 |
| Required | `batch_size` | `INT` | 1 to 4096 |
| Required | `red` | `FLOAT` | 0.0 to 1.0 |
| Required | `green` | `FLOAT` | 0.0 to 1.0 |
| Required | `blue` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-27"></a>

### Image Matting

Workflow ID `ImageMatting` · Menu `Image-Filters/image`

![Image Matting · wiring diagram](../docs-cn/art/node-027.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `trimap` | `MASK` | Mask |
| Required | `preblur` | `INT` | 0 to 256 |
| Required | `blackpoint` | `FLOAT` | 0.0 to 0.99 |
| Required | `whitepoint` | `FLOAT` | 0.01 to 1.0 |
| Required | `max_iterations` | `INT` | 10 to 10000 |
| Required | `estimate_fg` | `BOOLEAN` | Boolean |
| Output 1 | `matte` | `MASK` | Mask |
| Output 2 | `fg` | `IMAGE` | Image batch |
| Output 3 | `bg` | `IMAGE` | Image batch |

<a name="node-28"></a>

### Keyer

Workflow ID `Keyer` · Menu `Image-Filters/image`

![Keyer · wiring diagram](../docs-cn/art/node-028.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `operation` | `COMBO` | Dropdown |
| Required | `low` | `FLOAT` | Float |
| Required | `high` | `FLOAT` | Float |
| Required | `gamma` | `FLOAT` | Float |
| Required | `premult` | `BOOLEAN` | Boolean |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `alpha` | `IMAGE` | Image batch |
| Output 3 | `mask` | `MASK` | Mask |

<a name="node-29"></a>

### Median Filter Image

Workflow ID `MedianFilterImage` · Menu `Image-Filters/image`

![Median Filter Image · wiring diagram](../docs-cn/art/node-029.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `size` | `INT` | 1 to 1023 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-30"></a>

### Normal Map (Simple)

Workflow ID `NormalMapSimple` · Menu `Image-Filters/image`

![Normal Map (Simple) · wiring diagram](../docs-cn/art/node-030.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `scale_XY` | `FLOAT` | 0 to 100 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)
