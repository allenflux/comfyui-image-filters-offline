# ComfyUI-Image-Filters · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-05.md)　·　[下一页](ports-07.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Upscale Hunyuan3Dv2 Latent By](#node-51) | `Hunyuan3Dv2LatentUpscaleBy` | 2 / 0 | `LATENT` |
| [Blur Mask (Fast)](#node-52) | `BlurMaskFast` | 3 / 0 | `MASK` |
| [Dilate/Erode Mask](#node-53) | `DilateErodeMask` | 3 / 0 | `MASK` |
| [Mask (Alpha) Clean](#node-54) | `MaskClean` | 5 / 0 | `MASK` |
| [Pack Video Mask](#node-55) | `PackVideoMask` | 4 / 0 | `MASK` |
| [CustomNoise](#node-56) | `CustomNoise` | 1 / 0 | `NOISE` |
| [Latent Stats](#node-57) | `LatentStats` | 1 / 0 | `STRING` · `FLOAT` |
| [Model Test](#node-58) | `ModelTest` | 2 / 0 | 执行终点 |
| [Print Sigmas](#node-59) | `PrintSigmas` | 1 / 0 | `SIGMAS` |
| [Show Sigmas](#node-60) | `ShowSigmas` | 1 / 0 | `SIGMAS` |

<a name="node-51"></a>

### Upscale Hunyuan3Dv2 Latent By

工作流标识 `Hunyuan3Dv2LatentUpscaleBy`　·　菜单 `Image-Filters/latent`

```mermaid
flowchart LR
    N["Upscale Hunyuan3Dv2 Latent By"]
    A["samples · LATENT<br/>scale_by · FLOAT"] -->|必填| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `samples` | `LATENT` | 潜空间样本 |
| 必填 | `scale_by` | `FLOAT` | 0.01 ～ 8.0 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-52"></a>

### Blur Mask (Fast)

工作流标识 `BlurMaskFast`　·　菜单 `Image-Filters/mask`

```mermaid
flowchart LR
    N["Blur Mask (Fast)"]
    A["masks · MASK<br/>radius_x · INT<br/>radius_y · INT"] -->|必填| N
    N -->|输出| Z["MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `masks` | `MASK` | 遮罩 |
| 必填 | `radius_x` | `INT` | 0 ～ 1023 |
| 必填 | `radius_y` | `INT` | 0 ～ 1023 |
| 输出 1 | `MASK` | `MASK` | 遮罩 |

<a name="node-53"></a>

### Dilate/Erode Mask

工作流标识 `DilateErodeMask`　·　菜单 `Image-Filters/mask`

```mermaid
flowchart LR
    N["Dilate/Erode Mask"]
    A["masks · MASK<br/>radius · INT<br/>shape · COMBO"] -->|必填| N
    N -->|输出| Z["MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `masks` | `MASK` | 遮罩 |
| 必填 | `radius` | `INT` | -1023 ～ 1023 |
| 必填 | `shape` | `COMBO` | 下拉选项 |
| 输出 1 | `MASK` | `MASK` | 遮罩 |

<a name="node-54"></a>

### Mask (Alpha) Clean

工作流标识 `MaskClean`　·　菜单 `Image-Filters/mask`

```mermaid
flowchart LR
    N["Mask (Alpha) Clean"]
    A["mask · MASK<br/>radius · INT<br/>fill_holes · INT<br/>white_threshold · FLOAT<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `radius` | `INT` | 1 ～ 64 |
| 必填 | `fill_holes` | `INT` | 0 ～ 16 |
| 必填 | `white_threshold` | `FLOAT` | 0.001 ～ 1.0 |
| 必填 | `extra_clip` | `FLOAT` | 0.001 ～ 1.0 |
| 输出 1 | `MASK` | `MASK` | 遮罩 |

<a name="node-55"></a>

### Pack Video Mask

工作流标识 `PackVideoMask`　·　菜单 `Image-Filters/mask`

```mermaid
flowchart LR
    N["Pack Video Mask"]
    A["mask · MASK<br/>blend_mode · COMBO<br/>causal · BOOLEAN<br/>stride · INT"] -->|必填| N
    N -->|输出| Z["MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `blend_mode` | `COMBO` | `max` / `min` / `average` |
| 必填 | `causal` | `BOOLEAN` | 布尔值 |
| 必填 | `stride` | `INT` | 整数 |
| 输出 1 | `MASK` | `MASK` | 遮罩 |

<a name="node-56"></a>

### CustomNoise

工作流标识 `CustomNoise`　·　菜单 `Image-Filters/sampling`

```mermaid
flowchart LR
    N["CustomNoise"]
    A["noise · LATENT"] -->|必填| N
    N -->|输出| Z["NOISE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `noise` | `LATENT` | 潜空间样本 |
| 输出 1 | `NOISE` | `NOISE` | — |

<a name="node-57"></a>

### Latent Stats

工作流标识 `LatentStats`　·　菜单 `Image-Filters/utils`

```mermaid
flowchart LR
    N["Latent Stats"]
    A["latent · LATENT"] -->|必填| N
    N -->|输出| Z["stats · STRING<br/>c0_mean · FLOAT<br/>c1_mean · FLOAT<br/>c2_mean · FLOAT<br/>另有 1 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 输出 1 | `stats` | `STRING` | 文本 |
| 输出 2 | `c0_mean` | `FLOAT` | 浮点数 |
| 输出 3 | `c1_mean` | `FLOAT` | 浮点数 |
| 输出 4 | `c2_mean` | `FLOAT` | 浮点数 |
| 输出 5 | `c3_mean` | `FLOAT` | 浮点数 |

可作为工作流执行终点。

<a name="node-58"></a>

### Model Test

工作流标识 `ModelTest`　·　菜单 `Image-Filters/utils`

```mermaid
flowchart LR
    N["Model Test"]
    A["model · MODEL<br/>code · STRING"] -->|必填| N
    N --> Z["执行终点"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `code` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-59"></a>

### Print Sigmas

工作流标识 `PrintSigmas`　·　菜单 `Image-Filters/utils`

```mermaid
flowchart LR
    N["Print Sigmas"]
    A["sigmas · SIGMAS"] -->|必填| N
    N -->|输出| Z["SIGMAS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 输出 1 | `SIGMAS` | `SIGMAS` | 噪声强度序列 |

可作为工作流执行终点。

<a name="node-60"></a>

### Show Sigmas

工作流标识 `ShowSigmas`　·　菜单 `Image-Filters/utils`

```mermaid
flowchart LR
    N["Show Sigmas"]
    A["sigmas · SIGMAS"] -->|必填| N
    N -->|输出| Z["SIGMAS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 输出 1 | `SIGMAS` | `SIGMAS` | 噪声强度序列 |

可作为工作流执行终点。

[返回节点索引](../README.md#catalog)　·　[上一页](ports-05.md)　·　[下一页](ports-07.md)
