# ComfyUI-Image-Filters · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-06.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Visualize Latents](#node-61) | `VisualizeLatents` | 1 / 0 | `IMAGE` |

<a name="node-61"></a>

### Visualize Latents

工作流标识 `VisualizeLatents`　·　菜单 `Image-Filters/utils`

```mermaid
flowchart LR
    N["Visualize Latents"]
    A["latent · LATENT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-06.md)
