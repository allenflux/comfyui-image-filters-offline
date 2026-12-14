# ComfyUI-Image-Filters · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `PoissonNoise`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["Poisson Noise Image"]
    A["image · IMAGE<br/>gain · FLOAT<br/>gain_r · FLOAT<br/>gain_g · FLOAT<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `gain` | `FLOAT` | 0.001 ～ 1000000 |
| 必填 | `gain_r` | `FLOAT` | 0 ～ 1000000 |
| 必填 | `gain_g` | `FLOAT` | 0 ～ 1000000 |
| 必填 | `gain_b` | `FLOAT` | 0 ～ 1000000 |
| 必填 | `clamp` | `BOOLEAN` | 布尔值 |
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-32"></a>

### Relight (Simple)

工作流标识 `RelightSimple`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["Relight (Simple)"]
    A["image · IMAGE<br/>normals · IMAGE<br/>x · FLOAT<br/>y · FLOAT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `normals` | `IMAGE` | 图像批次 |
| 必填 | `x` | `FLOAT` | -1.0 ～ 1.0 |
| 必填 | `y` | `FLOAT` | -1.0 ～ 1.0 |
| 必填 | `z` | `FLOAT` | -1.0 ～ 1.0 |
| 必填 | `brightness` | `FLOAT` | 0.0 ～ 100 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-33"></a>

### Remap Range

工作流标识 `RemapRange`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["Remap Range"]
    A["image · IMAGE<br/>blackpoint · FLOAT<br/>whitepoint · FLOAT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `blackpoint` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `whitepoint` | `FLOAT` | 0.01 ～ 1.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-34"></a>

### Restore Detail

工作流标识 `RestoreDetail`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["Restore Detail"]
    A["images · IMAGE<br/>detail · IMAGE<br/>mode · COMBO<br/>blur_type · COMBO<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `detail` | `IMAGE` | 图像批次 |
| 必填 | `mode` | `COMBO` | `add` / `multiply` |
| 必填 | `blur_type` | `COMBO` | 下拉选项 |
| 必填 | `blur_size` | `INT` | 1 ～ 1023 |
| 必填 | `factor` | `FLOAT` | -10.0 ～ 10.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-35"></a>

### Shuffle Channels

工作流标识 `ShuffleChannels`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["Shuffle Channels"]
    A["image · IMAGE<br/>red · COMBO<br/>green · COMBO<br/>blue · COMBO<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `red` | `COMBO` | 下拉选项 |
| 必填 | `green` | `COMBO` | 下拉选项 |
| 必填 | `blue` | `COMBO` | 下拉选项 |
| 必填 | `alpha` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-36"></a>

### Tonemap

工作流标识 `Tonemap`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["Tonemap"]
    A["images · IMAGE<br/>input_mode · COMBO<br/>output_mode · COMBO<br/>tonemap_scale · FLOAT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `input_mode` | `COMBO` | 下拉选项 |
| 必填 | `output_mode` | `COMBO` | 下拉选项 |
| 必填 | `tonemap_scale` | `FLOAT` | 0.1 ～ 10 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-37"></a>

### UnTonemap

工作流标识 `UnTonemap`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["UnTonemap"]
    A["images · IMAGE<br/>input_mode · COMBO<br/>output_mode · COMBO<br/>tonemap_scale · FLOAT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `input_mode` | `COMBO` | 下拉选项 |
| 必填 | `output_mode` | `COMBO` | 下拉选项 |
| 必填 | `tonemap_scale` | `FLOAT` | 0.1 ～ 10 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-38"></a>

### Extract N Frames

工作流标识 `ExtractNFrames`　·　菜单 `Image-Filters/image/frames`

```mermaid
flowchart LR
    N["Extract N Frames"]
    A["frames · INT"] -->|必填| N
    B["images · IMAGE<br/>masks · MASK"] -->|可选| N
    N -->|输出| Z["index_list · LIST<br/>images · IMAGE<br/>masks · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `frames` | `INT` | 整数 |
| 可选 | `images` | `IMAGE` | 图像批次 |
| 可选 | `masks` | `MASK` | 遮罩 |
| 输出 1 | `index_list` | `LIST` | — |
| 输出 2 | `images` | `IMAGE` | 图像批次 |
| 输出 3 | `masks` | `MASK` | 遮罩 |

<a name="node-39"></a>

### Merge Frames By Index

工作流标识 `MergeFramesByIndex`　·　菜单 `Image-Filters/image/frames`

```mermaid
flowchart LR
    N["Merge Frames By Index"]
    A["index_list · LIST<br/>orig_images · IMAGE<br/>images · IMAGE"] -->|必填| N
    B["orig_masks · MASK<br/>masks · MASK"] -->|可选| N
    N -->|输出| Z["images · IMAGE<br/>masks · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `index_list` | `LIST` | — |
| 必填 | `orig_images` | `IMAGE` | 图像批次 |
| 必填 | `images` | `IMAGE` | 图像批次 |
| 可选 | `orig_masks` | `MASK` | 遮罩 |
| 可选 | `masks` | `MASK` | 遮罩 |
| 输出 1 | `images` | `IMAGE` | 图像批次 |
| 输出 2 | `masks` | `MASK` | 遮罩 |

<a name="node-40"></a>

### Batch Average Un-Jittered

工作流标识 `BatchAverageUnJittered`　·　菜单 `Image-Filters/image/jitter`

```mermaid
flowchart LR
    N["Batch Average Un-Jittered"]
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

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)
