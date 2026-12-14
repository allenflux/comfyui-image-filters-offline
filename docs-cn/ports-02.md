# Image Filters · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `BetterFilmGrain`　·　菜单 `Image-Filters/image`

![Better Film Grain · 接线图](art/node-011.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `scale` | `FLOAT` | 0.25 ～ 2.0 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `saturation` | `FLOAT` | 0.0 ～ 2.0 |
| 必填 | `toe` | `FLOAT` | -0.2 ～ 0.5 |
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-12"></a>

### Bilateral Filter Image

工作流标识 `BilateralFilterImage`　·　菜单 `Image-Filters/image`

![Bilateral Filter Image · 接线图](art/node-012.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `size` | `INT` | 1 ～ 64 |
| 必填 | `sigma_color` | `FLOAT` | 0.01 ～ 1000.0 |
| 必填 | `sigma_space` | `FLOAT` | 0.01 ～ 1000.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-13"></a>

### Blur Image (Fast)

工作流标识 `BlurImageFast`　·　菜单 `Image-Filters/image`

![Blur Image (Fast) · 接线图](art/node-013.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `radius_x` | `INT` | 0 ～ 1023 |
| 必填 | `radius_y` | `INT` | 0 ～ 1023 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-14"></a>

### Clamp Image

工作流标识 `ClampImage`　·　菜单 `Image-Filters/image`

![Clamp Image · 接线图](art/node-014.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `blackpoint` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `whitepoint` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-15"></a>

### Color Match Image

工作流标识 `ColorMatchImage`　·　菜单 `Image-Filters/image`

![Color Match Image · 接线图](art/node-015.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `reference` | `IMAGE` | 图像批次 |
| 必填 | `blur_type` | `COMBO` | 下拉选项 |
| 必填 | `blur_size` | `INT` | 0 ～ 1023 |
| 必填 | `factor` | `FLOAT` | -10.0 ～ 10.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-16"></a>

### Convert Normals

工作流标识 `ConvertNormals`　·　菜单 `Image-Filters/image`

![Convert Normals · 接线图](art/node-016.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `normals` | `IMAGE` | 图像批次 |
| 必填 | `input_mode` | `COMBO` | 下拉选项 |
| 必填 | `output_mode` | `COMBO` | 下拉选项 |
| 必填 | `scale_XY` | `FLOAT` | 0 ～ 100 |
| 必填 | `normalize` | `BOOLEAN` | 布尔值 |
| 必填 | `fix_black` | `BOOLEAN` | 布尔值 |
| 可选 | `optional_fill` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-17"></a>

### Depth To Normals

工作流标识 `DepthToNormals`　·　菜单 `Image-Filters/image`

![Depth To Normals · 接线图](art/node-017.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `depth` | `IMAGE` | 图像批次 |
| 必填 | `scale` | `FLOAT` | 0.001 ～ 1000 |
| 必填 | `output_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `normals` | `IMAGE` | 图像批次 |

<a name="node-18"></a>

### Difference Checker

工作流标识 `DifferenceChecker`　·　菜单 `Image-Filters/image`

![Difference Checker · 接线图](art/node-018.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images1` | `IMAGE` | 图像批次 |
| 必填 | `images2` | `IMAGE` | 图像批次 |
| 必填 | `multiplier` | `FLOAT` | 0.01 ～ 1000.0 |
| 必填 | `print_MAE` | `BOOLEAN` | 布尔值 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

可作为工作流执行终点。

<a name="node-19"></a>

### Enhance Detail

工作流标识 `EnhanceDetail`　·　菜单 `Image-Filters/image`

![Enhance Detail · 接线图](art/node-019.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `filter_radius` | `INT` | 1 ～ 64 |
| 必填 | `sigma` | `FLOAT` | 0.01 ～ 100.0 |
| 必填 | `denoise` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `detail_mult` | `FLOAT` | 浮点数 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-20"></a>

### Exposure Adjust

工作流标识 `ExposureAdjust`　·　菜单 `Image-Filters/image`

![Exposure Adjust · 接线图](art/node-020.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `stops` | `FLOAT` | -100 ～ 100 |
| 必填 | `input_mode` | `COMBO` | 下拉选项 |
| 必填 | `output_mode` | `COMBO` | 下拉选项 |
| 必填 | `tonemap` | `COMBO` | 下拉选项 |
| 必填 | `tonemap_scale` | `FLOAT` | 0.1 ～ 10 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
