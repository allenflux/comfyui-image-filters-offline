# Image Filters · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)　·　[下一页](ports-06.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `JitterImage`　·　菜单 `Image-Filters/image/jitter`

![Jitter Image · 接线图](art/node-041.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `jitter_scale` | `FLOAT` | 浮点数 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-42"></a>

### Un-Jitter Image

工作流标识 `UnJitterImage`　·　菜单 `Image-Filters/image/jitter`

![Un-Jitter Image · 接线图](art/node-042.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `jitter_scale` | `FLOAT` | 浮点数 |
| 必填 | `oflow_align` | `BOOLEAN` | 布尔值 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-43"></a>

### AdaIN (Latent)

工作流标识 `AdainLatent`　·　菜单 `Image-Filters/latent`

![AdaIN (Latent) · 接线图](art/node-043.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latents` | `LATENT` | 潜空间样本 |
| 必填 | `reference` | `LATENT` | 潜空间样本 |
| 必填 | `factor` | `FLOAT` | -10.0 ～ 10.0 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-44"></a>

### AdaIN Filter (Latent)

工作流标识 `AdainFilterLatent`　·　菜单 `Image-Filters/latent`

![AdaIN Filter (Latent) · 接线图](art/node-044.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latents` | `LATENT` | 潜空间样本 |
| 必填 | `reference` | `LATENT` | 潜空间样本 |
| 必填 | `filter_size` | `INT` | 1 ～ 128 |
| 必填 | `factor` | `FLOAT` | -10.0 ～ 10.0 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-45"></a>

### Batch Normalize (Latent)

工作流标识 `BatchNormalizeLatent`　·　菜单 `Image-Filters/latent`

![Batch Normalize (Latent) · 接线图](art/node-045.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latents` | `LATENT` | 潜空间样本 |
| 必填 | `factor` | `FLOAT` | -10.0 ～ 10.0 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-46"></a>

### Clamp Outliers

工作流标识 `ClampOutliers`　·　菜单 `Image-Filters/latent`

![Clamp Outliers · 接线图](art/node-046.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latents` | `LATENT` | 潜空间样本 |
| 必填 | `std_dev` | `FLOAT` | 0.1 ～ 100.0 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-47"></a>

### LatentNormalizeShuffle

工作流标识 `LatentNormalizeShuffle`　·　菜单 `Image-Filters/latent`

![LatentNormalizeShuffle · 接线图](art/node-047.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latents` | `LATENT` | 潜空间样本 |
| 必填 | `flatten` | `INT` | 0 ～ 16 |
| 必填 | `normalize` | `BOOLEAN` | 布尔值 |
| 必填 | `shuffle` | `BOOLEAN` | 布尔值 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-48"></a>

### Offset Latent Image

工作流标识 `OffsetLatentImage`　·　菜单 `Image-Filters/latent`

![Offset Latent Image · 接线图](art/node-048.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `width` | `INT` | 16 ～ 8192 |
| 必填 | `height` | `INT` | 16 ～ 8192 |
| 必填 | `batch_size` | `INT` | 1 ～ 4096 |
| 必填 | `offset_0` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `offset_1` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `offset_2` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `offset_3` | `FLOAT` | -10.0 ～ 10.0 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-49"></a>

### RandnLikeLatent

工作流标识 `RandnLikeLatent`　·　菜单 `Image-Filters/latent`

![RandnLikeLatent · 接线图](art/node-049.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latents` | `LATENT` | 潜空间样本 |
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-50"></a>

### Sharpen Filter (Latent)

工作流标识 `SharpenFilterLatent`　·　菜单 `Image-Filters/latent`

![Sharpen Filter (Latent) · 接线图](art/node-050.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latents` | `LATENT` | 潜空间样本 |
| 必填 | `filter_size` | `INT` | 1 ～ 128 |
| 必填 | `factor` | `FLOAT` | -100.0 ～ 100.0 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)　·　[下一页](ports-06.md)
