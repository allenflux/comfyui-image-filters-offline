# Image Filters · Node reference

[Node index](nodes.md) · [Previous](ports-04.md) · [Next](ports-06.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Jitter Image](#node-41) | `JitterImage` | 2 / 0 | `IMAGE` |
| [Un-Jitter Image](#node-42) | `UnJitterImage` | 3 / 0 | `IMAGE` |
| [AdaIN (Latent)](#node-43) | `AdainLatent` | 3 / 0 | `LATENT` |
| [AdaIN Filter (Latent)](#node-44) | `AdainFilterLatent` | 4 / 0 | `LATENT` |
| [Batch Normalize (Latent)](#node-45) | `BatchNormalizeLatent` | 2 / 0 | `LATENT` |
| [Clamp Outliers](#node-46) | `ClampOutliers` | 2 / 0 | `LATENT` |
| [LatentNormalizeShuffle](#node-47) | `LatentNormalizeShuffle` | 4 / 0 | `LATENT` |
| [Offset Latent Image](#node-48) | `OffsetLatentImage` | 7 / 0 | `LATENT` |
| [RandnLikeLatent](#node-49) | `RandnLikeLatent` | 2 / 0 | `LATENT` |
| [Sharpen Filter (Latent)](#node-50) | `SharpenFilterLatent` | 3 / 0 | `LATENT` |

<a name="node-41"></a>

### Jitter Image

Workflow ID `JitterImage` · Menu `Image-Filters/image/jitter`

![Jitter Image · wiring diagram](../docs-cn/art/node-041.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `jitter_scale` | `FLOAT` | Float |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-42"></a>

### Un-Jitter Image

Workflow ID `UnJitterImage` · Menu `Image-Filters/image/jitter`

![Un-Jitter Image · wiring diagram](../docs-cn/art/node-042.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `jitter_scale` | `FLOAT` | Float |
| Required | `oflow_align` | `BOOLEAN` | Boolean |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-43"></a>

### AdaIN (Latent)

Workflow ID `AdainLatent` · Menu `Image-Filters/latent`

![AdaIN (Latent) · wiring diagram](../docs-cn/art/node-043.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latents` | `LATENT` | Latent samples |
| Required | `reference` | `LATENT` | Latent samples |
| Required | `factor` | `FLOAT` | -10.0 to 10.0 |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-44"></a>

### AdaIN Filter (Latent)

Workflow ID `AdainFilterLatent` · Menu `Image-Filters/latent`

![AdaIN Filter (Latent) · wiring diagram](../docs-cn/art/node-044.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latents` | `LATENT` | Latent samples |
| Required | `reference` | `LATENT` | Latent samples |
| Required | `filter_size` | `INT` | 1 to 128 |
| Required | `factor` | `FLOAT` | -10.0 to 10.0 |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-45"></a>

### Batch Normalize (Latent)

Workflow ID `BatchNormalizeLatent` · Menu `Image-Filters/latent`

![Batch Normalize (Latent) · wiring diagram](../docs-cn/art/node-045.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latents` | `LATENT` | Latent samples |
| Required | `factor` | `FLOAT` | -10.0 to 10.0 |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-46"></a>

### Clamp Outliers

Workflow ID `ClampOutliers` · Menu `Image-Filters/latent`

![Clamp Outliers · wiring diagram](../docs-cn/art/node-046.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latents` | `LATENT` | Latent samples |
| Required | `std_dev` | `FLOAT` | 0.1 to 100.0 |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-47"></a>

### LatentNormalizeShuffle

Workflow ID `LatentNormalizeShuffle` · Menu `Image-Filters/latent`

![LatentNormalizeShuffle · wiring diagram](../docs-cn/art/node-047.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latents` | `LATENT` | Latent samples |
| Required | `flatten` | `INT` | 0 to 16 |
| Required | `normalize` | `BOOLEAN` | Boolean |
| Required | `shuffle` | `BOOLEAN` | Boolean |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-48"></a>

### Offset Latent Image

Workflow ID `OffsetLatentImage` · Menu `Image-Filters/latent`

![Offset Latent Image · wiring diagram](../docs-cn/art/node-048.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `width` | `INT` | 16 to 8192 |
| Required | `height` | `INT` | 16 to 8192 |
| Required | `batch_size` | `INT` | 1 to 4096 |
| Required | `offset_0` | `FLOAT` | -10.0 to 10.0 |
| Required | `offset_1` | `FLOAT` | -10.0 to 10.0 |
| Required | `offset_2` | `FLOAT` | -10.0 to 10.0 |
| Required | `offset_3` | `FLOAT` | -10.0 to 10.0 |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-49"></a>

### RandnLikeLatent

Workflow ID `RandnLikeLatent` · Menu `Image-Filters/latent`

![RandnLikeLatent · wiring diagram](../docs-cn/art/node-049.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latents` | `LATENT` | Latent samples |
| Required | `seed` | `INT` | Integer |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-50"></a>

### Sharpen Filter (Latent)

Workflow ID `SharpenFilterLatent` · Menu `Image-Filters/latent`

![Sharpen Filter (Latent) · wiring diagram](../docs-cn/art/node-050.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latents` | `LATENT` | Latent samples |
| Required | `filter_size` | `INT` | 1 to 128 |
| Required | `factor` | `FLOAT` | -100.0 to 100.0 |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

[Node index](nodes.md) · [Previous](ports-04.md) · [Next](ports-06.md)
