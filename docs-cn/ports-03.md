# ComfyUI-Image-Filters · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `FrequencyCombine`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["Frequency Combine"]
    A["high_frequency · IMAGE<br/>low_frequency · IMAGE<br/>mode · COMBO<br/>eps · FLOAT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `high_frequency` | `IMAGE` | 图像批次 |
| 必填 | `low_frequency` | `IMAGE` | 图像批次 |
| 必填 | `mode` | `COMBO` | `subtract` / `divide` |
| 必填 | `eps` | `FLOAT` | 0.01 ～ 0.99 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-22"></a>

### Frequency Separate

工作流标识 `FrequencySeparate`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["Frequency Separate"]
    A["original · IMAGE<br/>low_frequency · IMAGE<br/>mode · COMBO<br/>eps · FLOAT"] -->|必填| N
    N -->|输出| Z["high_frequency · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `original` | `IMAGE` | 图像批次 |
| 必填 | `low_frequency` | `IMAGE` | 图像批次 |
| 必填 | `mode` | `COMBO` | `subtract` / `divide` |
| 必填 | `eps` | `FLOAT` | 0.01 ～ 0.99 |
| 输出 1 | `high_frequency` | `IMAGE` | 图像批次 |

<a name="node-23"></a>

### Game Of Life

工作流标识 `GameOfLife`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["Game Of Life"]
    A["width · INT<br/>height · INT<br/>cell_size · INT<br/>seed · INT<br/>另有 2 项"] -->|必填| N
    B["optional_start · MASK"] -->|可选| N
    N -->|输出| Z["image · IMAGE<br/>mask · MASK<br/>off · MASK<br/>on · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `width` | `INT` | 8 ～ 1024 |
| 必填 | `height` | `INT` | 8 ～ 1024 |
| 必填 | `cell_size` | `INT` | 8 ～ 1024 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `steps` | `INT` | 1 ～ 999999 |
| 可选 | `optional_start` | `MASK` | 遮罩 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `mask` | `MASK` | 遮罩 |
| 输出 3 | `off` | `MASK` | 遮罩 |
| 输出 4 | `on` | `MASK` | 遮罩 |

<a name="node-24"></a>

### Guided Filter Image

工作流标识 `GuidedFilterImage`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["Guided Filter Image"]
    A["images · IMAGE<br/>guide · IMAGE<br/>size · INT<br/>sigma · FLOAT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `guide` | `IMAGE` | 图像批次 |
| 必填 | `size` | `INT` | 0 ～ 1023 |
| 必填 | `sigma` | `FLOAT` | 0.01 ～ 100.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-25"></a>

### Image Constant Color (HSV)

工作流标识 `ImageConstantHSV`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["Image Constant Color (HSV)"]
    A["width · INT<br/>height · INT<br/>batch_size · INT<br/>hue · FLOAT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `width` | `INT` | 1 ～ 8192 |
| 必填 | `height` | `INT` | 1 ～ 8192 |
| 必填 | `batch_size` | `INT` | 1 ～ 4096 |
| 必填 | `hue` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `saturation` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `value` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-26"></a>

### Image Constant Color (RGB)

工作流标识 `ImageConstant`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["Image Constant Color (RGB)"]
    A["width · INT<br/>height · INT<br/>batch_size · INT<br/>red · FLOAT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `width` | `INT` | 1 ～ 8192 |
| 必填 | `height` | `INT` | 1 ～ 8192 |
| 必填 | `batch_size` | `INT` | 1 ～ 4096 |
| 必填 | `red` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `green` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `blue` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-27"></a>

### Image Matting

工作流标识 `ImageMatting`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["Image Matting"]
    A["images · IMAGE<br/>trimap · MASK<br/>preblur · INT<br/>blackpoint · FLOAT<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["matte · MASK<br/>fg · IMAGE<br/>bg · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `trimap` | `MASK` | 遮罩 |
| 必填 | `preblur` | `INT` | 0 ～ 256 |
| 必填 | `blackpoint` | `FLOAT` | 0.0 ～ 0.99 |
| 必填 | `whitepoint` | `FLOAT` | 0.01 ～ 1.0 |
| 必填 | `max_iterations` | `INT` | 10 ～ 10000 |
| 必填 | `estimate_fg` | `BOOLEAN` | 布尔值 |
| 输出 1 | `matte` | `MASK` | 遮罩 |
| 输出 2 | `fg` | `IMAGE` | 图像批次 |
| 输出 3 | `bg` | `IMAGE` | 图像批次 |

<a name="node-28"></a>

### Keyer

工作流标识 `Keyer`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["Keyer"]
    A["images · IMAGE<br/>operation · COMBO<br/>low · FLOAT<br/>high · FLOAT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["image · IMAGE<br/>alpha · IMAGE<br/>mask · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `operation` | `COMBO` | 下拉选项 |
| 必填 | `low` | `FLOAT` | 浮点数 |
| 必填 | `high` | `FLOAT` | 浮点数 |
| 必填 | `gamma` | `FLOAT` | 浮点数 |
| 必填 | `premult` | `BOOLEAN` | 布尔值 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `alpha` | `IMAGE` | 图像批次 |
| 输出 3 | `mask` | `MASK` | 遮罩 |

<a name="node-29"></a>

### Median Filter Image

工作流标识 `MedianFilterImage`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["Median Filter Image"]
    A["images · IMAGE<br/>size · INT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `size` | `INT` | 1 ～ 1023 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-30"></a>

### Normal Map (Simple)

工作流标识 `NormalMapSimple`　·　菜单 `Image-Filters/image`

```mermaid
flowchart LR
    N["Normal Map (Simple)"]
    A["images · IMAGE<br/>scale_XY · FLOAT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `scale_XY` | `FLOAT` | 0 ～ 100 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)
