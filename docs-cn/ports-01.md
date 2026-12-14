# ComfyUI-Image-Filters · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [ConditioningSubtract](#node-1) | `ConditioningSubtract` | 3 / 0 | `CONDITIONING` |
| [Inpaint Condition Apply](#node-2) | `InpaintConditionApply` | 4 / 1 | `CONDITIONING` · `LATENT` |
| [Inpaint Condition Encode](#node-3) | `InpaintConditionEncode` | 3 / 0 | `INPAINT_CONDITION` |
| [IP2P Conditioning Advanced](#node-4) | `InstructPixToPixConditioningAdvanced` | 6 / 0 | `CONDITIONING` · `LATENT` |
| [AdaIN (Image)](#node-5) | `AdainImage` | 3 / 0 | `IMAGE` |
| [Alpha Clean (DEPRECATED, use MaskClean)](#node-6) | `AlphaClean` | 5 / 0 | `IMAGE` |
| [Alpha Matte (DEPRECATED, use ImageMatting)](#node-7) | `AlphaMatte` | 7 / 0 | `IMAGE` |
| [Batch Align (RAFT)](#node-8) | `BatchAlign` | 4 / 0 | `IMAGE` |
| [Batch Average Image](#node-9) | `BatchAverageImage` | 2 / 0 | `IMAGE` |
| [Batch Normalize (Image)](#node-10) | `BatchNormalizeImage` | 2 / 0 | `IMAGE` |

<a name="node-1"></a>

### ConditioningSubtract

工作流标识 `ConditioningSubtract`　·　菜单 `Image-Filters/conditioning`

```mermaid
flowchart LR
    N["ConditioningSubtract"]
    A["cond_orig · CONDITIONING<br/>cond_subtract · CONDITIONING<br/>subtract_strength · FLOAT"] -->|必填| N
    N -->|输出| Z["CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `cond_orig` | `CONDITIONING` | 条件数据 |
| 必填 | `cond_subtract` | `CONDITIONING` | 条件数据 |
| 必填 | `subtract_strength` | `FLOAT` | 浮点数 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

<a name="node-2"></a>

### Inpaint Condition Apply

工作流标识 `InpaintConditionApply`　·　菜单 `Image-Filters/conditioning`

```mermaid
flowchart LR
    N["Inpaint Condition Apply"]
    A["positive · CONDITIONING<br/>negative · CONDITIONING<br/>inpaint_condition · INPAINT_CONDITION<br/>noise_mask · BOOLEAN"] -->|必填| N
    B["latents_optional · LATENT"] -->|可选| N
    N -->|输出| Z["positive · CONDITIONING<br/>negative · CONDITIONING<br/>latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `inpaint_condition` | `INPAINT_CONDITION` | — |
| 必填 | `noise_mask` | `BOOLEAN` | 布尔值 |
| 可选 | `latents_optional` | `LATENT` | 潜空间样本 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 3 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-3"></a>

### Inpaint Condition Encode

工作流标识 `InpaintConditionEncode`　·　菜单 `Image-Filters/conditioning`

```mermaid
flowchart LR
    N["Inpaint Condition Encode"]
    A["vae · VAE<br/>pixels · IMAGE<br/>mask · MASK"] -->|必填| N
    N -->|输出| Z["inpaint_condition · INPAINT_CONDITION"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `pixels` | `IMAGE` | 图像批次 |
| 必填 | `mask` | `MASK` | 遮罩 |
| 输出 1 | `inpaint_condition` | `INPAINT_CONDITION` | — |

<a name="node-4"></a>

### IP2P Conditioning Advanced

工作流标识 `InstructPixToPixConditioningAdvanced`　·　菜单 `Image-Filters/conditioning`

```mermaid
flowchart LR
    N["IP2P Conditioning Advanced"]
    A["positive · CONDITIONING<br/>negative · CONDITIONING<br/>new · LATENT<br/>new_scale · FLOAT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["cond1 · CONDITIONING<br/>cond2 · CONDITIONING<br/>negative · CONDITIONING<br/>latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `new` | `LATENT` | 潜空间样本 |
| 必填 | `new_scale` | `FLOAT` | 0.01 ～ 100.0 |
| 必填 | `original` | `LATENT` | 潜空间样本 |
| 必填 | `original_scale` | `FLOAT` | 0.01 ～ 100.0 |
| 输出 1 | `cond1` | `CONDITIONING` | 条件数据 |
| 输出 2 | `cond2` | `CONDITIONING` | 条件数据 |
| 输出 3 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 4 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-5"></a>

### AdaIN (Image)

工作流标识 `AdainImage`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["AdaIN (Image)"]
    A["images · IMAGE<br/>reference · IMAGE<br/>factor · FLOAT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `reference` | `IMAGE` | 图像批次 |
| 必填 | `factor` | `FLOAT` | -10.0 ～ 10.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-6"></a>

### Alpha Clean (DEPRECATED, use MaskClean)

工作流标识 `AlphaClean`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["Alpha Clean (DEPRECATED  use MaskClean)"]
    A["images · IMAGE<br/>radius · INT<br/>fill_holes · INT<br/>white_threshold · FLOAT<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `radius` | `INT` | 1 ～ 64 |
| 必填 | `fill_holes` | `INT` | 0 ～ 16 |
| 必填 | `white_threshold` | `FLOAT` | 0.01 ～ 1.0 |
| 必填 | `extra_clip` | `FLOAT` | 0.01 ～ 1.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-7"></a>

### Alpha Matte (DEPRECATED, use ImageMatting)

工作流标识 `AlphaMatte`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["Alpha Matte (DEPRECATED  use ImageMatting)"]
    A["images · IMAGE<br/>alpha_trimap · IMAGE<br/>preblur · INT<br/>blackpoint · FLOAT<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["alpha · IMAGE<br/>fg · IMAGE<br/>bg · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `alpha_trimap` | `IMAGE` | 图像批次 |
| 必填 | `preblur` | `INT` | 0 ～ 256 |
| 必填 | `blackpoint` | `FLOAT` | 0.0 ～ 0.99 |
| 必填 | `whitepoint` | `FLOAT` | 0.01 ～ 1.0 |
| 必填 | `max_iterations` | `INT` | 100 ～ 10000 |
| 必填 | `estimate_fg` | `COMBO` | 下拉选项 |
| 输出 1 | `alpha` | `IMAGE` | 图像批次 |
| 输出 2 | `fg` | `IMAGE` | 图像批次 |
| 输出 3 | `bg` | `IMAGE` | 图像批次 |

<a name="node-8"></a>

### Batch Align (RAFT)

工作流标识 `BatchAlign`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["Batch Align (RAFT)"]
    A["images · IMAGE<br/>ref_frame · INT<br/>direction · COMBO<br/>blur · INT"] -->|必填| N
    N -->|输出| Z["aligned · IMAGE<br/>flow · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `ref_frame` | `INT` | 整数 |
| 必填 | `direction` | `COMBO` | `forward` / `backward` |
| 必填 | `blur` | `INT` | 整数 |
| 输出 1 | `aligned` | `IMAGE` | 图像批次 |
| 输出 2 | `flow` | `IMAGE` | 图像批次 |

<a name="node-9"></a>

### Batch Average Image

工作流标识 `BatchAverageImage`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["Batch Average Image"]
    A["images · IMAGE<br/>operation · COMBO"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `operation` | `COMBO` | `mean` / `median` |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-10"></a>

### Batch Normalize (Image)

工作流标识 `BatchNormalizeImage`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["Batch Normalize (Image)"]
    A["images · IMAGE<br/>factor · FLOAT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `factor` | `FLOAT` | -10.0 ～ 10.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
