# Image Filters · Node reference

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Better Film Grain](#node-11) | `BetterFilmGrain` | 6 / 0 | `IMAGE` |
| [Bilateral Filter Image](#node-12) | `BilateralFilterImage` | 4 / 0 | `IMAGE` |
| [Blur Image (Fast)](#node-13) | `BlurImageFast` | 3 / 0 | `IMAGE` |
| [Clamp Image](#node-14) | `ClampImage` | 3 / 0 | `IMAGE` |
| [Color Match Image](#node-15) | `ColorMatchImage` | 5 / 0 | `IMAGE` |
| [Convert Normals](#node-16) | `ConvertNormals` | 6 / 1 | `IMAGE` |
| [Depth To Normals](#node-17) | `DepthToNormals` | 3 / 0 | `IMAGE` |
| [Difference Checker](#node-18) | `DifferenceChecker` | 4 / 0 | `IMAGE` |
| [Enhance Detail](#node-19) | `EnhanceDetail` | 5 / 0 | `IMAGE` |
| [Exposure Adjust](#node-20) | `ExposureAdjust` | 6 / 0 | `IMAGE` |

<a name="node-11"></a>

### Better Film Grain

Workflow ID `BetterFilmGrain` · Menu `Image-Filters/image`

![Better Film Grain · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `scale` | `FLOAT` | 0.25 to 2.0 |
| Required | `strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `saturation` | `FLOAT` | 0.0 to 2.0 |
| Required | `toe` | `FLOAT` | -0.2 to 0.5 |
| Required | `seed` | `INT` | Integer |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-12"></a>

### Bilateral Filter Image

Workflow ID `BilateralFilterImage` · Menu `Image-Filters/image`

![Bilateral Filter Image · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `size` | `INT` | 1 to 64 |
| Required | `sigma_color` | `FLOAT` | 0.01 to 1000.0 |
| Required | `sigma_space` | `FLOAT` | 0.01 to 1000.0 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-13"></a>

### Blur Image (Fast)

Workflow ID `BlurImageFast` · Menu `Image-Filters/image`

![Blur Image (Fast) · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `radius_x` | `INT` | 0 to 1023 |
| Required | `radius_y` | `INT` | 0 to 1023 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-14"></a>

### Clamp Image

Workflow ID `ClampImage` · Menu `Image-Filters/image`

![Clamp Image · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `blackpoint` | `FLOAT` | 0.0 to 1.0 |
| Required | `whitepoint` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-15"></a>

### Color Match Image

Workflow ID `ColorMatchImage` · Menu `Image-Filters/image`

![Color Match Image · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `reference` | `IMAGE` | Image batch |
| Required | `blur_type` | `COMBO` | Dropdown |
| Required | `blur_size` | `INT` | 0 to 1023 |
| Required | `factor` | `FLOAT` | -10.0 to 10.0 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-16"></a>

### Convert Normals

Workflow ID `ConvertNormals` · Menu `Image-Filters/image`

![Convert Normals · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `normals` | `IMAGE` | Image batch |
| Required | `input_mode` | `COMBO` | Dropdown |
| Required | `output_mode` | `COMBO` | Dropdown |
| Required | `scale_XY` | `FLOAT` | 0 to 100 |
| Required | `normalize` | `BOOLEAN` | Boolean |
| Required | `fix_black` | `BOOLEAN` | Boolean |
| Optional | `optional_fill` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-17"></a>

### Depth To Normals

Workflow ID `DepthToNormals` · Menu `Image-Filters/image`

![Depth To Normals · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `depth` | `IMAGE` | Image batch |
| Required | `scale` | `FLOAT` | 0.001 to 1000 |
| Required | `output_mode` | `COMBO` | Dropdown |
| Output 1 | `normals` | `IMAGE` | Image batch |

<a name="node-18"></a>

### Difference Checker

Workflow ID `DifferenceChecker` · Menu `Image-Filters/image`

![Difference Checker · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images1` | `IMAGE` | Image batch |
| Required | `images2` | `IMAGE` | Image batch |
| Required | `multiplier` | `FLOAT` | 0.01 to 1000.0 |
| Required | `print_MAE` | `BOOLEAN` | Boolean |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

This node can serve as a workflow output.

<a name="node-19"></a>

### Enhance Detail

Workflow ID `EnhanceDetail` · Menu `Image-Filters/image`

![Enhance Detail · wiring diagram](../docs-cn/art/node-019.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `filter_radius` | `INT` | 1 to 64 |
| Required | `sigma` | `FLOAT` | 0.01 to 100.0 |
| Required | `denoise` | `FLOAT` | 0.0 to 10.0 |
| Required | `detail_mult` | `FLOAT` | Float |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-20"></a>

### Exposure Adjust

Workflow ID `ExposureAdjust` · Menu `Image-Filters/image`

![Exposure Adjust · wiring diagram](../docs-cn/art/node-020.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `stops` | `FLOAT` | -100 to 100 |
| Required | `input_mode` | `COMBO` | Dropdown |
| Required | `output_mode` | `COMBO` | Dropdown |
| Required | `tonemap` | `COMBO` | Dropdown |
| Required | `tonemap_scale` | `FLOAT` | 0.1 to 10 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)
